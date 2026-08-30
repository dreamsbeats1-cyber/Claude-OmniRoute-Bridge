# 🔧 Guide d'intégration avancée : OmniRoute

Ce guide vous montre comment configurer OmniRoute côté **serveur** pour recevoir et traiter les messages envoyés depuis Claude Android via HTTP Shortcuts.

---

## 📋 Table des matières

1. [Recevoir les webhooks dans OmniRoute](#recevoir-les-webhooks-dans-omniroute)
2. [Configurer les événements](#configurer-les-événements)
3. [Traiter les messages avec des actions](#traiter-les-messages-avec-des-actions)
4. [Exemples d'intégration](#exemples-dintégration)
5. [Sécurité](#sécurité)

---

## 📥 Recevoir les webhooks dans OmniRoute

### Étape 1 : Créer un webhook entrant dans OmniRoute

Si OmniRoute a un endpoint pour **recevoir** des webhooks (c.-à-d. un endpoint `POST /webhooks/incoming` ou similaire) :

1. Ouvrez votre **OmniRoute Dashboard**
2. Allez dans **Settings** → **Webhooks** (ou **Integrations**)
3. Cliquez **Add Webhook** ou **New Incoming Webhook**
4. Remplissez :
   - **Name** : `Claude Android Bridge`
   - **URL Pattern** : `/webhooks/claude-android` (ou ce que vous voulez)
   - **Methods** : `POST`
   - **Description** : `Reçoit les réponses Claude depuis l'app Android`

5. **Save** → vous recevrez une **URL publique** (ex: `https://votre-omniroute.com/webhooks/claude-android`)

### Étape 2 : Utiliser l'URL dans HTTP Shortcuts

Retournez à votre téléphone et mettez à jour le raccourci HTTP Shortcuts :

1. Ouvrez **HTTP Shortcuts**
2. Éditez le raccourci **"Envoyer à Claude"**
3. Changez l'**URL** en celle fournie par OmniRoute
4. **Save**

✅ Maintenant, chaque envoi ira directement à votre OmniRoute.

---

## 🎯 Configurer les événements

### Format attendu par OmniRoute

Quand OmniRoute reçoit un webhook, il le traite selon la structure du JSON. Voici ce que vous envoyez :

```json
{
  "source": "Claude Android",
  "timestamp": "2026-08-30 15:45:23",
  "text": "Votre réponse Claude ici..."
}
```

### Adapter le format si OmniRoute attend un schéma différent

Si OmniRoute demande un format spécifique (ex: avec des champs différents), modifiez le **"Raw (JSON)"** body dans HTTP Shortcuts.

**Exemple** : si OmniRoute attend `{ "content": "...", "source_app": "..." }` :

Dans HTTP Shortcuts, changez le body en :
```json
{
  "content": "{{input}}",
  "source_app": "Claude Android",
  "received_at": "{{#date 'yyyy-MM-dd HH:mm:ss'}}"
}
```

---

## ⚙️ Traiter les messages avec des actions

Une fois qu'OmniRoute reçoit le webhook, vous pouvez configurer des **actions** ou **workflows**.

### Exemple 1 : Logger les messages

Configurez OmniRoute pour stocker chaque message reçu dans une base de données ou un fichier log.

**Dans OmniRoute Dashboard** (pseudo-interface) :
```
Webhook reçu → Trigger: "claude-android"
  → Action: "Log to Database"
  → Mapper: { message: "{{text}}", app: "{{source}}", date: "{{timestamp}}" }
```

### Exemple 2 : Envoyer une notification

Quand un message Claude arrive, envoyer une notification à un autre service (email, Slack, etc.).

```
Webhook reçu → Trigger: "claude-android"
  → Action: "Send Email"
  → To: "your@email.com"
  → Body: "Nouveau message Claude: {{text}}"
```

### Exemple 3 : Router vers plusieurs destinations

Envoyer le message à plusieurs services selon le contenu.

```
Webhook reçu → Trigger: "claude-android"
  → Condition: "if text contains 'urgent'"
    → Action: "Send to Priority Queue"
  → Else:
    → Action: "Send to Normal Queue"
```

---

## 💡 Exemples d'intégration

### Cas d'usage 1 : Archivage des conversations Claude

**Objectif** : Garder un historique de toutes les conversations Claude/OmniRoute.

**Flux** :
1. HTTP Shortcuts envoie le message à OmniRoute
2. OmniRoute reçoit le webhook
3. OmniRoute sauvegarde dans une base de données (MongoDB, PostgreSQL, etc.)
4. Vous pouvez consulter l'historique dans OmniRoute Dashboard

**Exemple de configuration OmniRoute** (pseudo-code) :
```javascript
router.post('/webhooks/claude-android', async (req, res) => {
  const { source, timestamp, text } = req.body;
  
  // Sauvegarder dans la base de données
  await db.claudeMessages.insert({
    source,
    timestamp,
    text,
    receivedAt: new Date()
  });
  
  res.json({ success: true, message: "Message archivé" });
});
```

### Cas d'usage 2 : Intégration avec un assistant AI personnalisé

**Objectif** : Utiliser OmniRoute comme middleware pour enrichir la réponse Claude avant de la traiter.

**Flux** :
1. Claude Android → HTTP Shortcuts → OmniRoute
2. OmniRoute appelle un autre service (ex: votre API personnalisée)
3. Le service enrichit/traite le message
4. Résultat stocké ou envoyé ailleurs

**Exemple** :
```javascript
router.post('/webhooks/claude-android', async (req, res) => {
  const { text } = req.body;
  
  // Appeler votre API pour traiter le texte
  const processed = await myCustomAPI.process(text);
  
  // Envoyer vers une autre destination
  await sendToService(processed);
  
  res.json({ success: true, processed });
});
```

### Cas d'usage 3 : Synchronisation avec une base de données

**Objectif** : Synchroniser les messages Claude avec un CRM, Notion, Google Sheets, etc.

**Flux** :
1. HTTP Shortcuts → OmniRoute → Google Sheets API
2. Chaque message est ajouté à une ligne de la feuille

**Configuration simplifiée** :
```javascript
// Dans OmniRoute, créer une action "Google Sheets"
POST /webhooks/claude-android
  → Mapper: { message: "{{text}}", timestamp: "{{timestamp}}" }
  → Appeler: Google Sheets API
  → Ajouter une ligne avec les données mappées
```

---

## 🔐 Sécurité

### Valider la provenance du webhook

Si vous voulez vous assurer que le webhook vient **vraiment** de votre téléphone (et pas d'un attaquant), utilisez une **clé secrète** :

#### Côté HTTP Shortcuts (téléphone)

1. Ouvrez le raccourci dans **HTTP Shortcuts**
2. Allez dans **Advanced** → **Headers** → Ajoutez :
   ```
   X-Webhook-Secret: votre-clé-secrète-ici
   ```
   *(Remplacez par une clé complexe, ex: `abc123xyz789`)*

#### Côté OmniRoute (serveur)

Vérifiez le header avant de traiter :

```javascript
router.post('/webhooks/claude-android', (req, res) => {
  const secret = req.headers['x-webhook-secret'];
  
  if (secret !== process.env.WEBHOOK_SECRET) {
    return res.status(401).json({ error: "Unauthorized" });
  }
  
  // Traiter le webhook
  const { source, timestamp, text } = req.body;
  // ... votre logique ...
  
  res.json({ success: true });
});
```

### Rate limiting (limiter les requêtes)

Si vous avez peur de recevoir trop de messages d'un coup :

1. Configurez OmniRoute pour **limiter** le nombre de requêtes par minute/heure
2. Ou ajoutez un **délai** entre chaque traitement

---

## 📊 Monitoring et debugging

### Voir les webhooks reçus

Dans **OmniRoute Dashboard** :
1. Allez dans **Webhooks** ou **Logs**
2. Cherchez les entrées pour `claude-android`
3. Cliquez sur une entrée pour voir le **JSON brut** reçu
4. Vérifiez les **erreurs** ou **statuts** si quelque chose ne va pas

### Tester le webhook manuellement

Utilisez **cURL** ou **Postman** pour envoyer un test :

```bash
curl -X POST 'https://votre-omniroute.com/webhooks/claude-android' \
  -H 'Content-Type: application/json' \
  -H 'X-Webhook-Secret: votre-clé-secrète-ici' \
  -d '{
    "source": "Claude Android",
    "timestamp": "2026-08-30 15:45:23",
    "text": "Message de test"
  }'
```

### Répondre avec un statut

Assurez-vous que le webhook OmniRoute renvoie toujours un **status 200 OK** :

```javascript
res.status(200).json({ success: true, message: "Webhook traité avec succès" });
```

---

## 🚀 Prochaines étapes

1. ✅ Tester avec webhook.site (fait)
2. ✅ Configurer HTTP Shortcuts sur le téléphone (fait)
3. ✅ Intégrer avec OmniRoute (ce guide)
4. 🔄 Surveiller les webhooks reçus dans OmniRoute
5. 🎯 Ajouter des actions/workflows dans OmniRoute
6. 🔐 Ajouter la sécurité (clé secrète, rate limiting)

---

## ❓ Support

Si vous avez des questions sur la configuration OmniRoute, consultez :
- [Documentation OmniRoute](https://github.com/diegosouzapw/OmniRoute)
- Les issues du dépôt OmniRoute
- Votre admin OmniRoute

Si vous avez des questions sur HTTP Shortcuts, consultez la doc officielle de l'app.

---

**Bonne intégration ! 🚀**
