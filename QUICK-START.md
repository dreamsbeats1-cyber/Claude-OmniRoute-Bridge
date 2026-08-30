# 📱 Aide-mémoire rapide : Claude → OmniRoute en 3 minutes

## ⚡ Résumé ultra-rapide

| Étape | Action | Détail |
|-------|--------|--------|
| 1️⃣ | Play Store | Installer `HTTP Shortcuts` (gratuit) |
| 2️⃣ | HTTP Shortcuts | Créer raccourci : `POST` → URL webhook → Body JSON |
| 3️⃣ | Claude Android | Sélectionner texte → `Partager` → `HTTP Shortcuts` |
| 4️⃣ | OmniRoute | Reçoit le JSON → traite comme configuré |

---

## 🔑 Étapes clés

### A. Configuration HTTP Shortcuts (5 min)

1. Ouvrir **HTTP Shortcuts** → Tapez **+**
2. **Nom** : `Envoyer à Claude`
3. **Méthode** : `POST`
4. **URL** : `https://webhook.site/1e272a7c-ee2a-492f-b4f3-608d6140f200` (ou votre URL OmniRoute)
5. **Body (Raw JSON)** :
   ```json
   {
     "source": "Claude Android",
     "timestamp": "{{#date 'yyyy-MM-dd HH:mm:ss'}}",
     "text": "{{input}}"
   }
   ```
6. **Advanced** → **Prompt for input** → Activé
7. **Save**

### B. Tester depuis Claude (1 min)

1. Ouvrir **Claude** → Obtenez une réponse
2. Sélectionnez le texte → **Partager** → **HTTP Shortcuts**
3. Choisissez `Envoyer à Claude` → **Validez**

### C. Vérifier (1 min)

- Allez sur https://webhook.site/1e272a7c-ee2a-492f-b4f3-608d6140f200
- Vous devriez voir un message **vert ✅** avec votre JSON

---

## 🔗 Changer l'URL pour OmniRoute

Une fois que ça marche avec webhook.site :

1. Dans **OmniRoute** → Webhooks → Notez l'URL fournie
2. Dans **HTTP Shortcuts** → Éditez le raccourci
3. Changez l'**URL** par celle d'OmniRoute
4. **Save**

---

## 🔐 Si OmniRoute demande une clé

Dans **HTTP Shortcuts** → Éditez le raccourci → **Advanced** → **Headers** → Ajoutez :
```
Authorization: Bearer VOTRE_TOKEN_ICI
```

---

## ❌ Ça ne marche pas ?

| Symptôme | Solution |
|----------|----------|
| Rien n'arrive sur webhook.site | Vérifiez : Wi-Fi ON, URL copiée correctement, HTTP Shortcuts bien installé |
| "Authorization failed" | Vérifiez la clé API / token dans le header `Authorization` |
| HTTP Shortcuts n'apparaît pas au partage | Désinstallez/réinstallez l'app, redémarrez le téléphone |

---

## 📞 Format du message envoyé

```json
{
  "source": "Claude Android",
  "timestamp": "2026-08-30 15:45:23",
  "text": "Votre réponse Claude..."
}
```

Vous pouvez **modifier ce format** en éditant le **Body** dans HTTP Shortcuts.

---

## ✅ Checklist

- [ ] HTTP Shortcuts installé
- [ ] Raccourci créé et configuré
- [ ] Testé avec webhook.site (message ✅ reçu)
- [ ] URL OmniRoute obtenue et mise à jour
- [ ] Premier message envoyé à OmniRoute avec succès
- [ ] OmniRoute reçoit et traite le message

---

**Besoin d'aide ?** Consultez le guide complet `README.md` ou `omniroute-integration.md`.
