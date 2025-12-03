# TOD - Pages Transactionnelles

Pages frontend statiques pour le service TOD : loader post-paiement et page d'erreur unique.

## 📁 Structure du projet

```
TOD/
├── assets/
│   └── tod-logo.png          # Logo TOD (à ajouter)
├── css/
│   └── styles.css            # Styles communs (responsive, RTL/LTR)
├── js/
│   ├── loader.js             # Script pour la page loader
│   └── error-page.js         # Script pour la page d'erreur
├── loader.html               # Page loader post-paiement
├── error.html                # Page d'erreur unique
└── README.md                 # Ce fichier
```

## 🚀 Déploiement

Ces pages sont 100% statiques et peuvent être déployées sur :
- Amazon S3 (Static Website Hosting)
- CloudFront
- Tout autre service d'hébergement statique

### Configuration requise

1. **Logo TOD** : Placez le logo TOD dans `assets/tod-logo.png`
2. **Configuration API** : Modifiez les URLs dans `js/loader.js` :
   - `apiEndpoint` : URL de l'API backend TOD
   - `successUrl` : URL de redirection en cas de succès
3. **Configuration redirection** : Modifiez l'URL dans `js/error-page.js` :
   - `todRedirectUrl` : URL vers laquelle rediriger pour les cas spécifiques

## 📄 Pages

### 1. Loader (`loader.html`)

**URL d'accès** : `loader.html?lang=fr&transactionId=XXX&merchantId=YYY`

**Paramètres** :
- `lang` : `fr` ou `ar` (défaut: `fr`)
- `transactionId` : ID de la transaction (requis)
- `merchantId` : ID du marchand (requis)

**Fonctionnement** :
- Affiche un spinner et un message d'attente
- Appelle l'API backend pour vérifier l'état de l'activation
- Redirige vers `successUrl` en cas de succès
- Redirige vers `error.html` avec le code d'erreur en cas d'échec

### 2. Erreur (`error.html`)

**URL d'accès** : `error.html?errorCode=XXX&lang=YYY`

**Paramètres** :
- `errorCode` : Code d'erreur (voir mapping ci-dessous)
- `lang` : `fr` ou `ar` (défaut: `fr`)

**Fonctionnement** :
- Affiche le message d'erreur correspondant au code
- Pour certains codes, redirige automatiquement après 5 secondes
- Aucun bouton visible (pas de CTA)

## 🗺️ Mapping des erreurs

### Erreurs de paiement
- `PAYMENT_INSUFFICIENT_FUNDS` : Solde insuffisant
- `PAYMENT_FAILED` : Paiement échoué
- `PAYMENT_INVALID_PIN` : Code PIN incorrect

### Erreurs d'authentification TOD
- `TOD_AUTH_INVALID_REQUEST`
- `TOD_AUTH_MISSING_PASSWORD`
- `TOD_AUTH_MISSING_USERNAME`

### Erreurs de compte TOD
- `TOD_ACCOUNT_PHONE_REQUIRED` : Numéro de téléphone manquant
- `TOD_ACCOUNT_PHONE_INVALID` : Numéro de téléphone invalide
- `TOD_ACCOUNT_USER_ALREADY_EXISTS` : **→ Redirection automatique vers TOD**

### Erreurs d'abonnement TOD
- `TOD_SUB_OPTIONID_NOT_FOUND` : Offre non disponible
- `TOD_SUB_EXPIRATION_PAST` : Erreur d'activation
- `TOD_SUB_ALREADY_EXISTS` : **→ Redirection automatique vers TOD**

### Erreur générique
- `TECHNICAL_ERROR` : Erreur technique (fallback)

## 🌐 Support multilingue

- **Français (fr)** : Direction LTR, alignement à gauche
- **Arabe (ar)** : Direction RTL, alignement à droite, police Cairo/Noto Sans Arabic

## 📱 Responsive

Les pages sont optimisées pour :
- Mobile (< 480px)
- Tablette (< 768px)
- Desktop (> 768px)

## ⚙️ Configuration

### Modifier les URLs

**Dans `js/loader.js`** :
```javascript
const CONFIG = {
    apiEndpoint: 'https://api.tod.example.com/v1/activation/status',
    successUrl: 'https://merchant.example.com/success',
    errorPageUrl: 'error.html',
    // ...
};
```

**Dans `js/error-page.js`** :
```javascript
const CONFIG = {
    todRedirectUrl: 'https://tod.example.com/login',
    redirectDelay: 5000
};
```

## 🔒 Sécurité

- Pas de dépendances externes (sauf Google Fonts pour l'arabe)
- Pas de données sensibles dans le code
- Validation des paramètres URL
- Gestion d'erreurs robuste

## 📝 Notes

- Les pages sont entièrement statiques (HTML/CSS/JS vanilla)
- Aucun framework requis
- Compatible avec tous les navigateurs modernes
- Pas de boutons sur la page d'erreur (conformément aux spécifications)

