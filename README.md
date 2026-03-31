---
title: BiblioScan
emoji: 📚
colorFrom: green
colorTo: yellow
sdk: static
pinned: false
license: mit
language:
  - fr
  - en
  - es
tags:
  - object-detection
  - visual-question-answering
  - image-to-text
  - computer-vision
  - multimodal
  - gemini
  - google-ai
  - google-gemini
  - react
  - typescript
  - vite
  - tailwindcss
  - books
  - library
  - bookshelf
  - book-search
  - personal-library
  - image-search
  - visual-search
  - photo-search
  - document-retrieval
  - no-server
  - browser-only
  - serverless
  - byok
  - privacy
  - multilingual
  - french
  - english
  - spanish
short_description: Find any book on your shelves using Gemini AI vision
---

# 📚 BiblioScan

[![HF Space](https://img.shields.io/badge/🤗%20Space-BiblioScan-yellow)](https://huggingface.co/spaces/ArtelTaleb/BiblioScan)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Static](https://img.shields.io/badge/SDK-Static-blue)](https://huggingface.co/docs/hub/spaces-sdks-static)

---

## 🇫🇷 Français

BiblioScan utilise l'IA Gemini Vision de Google pour analyser des photos de vos étagères et localiser précisément n'importe quel livre — par son **titre**, son **auteur** ou sa **couleur**. L'IA pointe l'emplacement exact sur la photo avec un crosshair animé. Zéro serveur, zéro collecte de données : tout reste dans votre navigateur.

### ✨ Fonctionnalités

- 📷 Jusqu'à **6 photos** de votre bibliothèque sous différents angles
- 🔍 Recherche par titre, auteur ou description visuelle
- 🎯 Localisation au pixel près sur la photo (crosshair animé)
- 🧭 Ancrage contextuel : identifie les livres voisins pour confirmer la position
- 🔐 Votre clé API reste dans votre navigateur (jamais envoyée à un serveur tiers)
- 🌐 Interface multilingue (FR / EN / ES)

### 🚀 Utilisation

1. Obtenez une clé API Google Gemini gratuitement sur [Google AI Studio](https://aistudio.google.com/apikey)
2. Importez 1 à 6 photos de vos étagères
3. Tapez le titre ou l'auteur recherché
4. L'IA localise le livre et pointe son emplacement exact

### 🔐 Confidentialité

Votre clé API Gemini n'est jamais transmise à un serveur externe. Tout le traitement — analyse d'image, localisation de livre — se fait directement dans votre navigateur via l'API Google.

---

## 🇬🇧 English

BiblioScan uses Google Gemini Vision AI to scan your bookshelf photos and pinpoint any book by **title**, **author**, or **color**. The AI marks the exact location on your photo with an animated crosshair. No server, no data collection — all processing stays in your browser.

### ✨ Features

- 📷 Upload up to **6 photos** of your shelves from different angles
- 🔍 Search by title, author, or visual description
- 🎯 Pixel-precise book localization with animated crosshair overlay
- 🧭 Contextual anchoring: identifies neighboring books to confirm position
- 🔐 Your API key stays in your browser (never sent to any third-party server)
- 🌐 Multilingual interface (FR / EN / ES)

### 🚀 Usage

1. Get a free Google Gemini API key at [Google AI Studio](https://aistudio.google.com/apikey)
2. Upload 1 to 6 photos of your bookshelves
3. Type the title or author you're looking for
4. The AI locates the book and pinpoints its exact position

### 🔐 Privacy

Your Gemini API key is never sent to any external server. All processing — image analysis, book localization — happens directly in your browser via the Google API.

---

## 🇪🇸 Español

BiblioScan usa la IA de visión Gemini de Google para analizar fotos de tus estanterías y localizar cualquier libro por **título**, **autor** o **color**. La IA señala la ubicación exacta en la foto con una mira animada. Sin servidor, sin recopilación de datos — todo en tu navegador.

### ✨ Funcionalidades

- 📷 Hasta **6 fotos** de tus estanterías desde distintos ángulos
- 🔍 Búsqueda por título, autor o descripción visual
- 🎯 Localización al píxel exacto con mira animada superpuesta
- 🧭 Anclaje contextual: identifica libros vecinos para confirmar la posición
- 🔐 Tu clave API permanece en tu navegador (nunca se envía a servidores externos)
- 🌐 Interfaz multilingüe (FR / EN / ES)

### 🚀 Uso

1. Obtén una clave API de Google Gemini gratis en [Google AI Studio](https://aistudio.google.com/apikey)
2. Importa 1 a 6 fotos de tus estanterías
3. Escribe el título o el autor que buscas
4. La IA localiza el libro y señala su ubicación exacta

### 🔐 Privacidad

Tu clave API de Gemini nunca se transmite a ningún servidor externo. Todo el procesamiento — análisis de imagen, localización de libros — ocurre directamente en tu navegador a través de la API de Google.

---

## 🛠️ Stack

| Technologie | Usage |
|---|---|
| React 19 + TypeScript | UI & logique |
| Vite + TailwindCSS v4 | Build & styles |
| Google Gemini API (`gemini-3-flash-preview`) | Vision AI + Google Search |
| Framer Motion | Animations crosshair |

---

## 🔗 Related Spaces

- [🎨 Canva3D](https://huggingface.co/spaces/ArtelTaleb/canva3d) — Visualiseur 3D interactif de Gaussian Splats
