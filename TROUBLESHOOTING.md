# 🐛 Troubleshooting : Guide de dépannage complet

Vous avez un problème ? Ce guide vous aide à le résoudre.

---

## 📋 Table des matières

1. [Problèmes d'installation](#problèmes-dinstallation)
2. [Problèmes de connexion](#problèmes-de-connexion)
3. [Problèmes avec le webhook](#problèmes-avec-le-webhook)
4. [Problèmes avec OmniRoute](#problèmes-avec-omniroute)
5. [Questions fréquentes](#questions-fréquentes)

---

## 🛠️ Problèmes d'installation

### ❌ HTTP Shortcuts ne s'installe pas

**Symptôme** : L'app ne télécharge pas ou reste bloquée.

**Solutions** :
1. Vérifiez que vous avez **au moins 100 MB** d'espace libre
2. Redémarrez votre téléphone
3. Allez dans **Settings** → **Apps** → désinstallez l'ancienne version (si présente)
4. Retournez au Play Store et réessayez
5. Si toujours bloqué, essayez une autre app : `Tasker` + `AutoInput` (plus complexe mais plus puissante)

### ❌ HTTP Shortcuts s'installe mais ne s'ouvre pas

**Symptôme** : L'app crash au démarrage.

**Solutions** :
1. Allez dans **Settings** → **Apps** → **HTTP Shortcuts** → **Storage** → **Clear Cache**
2. Redémarrez l'app
3. Si toujours pas, allez dans **Settings** → **Apps** → **HTTP Shortcuts** → **Permissions** → vérifiez que :
   - ✅ Camera (peut être nécessaire pour QR codes)
   - ✅ Network (pour envoyer des requêtes HTTP)
4. Si ça ne marche pas, désinstallez complètement et réinstallez

### ❌ Permission refusée / "HTTP Shortcuts doesn't have permission to..."

**Symptôme** : L'app demande une permission que vous refusez.

**Solutions** :
1. Ouvrez **Settings** → **Apps** → **HTTP Shortcuts** → **Permissions**
2. Pour chaque permission : **Allow** (Autoriser)
3. Les permissions critiques : `Network`, `Internet`
4. Les permissions optionnelles : `Camera`, `Storage`

---

## 🌐 Problèmes de connexion

### ❌ "Failed to send request" dans HTTP Shortcuts

**Symptôme** : Vous recevez une erreur quand vous essayez d'envoyer.

**Solutions** :
1. **Vérifiez la connexion Internet** :
   - Ouvrez un navigateur web et allez sur Google.com
   - Si Google n'ouvre pas, votre Internet est down
   - Redémarrez le Wi-Fi ou basculez sur les données mobiles

2. **Vérifiez l'URL** :
   - Retournez dans le raccourci et **copiez-collez** l'URL depuis webhook.site ou OmniRoute
   - Assurez-vous qu'elle commence par `https://` (pas `http://`)
   - Pas d'espaces avant/après l'URL

3. **Testez avec webhook.site** :
   - Allez sur https://webhook.site/1e272a7c-ee2a-492f-b4f3-608d6140f200
   - Changez l'URL du raccourci par celle-ci
   - Réessayez d'envoyer
   - Si ça marche ici, le problème est avec votre URL OmniRoute

4. **Timeout** :
   - Si le message prend plus de 30 secondes à envoyer, votre serveur est peut-être lent
   - Essayez depuis un autre réseau (passez de Wi-Fi à données mobiles ou vice-versa)

### ❌ "Certificate error" ou "SSL/TLS error"

**Symptôme** : Erreur de certificat SSL/sécurité.

**Solutions** :
1. Vérifiez que l'URL est **`https://`** et pas `http://`
2. Si vous utilisez un serveur auto-signé (certificat non fiable), vous devrez :
   - Soit utiliser `http://` (moins sûr, pas recommandé)
   - Soit ajouter le certificat à votre téléphone (avancé)
3. Contactez l'admin d'OmniRoute si c'est un serveur d'entreprise

---

## 🪝 Problèmes avec le webhook

### ❌ Rien n'arrive sur webhook.site

**Symptôme** : Vous voyez toujours "Waiting for requests..." sur webhook.site.

**Solutions** :
1. **Vérifiez le URL dans HTTP Shortcuts** :
   - Retournez dans le raccourci
   - Vérifiez que l'URL **exacte** est la même que celle sur webhook.site
   - Copiez-collez de nouveau pour être sûr

2. **Testez depuis un navigateur** (pour vérifier que l'URL marche) :
   - Sur votre PC/Mac, ouvrez un terminal/PowerShell et tapez :
     ```bash
     curl -X POST "https://webhook.site/1e272a7c-ee2a-492f-b4f3-608d6140f200" \
       -H "Content-Type: application/json" \
       -d '{"test": "message"}'
     ```
   - Vérifiez que le message arrive sur webhook.site
   - Si ça marche ici, le problème est avec votre téléphone/HTTP Shortcuts

3. **Vérifiez la connexion Internet du téléphone** :
   - Ouvrez un navigateur web (Chrome, Firefox) sur votre téléphone
   - Allez sur google.com
   - Si ça charge, Internet marche
   - Si ça ne marche pas, votre Wi-Fi/données sont coupés

4. **Réactualiser webhook.site** :
   - Parfois webhook.site ne met pas à jour automatiquement
   - Rafraîchissez la page (bouton F5 ou actualiser)

### ❌ Le webhook arrive mais le body est vide ou faux

**Symptôme** : Vous voyez un message sur webhook.site, mais le contenu JSON est bizarre.

**Solutions** :
1. Vérifiez le **Body (Raw JSON)** dans HTTP Shortcuts :
   ```json
   {
     "source": "Claude Android",
     "timestamp": "{{#date 'yyyy-MM-dd HH:mm:ss'}}",
     "text": "{{input}}"
   }
   ```
   - Assurez-vous qu'il n'y a pas d'erreurs de syntaxe (guillemets, virgules, accolades)

2. Vérifiez que **"Prompt for input"** est **activé** en Advanced
   - Si c'est éteint, `{{input}}` ne sera pas remplacé

3. Testez manuellement :
   - Tapez directement dans le body :
     ```json
     {
       "source": "Claude Android",
       "text": "Test fixe"
     }
     ```
   - Envoyez et vérifiez que ça arrive sur webhook.site
   - Si ça marche, le problème est avec les variables `{{input}}`

### ❌ Webhook arrive mais avec erreur 400/401/403

**Symptôme** : webhook.site affiche "Bad Request" ou "Unauthorized".

**Solutions** :
1. **400 Bad Request** : le serveur n'aime pas le JSON
   - Vérifiez la **syntaxe JSON** (pas d'erreurs)
   - Vérifiez que le header **Content-Type** est `application/json`

2. **401 Unauthorized** : vous devez vous authentifier
   - Vous avez oublié le header **Authorization** ?
   - Allez dans HTTP Shortcuts → Advanced → Headers → Vérifiez :
     ```
     Authorization: Bearer VOTRE_TOKEN_ICI
     ```
   - Remplacez `VOTRE_TOKEN_ICI` par la vraie clé (pas les mots "VOTRE_TOKEN_ICI")

3. **403 Forbidden** : vous n'avez pas la permission
   - Vérifiez votre token/clé API
   - Vérifiez auprès de l'admin OmniRoute que votre compte a l'accès

---

## ⚙️ Problèmes avec OmniRoute

### ❌ OmniRoute ne reçoit pas les webhooks

**Symptôme** : HTTP Shortcuts dit "Succès" mais OmniRoute n'a rien.

**Solutions** :
1. Vérifiez l'**URL OmniRoute** :
   - Retournez dans OmniRoute Dashboard → Webhooks
   - Copiez l'URL officielle fournie par OmniRoute
   - Remplacez-la dans HTTP Shortcuts

2. Vérifiez que le webhook **n'est pas désactivé** dans OmniRoute :
   - Dans OmniRoute Dashboard, vérifiez que le webhook a un statut "Active" (vert) ou "Enabled"
   - Si c'est "Disabled" (rouge), cliquez pour l'activer

3. Vérifiez les **événements/permissions** :
   - Certains webhooks OmniRoute doivent être configurés pour recevoir les bonnes données
   - Vérifiez que le webhook accepte POST (pas seulement GET)

4. Regardez les **logs OmniRoute** :
   - Dans OmniRoute Dashboard → Logs ou Activity
   - Cherchez les erreurs récentes
   - Cherchez des mentions de votre URL ou événement

### ❌ OmniRoute reçoit mais ne traite pas

**Symptôme** : Le webhook arrive dans les logs, mais aucune action n'est exécutée.

**Solutions** :
1. Vérifiez que vous avez **configuré une action** pour ce webhook :
   - Dans OmniRoute Dashboard, vérifiez que le webhook a une action attachée
   - Exemple : "Log to file", "Send notification", etc.

2. Vérifiez les **conditions** :
   - Si vous avez une condition (ex: "if text contains 'urgent'"), vérifiez qu'elle est respectée
   - Regardez le **format du JSON** reçu (certains champs peuvent être mal mappés)

3. Testez avec un webhook de test :
   - Dans OmniRoute Dashboard, cliquez **Test** sur le webhook
   - Vérifiez que l'action s'exécute
   - Si le test marche mais pas le webhook réel, le problème est le format JSON

---

## ❓ Questions fréquentes

### Q1: Puis-je envoyer plusieurs messages d'affilée ?

**Réponse** : Oui, mais attention aux **rate limits** :
- Chaque envoi prend 1-2 secondes
- OmniRoute peut avoir une limite (ex: 10 req/min)
- Si vous dépassez, OmniRoute bloquera temporairement
- **Solution** : attendez quelques secondes entre chaque envoi

### Q2: Puis-je modifier le format du JSON ?

**Réponse** : Oui complètement. Dans HTTP Shortcuts, changez le body JSON :

**Exemple 1** (plus de champs) :
```json
{
  "source": "Claude Android",
  "timestamp": "{{#date 'yyyy-MM-dd HH:mm:ss'}}",
  "text": "{{input}}",
  "priority": "normal",
  "category": "response"
}
```

**Exemple 2** (champs différents) :
```json
{
  "message": "{{input}}",
  "app": "Claude",
  "device": "Android"
}
```

Dites à OmniRoute quel format vous utilisez.

### Q3: Comment je sécurise mon webhook ?

**Réponse** : Utilisez un **secret/token** :

Dans HTTP Shortcuts → Advanced → Headers → Ajoutez :
```
Authorization: Bearer abc123xyz789
```

Dans OmniRoute, configurez ce secret pour vérifier que seul votre téléphone envoie des webhooks.

### Q4: Je peux tester depuis mon PC ?

**Réponse** : Oui, avec **cURL** (terminal/PowerShell) :

```bash
curl -X POST "https://webhook.site/1e272a7c-ee2a-492f-b4f3-608d6140f200" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "Claude Android",
    "timestamp": "2026-08-30 15:45:23",
    "text": "Message de test"
  }'
```

Adaptez l'URL et le body selon ce que vous testez.

### Q5: Pourquoi mon webhook n'envoie que des majuscules / caractères bizarres ?

**Réponse** : Problème d'encodage.

**Solutions** :
1. Dans HTTP Shortcuts → Advanced → Charset → Vérifiez : `UTF-8` (par défaut)
2. Si c'est déjà UTF-8, ne changez rien
3. Essayez un texte simple (pas d'accents) pour tester

---

## 🆘 Ça ne marche toujours pas ?

1. **Collectez les infos** :
   - URL exacte de votre webhook
   - Message d'erreur exact (écran/capture)
   - Étapes que vous avez suivies
   - Platform (OmniRoute Cloud / auto-hébergé ?)

2. **Testez étape par étape** :
   - Commencez avec webhook.site (plus simple)
   - Une fois que ça marche, passez à OmniRoute
   - N'ajouter la sécurité que quand c'est fonctionnel

3. **Consultez** :
   - [Documentation OmniRoute](https://github.com/diegosouzapw/OmniRoute)
   - [HTTP Shortcuts FAQ](https://http-shortcuts.app/)
   - Ouvrez une **Issue** sur ce dépôt

---

**Bonne chance ! 💪**
