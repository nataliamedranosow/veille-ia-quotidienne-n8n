# Veille IA quotidienne (n8n)

Workflow n8n qui t'envoie chaque jour à 8h un e-mail avec les 7 actualités de l'IA les plus utiles, expliquées simplement en français, et les hackathons annoncés dans tes communautés.

## Fonctionnement
1. Lecture des e-mails étiquetés « hackathon » dans Gmail : annonces que tu t'es transférées depuis WhatsApp.
2. Lecture de 7 flux RSS : OpenAI, Google DeepMind, Hugging Face, Import AI, ActuIA, The Verge (IA), blog n8n.
3. Filtre : articles des 2 derniers jours, pas déjà envoyés (mémoire de 30 jours), sans doublon. Classement par mots-clés, 15 articles gardés.
4. Gemini Flash-Lite choisit les 7 plus utiles, les explique en 2 phrases avec « Pour toi », et extrait des e-mails : nom, date, date limite d'inscription, lieu, lien.
5. E-mail Gmail : section « Hackathons et événements » (triée par date limite), puis les actualités. Rien de neuf : aucun e-mail.

## Transférer une annonce de hackathon depuis WhatsApp
1. Dans Gmail, créer un filtre : e-mails dont l'objet contient « hackathon » → appliquer l'étiquette « hackathon ».
2. Dans WhatsApp, copier le message d'annonce et te l'envoyer par e-mail avec l'objet « hackathon ».
3. Le lendemain à 8h, l'événement apparaît dans ta veille. Les e-mails de plus de 14 jours ne sont plus lus.

Seul le texte que tu envoies est lu. Aucune lecture automatique de WhatsApp.

## Garde-fous
- Un flux ou Gmail en panne est ignoré : le reste de la veille part quand même.
- L'IA ne peut pas inventer de lien d'article ni d'événement : seuls les identifiants réellement lus sont acceptés.
- Articles et e-mails sont traités comme des données, jamais comme des consignes.
- Le texte venant de l'IA est échappé ; seuls les liens http(s) sont cliquables.
- L'IA a pour consigne de ne jamais écrire de nom, de téléphone ni d'adresse e-mail dans les événements.
- Si la réponse de l'IA est illisible, la liste brute des articles est envoyée.

## Utiliser
1. Importer `workflow.json` dans n8n.
2. Configurer les credentials Google Gemini et Gmail, remplacer l'adresse du nœud 08 (`votre.email@example.com`).
3. Activer le workflow : la mémoire des éléments déjà envoyés ne fonctionne que workflow activé.

Aucune clé dans ce dépôt.

## Tester
`node tests/test_nodes.js` vérifie les nœuds de code avec de fausses données : article ancien, doublon, flux en panne, e-mail déjà traité, tentative d'injection, faux identifiants, lien dangereux, réponse IA illisible.

## Limites
- Pas testé dans n8n avec de vrais flux, Gemini et Gmail. Au premier lancement, vérifier que le nœud Gmail renvoie bien le texte du message (le code essaie `text`, `textPlain`, puis `snippet`, qui est plus court).
- Les hackathons dépendent de ce que tu transfères : rien n'est détecté tout seul. Anthropic n'a pas de flux RSS.
- Le tri par mots-clés est simple : il peut manquer une actualité qui n'utilise pas ces mots.
- Le modèle `gemini-3.5-flash-lite` est celui d'un autre workflow déjà utilisé ; sa disponibilité n'a pas été revérifiée ce jour.

Outils : n8n, Gemini, RSS, Gmail.
