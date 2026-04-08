# Deutsch Lernen v3 — Installation Mobile

## OPTION 1 : PWA (Recommandé — aucun store requis)

### Android (Chrome)
1. Ouvre **Chrome** sur ton Android
2. Accède au fichier `index.html` via un serveur local ou GitHub Pages
3. Appuie sur les **3 points** (menu) en haut à droite
4. Sélectionne **"Ajouter à l'écran d'accueil"**
5. Confirme → l'app apparaît comme une vraie application !

### iOS (Safari)
1. Ouvre **Safari** sur ton iPhone/iPad
2. Accède au fichier `index.html`
3. Appuie sur le bouton **Partager** (carré avec flèche ↑)
4. Sélectionne **"Sur l'écran d'accueil"**
5. Confirme → l'app s'installe avec son icône !

---

## OPTION 2 : Serveur local rapide

Si tu veux tester en local sur ton téléphone :

**Avec Python (sur ton PC/Mac) :**
```bash
cd deutsch_app/
python3 -m http.server 8080
```
Puis sur ton téléphone (même réseau WiFi) :
`http://[IP-de-ton-PC]:8080`

---

## OPTION 3 : Héberger sur GitHub Pages (gratuit)

1. Crée un repo GitHub
2. Upload les fichiers du dossier `deutsch_app/`
3. Va dans Settings → Pages → Source: main
4. Ton app sera accessible sur `https://[username].github.io/[repo]/`
5. Installe-la comme PWA depuis l'URL publique

---

## OPTION 4 : APK Android via PWABuilder

1. Va sur **https://www.pwabuilder.com**
2. Entre l'URL de ton app (GitHub Pages)
3. Clique sur **"Build My PWA"** → **Android** → **Télécharger l'APK**
4. Installe l'APK directement sur ton Android !

## OPTION 5 : App iOS via PWABuilder

Même procédure sur PWABuilder → sélectionne **iOS** → génère le projet Xcode.
(Nécessite un Mac avec Xcode pour le build final)

---

## Fichiers inclus
- `index.html` — Application complète (fonctionne hors ligne)
- `manifest.json` — Configuration PWA
- `sw.js` — Service Worker (cache hors ligne)
- `icon-192.png` — Icône Android
- `icon-512.png` — Icône haute résolution
- `icon-180.png` — Icône Apple Touch (iOS)
