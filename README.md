# Quiz — Atelier démarches administratives 🏛️📄

Quiz de synthèse interactif pour la formation **« Ce que je dois savoir pour maintenir mes droits »**
(programme **ATRIUM / AGIR** — Foyer des Jeunes Travailleurs de Tarbes).

Public visé : **personnes allophones, niveau A1 / A2 en français**.
Le quiz est un **fichier HTML autonome** (`index.html`) : aucune installation, aucun serveur.
Il fonctionne sur ordinateur, tablette et téléphone, et hors connexion une fois ouvert.

---

## 🎯 Ce que le quiz évalue

Le quiz reprend exactement les deux séquences du déroulé pédagogique.

**Page de garde** → l'apprenant·e saisit son **prénom** et son **nom** (obligatoire) avant de commencer.

| Partie | Thème | Questions | Type |
|--------|-------|-----------|------|
| 1 | Reconnaître les administrations | **5** | Logos à identifier (CAF, France Travail, CPAM) + missions de chaque organisme (France Travail, OFPRA) |
| 2 | Examiner mes courriers | **15** | **Un vrai document affiché par question** : on cherche l'information importante |
| | **Total** | **20** | |

**Documents utilisés en partie 2** (visibles pendant la question, agrandissables d'un clic) :
attestation de paiement CAF · application CAF · bulletin de salaire · **bulletin de paie**
(montant net social / net imposable) · attestation EDF · facture EDF · avis d'impôt ·
attestation CPAM / CSS · titre de séjour (nom, prénom et photo **floutés**) ·
attestation de prolongation (ANEF) · décision OFPRA.

> Tous les documents sont **fictifs** et servent uniquement de support d'entraînement.
> Sur le titre de séjour, les données personnelles (nom, prénom, photo, bande MRZ) ont été
> **floutées** pour l'anonymisation ; seules les informations utiles à l'exercice
> (par ex. la date de validité) restent lisibles.

Chaque réponse déclenche une **explication courte et simple** (feedback pédagogique immédiat).
À la fin : **score global + score par partie**.

---

## 🎲 Résultats aléatoires et imprévisibles (SKILL QUIZ)

Conformément à la consigne, le quiz est conçu pour qu'on **ne puisse pas deviner les réponses** :

- **L'ordre des questions change à chaque essai** (la partie 1 puis la partie 2 sont mélangées).
- **L'ordre des réponses (A, B, C, D) est mélangé à chaque chargement** : la bonne réponse
  ne tombe jamais toujours au même endroit.
- La distribution des bonnes réponses est **équilibrée et vérifiée** à la génération
  (autant de A, B, C, D), puis **re-mélangée côté navigateur** à chaque session.

Deux apprenant·es côte à côte n'ont donc **pas le même quiz au même moment**.

---

## 📧 Remontée automatique des résultats

À la fin du quiz, le résultat est **envoyé automatiquement par e-mail** à :

> **r.fabbri@fjt-tarbes.fr**

Fonctionnement (sans serveur, via `mailto:`) :

1. L'écran de résultat **ouvre automatiquement** la messagerie de l'appareil avec un message pré-rempli
   (prénom, nom, date, score total, score par partie, détail question par question).
2. L'apprenant·e (ou le formateur) **appuie sur « Envoyer »**.
3. Si la messagerie ne s'ouvre pas, deux solutions :
   - bouton **« 📧 Envoyer mon résultat au formateur »** ;
   - bouton **« 📋 Copier mon résultat »** → coller dans un e-mail, un message ou un tableau.

> 💡 Sur certains téléphones, l'envoi `mailto:` nécessite qu'une application e-mail
> (Gmail, Mail, Outlook…) soit configurée sur l'appareil.

**Changer l'adresse e-mail** : ouvrir `index.html`, chercher la ligne
`var EMAIL = "r.fabbri@fjt-tarbes.fr";` et remplacer l'adresse.

---

## 🚀 Mise en ligne manuelle sur GitHub (dépôt + GitHub Pages)

Méthode **glisser-déposer** dans le navigateur — aucune commande à taper.

### Étape 1 — Créer le dépôt
1. Se connecter sur **https://github.com**.
2. En haut à droite : **+** → **New repository**.
3. **Repository name** : par exemple `quiz-demarches-administratives`.
4. Cocher **Public**.
5. Cliquer **Create repository**.

### Étape 2 — Déposer les fichiers
1. Sur la page du dépôt : **Add file** → **Upload files**.
2. Glisser **`index.html`** et **`README.md`**.
3. En bas : **Commit changes**.

### Étape 3 — Activer GitHub Pages (l'adresse publique)
1. Onglet **Settings** du dépôt.
2. Menu de gauche : **Pages**.
3. Section **Build and deployment** → **Source** : choisir **Deploy from a branch**.
4. **Branch** : `main` · **dossier** : `/ (root)` → **Save**.
5. Patienter ~1 minute, puis rafraîchir : l'adresse publique apparaît, du type
   **`https://VOTRE-COMPTE.github.io/quiz-demarches-administratives/`**.

> Le fichier s'appelle **`index.html`** : GitHub Pages l'ouvre automatiquement.
> Partagez simplement le lien (ou un QR code) aux apprenant·es.

### Mettre à jour plus tard
Re-déposer un nouveau `index.html` (**Add file → Upload files → Commit**) :
la page se met à jour toute seule en quelques instants.

---

## 🖥️ Utilisation en atelier (sans Internet)

Le quiz marche aussi **sans le mettre en ligne** : il suffit d'ouvrir le fichier `index.html`
directement dans un navigateur (double-clic), sur l'ordinateur du formateur ou sur une clé USB.

---

## 🔧 Notes techniques

- **1 seul fichier** `index.html` (~1,4 Mo), **tout inclus** : images des documents
  intégrées en base64, styles et logique à l'intérieur.
- **Aucune dépendance** sauf la police Google Fonts (le quiz reste lisible sans elle).
- **Pas de base de données, pas de cookie, pas de localStorage** : rien n'est stocké sur l'appareil.
- Pensé **mobile-first**, gros boutons, gros textes, contrastes élevés (adapté A1/A2).
- Chaque document est **agrandissable en plein écran** (utile pour lire les petits chiffres).

---

## ✏️ Personnalisation rapide

| Pour changer… | Où, dans `index.html` |
|---------------|----------------------|
| L'adresse e-mail de remontée | ligne `var EMAIL = "r.fabbri@fjt-tarbes.fr";` |
| Le texte des questions / réponses | bloc `var QUESTIONS = [...]` (généré) |
| Les couleurs | variables CSS en haut (`--navy`, `--teal`, …) |

> Le fichier `index.html` est **généré** par le script `build_quiz.py` (à conserver si vous
> souhaitez régénérer le quiz proprement : il garantit la distribution équilibrée des réponses
> et le mélange aléatoire).

---

*Programme **ATRIUM / AGIR** — Foyer des Jeunes Travailleurs de Tarbes.*
*Quiz construit à partir des supports de l'atelier « Mes démarches, mes papiers ».*
