# Aseul

**Un logiciel gratuit pour Windows et macOS qui affiche d'un coup d'œil, dans la barre des tâches ou la barre des menus, votre consommation de Claude, de Codex et d'autres IA.**

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · Français

> Ce document est une traduction. En cas de différence, la [version coréenne](README.ko.md) fait foi.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20macOS%2013%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/aseul?lang=fr)

![Écran d'Aseul](images/aseul-en.png)

## Présentation

Claude et Codex ont une limite sur 5 heures et une limite hebdomadaire, et d'autres IA ont leurs propres limites hebdomadaires ou mensuelles. Il vous est sûrement déjà arrivé d'en atteindre une en plein travail, ou d'ouvrir une page d'utilisation juste pour voir ce qu'il vous restait.

Aseul place une **petite jauge circulaire** dans la barre des tâches, à côté de l'horloge (dans la barre des menus sous macOS). Un cercle par compte : l'anneau extérieur indique l'utilisation hebdomadaire, l'anneau intérieur l'utilisation sur 5 heures. Chaque anneau se remplit dans le sens des aiguilles d'une montre à partir de midi au fil de l'utilisation, et passe du vert au rouge à mesure que la limite approche. Un coup d'œil suffit pour savoir si vous êtes juste.

Cliquez sur la jauge pour ouvrir la fenêtre d'état : utilisation exacte, temps restant avant la prochaine réinitialisation, moment où vous atteindrez la limite au rythme actuel et utilisation des 7 derniers jours. Fermer la fenêtre laisse la jauge dans la barre des tâches, qui continue de se mettre à jour.

## Fonctionnalités

- **Jauge circulaire** — un double anneau par compte (extérieur = semaine, intérieur = 5 heures). Au départ, de gauche à droite : Claude, Codex, Gemini ; vous pouvez changer l'ordre.
- **Cinq paliers de couleur** — chaque anneau est découpé en cinq segments de 20 % : vert, vert-jaune, jaune, orange, rouge. Les segments vides restent visibles en teinte pâle, pour toujours voir la couleur suivante.
- **De nombreuses IA prises en charge** — Claude · Codex · Gemini (Windows) · GitHub Copilot · Grok · Cursor · OpenCode Go · MiniMax Code. Si vous êtes connecté à l'application que vous utilisez, elle apparaît d'elle-même.
- **Connexion directe** — pour Claude et Codex (ChatGPT), connectez-vous dans le navigateur depuis **Compte**, dans les paramètres. L'utilisation s'affiche même sans Claude Code ni Codex installés, et si vous y êtes déjà connecté, Aseul lit simplement cette connexion.
- **Plusieurs comptes** — ajoutez d'autres comptes Claude et Codex et voyez-les tous ensemble. Chaque compte a son cercle sur la jauge et sa section dans la fenêtre d'état.
- **Mise à jour automatique** — vérifie régulièrement l'utilisation pour rester à jour, et plus souvent lorsque vous approchez vite d'une limite.
- **Les chiffres au survol** — survolez la jauge pour voir une ligne par compte, par exemple `Claude : 5% / 50%` (5 heures / semaine).
- **Fenêtre d'état en forme d'horloge** — l'arc coloré indique ce que vous avez consommé, l'aiguille blanche le temps écoulé. Si la couleur devance l'aiguille, vous consommez plus vite que le temps ne passe.
- **Prévision de la limite** — indique quand vous atteindrez la limite au rythme actuel, par exemple **Dans les temps** ou **À ce rythme, limite dans env. 48 min**.
- **Historique sur 7 jours** — un graphique toujours visible dans la fenêtre d'état, avec une barre par jour indiquant l'utilisation hebdomadaire et la part consommée ce jour-là.
- **Suit le thème de la barre des tâches** — sur une barre des tâches claire, la jauge repose sur un panneau LED noir ; sur une barre sombre, seuls les anneaux s'affichent. Le changement de thème s'applique immédiatement. Vous pouvez aussi choisir la couleur de fond ou arrondir les coins (Windows).
- **Une jauge sur chaque écran** — la jauge apparaît aussi dans la barre des tâches du second écran, et la fenêtre d'état s'ouvre sur l'écran où vous cliquez (Windows).
- **Uniquement les services utilisés** — seuls les services connectés ont un cercle. Si vous n'utilisez que Codex, vous ne voyez que le cercle de Codex. Vous pouvez aussi masquer un compte que vous ne voulez pas voir, ou faire glisser les services pour changer l'ordre.
- **Neuf thèmes** — Système · Clair · Sombre · Lavande · Menthe · Sépia · Rose · Minuit · Forêt.
- **Lancer au démarrage** — s'active ou se désactive dans les paramètres. Le programme d'installation l'active.
- **22 langues** — suit la langue du système, et vous pouvez en changer aussitôt dans les paramètres.

## Téléchargement / Installation

| Type | Lien |
|---|---|
| Programme d'installation Windows | [Télécharger](https://down.kilho.net/aseul?lang=fr) |
| Portable Windows (ZIP) | [Télécharger](https://down.kilho.net/aseul?lang=fr&nosetup) |
| macOS (dmg) | [Télécharger](https://down.kilho.net/aseul?lang=fr&mac) |

Le programme d'installation lance Aseul dès la fin de l'installation et active Lancer au démarrage. Pour la version portable, décompressez le ZIP et exécutez `Aseul.exe`. Sous macOS, ouvrez le dmg et faites glisser Aseul dans le dossier Applications. Les écrans et menus de ce document sont ceux de la version Windows.

## Utilisation

### Premiers pas

1. Lancez Aseul. Au bout d'un instant, une **jauge circulaire** apparaît dans la barre des tâches, juste à gauche de la zone de notification (dans la barre des menus sous macOS).
2. Si vous êtes déjà connecté à une application prise en charge, comme **Claude Code**, **Codex** ou **Antigravity** (Gemini), l'utilisation s'affiche aussitôt. Sinon, la fenêtre d'état s'ouvre : cliquez sur le bouton des paramètres dans la barre de titre, allez dans **Compte** → **Ajouter**, choisissez **Se connecter à Claude** ou **Se connecter à Codex**, puis terminez dans le navigateur.
3. Regardez la jauge. L'anneau extérieur indique l'utilisation hebdomadaire, l'anneau intérieur celle sur 5 heures. Plus l'anneau est plein et proche du rouge, moins il vous en reste.
4. Pour les chiffres exacts, **survolez** la jauge ou **cliquez** dessus pour ouvrir la fenêtre d'état.
5. Fermez la fenêtre d'état avec son bouton de fermeture ou **Échap**. La jauge reste et continue de se mettre à jour.

### Éléments de l'écran

**Jauge de la barre des tâches**

| Élément | Signification |
|---|---|
| Cercles (de gauche à droite) | Un par compte (services connectés uniquement ; l'ordre se change dans la fenêtre d'état). Un cercle vide s'il n'y a rien à afficher |
| Anneau extérieur | Utilisation hebdomadaire (mensuelle pour les services à limite mensuelle, comme Copilot) |
| Anneau intérieur | Utilisation sur 5 heures (uniquement pour les services avec une limite sur 5 heures) |
| Couleur de l'anneau | 0–20 % vert, 20–40 % vert-jaune, 40–60 % jaune, 60–80 % orange, 80–100 % rouge |
| Survol | `% sur 5 heures / % hebdomadaire` par compte |
| Clic | Ouvre la fenêtre d'état |
| Clic droit | Menu (tableau ci-dessous) |

**Menu du clic droit**

| Menu | Action |
|---|---|
| **Aseul** | Ouvre la fenêtre d'état — comme un clic sur la jauge |
| **Paramètres** | Ouvre la fenêtre des paramètres |
| **Créé par Kilho Oh** | Ouvre le site web |
| **Quitter** | Quitte Aseul |

**Fenêtre d'état**

| Élément | Signification |
|---|---|
| Bouton des paramètres (barre de titre) | Ouvre les paramètres |
| Nom du service | Icône et nom, suivis de l'adresse e-mail du compte connecté |
| **Dans les temps** · **À ce rythme, limite dans env. …** · **Limite atteinte** | Prévision selon votre rythme jusqu'ici, pour la plus urgente des limites sur 5 heures et hebdomadaire |
| Cadrans **5 h** · **Semaine** | Le chiffre au centre est l'utilisation. L'arc coloré indique ce que vous avez consommé, l'aiguille blanche le temps écoulé depuis la réinitialisation. Les services à limite mensuelle affichent **Mois** |
| **Réinit. dans …** | Temps restant avant que cette limite revienne à 0 |
| Graphique sur 7 jours | Une barre par jour, aujourd'hui tout à droite |
| **⠿** | Apparaît à gauche au survol d'un service. Faites-le glisser pour changer l'ordre |

**Paramètres**

| Onglet | Ce que vous pouvez faire |
|---|---|
| **Général** | Thème, langue, fond et coins de la jauge (Windows), lancer au démarrage |
| **Compte** | Ajouter, supprimer et connecter des comptes ; les afficher ou les masquer avec les cases |
| **À propos** | Version, site web, licences |

### Astuces selon les situations

**Vérifier ce qu'il reste avant une longue tâche**
Survolez la jauge pour voir aussitôt l'utilisation sur 5 heures / hebdomadaire, par exemple `Claude : 35% / 72%`. Si l'utilisation hebdomadaire approche du segment rouge, vous pouvez repousser les gros travaux après la réinitialisation.

**Savoir quand une limite se réinitialise**
Cliquez sur la jauge pour ouvrir la fenêtre d'état. Sous les cadrans 5 h et Semaine s'affiche le temps restant, par exemple **Réinit. dans 2 j 21 h**.

**Savoir si vous tiendrez jusqu'à la réinitialisation**
Regardez l'extrémité droite de la ligne du nom dans la fenêtre d'état. **Dans les temps** signifie qu'au rythme actuel vous tiendrez jusqu'à la réinitialisation ; une mention comme **5 h: À ce rythme, limite dans env. 48 min** signifie que vous atteindrez la limite vers ce moment-là. Il suffit aussi de voir si la couleur du cadran a dépassé l'aiguille.

**Voir les jours où vous avez le plus consommé cette semaine**
Chaque service de la fenêtre d'état a, à droite, un graphique des 7 derniers jours. Il y a une barre par jour, aujourd'hui tout à droite. La hauteur de la barre correspond à l'utilisation hebdomadaire de ce jour ; la partie supérieure plus foncée, à la hausse de ce jour-là. Survolez une barre pour voir la date, l'utilisation hebdomadaire et la hausse du jour, par exemple `10/15(jeu.) · 56% (+12%)`.

**Voir aussi Copilot, Grok ou Cursor**
Rien à faire dans Aseul. Si vous êtes connecté à l'application sur ce PC, elle apparaît d'elle-même à la vérification suivante. Il en va de même pour OpenCode Go et MiniMax Code ; pour GitHub Copilot, connectez-vous à GitHub CLI (`gh`). Pour les services à limite mensuelle, l'anneau extérieur et le second cadran affichent l'utilisation mensuelle.

**Voir aussi l'utilisation de Gemini (Windows)**
Il suffit de vous connecter à Antigravity avec votre compte Google. À la vérification suivante, un cercle Gemini s'ajoute à la jauge et une section Gemini à la fenêtre d'état. Si votre compte n'a pas de limite sur 5 heures, seul l'anneau extérieur (hebdomadaire) est dessiné et l'infobulle affiche `-` à la place des 5 heures, par exemple `Gemini : - / 5%`.

**N'utiliser que l'application ou le site de Claude, ou ChatGPT**
Inutile d'installer Claude Code ou Codex. Clic droit sur la jauge → **Paramètres** → **Compte** → **Ajouter**, puis choisissez **Se connecter à Claude** ou **Se connecter à Codex** ; le navigateur s'ouvre. Une fois connecté, votre utilisation s'affiche.

**Utiliser ensemble un compte professionnel et un compte personnel**
Dans les paramètres, allez dans **Compte** → **Ajouter** et connectez-vous encore une fois avec un autre compte Claude ou Codex. Chaque compte a son cercle sur la jauge et sa section dans la fenêtre d'état. L'infobulle ajoute l'adresse e-mail, par exemple `Claude (kim@example.com) : 35% / 72%`, pour les distinguer.

**N'utiliser qu'un seul service**
Rien à régler. Seuls les services connectés ont un cercle sur la jauge et une section dans la fenêtre d'état.

**Masquer un compte que vous ne voulez pas voir**
Dans **Compte**, dans les paramètres, décochez la case de ce compte. Il disparaît de la jauge, de l'infobulle et de la fenêtre d'état. La connexion est conservée : recochez la case et il revient aussitôt.

**Placer en premier le service que vous consultez le plus**
Dans la fenêtre d'état, survolez un service, saisissez **⠿** à gauche et faites-le glisser vers le haut ou le bas. Les cercles de la jauge et l'infobulle suivent le même ordre, conservé au prochain lancement.

**Vérifier à quel compte correspond l'utilisation**
Dans la fenêtre d'état, l'adresse e-mail du compte connecté s'affiche à côté du nom du service. Dans **Compte**, dans les paramètres, un tableau réunit l'adresse e-mail et l'état de connexion de tous les comptes.

**Utiliser une barre des tâches claire**
Un panneau LED noir se place derrière la jauge pour que les couleurs des anneaux restent nettes. Passez en sombre et le panneau disparaît, ne laissant que les anneaux. Le changement de thème s'applique immédiatement.

**Accorder la jauge à la couleur de la barre des tâches (Windows)**
Dans **Général**, dans les paramètres, choisissez **Choisir une couleur...** sous **Fond de la jauge** et prenez la couleur voulue. Avec **Aucun**, seuls les anneaux s'affichent. Activez **Coins arrondis de la jauge** pour arrondir les coins du fond.

**Changer les couleurs de la fenêtre d'état**
Choisissez sous **Thème**, dans l'onglet **Général** des paramètres. La fenêtre d'état et celle des paramètres changent aussitôt.

**Utiliser deux écrans (Windows)**
Si le second écran a une barre des tâches, la jauge y apparaît aussi. Cliquez sur la jauge la plus proche et la fenêtre d'état s'ouvre sur cet écran.

**Modifier la taille de la barre des tâches**
Quand la hauteur de la barre des tâches change, par exemple avec de petits boutons ou une barre sur deux lignes, la jauge se redessine aussitôt pour s'adapter. Les cercles ont la taille d'une icône de la zone de notification ; ils restent nets sur les écrans haute résolution.

**Afficher la jauge à chaque démarrage du PC**
Activez **Lancer au démarrage** dans l'onglet **Général** des paramètres. Le programme d'installation l'a déjà activé.

**Après une nouvelle connexion à Claude Code, à Codex ou à Antigravity**
Rien à faire dans Aseul. La vérification suivante récupère les nouvelles valeurs et la jauge reprend. En attendant, la fenêtre d'état affiche en grisé les dernières valeurs reçues.

**Lancer Aseul avant de vous connecter**
La fenêtre d'état s'ouvre avec « Aucune IA connectée. Ajoutez un compte dans les paramètres. » et la jauge affiche un cercle vide. Connectez-vous depuis **Compte**, dans les paramètres, et c'est prêt. Pour le faire plus tard, fermez la fenêtre d'état, puis cliquez sur le cercle vide pour la rouvrir.

**Retrouver la fenêtre d'état**
La fenêtre d'état n'ajoute pas de bouton dans la barre des tâches. Un clic sur la jauge l'ouvre la première fois au centre de l'écran où se trouve la jauge, puis là où vous l'avez laissée, ou la ramène au premier plan si elle est déjà ouverte. Lancer Aseul une seconde fois ouvre aussi la fenêtre d'état au lieu de démarrer une autre copie.

**Utiliser Aseul sous macOS**
Cliquez sur la jauge dans la barre des menus pour ouvrir la fenêtre d'état juste en dessous, et cliquez à l'extérieur pour la fermer. Le clic droit affiche le même menu que sous Windows.

**Quitter complètement Aseul**
Clic droit sur la jauge → **Quitter**. Fermer seulement la fenêtre d'état ne quitte pas le programme ; la jauge reste.

## Configuration

Clic droit sur la jauge → **Paramètres**, ou cliquez sur le bouton des paramètres dans la barre de titre de la fenêtre d'état. Les changements s'appliquent aussitôt.

| Élément | Choix | Valeur initiale |
|---|---|---|
| Thème | Système, Clair, Sombre, Lavande, Menthe, Sépia, Rose, Minuit, Forêt | Sombre |
| Langue | Système, 22 langues | Système |
| Fond de la jauge (Windows) | Automatique (selon le thème de la barre des tâches), Aucun, Choisir une couleur | Automatique |
| Coins arrondis de la jauge (Windows) | Activé, désactivé | Désactivé |
| Lancer au démarrage | Activé, désactivé | Activé avec le programme d'installation, sinon désactivé |
| Comptes | Ajouter, supprimer, afficher ou masquer | Tous les comptes connectés |

L'ordre des comptes se change en les faisant glisser dans la fenêtre d'état. La taille de la jauge s'adapte d'elle-même à celle des icônes de la zone de notification.

## Configuration requise

- Windows 10 · Windows 11 (64 bits)
- macOS 13 ou version ultérieure (Apple Silicon · Intel)
- Être connecté à au moins une des IA prises en charge.
  - Claude : connectez-vous avec votre compte Claude dans Aseul, ou à Claude Code
  - Codex : connectez-vous avec votre compte ChatGPT dans Aseul, ou à Codex avec un compte ChatGPT (la connexion par clé API n'a pas de données d'utilisation, elle n'est donc pas affichée)
  - Gemini (Windows) : Antigravity installé et connecté avec un compte Google
  - GitHub Copilot : connecté à GitHub CLI (`gh`)
  - Grok · Cursor · OpenCode Go · MiniMax Code : connecté à l'application
- Une connexion Internet est nécessaire pour récupérer l'utilisation.
- Aucun runtime supplémentaire n'est nécessaire. Le programme d'installation n'utilise les droits d'administrateur que pendant l'installation.

## Mises à jour

Aseul ne se met **pas** à jour tout seul. Au lancement, il vérifie si une nouvelle version existe et affiche un avis ; en appuyant sur **Oui**, la page de téléchargement s'ouvre et le programme se ferme. Les nouvelles versions sont publiées manuellement après vérification interne et annoncées sur la [page Aseul](https://kilho.net/aseul). Consultez l'[avis sur la politique de mise à jour](https://en.kilho.net/archives/notice/2940).

## Licence

Aseul est un **freeware**. Utilisez-le partout — au bureau, à la maison, dans les administrations, à l'école — gratuitement et sans restriction, et redistribuez-le librement.

## Liens

- Site web : <https://kilho.net/aseul>
- Forum : <https://kilho.top/forum/qna>
- X (Twitter) : <https://www.twitter.com/kilhonet>

© KILHO.NET
