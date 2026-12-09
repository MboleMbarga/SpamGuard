ETUDIANT A: MBOLE MBARGA IR
ETUDIANT B: MEKUI ANNA
1. Modèle qui répond toujours « ham » :
 * Exactitude : Environ 87 % (car 87 % des SMS du dataset sont normaux et seulement 13 % sont des spams).
 * Pourquoi c'est trompeur : Le dataset est déséquilibré. Même sans détecter un seul spam, le modèle semble performant avec 87 %, alors qu'il est totalement inutile. Il faut donc regarder le score F1 plutôt que l'exactitude seule.
2. Erreur la plus grave et métrique prioritaire :
 * Erreur la plus grave : Le Faux Positif (FP) — bloquer un vrai message important (code bancaire, message d'un proche) en le classant comme spam. (Note : un Faux Négatif (FN) est aussi risqué s'il laisse passer une grosse arnaque.)
 * Métrique à surveiller : La Précision (precision_spam) pour éviter de bloquer les vrais messages (ou le F1-score pour garder un bon équilibre avec le rappel).