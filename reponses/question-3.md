# Labo 09 – Réponse à la question 3

## Question 3

> Répétez le test avec 5 threads au lieu de 20. Quelle approche a actuellement la latence moyenne la plus élevée et pourquoi? Illustrez votre réponse avec les sorties du terminal.

### Test : 5 threads sur l'article 3 (stock initial : 2), YugabyteDB

```bash
docker exec python_app python tests/concurrency_test.py --threads 5 --product 3
```

```txt
  Stratégie : Pessimiste (SELECT FOR UPDATE)
  ✅ thread 0  user_id=1  HTTP 201  0.077s  →  {'order_id': 201, 'total': '5.75'}
  ❌ thread 1  user_id=2  HTTP 409  0.192s  →  {'error': 'Order failed (stock or constraint issue)'}
  ❌ thread 2  user_id=3  HTTP 409  0.141s  →  {'error': 'Order failed (stock or constraint issue)'}
  ✅ thread 3  user_id=1  HTTP 201  0.166s  →  {'order_id': 301, 'total': '5.75'}
  ❌ thread 4  user_id=2  HTTP 409  0.145s  →  {'error': 'Order failed (stock or constraint issue)'}

  Résultat : 2 commande(s) réussie(s), 3 échouée(s) sur 5 threads
  Latence moyenne (succès)  : 0.121s
  Latence moyenne (échecs)  : 0.159s
  Latence moyenne (total)   : 0.144s

  Stratégie : Optimiste  (version + UPDATE conditionnel)
  ❌ thread 0  user_id=1  HTTP 409  0.248s  →  {'error': 'Order failed (stock or constraint issue)'}
  ✅ thread 1  user_id=2  HTTP 201  0.102s  →  {'order_id': 202, 'total': '5.75'}
  ❌ thread 2  user_id=3  HTTP 409  0.268s  →  {'error': 'Order failed (stock or constraint issue)'}
  ❌ thread 3  user_id=1  HTTP 409  0.267s  →  {'error': 'Order failed (stock or constraint issue)'}
  ✅ thread 4  user_id=2  HTTP 201  0.092s  →  {'order_id': 401, 'total': '5.75'}

  Résultat : 2 commande(s) réussie(s), 3 échouée(s) sur 5 threads
  Latence moyenne (succès)  : 0.097s
  Latence moyenne (échecs)  : 0.261s
  Latence moyenne (total)   : 0.195s
```

Stock final : l'article 3 est toujours à 0.

```txt
> curl http://localhost:5000/stocks
[{"product_id":1,"quantity":1000},{"product_id":2,"quantity":500},{"product_id":3,"quantity":0},{"product_id":4,"quantity":90}]
```

### Comparaison avec 20 threads

| Stratégie | 20 threads (total) | 5 threads (total) | Échecs (20 → 5) |
|---|---|---|---|
| Pessimiste | 0,212 s | **0,144 s** | 0,217 s → 0,159 s |
| Optimiste | 0,276 s | **0,195 s** | 0,300 s → 0,261 s |

### Réponse

Avec 5 threads, **l'approche optimiste a encore la latence moyenne la plus élevée** (0,195 s contre 0,144 s). Les deux stratégies restent correctes : 2 commandes réussies et un stock final à 0.

- **Le pessimiste profite le plus de la baisse de contention.** Sa latence dépend surtout de la **longueur de la file d'attente** derrière le verrou de la ligne de l'article 3. Avec 5 transactions au lieu de 20, chacune attend moins longtemps son tour : la moyenne passe de 0,212 s à 0,144 s, et les échecs de 0,217 s à 0,159 s.

- **L'optimiste profite moins de la baisse, parce que le coût de ses échecs ne dépend presque pas du nombre de threads.** Ses succès restent les plus rapides (0,097 s contre 0,121 s), puisqu'ils ne prennent aucun verrou. Mais une requête perdante passe toujours par la boucle de tentatives : conflit de version ou stock insuffisant, rollback, pause aléatoire de 10 à 100 ms, puis nouvel essai, jusqu'à `max_retries = 5`. Que la contention vienne de 5 ou de 20 requêtes, un perdant fait le même nombre de tentatives avant d'abandonner. Ses échecs restent donc autour de 0,26 s (contre 0,3 s avec 20 threads).

- Il y a **2 gagnants sur 5** : 60 % des requêtes échouent, contre 90 % avec 20 threads. La contention est plus faible, mais pas encore assez pour que l'optimiste passe devant. Les échecs, plus coûteux, pèsent encore sur la moyenne.

**Conclusion :** tant que le stock disponible est beaucoup plus petit que le nombre de requêtes simultanées, la majorité des transactions échouent, et le pessimiste, qui fait échouer vite, reste le meilleur choix. L'optimiste deviendrait plus rapide si les conflits étaient rares, par exemple avec beaucoup de stock ou des requêtes sur des articles différents. Dans ce cas, presque toutes ses transactions réussiraient du premier coup, sans attendre de verrou.