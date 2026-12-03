# TP Python – Météo avancée et génération d’un QR Code

## Contexte

Ce TP fait suite au cours sur la récupération de données météo avec l’API **Open-Meteo** en Python.

Les notions suivantes sont **considérées comme acquises** :

* appel à une API avec `requests`
* structure d’une réponse JSON
* extraction de données simples
* génération basique d’un QR code

Dans ce TP, vous allez organiser un **projet Python complet**, exploiter des **prévisions horaires**, traduire des **codes météo**, et générer un **QR Code météo** lisible sur smartphone.

### Objectifs

* organiser un projet Python en plusieurs fichiers
* factoriser et configurer des paramètres (ville, coordonnées, API)
* exploiter des données météo actuelles et horaires
* traduire des codes météo numériques
* gérer les erreurs lors d’appels à une API
* générer un QR code contenant des informations dynamiques

## Prérequis techniques

* Python 3
* Environnement : **Thonny**
* Bibliothèques Python :

  * `requests`
  * `qrcode` (avec `pillow` pour créer l’image)

> Si nécessaire :

```bash
pip install requests "qrcode[pil]"
```

> Dans Thonny : menu *Outils → Gérer les paquets…*, puis installer `requests` et `qrcode`.

## Création de l’arborescence du TP (à créer avec un script Python)

### Organisation du TP

Le travail est découpé en plusieurs scripts, chacun ayant un rôle précis :

| Fichier                | Rôle                       |
| ---------------------- | -------------------------- |
| `meteo_actuelle.py`    | Requête météo actuelle     |
| `meteo_actuelle_V2.py` | Version configurable       |
| `meteo_code.py`        | Traduction des codes météo |
| `meteo_previsions.py`  | Prévisions horaires        |
| `meteo_qrcode.py`      | QR code météo final        |

### Arborescence attendue

```text
📂TP_Meteo_Python/
│
├── meteo_actuelle.py
├── meteo_actuelle_V2.py
├── meteo_code.py
├── meteo_previsions.py
├── meteo_qrcode.py
│
├── 📁images/
│
├── README.md
└── 1_TP_meteo.pdf          # À copier-coller ici
```

### Script de création automatique de l’arborescence - `create_project.py`

> Compléter les parties `TODO` afin de créer automatiquement l’arborescence du projet.

```python
import os

BASE_DIR = "TP_Meteo_Python"

# TODO 1 : compléter la liste des fichiers à créer
files = [
    # "meteo_actuelle.py",
    # ...
]

# TODO 2 : compléter la liste des dossiers à créer
folders = [
    # "images"
]

# TODO 3 : créer le dossier principal

# TODO 4 : créer les sous-dossiers

# TODO 5 : créer les fichiers vides
```

---

## 1. Météo actuelle – `meteo_actuelle.py`

### 1.1. Objectif

Récupérer la météo actuelle pour une localisation donnée et afficher la réponse complète de l’API.

### 1.2. Localisation utilisée

* Ville : **Rodez**
* Latitude : `44.35258`
* Longitude : `2.57338`

### 1.3. Travail demandé

Compléter le fichier `meteo_actuelle.py` :

> *Les coordonnées doivent être complétées avant exécution.*

```python
import requests

BASE_URL = "https://api.open-meteo.com/v1/forecast"

lat =      # latitude de Rodez
lon =      # longitude de Rodez

params = {
    "latitude": lat,
    "longitude": lon,
    "current_weather": True,
    "timezone": "Europe/Paris"
}

response = requests.get(BASE_URL, params=params, timeout=10)

if response.status_code != 200:
    print("Erreur lors de l'appel à l'API météo")
    exit()

data = response.json()
print(data)
```

**Question**

Quels champs sont présents dans `current_weather` ?

## 2. Extraction et affichage des données météo actuelles

### 2.1. Travail demandé

Dans `meteo_actuelle.py`, à partir de la réponse JSON :

1. Extraire :

   * la température
   * la vitesse du vent
   * la direction du vent
2. Afficher ces informations sous une forme lisible

### 2.2. Lever et coucher du soleil

* Réponse brute de l’API à observer dans le navigateur (Firefox affiche le JSON de façon lisible) : [lever et coucher du soleil à Rodez](https://api.open-meteo.com/v1/forecast?latitude=44.35258&longitude=2.57338&current_weather=true&daily=sunrise,sunset&timezone=auto)

Modifier la requête API afin d’obtenir :

* l’heure du lever du soleil
* l’heure du coucher du soleil

> Indice : ajouter ce paramètre dans le dictionnaire `params`.

```python
"daily": ["sunrise", "sunset"]
```

## 3. Version configurable – `meteo_actuelle_V2.py`

### 3.1. Objectif

Cette version vise à rendre le programme plus **lisible**, **modifiable** et **réutilisable** pour une autre ville.

### 3.2. Travail demandé

1. Créer une copie du fichier précédent nommée `meteo_actuelle_V2.py`
2. Ajouter, en début de fichier, une **section de configuration** contenant :

   * le nom de la ville
   * la latitude
   * la longitude
   * le fuseau horaire
   * l’URL de l’API
3. Modifier le programme pour utiliser ces variables (plus aucune valeur « en dur » dans la suite du code)
4. Afficher aussi l’heure de la mesure, au format `HH:MM`

> Par convention, les constantes de configuration s’écrivent en **MAJUSCULES**.

```python
# ========== CONFIGURATION ==========
CITY = ...
LAT = ...
LON = ...
TIMEZONE = ...
BASE_URL = ...
```

**Question**

* Que faut-il modifier pour obtenir la météo de Toulouse ?

## 4. Traduction du weathercode – `meteo_code.py`

Comme vu lors des TP sur la météo en JavaScript, l’API fournit un code météo numérique (`weathercode`).

### 4.1. Objectif

Associer un **code météo numérique** à une description textuelle.

### 4.2. Travail demandé

1. Créer le fichier `meteo_code.py` et compléter le dictionnaire suivant
2. Tester l’affichage d’une description météo

```python
# Dictionnaire de traduction des codes météo (codes WMO)
weather_codes = {
    0: "Ciel dégagé",
    1: "TODO : à compléter ......",
    2: "TODO : à compléter ......",
    3: "TODO : à compléter ......",
    61: "Pluie faible",
    63: "TODO : à compléter ......",
    65: "TODO : à compléter ......",
    71: "TODO : à compléter ......",
    73: "TODO : à compléter ......",
    75: "Neige forte",
    80: "TODO : à compléter ......",
    81: "Averses modérées",
    82: "TODO : à compléter ......",
    95: "Orage"
}

# Ce bloc s'exécute uniquement quand on lance meteo_code.py directement.
# Il ne s'exécute pas quand un autre fichier importe le dictionnaire
# avec : from meteo_code import weather_codes
if __name__ == "__main__":
    # TODO : tester avec d'autres valeurs de weathercode
    weathercode = 61  # valeur de test

    description = weather_codes.get(
        weathercode,
        f"Temps inconnu (code {weathercode})"
    )

    print(f"Conditions météo : {description}")
```

### 4.3. Travail demandé

* Ajouter de nouveaux codes météo (liste complète dans la documentation Open-Meteo, rubrique *WMO Weather interpretation codes*)
* Tester avec différentes valeurs de `weathercode`, dont une valeur absente du dictionnaire

**Questions**

* Que renvoie `weather_codes.get(...)` si le code n’existe pas dans le dictionnaire ?
* Pourquoi le test est-il placé dans le bloc `if __name__ == "__main__":` ?

## 5. Prévisions horaires – `meteo_previsions.py`

### 5.1. Objectif

Exploiter les **prévisions horaires** fournies sous forme de **listes synchronisées**.

> **Attention** : les listes horaires de l’API commencent toujours à **00:00** du jour demandé, et non à l’heure actuelle.
> Pour afficher les heures *à venir*, on cherche donc d’abord l’**indice** de l’heure actuelle dans la liste `time`.

```python
import requests

LAT = # à compléter
LON = # à compléter
TIMEZONE = "Europe/Paris"
BASE_URL = "https://api.open-meteo.com/v1/forecast"
NB_HEURES = 6

params = {
    "latitude": LAT,
    "longitude": LON,
    "current_weather": True,      # pour connaître l'heure actuelle
    "hourly": [
        "temperature_2m",
        "precipitation",
        "windspeed_10m"
    ],
    "forecast_days": 2,           # 2 jours : il reste toujours 6 heures à afficher, même à 23 h
    "timezone": TIMEZONE
}

response = requests.get(BASE_URL, params=params, timeout=10)

if response.status_code != 200:
    print("Erreur lors de l'appel à l'API météo")
    exit()

forecast = response.json()
hourly = forecast["hourly"]

# Les données horaires sont fournies sous forme de listes
# hourly["time"]           → ["2026-02-08T00:00", "2026-02-08T01:00", ...]
# hourly["temperature_2m"] → [temp1, temp2, temp3, ...]

# Indice de l'heure actuelle : "2026-02-08T10:45" → on cherche "2026-02-08T10:00"
heure_actuelle = forecast["current_weather"]["time"][:13] + ":00"
debut = hourly["time"].index(heure_actuelle)
fin = debut + NB_HEURES

times = hourly["time"][debut:fin]
temperatures = hourly["temperature_2m"][debut:fin]
precipitations = hourly["precipitation"][debut:fin]
vents = hourly["windspeed_10m"][debut:fin]

print(f"Prévisions – prochaines {NB_HEURES} heures\n")

for t, temp, p, v in zip(times, temperatures, precipitations, vents):
    print(f"{t} → {temp}°C | pluie : {p} mm | vent : {v} km/h")
```

**Questions**

* Pourquoi ces données sont-elles stockées dans des listes ?
* À quoi correspond l’indice `[0]` de `hourly["time"]` ?
* Qu’aurait-on affiché avec `hourly["time"][:6]` ?
* Que fait la méthode `.index()` ?
* Modifier l’affichage pour n’afficher que l’heure (`HH:MM`) au lieu de la date complète.

---

## 6. Génération d’un QR Code météo – `meteo_qrcode.py`

### 6.1. Objectif

Synthétiser l’ensemble du travail dans un **QR Code météo complet**.

Le QR Code contiendra :

* la météo actuelle
* les prévisions des prochaines heures
* la date et la ville

Une **seule requête** suffit : on demande en même temps la météo actuelle (`current_weather`) et les prévisions (`hourly`).

```python
import os
import requests
import qrcode
from datetime import datetime
from meteo_code import weather_codes   # dictionnaire créé à l'étape 4

os.makedirs("images", exist_ok=True)

# ========== CONFIGURATION ==========
CITY = "Rodez"
LAT = 44.35258
LON = 2.57338
TIMEZONE = "Europe/Paris"
BASE_URL = "https://api.open-meteo.com/v1/forecast"
NB_HEURES = 6

# 1. Récupération de la météo actuelle ET des prévisions horaires
params = {
    "latitude": LAT,
    "longitude": LON,
    "current_weather": True,
    "hourly": ["temperature_2m", "precipitation"],
    "forecast_days": 2,
    "timezone": TIMEZONE
}

response = requests.get(BASE_URL, params=params, timeout=10)

if response.status_code != 200:
    print("Erreur lors de l'appel à l'API météo")
    exit()

data = response.json()
current = data["current_weather"]
hourly = data["hourly"]

# 2. Extraction des données actuelles
temperature = current["temperature"]
vitesse_vent = current["windspeed"]
weathercode = current["weathercode"]
description = weather_codes.get(weathercode, f"Temps inconnu (code {weathercode})")

# 3. Prévisions des prochaines heures (à partir de l'heure actuelle)
debut = hourly["time"].index(current["time"][:13] + ":00")
fin = debut + NB_HEURES

times = hourly["time"][debut:fin]
temperatures = hourly["temperature_2m"][debut:fin]
precipitations = hourly["precipitation"][debut:fin]

# 4. Date actuelle
date = datetime.now().strftime("%d/%m/%Y %H:%M")

# 5. Construction du texte du QR code
# TODO : partie à compléter
qr_text = f"""Météo - ...
Date : ...

Température : ...
Vent : ...
Temps : ...

Prévisions :"""

for t, temp, p in zip(times, temperatures, precipitations):
    heure = t[11:16]
    qr_text += f"\n{heure} → {temp}°C | pluie : {p} mm"

# 6. Génération et sauvegarde du QR code
qr = qrcode.QRCode(
    version=None,  # taille du QR choisie automatiquement (1 à 40)
    error_correction=qrcode.constants.ERROR_CORRECT_Q,
    box_size=10,
    border=4,
)

qr.add_data(qr_text)
qr.make(fit=True)

img = qr.make_image(fill_color="black", back_color="white")
img.save("images/meteo_rodez_qr.png")

print("QR code généré : images/meteo_rodez_qr.png")
print(f"\nContenu du QR code :\n{qr_text}")
```

### 6.2. Travail demandé

* Compléter le texte du QR code (ville, date, température, vent, temps)
* Limiter les prévisions à **3 heures**
* Ajouter une ligne :

  ```
  Bonne journée ☀️
  ```
* Tester le QR code avec un smartphone

---

## 7. Questions de synthèse

* Quels sont les avantages d’une API par rapport à un fichier de données local ?
* Quelle différence voyez-vous entre l’utilisation d’une API en Python et en JavaScript ?
* Que se passerait-il si l’API ne répondait pas ? Comment le programme le gère-t-il ?

---

## 8. Travail attendu

* Tous les scripts fonctionnent
* Le QR code est généré correctement et lisible après scan
* Le code est structuré et commenté

---

## 9. Checklist

### 9.1. Avant de tester :

- [ ] Installer les dépendances : `pip install requests "qrcode[pil]"`
- [ ] Créer l'arborescence avec `create_project.py`
- [ ] Vérifier la connexion Internet

### 9.2. Tests à effectuer :

- [ ] `meteo_actuelle.py` → affiche les données brutes puis formatées
- [ ] `meteo_actuelle_V2.py` → affiche les données formatées à partir de la configuration
- [ ] `meteo_code.py` → traduit les codes météo
- [ ] `meteo_previsions.py` → affiche les 6 prochaines heures (à partir de l'heure actuelle)
- [ ] `meteo_qrcode.py` → génère `images/meteo_rodez_qr.png`

### 9.3. Vérifications :

- [ ] Aucune variable indéfinie
- [ ] Les chemins de fichiers sont corrects
- [ ] Les noms de variables sont cohérents
- [ ] Le QR code est scannable
