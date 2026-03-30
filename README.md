---
title: BiblioScan
emoji: 📚
colorFrom: green
colorTo: yellow
sdk: static
pinned: false
short_description: Localisez un livre dans vos étagères avec Gemini AI
---

# 📚 BiblioScan 3D

**Retrouvez n'importe quel livre dans votre bibliothèque — en photo.**

BiblioScan utilise l'IA Gemini de Google pour analyser des photos de vos étagères et localiser précisément un livre par son titre, son auteur ou sa couleur. Il pointe l'emplacement exact sur l'image avec des coordonnées chirurgicales.

## Fonctionnalités

- 📷 Jusqu'à 6 photos de votre bibliothèque sous différents angles
- 🔍 Recherche par titre, auteur ou description visuelle
- 🎯 Localisation au pixel près sur la photo (crosshair animé)
- 🧭 Ancrage contextuel : identifie les livres voisins pour confirmer la position
- 🔐 Votre clé API reste dans votre navigateur (jamais envoyée ailleurs)

## Utilisation

1. Entrez votre clé API Google Gemini ([obtenir une clé](https://aistudio.google.com/apikey))
2. Importez 1 à 6 photos de vos étagères
3. Tapez le titre ou l'auteur recherché
4. L'IA localise le livre et pointe son emplacement exact

## Stack

- React 19 + TypeScript
- Vite + TailwindCSS v4
- Google Gemini API (`gemini-3-flash-preview`) avec Google Search
- Framer Motion

---

*Clé API requise — gratuite sur [Google AI Studio](https://aistudio.google.com/apikey)*
