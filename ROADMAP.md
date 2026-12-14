# Futures fonctionnalités

## Mes demandes

Objectif : permettre à l’utilisateur de suivre ses tickets sans ouvrir GLPI, avec des informations fiables et compréhensibles. Le suivi passe par une liste dans l’application, pas par des questions posées à l’agent : l’affichage est instantané et le LLM ne risque pas d’inventer un statut.

Ordre conseillé : 1, 2, 3, puis 4.

### 1. Notifications par e-mail de GLPI (aucun code)

GLPI prévient déjà le demandeur à la création, à chaque suivi et à chaque changement de statut ; l’application met l’utilisateur SSO en demandeur, il les reçoit donc. Il suffit de vérifier que les notifications sont actives dans GLPI et que les adresses e-mail des utilisateurs remontent bien de l’AD. Aucune notification n’est à développer dans l’application.

### 2. Page « Mes demandes »

- Lien « Mes demandes » dans l’en-tête de la page.
- Liste des tickets du demandeur : titre, date, statut, dernier message du technicien, lien « Voir dans GLPI ».
- Statuts traduits en langage clair : « Nouveau » → « Reçu », « En cours » → « Un technicien s’en occupe », « En attente » → « On attend votre réponse », « Résolu » → « Réglé ? », « Clos » → « Terminé ».
- Seuls les suivis publics sont affichés, jamais les suivis privés ni les tâches internes.
- `GET /api/my-tickets` : tickets dont l’utilisateur de la session est demandeur, filtrés côté serveur sur son **id GLPI** (celui déjà déterminé à la création d’un ticket), pas sur un nom.
- `GET /api/tickets/{id}` : détail d’un ticket et ses suivis publics. Le serveur vérifie que l’utilisateur en est bien le demandeur, sinon 404.
- Les données GLPI ne sont jamais exposées telles quelles au navigateur : le backend ne renvoie que les champs utiles.

### 3. Répondre à un ticket « En attente »

- Zone de réponse sur un ticket en attente (avec le micro si la dictée vocale est en place).
- `POST /api/tickets/{id}/followup` : ajoute un suivi public avec le compte de service, au nom de l’utilisateur, après la même vérification du demandeur. Pièces jointes possibles, avec les mêmes contrôles qu’à la création.
- C’est l’action de suivi la plus utile : aujourd’hui, l’utilisateur doit passer par GLPI ou par e-mail pour répondre au technicien.

### 4. Détection des doublons par l’agent

- Lors d’une nouvelle demande, le serveur ajoute au dossier envoyé au LLM les titres des tickets ouverts de l’utilisateur.
- Si l’un d’eux semble correspondre, l’agent le signale : « Vous avez déjà une demande en cours pour l’imprimante, voulez-vous y ajouter cette information ? ». L’utilisateur peut alors compléter ce ticket (point 3) au lieu d’en créer un nouveau.
- Impose de faire évoluer `TECH_CONTRACT`, `normalize()`, `app.js` et le faux LLM de `mock_services.py`.

## Dictée vocale

Beaucoup d’utilisateurs décrivent plus facilement leur problème à l’oral qu’à l’écrit. Une dictée de qualité moyenne suffit, puisque l’agent reformule la description.

- **Bouton micro** dans le champ de description et dans le champ de réponse libre de chaque question (les choix proposés restent cliquables) : l’utilisateur peut faire tout le parcours à la voix. L’enregistrement utilise `MediaRecorder` (natif, sans dépendance). Le texte transcrit s’ajoute au champ et l’utilisateur peut le corriger avant d’envoyer.
- **`POST /api/stt`** (multipart, fichier audio) : le backend relaie l’audio par httpx vers un serveur Whisper local compatible OpenAI (`/v1/audio/transcriptions`, par exemple faster-whisper ou whisper.cpp) et renvoie le texte. Durée et taille de l’enregistrement bornées. Les erreurs sont tracées dans le journal.
- **Réglages dans l’admin** : section « Dictée » (activée ou non, URL du serveur, modèle, langue `fr`, clé éventuelle dans `SECRET_PATHS`), avec un bouton de test. La dictée est désactivée par défaut, et le bouton micro reste masqué tant qu’elle n’est pas configurée (à exposer dans `GET /api/me` ou équivalent).

Points d’attention :

- Ne pas utiliser l’API `SpeechRecognition` du navigateur : dans Chrome et Edge, elle envoie l’audio vers le cloud (Google ou Microsoft), ce qui va à l’encontre du choix d’un LLM local.
- Le micro n’est accessible qu’en HTTPS. La demande d’autorisation peut être évitée par GPO (`AudioCaptureAllowedUrls`).
- La lecture à voix haute (TTS) n’est pas prévue : les questions sont courtes, le ticket doit être relu, et les lecteurs d’écran couvrent déjà ce besoin.
