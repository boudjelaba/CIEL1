# Cours : Manipulation de données JSON avec HTML & JavaScript

## Introduction — Les fichiers et le format JSON

### Qu’est-ce qu’un format de fichier ?

Un **fichier** est une suite d’octets enregistrée sur un support (disque, clé USB, serveur).
Son **format** est l’ensemble des règles qui indiquent comment ces octets sont organisés, pour qu’un programme sache les lire et les écrire.

L’**extension** (`.txt`, `.png`, `.json`…) indique le format au système d’exploitation, mais ne le garantit pas : renommer `photo.png` en `photo.txt` ne change rien à son contenu.

On distingue deux grandes familles :

| Famille     | Contenu                                         | Lisible dans un éditeur de texte ? | Exemples                                          |
| ----------- | ----------------------------------------------- | ---------------------------------- | ------------------------------------------------- |
| **Texte**   | des caractères (encodés en UTF-8, par exemple)  | Oui                                | `.txt`, `.csv`, `.html`, `.css`, `.js`, `.json`, `.xml` |
| **Binaire** | des octets codant une image, un son, un programme | Non (caractères illisibles)      | `.png`, `.jpg`, `.mp3`, `.exe`, `.zip`            |

> Essayez : ouvrez un fichier `.html` puis un fichier `.png` avec le Bloc-notes (ou VS Code) et comparez.

---

### Le format JSON

**JSON** (*JavaScript Object Notation*) est un **format texte** qui sert à représenter des **données structurées** : des objets, des listes, des valeurs.

* Sa syntaxe vient des objets JavaScript, mais il est **indépendant du langage** : Python, PHP, C++, Java… savent tous le lire et l’écrire.
* Il est normalisé par la **RFC 8259** (IETF, 2017) et par la norme **ECMA-404**.

Fiche d’identité :

| Caractéristique                    | Valeur              |
| ---------------------------------- | ------------------- |
| Extension                          | `.json`             |
| Type MIME (en-têtes HTTP)          | `application/json`  |
| Encodage des caractères            | UTF-8               |
| Commentaires                       | interdits           |
| Normes                             | RFC 8259, ECMA-404  |

---

### Où rencontre-t-on JSON ?

* **API web** : les serveurs répondent en JSON (c’est le cas de l’API météo utilisée plus loin dans ce cours).
* **Fichiers de configuration** : `package.json` (Node.js), `settings.json` (VS Code), `composer.json` (PHP).
* **Échanges entre une page web et son serveur** avec `fetch()`.
* **Objets connectés** : un capteur envoie souvent ses mesures sous forme de message JSON (par exemple via MQTT).
* **Bases de données orientées documents** : MongoDB stocke des documents au format JSON.
* **Export et sauvegarde de données** : carnet d’adresses, scores, paramètres d’une application…

---

### Une même donnée dans trois formats texte

**CSV** — un tableau à plat, une ligne par enregistrement :

```csv
nom,prenom,tel
Nom0,Prénom0,0601020304
Nom1,Prénom1,0605060708
```

**XML** — des balises imbriquées, comme en HTML :

```xml
<personnes>
  <personne><nom>Nom0</nom><prenom>Prénom0</prenom><tel>0601020304</tel></personne>
  <personne><nom>Nom1</nom><prenom>Prénom1</prenom><tel>0605060708</tel></personne>
</personnes>
```

**JSON** — des objets et des tableaux :

```json
[
  { "nom": "Nom0", "prenom": "Prénom0", "tel": "0601020304" },
  { "nom": "Nom1", "prenom": "Prénom1", "tel": "0605060708" }
]
```

| Format | Imbrication des données | Lisibilité | Utilisation directe en JavaScript |
| ------ | ----------------------- | ---------- | --------------------------------- |
| CSV    | Non (tableau à plat)    | Bonne      | Non (découpage manuel)            |
| XML    | Oui                     | Verbeux    | Non (analyse du DOM XML)          |
| JSON   | Oui                     | Bonne      | **Oui** (`JSON.parse()`)          |

---

### Structure d’un document JSON

Un document JSON n’utilise que **deux structures** :

* l’**objet** `{ ... }` : des paires `"clé": valeur` séparées par des virgules ;
* le **tableau** `[ ... ]` : une liste ordonnée de valeurs.

Une valeur peut être une chaîne, un nombre, un booléen, `null`, un objet ou un tableau (détail dans la *Fiche récapitulative* en fin de cours).

Dans l’exemple JSON ci-dessus, on a un **tableau (`[...]`)** de **deux objets (`{...}`)** représentant des personnes.

---

### Sérialiser et désérialiser

Un programme manipule des **objets en mémoire** ; un fichier ou le réseau ne transportent que du **texte**. Il faut donc convertir :

* **sérialiser** : objet → texte JSON, pour l’enregistrer ou l’envoyer → `JSON.stringify(objet)` ;
* **désérialiser** (*parser*) : texte JSON → objet, pour l’utiliser → `JSON.parse(texte)`, ou `r.json()` après un `fetch()`.

```
objet JS ──JSON.stringify()──▶ texte JSON ──(fichier / réseau)──▶ texte JSON ──JSON.parse()──▶ objet JS
```

---

## Créer votre espace de travail

1. Créez un dossier **TP_JSON**
2. Vous travaillerez avec les fichiers :

   * `donnees.json` (partie 1)
   * `index.html` (partie 2)
   * `meteo.html` (application météo)

---

## Partie 1 — Créer un fichier JSON et l’ouvrir dans un navigateur

### Étape 1 : Créer `donnees.json`

Dans votre dossier **TP_JSON**, créez un fichier : `donnees.json`

Copiez-y ces données :

```json
[
  { "nom": "Nom0", "prenom": "Prénom0", "tel": "0601020304" },
  { "nom": "Nom1", "prenom": "Prénom1", "tel": "0605060708" }
]
```

---

#### Tester l'ouverture du JSON

**Objectif :** montrer que JSON = texte.

* Clic droit sur `donnees.json` → **Ouvrir avec** → Chrome
* Clic droit sur `donnees.json` → **Ouvrir avec** → Firefox

- Chrome l’affiche sous forme de texte brut (les versions récentes proposent une option de mise en forme).
- Firefox affiche le JSON de manière claire (et repliable).

---

## Partie 2 — Intégrer les données JSON directement dans le code JavaScript

### Étape 1 : Créer `index.html`

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>JSON intégré en JS</title>
</head>
<body>

<h2>Données JSON intégrées dans le script</h2>
<div id="resultat"></div>

<script>
// ---- JSON intégré directement ----
const personnes = [
  { "nom": "Nom0", "prenom": "Prénom0", "tel": "0601020304" },
  { "nom": "Nom1", "prenom": "Prénom1", "tel": "0605060708" }
];

// ---- Affichage ----
const div = document.getElementById("resultat");

personnes.forEach(p => {
    div.innerHTML += `<p>${p.prenom} ${p.nom} — ${p.tel}</p>`;
});

// Conseil : regarder dans la console
console.log("Données JSON :", personnes);
</script>

</body>
</html>
```

---

### Utilisation de l'inspecteur d'éléments

#### 1. Ouvrir les outils de développement

* F12 (ou clic droit : inspecter ...)
* Onglet **Console**
* Voir le tableau JSON (`console.log(personnes)`)

#### 2. Mettre un breakpoint

* Dans l’onglet **Sources**
* Mettre un point d’arrêt sur `forEach`
* Observer les variables

#### 3. Afficher avec un template HTML

Modifier le code d'affichage des données dans le fichier HTML et actualiser la page :

```js
div.innerHTML += `
    <p>
        <strong>${p.prenom}</strong> ${p.nom}<br>
        Tel : ${p.tel}
    </p>
`;
```

---

## TP 1 — Afficher les données dans un tableau HTML

À partir du JSON, afficher les données dans un tableau `<table>` :

Objectif :

* créer dynamiquement un tableau
* créer une ligne `<tr>` par personne
* afficher : **Prénom, Nom, Téléphone**

Exemple attendu :

```
| Prénom   | Nom   | Téléphone   |
|----------|--------|-------------|
| Prénom0  | Nom0   | 0601020304  |
| Prénom1  | Nom1   | 0605060708  |
```

---

<details>
<summary>Corrigé du TP 1 (<code>TP_JSON/tp1_tableau.html</code>)</summary>

```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>TP JSON - Tableau</title>
</head>
<body>

<h2>Affichage des données dans un tableau</h2>

<table border="1" id="tableau">
    <tr>
        <th>Prénom</th>
        <th>Nom</th>
        <th>Téléphone</th>
    </tr>
</table>

<script>
// Données JSON intégrées
const personnes = [
  { "nom": "Nom0", "prenom": "Prénom0", "tel": "0601020304" },
  { "nom": "Nom1", "prenom": "Prénom1", "tel": "0605060708" }
];

// Récupération du tableau HTML
const table = document.getElementById("tableau");

// Pour chaque personne, créer une ligne <tr>
personnes.forEach(p => {

    // Création d'une ligne
    const tr = document.createElement("tr");

    // Création et remplissage des cellules
    const tdPrenom = document.createElement("td");
    tdPrenom.textContent = p.prenom;

    const tdNom = document.createElement("td");
    tdNom.textContent = p.nom;

    const tdTel = document.createElement("td");
    tdTel.textContent = p.tel;

    // Ajout des cellules dans la ligne
    tr.appendChild(tdPrenom);
    tr.appendChild(tdNom);
    tr.appendChild(tdTel);

    // Ajouter la ligne dans le tableau
    table.appendChild(tr);
});
</script>

</body>
</html>
```

</details>

---
---

## Utiliser des données JSON en direct depuis Internet (API Météo)

### Le format JSON — Rappel

JSON est un format textuel utilisé pour échanger de l’information entre applications.

Il permet de transmettre :

* des **valeurs simples** : nombres, texte, vrai/faux
* des **objets** : `{ ... }`
* des **tableaux** : `[ ... ]`

Exemple d’objet JSON représentant une température :

```json
{
  "temperature": 8.5,
  "unite": "°C",
  "heure": "2025-11-24T12:00"
}
```

Exemple de tableau d’objets :

```json
[
  {"ville": "Paris", "temp": 8},
  {"ville": "Lyon", "temp": 11}
]
```

---

### L’API météo : qu’est-ce que c’est ?

Une **API** est un service accessible sur internet.
Elle fournit des données en JSON chaque fois qu’on appelle son adresse.

Adresse de l'exemple :

```
https://api.open-meteo.com/v1/forecast?latitude=44.3511408&longitude=2.572849&current=temperature_2m,wind_speed_10m,wind_direction_10m,weather_code&timezone=auto
```

Cette URL signifie :

* `latitude=44.3511408` → position Nord/Sud
* `longitude=2.572849` → position Est/Ouest
* `current=...` → la liste des mesures actuelles souhaitées, séparées par des virgules :
  * `temperature_2m` → température de l’air à 2 m du sol
  * `wind_speed_10m` → vitesse du vent à 10 m du sol
  * `wind_direction_10m` → direction d’où vient le vent (en degrés)
  * `weather_code` → code météo (soleil, pluie, neige…)
* `timezone=auto` → les heures sont données à l’heure locale du lieu (sinon en heure GMT)

> Copier et coller le lien dans la barre de navigation du navigateur Firefox et visualiser les données envoyées par l'API.

---

### Que renvoie l’API ? (structure JSON)

Voici une version **simplifiée** des données reçues :

```json
{
  "latitude": 44.36,
  "longitude": 2.57,
  "generationtime_ms": 0.08,
  "utc_offset_seconds": 3600,
  "timezone": "Europe/Paris",
  "elevation": 623.0,

  "current": {
    "time": "2026-11-30T12:15",
    "interval": 900,
    "temperature_2m": 7.8,
    "wind_speed_10m": 17.1,
    "wind_direction_10m": 210,
    "weather_code": 61
  }
}
```

#### Comment lire ce JSON ?

C’est un **objet** contenant :

| Propriété   | Type   | Signification                    |
| ----------- | ------ | -------------------------------- |
| `latitude`  | nombre | latitude du lieu                 |
| `longitude` | nombre | longitude du lieu                |
| `elevation` | nombre | altitude                         |
| `current`   | objet  | **la partie météo intéressante** |

La partie météo est un **objet dans un objet** :

```json
"current": {
  "time": "2026-11-30T12:15",
  "interval": 900,
  "temperature_2m": 7.8,
  "wind_speed_10m": 17.1,
  "wind_direction_10m": 210,
  "weather_code": 61
}
```

* `time` → date et heure de la mesure
* `interval` → durée (en secondes) sur laquelle la mesure est calculée : 900 s = 15 min
* les autres propriétés portent **exactement** les noms demandés dans `current=...`

### Comment accéder à ces données en JavaScript ?

**JSON → JavaScript → Objet JS → Accès aux données**

Lorsqu'on fait :

```js
fetch(url)
  .then(r => r.json())
  .then(data => {
```

La variable `data` contient **le JSON transformé en objet JavaScript**.

On peut donc écrire :

| Donnée souhaitée  | Code JS                             |
| ----------------- | ----------------------------------- |
| Température       | `data.current.temperature_2m`       |
| Vitesse du vent   | `data.current.wind_speed_10m`       |
| Heure des relevés | `data.current.time`                 |
| Altitude du lieu  | `data.elevation`                    |

* Tout se lit **avec des points**, de la même manière qu’un dossier contenant un sous-dossier.

Exemple :

```js
let meteo = data.current;
console.log(meteo.temperature_2m);
```

---

### Lien direct JSON → HTML

Pour afficher la température :

```js
document.getElementById("meteo").innerHTML =
  `<p>Température : ${data.current.temperature_2m} °C</p>`;
```

Et on peut faire pareil pour les autres champs.

---

### Schéma visuel des données

```
data
│
├── elevation
└── current
     │
     ├── time
     ├── interval
     ├── temperature_2m
     ├── wind_speed_10m
     ├── wind_direction_10m
     └── weather_code
```

→ En JavaScript :
`data.current.temperature_2m`
`data.current.wind_speed_10m`

---

### Exercice applicatif

**"Comment récupérer l’altitude ?"**

<details>
<summary>Réponse</summary>

```
data.elevation
```

</details>

**"Comment récupérer la direction du vent ?"**

<details>
<summary>Réponse</summary>

```
data.current.wind_direction_10m
```

</details>

---

### Résumé

* JSON est un **format texte**
* fetch() récupère ce texte
* `.json()` → transforme en objet JavaScript
* On accède aux données JSON transformées
  → **comme des objets JS classiques**

---

## EXERCICES — Comprendre et Lire du JSON

**Objectif :**

- savoir reconnaître la structure d’un fichier JSON
- savoir repérer les objets / tableaux
- savoir accéder aux valeurs dans un objet JSON
- comprendre ce que signifie `data.xxx.yyy` en JavaScript
- être capable de lire un JSON provenant d’une API (exemple météo)

---

### Exercice 1 — Identifier objets et tableaux

Voici un JSON :

```json
{
  "ville": "Paris",
  "population": 2161000,
  "coordonnees": { "lat": 48.85, "lon": 2.35 },
  "monuments": ["Tour Eiffel", "Arc de Triomphe", "Louvre"]
}
```

Questions :

1. Quel est le type de la valeur `ville` ?
2. Que contient `coordonnees` ?
3. Combien y a-t-il d’éléments dans `monuments` ?
4. Comment accéder à la longitude (`lon`) ?
5. Comment accéder au deuxième monument ("Arc de Triomphe") ?

<details>
<summary>Corrigé</summary>

1. Une chaîne de caractères (string)
2. Un **objet** contenant deux valeurs : `lat` et `lon`.
3. 3 éléments.
4. `coordonnees.lon`
5. `monuments[1]`

</details>

---

### Exercice 2 — Lire des données météo

Voici un extrait simplifié de l’API Open-Meteo :

```json
{
  "latitude": 48.75,
  "longitude": 2.13,
  "elevation": 163.0,
  "current": {
    "time": "2024-05-02T15:00",
    "interval": 900,
    "temperature_2m": 17.3,
    "wind_speed_10m": 3.9,
    "weather_code": 3
  }
}
```

Questions :

1. Où se trouvent les données météo (dans quel champ) ?
2. Quel est le type de `current` ?
3. Quelle est la température ?
4. Comment accéder à l’heure (`time`) ?
5. Comment accéder à l’altitude ?
6. Écrire le chemin complet (avec des points) pour accéder à `wind_speed_10m`.

<details>
<summary>Corrigé</summary>

1. Dans `current`.
2. Un **objet**.
3. `17.3`
4. `current.time`
5. `elevation`
6. `current.wind_speed_10m`

</details>

---

### Exercice 3 — Comprendre un tableau d’objets

Voici un JSON retourné par une API de géolocalisation :

```json
{
  "results": [
    { "name": "Paris", "latitude": 48.85, "longitude": 2.35 },
    { "name": "Lyon", "latitude": 45.75, "longitude": 4.85 }
  ]
}
```

Questions :

1. Quelle est la nature de `results` (objet ? tableau ?)
2. Combien contient-il d’éléments ?
3. Comment accéder :

   * au nom du premier résultat ?
   * à la latitude de Lyon ?
   * à la longitude de Paris ?
4. Écrire le chemin complet vers le nom du second résultat.

<details>
<summary>Corrigé</summary>

1. Un **tableau**.
2. 2 éléments.
3. Comment accéder :
   * `results[0].name`
   * `results[1].latitude`
   * `results[0].longitude`
4. `results[1].name`

</details>

---

### Exercice 4 — Lire un JSON et prédire le JS

Soit le JSON :

```json
{
    "film": "Intouchables",
    "details": {
      "realisateur": "Olivier Nakache et Éric Toledano",
      "acteurs": ["François Cluzet", "Omar Sy", "Anne Le Ny"]
    }
}
```

On suppose que ce JSON est stocké dans une variable `data`. On veut compléter le code JavaScript ci-dessous :

```js
console.log( ________ );      // doit afficher "Intouchables"
console.log( ________ );      // doit afficher "Olivier Nakache et Éric Toledano"
console.log( ________ );      // doit afficher "Anne Le Ny"
```

Compléter les parties manquantes.

<details>
<summary>Corrigé</summary>

1. `data.film`
2. `data.details.realisateur`
3. `data.details.acteurs[2]`

Code JS à compléter :

```js
console.log( data.film );          
console.log( data.details.realisateur );  
console.log( data.details.acteurs[2] );   
```

Arbre des données :

```
data
│
├── film
└── details
      │
      ├── realisateur
      └── acteurs
            │
            ├── [0] : François Cluzet
            ├── [1] : Omar Sy
            └── [2] : Anne Le Ny
```

</details>

---

### Exercice 5 — Lire la documentation d’une API

Voici un JSON retourné par une API fictive :

```json
{
  "status": "ok",
  "temperature": { "value": 24.5, "unit": "°C" },
  "forecast": [
    { "hour": "10:00", "temp": 23 },
    { "hour": "11:00", "temp": 24 },
    { "hour": "12:00", "temp": 26 }
  ]
}
```

Questions :

1. Quelle est la température actuelle ?
2. Quelle unité est utilisée ?
3. Quelle est la température prévue à 12h ?
4. Comment accéder au champ `temp` du 2e élément ?
5. Comment accéder à `"ok"` ?

<details>
<summary>Corrigé</summary>

1. `24.5` (dans `temperature.value`)
2. `"°C"` (dans `temperature.unit`)
3. `26` → `forecast[2].temp`
4. `forecast[1].temp`
5. `status`

</details>

---

### Exercice 6 — JavaScript (lecture seule)

Voici le JSON :

```json
{
  "produit": "Clavier",
  "prix": 29.9,
  "caracteristiques": { "sans_fil": true, "couleur": "noir" }
}
```

Compléter les lignes JS :

```js
let data = {
  "produit": "Clavier",
  "prix": 29.9,
  "caracteristiques": { "sans_fil": true, "couleur": "noir" }
};

console.log( data.produit );             // ?
console.log( data.caracteristiques.couleur );  // ?
console.log( data.caracteristiques.sans_fil ); // ?
```

<details>
<summary>Corrigé</summary>

```js
console.log( data.produit );                   // "Clavier"
console.log( data.caracteristiques.couleur );  // "noir"
console.log( data.caracteristiques.sans_fil ); // true
```

</details>

---
---

## Application météo

### Code HTML (`meteo.html`)

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Météo Rodez - Affichage sous forme de paragraphe</title>
</head>
<body>
  <h1>Météo à Rodez</h1>
  <div id="meteo"></div>
  <p><small>Données météo : <a href="https://open-meteo.com/">Open-Meteo.com</a></small></p>

  <script>
  // 1. URL de l'API avec latitude / longitude (timezone=auto : heure locale)
  const url = "https://api.open-meteo.com/v1/forecast?latitude=44.3511408&longitude=2.572849&current=temperature_2m,wind_speed_10m,wind_direction_10m,weather_code&timezone=auto";

  // 2. Appel à l'API
  fetch(url)

    // 3. Vérification de la réponse puis conversion en JSON
    .then(r => {
      if (!r.ok) throw new Error("Réponse HTTP " + r.status);
      return r.json();
    })

    // 4. Lecture et affichage
    .then(data => {
      const meteo = data.current;

      document.getElementById("meteo").innerHTML = `
        <p><strong>Température :</strong> ${meteo.temperature_2m} °C</p>
        <p><strong>Vent :</strong> ${meteo.wind_speed_10m} km/h</p>
        <p><strong>Heure :</strong> ${meteo.time}</p>
        <p><strong>Altitude :</strong> ${data.elevation} m</p>
        <p><strong>Code météo :</strong> ${meteo.weather_code}</p>
      `;
    })

    // 5. Gestion des erreurs
    .catch(err => {
      document.getElementById("meteo").innerHTML =
        "<p style='color:red;'>Erreur : Impossible de charger les données météo</p>";
      console.error("Erreur API météo :", err);
    });
  </script>
</body>
</html>
```

> `fetch()` ne déclenche pas d’erreur pour une réponse HTTP 404 ou 500 : c’est pourquoi on teste `r.ok` avant la conversion.
>
> Open-Meteo est gratuit pour un usage non commercial, à condition de citer la source (licence CC BY 4.0) : d’où la ligne « Données météo : Open-Meteo.com ».

---

## TP 2 — Afficher la météo d’une autre ville

**Objectif :** Modifier l’URL pour afficher la météo de Lyon, Paris, Marseille, Toulouse.

<details>
<summary>Corrigé : Paris</summary>

```js
const url = "https://api.open-meteo.com/v1/forecast?latitude=48.85&longitude=2.35&current=temperature_2m,wind_speed_10m,wind_direction_10m,weather_code&timezone=auto";
```

- Le reste du code ne change pas.

</details>

---

## TP 3 — Afficher une icône météo

Open-Meteo utilise des *weather codes*.

| Code  | Signification                 | Icône |
| ----- | ----------------------------- | ----- |
| 0     | Ciel dégagé                   | ☀️    |
| 1–3   | Peu nuageux à couvert         | ☁️    |
| 45–48 | Brouillard                    | 🌫️    |
| 51–67 | Bruine / pluie                | 🌧️    |
| 71–77 | Neige                         | ❄️    |
| 80–82 | Averses de pluie              | 🌦️    |
| 85–86 | Averses de neige              | 🌨️    |
| 95–99 | Orages (avec grêle : 96 / 99) | ⛈️    |

Liste complète des codes : documentation Open-Meteo, section *WMO Weather interpretation codes*.

<details>
<summary>Corrigé du TP 3 (<code>TP_JSON/tp3_meteo_icone.html</code>)</summary>

Ajouter une fonction :

```js
function icone(code) {
  if (code === 0) return "☀️";
  if (code >= 1 && code <= 3) return "☁️";
  if (code >= 45 && code <= 48) return "🌫️";
  if (code >= 51 && code <= 67) return "🌧️";
  if (code >= 71 && code <= 77) return "❄️";
  if (code >= 80 && code <= 82) return "🌦️";
  if (code >= 85 && code <= 86) return "🌨️";
  if (code >= 95 && code <= 99) return "⛈️";
  return "❓";
}
```

Puis, dans le gabarit (template) d’affichage :

```html
<p><strong>Icône météo :</strong> ${icone(meteo.weather_code)}</p>
```

</details>

---
---

## Fiche récapitulative

### Qu’est-ce que le JSON ?

JSON est un **format texte** permettant d’échanger des données entre applications (sites web, API, programmes…).
Il ressemble à des objets JavaScript, mais ce n’est **que du texte**.

* lisible par les humains
* compris nativement par JavaScript
* facile à envoyer sur Internet

---

### Les 2 structures de base

#### 1. Objet JSON → entouré par `{ }`

Représente un élément avec des propriétés.

```json
{
  "prenom": "Alice",
  "age": 25
}
```

* `"prenom"` → clé
* `"Alice"` → valeur
* les clés sont entre guillemets
* chaque paire clé/valeur est séparée par une virgule

> Accès en JavaScript :
`data.prenom` → `"Alice"`

---

#### 2. Tableau JSON → entouré par `[ ]`

Contient une liste de valeurs ou d’objets.

```json
[
  {"ville": "Paris"},
  {"ville": "Lyon"}
]
```

> Accès en JavaScript :
`data[0].ville` → `"Paris"`

---

### Types de données JSON

| Type               | Exemple              |
| ------------------ | -------------------- |
| **string** (texte) | `"Bonjour"`          |
| **number**         | `42`, `19.8`         |
| **boolean**        | `true`, `false`      |
| **null**           | `null`               |
| **object**         | `{ "a": 1, "b": 2 }` |
| **array**          | `[1, 2, 3]`          |

---

### Lire un JSON : méthode simple

#### Exemple :

```json
{
  "ville": "Paris",
  "meteo": {
    "temperature": 11.5,
    "vent": 5.3
  }
}
```

Accès aux données :

* `data.ville` → `"Paris"`
* `data.meteo.temperature` → `11.5`
* `data.meteo.vent` → `5.3`

---

### Lecture d’un tableau d’objets

```json
{
  "resultats": [
    { "nom": "Alice", "age": 22 },
    { "nom": "Bob", "age": 25 }
  ]
}
```

Accès :

* `data.resultats[0].nom` → `"Alice"`
* `data.resultats[1].age` → `25`

---

### Schéma visuel

```
data
│
├── ville
└── meteo
      │
      ├── temperature
      └── vent
```

- On "descend" dans la structure avec des **points** et des **indices**.

---

### JSON et JavaScript

Dans JS, après un `fetch()` :

```js
fetch(url)
  .then(r => r.json())
  .then(data => {
    console.log(data.meteo.temperature);
  });
```

- JSON → converti en **objet JavaScript**
- On peut utiliser `data.xxx.yyyy`

---

### Erreurs courantes à éviter

* Virgule en trop
* Clé sans guillemets
* Utilisation de commentaires (interdits en JSON)
* Mélanger simple `'` et double `"` (en JSON → seulement `"`)

> Un JSON valide = guillemets doubles uniquement

---
