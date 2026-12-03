# Customize Keyboard Shortcuts — Édition Améliorée

Gestionnaire avancé et visualiseur interactif de raccourcis clavier pour Anki, avec clavier virtuel, détection de votre disposition (AZERTY/QWERTY...) et découverte des raccourcis de vos autres extensions.

---

## Démarrage rapide en 30 secondes

1. Installez l'add-on via AnkiWeb avec le code **`353547840`** et redémarrez Anki.
2. Appuyez sur `Ctrl + Alt + S` ou ouvrez `Outils > Customize Keyboard Shortcuts...`.
3. Cliquez sur une touche du clavier virtuel ou double-cliquez sur une action pour la modifier, puis cliquez sur **Appliquer**.

---

## Toutes les fonctionnalités

- **Clavier virtuel interactif** : affiche dynamiquement les touches occupées selon `Ctrl`, `Alt`, `Shift`, avec détection automatique de votre disposition (**AZERTY**, **QWERTY**, **QWERTZ**, **Dvorak**, **Colemak**).
- **Découverte des add-ons tiers** : scanne et centralise les raccourcis des autres extensions installées (suite EDN, Diff Hunk, etc.) avec filtres dédiés (*Raccourcis Anki actifs* / *Raccourcis d'autres extensions*).
- **Capture de touche à la volée** : appuyez simplement sur la combinaison souhaitée.
- **Actions rapides** : boutons *Modifier...*, *Effacer (Désactiver)*, *Réinitialiser* et *Tout restaurer* ; clic droit *Copier la valeur* et *Copier la ligne*.
- **Raccourcis bonus dans l'explorateur** : aperçu (`window_browser preview`) et gestion des filtres sauvegardés (`save current filter`, `remove current filter`).
- **Multilingue** : français, anglais, chinois.

---

## Raccourci clavier

- **`Ctrl + Alt + S`** (Fenêtre principale) : ouvrir le gestionnaire de raccourcis clavier.

---

## Pour les développeurs d'add-ons (`shortcuts.json` & `mw.shortcut_broker`)

- **Option 1 — Manifeste `shortcuts.json`** : placez un fichier `shortcuts.json` à la racine de votre add-on (0 ligne de Python) pour déclarer `id`, `label`, `scope`, `default`, `fallbacks` et `config_key`.
- **Option 2 — Broker dynamique `mw.shortcut_broker`** : utilisez `broker.claim(...)` et `broker.get_occupied()` pour réserver une touche sans collision avec rechargement à chaud. Voir `DEVELOPER_PROTOCOL.md`.

---

## Installation & Compatibilité

- **AnkiWeb** : code **`353547840`** (extension amont originale : `1762336370`).
- **Compatibilité** : Anki 2.1.50+ à 25.x+ (Qt5 & Qt6, Windows / macOS / Linux).
- **Code source** : [github.com/Ficello/Anki-Customize-Keyboard-Shortcuts](https://github.com/Ficello/Anki-Customize-Keyboard-Shortcuts)
