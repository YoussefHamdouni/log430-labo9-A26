# Labo 09 – Réponse à la question 2

## Question 2

> Observez la latence moyenne des deux approches affichée dans la sortie du test. Laquelle a la latence moyenne la plus élevée et pourquoi? Illustrez votre réponse avec les sorties du terminal.

### Test : 20 threads sur l'article 3 (stock initial : 2), YugabyteDB

```bash
docker exec python_app python tests/concurrency_test.py --threads 20 --product 3
```

```txt
  Stratégie : Pessimiste (SELECT FOR UPDATE)
  ...
  ✅ thread 10  user_id=2  HTTP 201  0.141s  →  {'order_id': 1, 'total': '5.75'}
  ✅ thread 17  user_id=3  HTTP 201  0.181s  →  {'order_id': 101, 'total': '5.75'}
  (18 autres threads : HTTP 409, entre 0.187s et 0.311s)

  Résultat : 2 commande(s) réussie(s), 18 échouée(s) sur 20 threads
  Latence moyenne (succès)  : 0.161s
  Latence moyenne (échecs)  : 0.217s
  Latence moyenne (total)   : 0.212s

  Stratégie : Optimiste  (version + UPDATE conditionnel)
  ...
  ✅ thread 16  user_id=2  HTTP 201  0.057s  →  {'order_id': 2, 'total': '5.75'}
  ✅ thread 17  user_id=3  HTTP 201  0.073s  →  {'order_id': 102, 'total': '5.75'}
  (18 autres threads : HTTP 409, entre 0.2s et 0.362s)

  Résultat : 2 commande(s) réussie(s), 18 échouée(s) sur 20 threads
  Latence moyenne (succès)  : 0.065s
  Latence moyenne (échecs)  : 0.3s
  Latence moyenne (total)   : 0.276s
```

Stock final, vérifié depuis la machine hôte : l'article 3 est à 0, sans survente.

```txt
> curl http://localhost:5000/stocks
[{"product_id":1,"quantity":1000},{"product_id":2,"quantity":500},{"product_id":3,"quantity":0},{"product_id":4,"quantity":90}]
```

| Stratégie | Succès | Échecs | **Total** |
|---|---|---|---|
| Pessimiste | 0,161 s | 0,217 s | **0,212 s** |
| Optimiste | 0,065 s | 0,300 s | **0,276 s** |

### Réponse

Les deux stratégies sont **correctes** : seulement 2 commandes passent sur 20, et le stock de l'article 3 finit à 0. La différence est dans la latence : **l'approche optimiste a la latence moyenne la plus élevée** (0,276 s contre 0,212 s, soit environ 30 % de plus).

Le résultat se lit en deux parties :

- **Les succès sont plus rapides en optimiste** (0,065 s contre 0,161 s). Une transaction optimiste ne prend aucun verrou : elle lit, puis écrit si la version n'a pas changé. Les deux gagnants n'attendent personne. En pessimiste, même les gagnants passent par `SELECT … FOR UPDATE` : le second doit attendre que le premier fasse son commit pour obtenir le verrou.

- **Les échecs sont beaucoup plus lents en optimiste** (0,300 s contre 0,217 s), et ce sont eux qui font monter la moyenne, puisqu'ils représentent 18 requêtes sur 20. En pessimiste, un perdant attend son tour, lit le stock à 0 et échoue tout de suite. En optimiste, un perdant **recommence** : quand son `UPDATE … WHERE version = :old_version` ne touche aucune ligne (`rowcount == 0`), il fait un rollback, attend un délai aléatoire et relit tout. Et quand il relit un stock à 0, l'erreur « Insufficient stock » est attrapée par le même `except`, qui **recommence encore**, jusqu'à `max_retries = 5` :

```python
        except Exception as exc:
            session.rollback()
            logger.debug(f"[OPTIMISTIC] Attempt {attempt} failed: {exc}")
            if attempt == max_retries:
                return None
            time.sleep(random.uniform(0.01, 0.1))
```

Chaque requête perdante paie donc jusqu'à 4 pauses de 10 à 100 ms (environ 0,22 s en moyenne), plus 5 allers-retours vers la base distribuée, avant d'abandonner. C'est ce qui explique les 0,3 s.

**Conclusion :** avec une forte contention (20 requêtes sur une ligne qui n'a que 2 unités), presque toutes les transactions optimistes entrent en conflit, et leurs tentatives répétées coûtent plus cher que l'attente en file du verrou pessimiste. Le verrouillage optimiste est avantageux quand les conflits sont **rares**. Ici, ils sont la règle.