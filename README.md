# CV en ligne — Firaz Ben Ammar

Site CV d'une seule page : étudiant en BTS CIEL, recherche d'alternance en réseaux & cybersécurité.
Le site génère lui-même le CV en PDF (version écran et version impression) à partir de son contenu.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le site complet (contenu, design, animations, génération du PDF) |
| `.nojekyll` | Indique à GitHub Pages de publier le site tel quel |
| `README.md` | Ce mode d'emploi |
| `photo.jpg` | *(à ajouter)* ta photo, carrée de préférence |

## Modifier le CV

Ouvre `index.html` dans un éditeur de texte (VS Code, Notepad++…).

- **Bloc 1 « MODIFIE TES INFORMATIONS ICI »** (tout en haut) : nom, profil, expériences, projets, compétences, liens, etc.
  Le site **et** le PDF se mettent à jour ensemble. Une liste vide `[]` ou un texte vide `""` masque l'élément.
- **Bloc 2 « MODIFIE LE DESIGN ICI »** : couleurs (`--accent`, `--accent2`, `--bg`…), quadrillage (`--grid`, `--grid-size`), polices.

Pour vérifier, ouvre simplement `index.html` dans ton navigateur (double-clic).

### Ajouter ta photo

1. Place ta photo dans le dossier sous le nom `photo.jpg`.
2. Dans le bloc 1, remplace `photo: ""` par `photo: "photo.jpg"`.

### Ajouter tes liens (LinkedIn, GitHub, TryHackMe)

Dans le bloc 1, remplis les `url` de la liste `liens`, par exemple :
`{ nom: "GitHub", url: "https://github.com/ton-pseudo" }`.
Ils apparaissent alors sur le site et dans le PDF.

## Mettre en ligne sur GitHub Pages (gratuit)

1. Crée un compte sur [github.com](https://github.com) si besoin.
2. Clique sur **New repository**.
   - Pour une adresse du type `https://ton-pseudo.github.io`, nomme le dépôt exactement **`ton-pseudo.github.io`**.
   - Sinon, choisis un nom libre (ex. `cv`) : l'adresse sera `https://ton-pseudo.github.io/cv/`.
3. Laisse le dépôt en **Public**, puis **Create repository**.
4. Clique sur **uploading an existing file**, glisse **tous les fichiers du dossier** (dont `.nojekyll` : sur Mac, `Cmd + Maj + .` affiche les fichiers cachés ; si tu n'y arrives pas, ce fichier est facultatif), puis **Commit changes**.
5. Va dans **Settings → Pages** : *Source* = **Deploy from a branch**, *Branch* = **main** / **/(root)**, puis **Save**.
6. Après une à deux minutes, l'adresse du site s'affiche en haut de la page **Pages**.

Pour mettre à jour : modifie `index.html` sur ton ordinateur, puis ré-uploade-le dans le dépôt (**Add file → Upload files**).

### En ligne de commande (optionnel)

```bash
cd cv-firaz-ben-ammar
git init
git add .
git commit -m "CV en ligne"
git branch -M main
git remote add origin https://github.com/ton-pseudo/ton-pseudo.github.io.git
git push -u origin main
```

## Autre option : Netlify (sans compte GitHub)

1. Va sur [app.netlify.com/drop](https://app.netlify.com/drop).
2. Glisse le **dossier entier** dans la page.
3. Le site est en ligne immédiatement ; crée un compte gratuit pour garder l'adresse et la personnaliser.

## Bon à savoir

- Le site charge les polices (Google Fonts) et le générateur de PDF (jsPDF via cdnjs) depuis Internet : il faut une connexion pour le PDF.
- Le PDF contient du vrai texte : il est lisible par les logiciels de tri des recruteurs (ATS).
- Le bouton « Ajouter une photo » n'apparaît qu'en ouvrant le fichier en local, jamais sur le site en ligne.
- Le site s'adapte au téléphone, et les animations se désactivent si le visiteur a choisi de réduire les animations.
