+++
date = "2026-11-22T10:00:00+01:00"
draft = false
title = "Hoppy"
slug = "hoppy"
subtitle = "Application qui ouvre l’IA d’un raccourci, là où l’on écrit, et tape la réponse dans le champ"
description = "Application de bureau qui ouvre une petite fenêtre d’IA d’un raccourci ou d’un clic de souris, là où l’on écrit, et tape la réponse directement dans l’application. Open source. (Rust, Tauri.)"
tags = [
  "Rust",
  "Tauri",
  "JavaScript",
  "Claude",
  "IA",
  "Application de bureau",
  "Open source"
]
category = "projects"
sector = "appsweb-personnel"
featured = false
featuredInCV = false
fmContentType = "project-content-type"
status = "En cours"
image = "/images/projects/hoppy/couverture.webp"
logo = "/images/projects/hoppy/logo.svg"
programming_languages = [ "lang_rust", "lang_javascript", "lang_html", "lang_css" ]
frameworks_engines = [ "fw_tauri" ]
specialties = [ ]
soft_skills = [ ]
tools = [ "tool_claude", "tool_github_actions", "tool_github", "tool_visual_studio_code" ]

[[actions]]
type = "download"
label = "Télécharger"
url = "https://github.com/clixmods/hoppy/releases/latest"
primary = true
fieldGroup = "actions_group"

[[actions]]
type = "github"
label = "Code source"
url = "https://github.com/clixmods/hoppy"
primary = false
fieldGroup = "actions_group"

[[contributors]]
person = "clement-garcia"
roles = [ "Développeur", "Designer" ]
fieldGroup = "contributors_group"
+++

# Hoppy

**Hoppy** fait apparaître l’IA n’importe où sur l’ordinateur. On appuie sur un raccourci clavier ou sur un bouton latéral de la souris, une petite fenêtre s’ouvre juste au-dessus de la ligne où l’on écrit, on tape sa demande, et la réponse est écrite directement dans le champ où l’on était : une messagerie, un e-mail, un formulaire, un éditeur de code. Plus besoin de passer par un onglet de navigateur et de copier-coller.

Exemple : un profil « Traduire en anglais » sur le bouton latéral de la souris. On écrit son message dans n’importe quelle langue, on appuie sur le bouton, puis sur Entrée, et le texte arrive en anglais dans le champ. Si du texte est sélectionné, il est envoyé avec la demande et remplacé par la réponse.

C’est un projet personnel, **open source** (licence MIT), commencé en novembre 2026 et encore jeune (version 0.4). Il fonctionne sur Windows, macOS et Linux, avec quelques limites hors de Windows.

## Ce que fait l’application

- **Un raccourci par profil.** Chaque profil regroupe des instructions, des fichiers de référence et un modèle d’IA, et s’ouvre avec sa propre combinaison de touches, une touche isolée (F13, Pause…) ou un bouton de souris.
- **S’ouvre là où l’on écrit**, juste au-dessus du curseur de texte, et rend la main à l’application d’origine une fois la réponse insérée.
- **Écrit la réponse à votre place**, en collant le texte puis en restaurant le presse-papiers, ou en simulant la frappe au clavier.
- **Comprend ce qui est à l’écran** si on l’active : une capture est envoyée avec la question, pour demander par exemple « que veut dire cette erreur ? ».
- **Dictée vocale** : un bouton micro transcrit ce que l’on dit directement dans la fenêtre (Windows).
- **Mode discussion** avec un historique par profil, quand on préfère lire la réponse dans la fenêtre plutôt que l’insérer.
- **Se met à jour seule** depuis GitHub, avec des mises à jour signées qui ne s’installent que sur demande.
- **Respecte vos données** : aucune télémétrie, le texte ne part que vers l’IA choisie, la clé d’accès est rangée dans le trousseau du système.

## Les défis techniques

**Savoir où l’on écrivait.** Pour ouvrir la fenêtre au bon endroit puis y renvoyer la réponse, Hoppy mémorise l’application active et la position du curseur de texte au moment du raccourci, puis lui rend le focus avant d’insérer le texte. Sur Windows, la position du curseur est lue via l’API Win32, ou via l’accessibilité (MSAA) pour les navigateurs et les applications Electron qui ne l’exposent pas autrement ; sur macOS et Linux, la fenêtre s’ouvre près de la souris.

**Utiliser un bouton de souris comme raccourci.** Les systèmes ne savent associer des raccourcis globaux qu’au clavier. Sur Windows, Hoppy installe un hook bas niveau sur la souris pour intercepter les boutons latéraux et réserver ce clic à l’application.

**Deux moteurs d’IA.** Hoppy peut passer par **Claude Code**, avec un abonnement Claude existant et sans clé, ou par l’**API Anthropic**, plus rapide, avec une clé stockée dans le trousseau du système. La couche moteur est isolée pour accueillir d’autres fournisseurs par la suite.

**Léger et multiplateforme.** L’application est écrite en **Rust** avec **Tauri** : l’interface (HTML, CSS et JavaScript, sans framework) s’affiche dans le moteur web du système au lieu d’embarquer un navigateur complet, ce qui garde un poids et une mémoire très faibles. Les installeurs Windows, macOS et Linux sont construits et publiés automatiquement par **GitHub Actions**.

**Développé avec l’IA.** Comme MC Skin Creator, Hoppy est développé avec l’assistance de Claude Code, et sert lui-même d’outil au quotidien pour écrire, traduire et coder plus vite.
