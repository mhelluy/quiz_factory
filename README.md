# Quiz Factory (HTML/CSS/JS, 100% client-side)

Petite usine à quiz statiques : le moteur génère automatiquement le formulaire dans le DOM à partir d'une seule variable globale `quiz_content`.

Objectif : pouvoir réutiliser toujours les mêmes fichiers de moteur, et ne changer que le contenu du quiz.

## Fichiers du projet

- `quiz.html`: page hôte du quiz
- `quiz.css`: styles
- `quiz.js`: moteur de rendu/correction
- `get_quiz_from_ajax.js`: charge `quiz_content` via le paramètre GET `url`
- `exemple_quiz.js`: exemple de quiz local

## Format attendu de quiz_content

Le moteur attend un objet JSON avec :

- `title` (optionnel): titre du quiz
- `content` (obligatoire): tableau des questions

Exemple:

```js
const quiz_content = {
  title: "Mon quiz",
  content: [
    {
      type: "radio",
      question: "Quelle est la capitale de la France ?",
      options: ["Paris", "Londres", "Berlin", "Madrid"],
      answer: 0,
      explain: "La capitale de la France est Paris."
    },
    {
      type: "checkbox",
      question: "Lesquels sont des langages de programmation ?",
      options: ["Python", "HTML", "JavaScript", "CSS"],
      answer: [0, 2],
      explain: "Python et JavaScript sont des langages de programmation."
    },
    {
      type: "text",
      question: "Comment dit-on 'please' en français ?",
      answer: "S'il vous plaît",
      check: ["s'?il\\svous\\splai?t", "i"],
      explain: "La forme usuelle est 'S'il vous plaît'."
    }
  ]
};
```

## Types de questions

- `radio`
  - `options`: tableau de choix
  - `answer`: index numérique de la bonne réponse
- `checkbox`
  - `options`: tableau de choix
  - `answer`: tableau d'index numériques (les bonnes réponses)
- `text`
  - `answer`: texte attendu (fallback)
  - `check` (optionnel): `[patternRegex, flags]` pour valider avec une regex

## Fonctionnement de la correction

- Un bouton "Soumettre le quiz" corrige toutes les questions.
- Les bonnes réponses passent en vert avec un check et affichent l'explication.
- Les mauvaises réponses passent en rouge avec une croix.
- Pour une erreur, l'utilisateur peut :
  - corriger sa réponse puis cliquer sur "Valider cette correction" (le score est mis à jour)
  - ou cliquer sur "Afficher la solution"

## Utilisation locale (quiz statique)

1. Créez un fichier de quiz, par exemple `mon_quiz.js`, qui définit `quiz_content`.
2. Dans `quiz.html`, chargez ce fichier avant `quiz.js`.

Exemple:

```html
<script src="mon_quiz.js"></script>
<script src="quiz.js"></script>
```

## Utilisation via URL (AJAX)

`quiz.html` peut charger le quiz depuis une URL grâce à `get_quiz_from_ajax.js`.

Exemple d'ouverture:

```text
quiz.html?url=https://mon-domaine/mon_quiz.json
```

Le JSON distant doit respecter le même schéma (`{ title?, content }`).

## Lancer en local

Avec Node.js:

```bash
npx http-server .
```

Puis ouvrez l'URL locale affichée par le serveur (souvent `http://127.0.0.1:8080`).
