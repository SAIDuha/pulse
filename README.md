# Pulse · Tracker d'habitudes

App web installable sur ton téléphone comme une vraie application native. Stockage 100% local (localStorage), fonctionne offline après la première visite.

## Fichiers

```
├── index.html           ← L'app complète
├── manifest.webmanifest ← Métadonnées PWA
├── sw.js                ← Service worker (offline)
├── icon-192.png         ← Icône petite
├── icon-512.png         ← Icône grande
└── favicon.png
```

## Déployer sur Render (le plus simple)

Un site statique suffit — pas besoin de Flask.

1. Pousse les fichiers dans un repo GitHub
2. Sur Render, crée un **Static Site**
3. Build command : (laisser vide)
4. Publish directory : `.`
5. Déploie

Render te donne une URL en HTTPS (indispensable pour PWA).

## Alternative ultra-rapide : Netlify Drop

Va sur https://app.netlify.com/drop, glisse le dossier, et tu as une URL en 10 secondes.

## Alternative : l'intégrer à un Flask existant (NETEXIAL)

```python
from flask import Flask, send_from_directory

app = Flask(__name__)

@app.route('/pulse/')
@app.route('/pulse/<path:path>')
def pulse(path='index.html'):
    return send_from_directory('static/pulse', path)
```

Copie les fichiers dans `static/pulse/` et accède à `/pulse/`.
⚠️ Attention : tout doit être servi en HTTPS pour que la PWA s'installe.

## Installer sur le téléphone

**Android (Chrome)**
- Ouvre l'URL, une bannière "Installer Pulse" apparaît en bas
- Ou : menu ⋮ → "Ajouter à l'écran d'accueil"

**iOS (Safari, obligatoire)**
- Ouvre l'URL dans Safari (pas Chrome — iOS ne supporte PWA que via Safari)
- Appuie sur le bouton partage ⎙
- "Sur l'écran d'accueil"
- L'app s'ouvre en plein écran comme une app native

**Desktop (Chrome/Edge)**
- Icône d'installation ⊕ dans la barre d'adresse

## Stockage des données

Tout est en `localStorage` sous la clé `pulse_habits_v1`. Pour exporter :

```js
// Dans la console
copy(localStorage.getItem('pulse_habits_v1'))
```

Pour importer sur un autre appareil :

```js
localStorage.setItem('pulse_habits_v1', '...le JSON collé...')
```

## Évolutions possibles

Si tu veux pousser plus loin, quelques pistes qui s'intégreraient bien avec ton stack NETEXIAL :

- **Backend de sync** : ajouter un endpoint Flask + SQLite pour synchroniser entre plusieurs appareils
- **Google Sheets** : réutiliser le pattern de ta plateforme IDEA pour backup automatique
- **Auth Google** : OAuth pour sync multi-device
- **Notifications push** : Web Push API + VAPID keys
- **Widget home screen** : via l'API `setAppBadge` pour afficher le % du jour
- **Partage de streaks** : génération d'images OpenGraph avec le résultat du jour

Dis-moi laquelle t'intéresse et je code la suite.
