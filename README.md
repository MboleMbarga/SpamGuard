ETUDIANT A: MBOLE MBARGA SYLVIE IR
partie A
1.Sur votre téléphone et sur le PC, ouvrez https://spamguard.sikapal.org/api/sante. Notez la
réponse.
{"statut":"ok"}
Partie A — Explorer l'API avant de coder


3. Tableau des routes 

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
| :--- | :--- | :--- | :---: | :--- |
| GET | /api/sante | Aucun | 200 | {"statut": "ok"} |
| GET | /api/modele | Aucun | 200 | {
  "algorithme": "Naive Bayes",
  "exactitude": 0.9874,
  "precision_spam": 0.9927,
  "rappel_spam": 0.9128,
  "f1_spam": 0.951,
  "nb_entrainement": 4459,
  "nb_test": 1115,
  "date_entrainement": "2026-11-11 19:17"
} |
| POST | /api/analyser | {"Text": "Urgent! Your package is blocked at customs. Pay €2 via [http://bit.ly/colis-fr](http://bit.ly/colis-fr) Delivery."} | `200` | {
  "spam": true,
  "label": "spam",
  "probabilite_spam": 1
}|
| POST | /api/analyser (texte vide) | {"texte": ""} | 422 | {
  "status": 422,
  "message": "Le texte doit contenir entre 1 et 1000 caractères."
} |

4. Correspondance dans le projet Android
Interface Java décrivant les appels Retrofit :network/ApiService.java
Classe Java correspondant à la réponse de  /api/analyser : model/ReponseAnalyse.java
Classe Java correspondant à la réponse de GET /api/modele :model/InfosModele.java
Classe Java correspondant à la réponse de GET /api/sante :model/EtatServeur.java


Partie D — Comprendre les erreurs réseau

| # | Situation provoquée | Méthode appelée | Message ou exception obtenue | Explication en une phrase |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Téléphone en mode avion | onFailure | UnknownHostException : Unable to resolve host "spamguard.sikapal.org": No address associated with hostname | Aucune connexion internet pour se connecter au serveur |
| 2 | Faute de frappe dans le nom de domaine | onFailure| SSLHandshakeException : Chain validation failed | Le serveur DNS ne trouve aucune adresse IP associée à ce nom de domaine  |
| 3 | URL en http:// au lieu de https:// | onFailure | UnknownServiceException : CLEARTEXT communication to spamguard.sikapal.org not permitted by network security policy| Android bloque par défaut le trafic HTTP non chiffré |
| 4 | Chemin erroné dans ApiService (api/sant) | onResponse | Code HTTP 404 | Le serveur HTTPS a bien reçu la requête, mais la route /api/sant n'existe pas sur l'API FastAPI. |
| 5 | Analyse d'un texte composé uniquement d'espaces, envoyé sans vérification côté app | onResponse | Code HTTP 422  | Le serveur a bien reçu le JSON, mais la validation Pydantic de FastAPI rejette le texte vide après suppression des espaces. |