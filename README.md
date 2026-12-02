# Roseaux

Application pour hautboïstes, créée par Tristan : calcul de la densité des roseaux, suivi des anches, dossiers, accordeur et export PDF. Elle fonctionne sur iPhone, iPad et Android, sans passer par un magasin d'applications.

Les données de chaque personne restent **sur son appareil**. Rien n'est envoyé sur GitHub.

---

## 1. Mettre l'application en ligne (une seule fois, pour le créateur)

1. Créez un compte gratuit sur https://github.com.
2. Touchez **+** puis **New repository**. Nom : `densite-roseaux` (sans espace ni accent). Choisissez **Public** et cochez **Add a README file**. Touchez **Create repository**.
3. Dans le dépôt : **Add file → Upload files**. Déposez **tous les fichiers du zip, directement** (pas le zip, pas un dossier) :
   - `index.html`
   - `sw.js`
   - `manifest.webmanifest`
   - `jspdf.umd.min.js`
   - `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
4. Touchez **Commit changes**.
5. **Settings → Pages**. Sous **Source**, choisissez **Deploy from a branch**. Branche **main**, dossier **/ (root)**, puis **Save**.
6. Après quelques minutes, l'adresse apparaît en haut de la page : `https://votre-nom.github.io/densite-roseaux/`. Envoyez-la aux autres hautboïstes.

> Les 8 fichiers sont tous nécessaires. Sans `jspdf.umd.min.js`, l'export PDF ne marche pas ; sans les icônes, l'app ne s'installe pas proprement.

---

## 2. Installer l'application

### iPhone et iPad
1. Ouvrez l'adresse dans **Safari** (pas dans une autre app).
2. Touchez **Partager**, puis **Sur l'écran d'accueil**, puis **Ajouter**.
3. Ouvrez **Roseaux** depuis son icône, une première fois avec une connexion.

### Android
1. Ouvrez l'adresse dans **Chrome**.
2. Touchez **Installer l'application** si Chrome le propose, ou le menu **⋮** puis **Installer l'application** (parfois **Ajouter à l'écran d'accueil**).
3. Ouvrez **Roseaux** depuis son icône. L'onglet **Plus** de l'app affiche aussi un bouton **Installer** quand c'est possible.

Après la première ouverture avec connexion, l'app fonctionne **hors ligne**.

---

## 3. Mettre à jour

1. Dans l'app, onglet **Plus** : touchez **Tout sauvegarder** et enregistrez le fichier dans **Fichiers** (iCloud Drive) ou Google Drive.
2. Sur GitHub : **Add file → Upload files**, déposez les nouveaux fichiers (ils remplacent les anciens), puis **Commit changes**.
3. Attendez quelques minutes, puis fermez et rouvrez l'app avec une connexion, deux fois si besoin.

**Ne supprimez pas l'icône de l'écran d'accueil pour mettre à jour** : vous pourriez perdre vos données. Si cela arrive, utilisez **Restaurer** avec votre sauvegarde.

---

## 4. Sauvegarder et changer d'appareil

- **Tout sauvegarder** (onglet Plus) crée un fichier `.json` avec tout : roseaux, anches, matériel, dossiers, étiquettes, prix des lots.
- **Sauvegarder cette fiche** (dans une fiche) envoie un seul roseau ou une seule anche.
- **Restaurer** remet un fichier dans l'app, sur le même appareil ou sur un autre. Les éléments existants ne sont pas effacés.
- Il n'y a pas de synchronisation automatique entre appareils. Enregistrez le fichier dans iCloud Drive ou Google Drive pour le retrouver ailleurs.

---

## 5. Mesurer la densité

Voir le **Protocole de mesure** dans la fiche d'un roseau. En résumé : pesez le roseau sec, tarez avec le peigne immergé à la butée sans roseau, remettez le roseau sous le peigne et notez la lecture. **Densité = masse sèche ÷ lecture.**

---

## 6. Fonctions

- **Accueil** : tableau des anches en jeu, en rodage, à gratter, à monter ; dossiers et sous-dossiers.
- **Roseaux** et **Anches** : fiches, mesures, notes de jeu, étiquettes de couleur, recherche par période.
- **Matos** : instruments et outils.
- **Plus** : statistiques par lot, durée de vie des anches, prix du lot et coût par anche réussie, accordeur, étiquettes, sauvegarde, CSV.
- **Accordeur** : mesure la hauteur de l'anche ou de l'instrument avec le micro (la fréquence de référence est réglable).
- **Export PDF** d'une fiche de roseau, d'une fiche d'anche ou d'un dossier entier.
- Enregistrement automatique quand on quitte une fiche.

---

## 7. Problèmes fréquents

- **L'app n'affiche pas la dernière version** : fermez-la complètement et rouvrez-la avec une connexion, deux fois si besoin.
- **Le micro ne marche pas** : autorisez le micro pour le site dans les réglages du navigateur.
- **« Le module PDF n'est pas chargé »** : vérifiez que `jspdf.umd.min.js` est bien sur GitHub, puis rouvrez l'app avec une connexion.
- **Les données ont disparu** : vous avez peut-être supprimé l'icône ou vidé les données du navigateur. Utilisez **Restaurer** avec votre dernière sauvegarde.
- **Android : pas de bouton Installer** : utilisez le menu ⋮ de Chrome.

---

## 8. Application Android dans le Play Store (facultatif)

La PWA suffit pour Android. Pour la publier dans le Play Store, il faut un compte développeur Google Play (paiement unique) et un outil comme **PWABuilder** (https://www.pwabuilder.com) qui emballe l'adresse du site en application Android. Cette étape se fait depuis un ordinateur et n'est pas nécessaire pour utiliser l'app.

---

Créé par Tristan · Liam Claude
