# SECHE// : mise en ligne

1. Crée un repo GitHub **public** (ex: `seche`) et envoie-y tous ces fichiers (garde le dossier `.github`).
2. Settings > Pages > Source : "Deploy from a branch", branche `main`, dossier `/ (root)`.
3. Ton app : `https://TON-PSEUDO.github.io/seche/` : ouvre-la sur ton tel, puis "Ajouter à l'écran d'accueil".
4. Installe l'app **ntfy** (Android/iOS), abonne-toi à un topic secret long, ex: `seche-x8k2q9m4v7`.
5. Repo > Settings > Secrets and variables > Actions > New secret : nom `NTFY_TOPIC`, valeur = ton topic.
6. Onglet Actions > Rappels > Run workflow pour tester.

Heures en UTC : en été (heure d'été FR), décale les crons d'une heure en moins (ex: 6:30 -> 5:30).
Si le repo reste inactif 60 jours, GitHub désactive les crons : relance-les dans l'onglet Actions.
