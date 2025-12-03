# URLs de Test - TOD Pages Transactionnelles

## 🌐 Serveur Local
Base URL: `http://localhost:8000`

---

## 📄 PAGE LOADER

### Français
```
http://localhost:8000/loader.html?lang=fr&transactionId=TEST123&merchantId=MERCHANT456
```

### Arabe
```
http://localhost:8000/loader.html?lang=ar&transactionId=TEST123&merchantId=MERCHANT456
```

**Note:** Le loader va tenter d'appeler l'API backend. Si l'API n'est pas disponible, il redirigera vers la page d'erreur après le timeout.

---

## ❌ PAGE D'ERREUR - Erreurs de Paiement

### PAYMENT_INSUFFICIENT_FUNDS (Solde insuffisant)
**FR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_INSUFFICIENT_FUNDS&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_INSUFFICIENT_FUNDS&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### PAYMENT_FAILED (Paiement échoué)
**FR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_FAILED&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_FAILED&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### PAYMENT_INVALID_PIN (Code PIN incorrect)
**FR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_INVALID_PIN&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=PAYMENT_INVALID_PIN&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

## 🔐 PAGE D'ERREUR - Erreurs d'Authentification TOD

### TOD_AUTH_INVALID_REQUEST
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_INVALID_REQUEST&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_INVALID_REQUEST&lang=ar
```
**Comportement:** Message d'erreur technique, pas de redirection

---

### TOD_AUTH_MISSING_PASSWORD
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_MISSING_PASSWORD&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_MISSING_PASSWORD&lang=ar
```
**Comportement:** Message d'erreur technique, pas de redirection

---

### TOD_AUTH_MISSING_USERNAME
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_MISSING_USERNAME&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_AUTH_MISSING_USERNAME&lang=ar
```
**Comportement:** Message d'erreur technique, pas de redirection

---

## 👤 PAGE D'ERREUR - Erreurs de Compte TOD

### TOD_ACCOUNT_PHONE_REQUIRED (Numéro de téléphone manquant)
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_PHONE_REQUIRED&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_PHONE_REQUIRED&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### TOD_ACCOUNT_PHONE_INVALID (Numéro de téléphone invalide)
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_PHONE_INVALID&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_PHONE_INVALID&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### TOD_ACCOUNT_USER_ALREADY_EXISTS (Compte déjà existant) ⚠️ REDIRECTION AUTO
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_USER_ALREADY_EXISTS&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_ACCOUNT_USER_ALREADY_EXISTS&lang=ar
```
**Comportement:** Message + compte à rebours 5 secondes → Redirection automatique vers TOD

---

## 📦 PAGE D'ERREUR - Erreurs d'Abonnement TOD

### TOD_SUB_OPTIONID_NOT_FOUND (Offre non disponible)
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_OPTIONID_NOT_FOUND&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_OPTIONID_NOT_FOUND&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### TOD_SUB_EXPIRATION_PAST (Erreur d'activation d'abonnement)
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_EXPIRATION_PAST&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_EXPIRATION_PAST&lang=ar
```
**Comportement:** Message d'erreur, pas de redirection

---

### TOD_SUB_ALREADY_EXISTS (Abonnement déjà existant) ⚠️ REDIRECTION AUTO
**FR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_ALREADY_EXISTS&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TOD_SUB_ALREADY_EXISTS&lang=ar
```
**Comportement:** Message + compte à rebours 5 secondes → Redirection automatique vers TOD

---

## 🔧 PAGE D'ERREUR - Erreur Générique

### TECHNICAL_ERROR (Erreur technique - Fallback)
**FR:**
```
http://localhost:8000/error.html?errorCode=TECHNICAL_ERROR&lang=fr
```
**AR:**
```
http://localhost:8000/error.html?errorCode=TECHNICAL_ERROR&lang=ar
```
**Comportement:** Message d'erreur technique, pas de redirection

---

## 🧪 Tests de Cas Limites

### Code d'erreur inconnu (utilise TECHNICAL_ERROR comme fallback)
```
http://localhost:8000/error.html?errorCode=UNKNOWN_ERROR&lang=fr
```

### Langue non spécifiée (défaut: français)
```
http://localhost:8000/error.html?errorCode=PAYMENT_FAILED
```

### Paramètres manquants (défaut: TECHNICAL_ERROR, lang=fr)
```
http://localhost:8000/error.html
```

---

## 📋 Checklist de Test

### ✅ Loader
- [ ] Loader en français
- [ ] Loader en arabe (RTL)
- [ ] Spinner animé
- [ ] Textes corrects selon langue

### ✅ Erreurs sans redirection
- [ ] PAYMENT_INSUFFICIENT_FUNDS (FR/AR)
- [ ] PAYMENT_FAILED (FR/AR)
- [ ] PAYMENT_INVALID_PIN (FR/AR)
- [ ] TOD_AUTH_* (FR/AR)
- [ ] TOD_ACCOUNT_PHONE_REQUIRED (FR/AR)
- [ ] TOD_ACCOUNT_PHONE_INVALID (FR/AR)
- [ ] TOD_SUB_OPTIONID_NOT_FOUND (FR/AR)
- [ ] TOD_SUB_EXPIRATION_PAST (FR/AR)
- [ ] TECHNICAL_ERROR (FR/AR)

### ✅ Erreurs avec redirection automatique
- [ ] TOD_ACCOUNT_USER_ALREADY_EXISTS (FR/AR) - Vérifier compte à rebours
- [ ] TOD_SUB_ALREADY_EXISTS (FR/AR) - Vérifier compte à rebours

### ✅ Responsive
- [ ] Mobile (< 480px)
- [ ] Tablette (< 768px)
- [ ] Desktop (> 768px)

### ✅ RTL/LTR
- [ ] Direction RTL pour l'arabe
- [ ] Direction LTR pour le français
- [ ] Alignement du texte correct

### ✅ UI/UX
- [ ] Logo TOD visible
- [ ] Aucun bouton visible sur page d'erreur
- [ ] Messages clairs et professionnels
- [ ] Design sobre et cohérent

