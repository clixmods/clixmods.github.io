+++
date = "2026-11-28T10:00:00+01:00"
draft = false
title = "Coffee"
slug = "coffee"
subtitle = "Application Windows qui lance tout son environnement de travail en un clic, le temps d’un café"
description = "Tableau de bord Windows où chaque routine de travail lance en un clic ses serveurs, scripts et outils, avec des widgets en direct et une IA qui peut réorganiser le tableau. (Electron.)"
tags = [
  "JavaScript",
  "Electron",
  "Node.js",
  "Claude",
  "IA",
  "Application de bureau",
  "Windows"
]
category = "projects"
sector = "appsweb-personnel"
featured = false
featuredInCV = false
fmContentType = "project-content-type"
status = "En cours"
image = "/images/projects/coffee/tableau-de-bord.webp"
logo = "/images/projects/coffee/icone.webp"
programming_languages = [ "lang_javascript", "lang_html", "lang_css" ]
frameworks_engines = [ "fw_electron", "fw_nodejs" ]
specialties = [ ]
soft_skills = [ ]
tools = [ "tool_claude", "tool_github_actions", "tool_github", "tool_visual_studio_code" ]

[[actions]]
type = "github"
label = "Page des versions"
url = "https://github.com/clixmods/coffee-releases"
primary = true
fieldGroup = "actions_group"

[[contributors]]
person = "clement-garcia"
roles = [ "Développeur", "Designer" ]
fieldGroup = "contributors_group"
+++

# Coffee

**Coffee** part d’une idée simple : le temps que le café soit prêt, tout l’environnement de travail est lancé. C’est un tableau de bord pour Windows où chaque **routine** (un projet, un client, une activité) a son onglet et sa page de boutons : démarrer ses serveurs et ses bots, lancer ses scripts, ouvrir ses outils, suivre des chiffres en direct, et discuter avec une IA qui travaille dans le dossier du projet. On allume le PC, on clique sur **Lancer la routine**, on va se faire un café.

La présentation reprend celle de navigateurs comme Arc ou Zen Browser : les routines sont des onglets verticaux sur la gauche, et ce qu’elles font tourner (terminaux, conversations avec l’IA) apparaît en sous-onglets.

C’est un projet personnel commencé fin novembre 2026, encore en version 0.1. L’application est **gratuite mais pas open source**, et son interface est en français pour l’instant.

{{< figure src="/images/projects/coffee/tableau-de-bord.webp" alt="Le tableau de bord de Coffee" caption="Une routine : ses sections de boutons au centre, les routines en onglets à gauche et la discussion avec l’IA à droite." >}}

## Ce que fait l’application

- **Une routine, un onglet.** Chaque routine a sa couleur, son icône, son dossier de projet, ses notes et ses réglages d’IA.
- **Un tableau que l’on compose soi-même.** Les sections et les cartes se déplacent et se redimensionnent par glisser-déposer sur une grille ; un clic droit ouvre leurs options.
- **Lancer la routine en un clic** : démarre les services, exécute les scripts l’un après l’autre, puis envoie les demandes à l’IA.
- **Plusieurs types d’actions** : un serveur ou un bot à garder allumé (avec interrupteur, terminal en direct et vérification qu’il répond), un script qui se termine, un raccourci vers une application, un site ou un dossier, une demande à l’IA, les pull requests et builds GitHub du projet, une note, ou un widget.
- **Des widgets en direct.** N’importe quel script qui renvoie des chiffres devient une carte qui se met à jour seule et montre l’évolution depuis la veille. Coffee en fournit un qui suit les téléchargements d’un mod sur Modrinth, CurseForge, Nexus Mods et GitHub.
- **Une IA qui modifie le tableau.** Chaque routine a une discussion avec Claude Code dans le dossier du projet ; elle connaît la configuration de Coffee, donc « ajoute un bouton qui lance le serveur de développement » fonctionne directement.
- **Vue partagée** : un terminal ou une conversation se glisse à côté du tableau, à gauche, à droite ou en bas.
- **Thèmes clair et sombre**, teinte de fenêtre propre à chaque routine, démarrage avec Windows et mises à jour automatiques.

## Les défis techniques

**Garder des programmes allumés et savoir s’ils marchent.** Un serveur de développement peut planter, ou avoir été lancé ailleurs. Coffee gère chaque service comme un processus suivi, avec son terminal, et peut vérifier un port ou une adresse pour savoir s’il répond, même s’il n’a pas été démarré par l’application.

**Une configuration que l’IA peut éditer.** Tout le tableau (routines, actions, disposition) tient dans un fichier `coffee.json` lisible, que Coffee recharge à la volée. C’est ce qui permet à Claude Code de modifier le tableau sur simple demande ; les autorisations d’outils de l’IA sont demandées dans la discussion (une fois ou toujours).

**Des widgets sans dépendance.** Un widget est une simple commande qui affiche du JSON. Coffee l’exécute à intervalle régulier, garde un relevé par jour et calcule l’évolution. Un widget en JavaScript tourne avec le Node.js intégré à l’application, sans rien installer.

**Une application de bureau testée.** Coffee est construit avec **Electron** (Node.js côté système, HTML, CSS et JavaScript sans framework pour l’interface, terminaux avec xterm.js). Des tests unitaires couvrent la configuration, les processus, l’IA et les widgets, un test de fumée démarre la vraie application pour vérifier qu’elle s’affiche sans erreur, et l’installeur Windows est construit par **GitHub Actions**.

**Développé avec l’IA.** Comme Hoppy et MC Skin Creator, Coffee est développé avec l’assistance de Claude Code.
