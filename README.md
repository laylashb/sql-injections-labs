# SQL Injection Labs

Fiches pédagogiques sur les vulnérabilités SQL injection et leurs exploitations.

**Source :** root-me.org

## 📚 Types de SQL Injection couverts

- **Authentication** : Bypass login sans mot de passe
- **Authentication GBK** : Contournement avec encoding
- **Error Based** : Extraction données via messages d'erreur
- **Numérique** : Injection sur paramètres numériques
- **String** : Injection sur paramètres texte
- **Time Based** : Blind SQLi avec délais


## 🎯 Concepts clés
SELECT * FROM users WHERE id=1      **OU**      SELECT * FROM users WHERE id=1 OR '1'='1' → tous les users



## Cas d'usage
- Extraction données (credentials, données sensibles)
- Authentification bypass
- Modification/suppression données
- Escalade de privilèges


## ⚠️ Légal
Seulement sur l'environnement de tests autorisés root-me.org

---

**Auteur :** Layla Shabi | Prépa Cyber IPSSI
