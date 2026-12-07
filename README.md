# 🃏 Manabase

**Vos terrains font-ils vraiment marcher votre deck ?** Collez votre liste Magic: The Gathering : Manabase joue des milliers de mains et vous dit, sort par sort, vos chances de le lancer à temps. Puis il vous dit quel terrain changer, ajouter ou retirer, et peut même construire toute la manabase à votre place. Gratuit, en français et en anglais, sur le web et sur Android.

*Do your lands really make your deck work? Paste your Magic: The Gathering list: Manabase plays thousands of hands and tells you, spell by spell, your odds of casting it on time. Then it tells you which land to swap, add or cut, and can even build the whole mana base for you. Free, in French and English, on the web and on Android.*

**▶ [Ouvrir la page / Open the page](https://youdontknowmu.github.io/munabase/)** · **📱 [Application Android (APK)](https://github.com/youdontknowmu/munabase/raw/main/Manabase.apk)** · **📜 [Historique / Changelog](CHANGELOG.md)**

---

## ✨ Nouveautés de la version 4.36 / What's new

Scanner ses cartes : bouton 📷 « Scanner mes cartes » dans l'étape ①. On cadre toute la carte, posée à plat (de travers, à l'envers ou dans un card slinger, c'est accepté). Repérage du contour (`scFindCard`, code maison) : image réduite à 320 px, contours (Sobel), droites (Hough, vote seulement près de la direction du contour), paires de droites presque parallèles (≤ 11°), quadrilatère de forme carte (rapport 0,6-0,84, ≥ 6 % de l'image) dont chaque côté a un contour ET le bord noir juste à l'intérieur ; le plus grand et le plus central gagne. La carte est redressée (`scHomog`, `scWarp`), la ligne du nom lue à sa place (bande serrée et bande large), à l'endroit puis à l'envers si besoin. Lecture lancée dès que la carte ne bouge plus entre deux images. Contour dessiné sur la vidéo, flash vert + son (case « 🔊 Son », `mb.scSound`) + petite vibration quand une carte est reconnue. Lecture sur l'appareil (tesseract.js 7, données anglais + français `4.0.0_best_int`), rapprochement avec le nom le plus proche, anglais ou français (sans accents ni espaces, trigrammes puis distance d'édition). Carte affichée quand la lecture est sûre (≥ 0,93) ou quand la même carte sort deux fois. Boutons 1 · 2 · 3 · 4 (un toucher ajoute et passe à la suivante) et « Autre… » ; si la caméra reconnaît une autre carte pendant qu'une carte est affichée, celle-ci est ajoutée en 1 exemplaire, et « Terminer » compte aussi la dernière (scan rapide d'un deck Commander) ; « Ce n'est pas elle », 2 autres propositions, nom à taper (français ou anglais), photo si pas de caméra. Noms français : fichier de traduction de Forge (`ocr_src/cardnames-fr-FR.txt`, 29 881 noms). Fichiers de lecture dans `ocr/` (`ocr_pack.py`) : intégrés à l'APK (servis à `https://appassets.androidplatform.net/ocr/` par `shouldInterceptRequest`, autorisation caméra par `onPermissionRequest`, permission VIBRATE, bouton Retour qui ferme les fenêtres de la page), publiés dans le dépôt GitHub pour la page web (environ 5 Mo téléchargés au premier scan, puis gardés). Essai sur 11 vraies photos (foils, français, carte de travers, card slinger, cartes voisines) : 11 reconnues, en vidéo simulée comme en photo. Une première version qui demandait de viser la ligne du nom a été jugée trop peu pratique et remplacée avant publication. Calculs inchangés : résultats identiques à la 4.35 sur les 4 decks de test.

---

## 🚀 Guide rapide

L'appli vous guide en quatre étapes, avec un bouton « Étape suivante » en bas de chaque écran : **① Mon deck · ② Diagnostic · ③ Budget · ④ Améliorer**.

1. **Collez votre liste** (une carte par ligne, comme « 4 Lightning Bolt ») et cliquez sur **Analyser mon deck**. Depuis Moxfield : More → Export, un bouton Copy, puis **📋 Coller ma liste** sur la page. Un fichier .txt exporté s'ouvre aussi directement.
2. **Lisez le pourcentage de chaque sort** : sa chance d'être lancé au tour égal à son coût. Vert, ça va ; orange ou rouge, la carte souffre.
3. **Choisissez votre budget** (étape ③) : Économique, Intermédiaire ou No-Limit. Il décide quels terrains peuvent vous être proposés.
4. **Suivez les suggestions** (étape ④) : quel terrain ajouter ou échanger, avec le gain en points. Touchez un sort pour voir ce qui l'aide, lui.
5. **Le plus simple : « Optimiser la manabase »** (étape ④). Marquez d'une ★ les 2 ou 3 sorts qui comptent le plus, puis lancez l'optimisation. Le 🔒 (dans « Terrains détectés dans votre liste ») garde un terrain que vous ne voulez pas retirer.

## 🚀 Quick guide

The app guides you in four steps, with a "Next step" button at the bottom of each screen: **① My deck · ② Diagnosis · ③ Budget · ④ Improve**.

1. **Paste your list** (one card per line, like "4 Lightning Bolt") and click **Analyse my deck**. From Moxfield: More → Export, a Copy button, then **📋 Paste my list** on the page. An exported .txt file can be opened directly too.
2. **Read each spell's percentage**: its chance of being cast on the turn equal to its cost. Green is fine; orange or red means the card struggles.
3. **Choose your budget** (step ③): Budget, Mid-range or No-Limit. It decides which lands can be suggested to you.
4. **Follow the suggestions** (step ④): which land to add or swap, with the gain in points. Tap a spell to see what helps that card.
5. **Easiest: "Optimise the mana base"** (step ④). Mark the 2 or 3 spells that matter most with a ★, then run it. The 🔒 (in "Lands found in your list") keeps a land you don't want cut.

---

## 🔎 Ce que Manabase sait faire

### Comprendre son deck, même sans rien changer
- **Détection automatique du format** : deck de 60 cartes, ou Commander dès 99 cartes (commandant compris). En Commander, un tableau dédié donne pour chaque sort ses chances d'être lancé à temps et son retard moyen, avec ou sans vos rocks et dorks (repérés tout seuls).
- **Accélération en option en 60 cartes** : cochez « Compter l'accélération » pour voir, à côté du pourcentage habituel, vos chances avec vos dorks, rocks, Utopia Sprawl, Mox, Lotus Petal et sorts qui vont chercher un terrain. Le « ? » explique ce qui est compté. Les suggestions, elles, restent 100 % terrains.
- **Des « ? » pour comprendre** : à côté de l'accélération, des suggestions de terrains, des terrains en trop et de l'optimiseur, un bouton ouvre une explication courte sans quitter la page.
- **Un pourcentage par sort**, coloré du vert au violet, plus le nombre de land drops réussis, les sources par couleur et une note pour chaque terrain.
- **Mêmes mains d'une analyse à l'autre** : quand vous changez un terrain, l'écart affiché à côté de chaque pourcentage vient de votre changement, pas du hasard.

### Carte par carte
- **Touchez un sort** : quel terrain l'aiderait le plus, et quoi retirer pour lui faire de la place.
- **L'effet sur tout le deck** est affiché à chaque fois : vous voyez si le changement aide cette carte au détriment des autres, ou s'il améliore le deck tout court.
- **Des signaux discrets** sur les cartes qui souffrent : la couleur qui leur manque, ou un « + » quand c'est le nombre de terrains qui coince.

### Améliorer la manabase
- **Suggestions en quatre points** : les couleurs qui manquent, le terrain à échanger, les cartes limitées par le nombre de terrains et, quand toutes vos cartes sont confortables, les **terrains en trop** (combien de terrains pourraient devenir des sorts, et jusqu'à quel coût).
- **Un terrain de plus, deux façons** : à la place d'un sort que vous choisissez dans un menu, ou en **61ᵉ carte**. Un terrain en plus dilue un tout petit peu vos sorts mais les rend tous plus jouables, et Manabase chiffre les deux options côte à côte.
- **Fetchlands calculées automatiquement** : leurs couleurs dépendent des terrains qu'elles peuvent vraiment aller chercher dans votre liste, et de leur entrée en jeu dégagée ou engagée. Une cible déjà piochée ou déjà cherchée par une autre fetch n'est plus disponible.
- **Terrains conditionnels pris en compte** : fastlands, slowlands, checklands, Verges, battle lands, pathways…, évalués main par main.

### L'optimiseur (decks de 60 cartes)
- **Il enchaîne les échanges de terrains tout seul** tant que le deck s'améliore, sans sacrifier les cartes déjà très jouables.
- **★ cartes urgentes** (elles comptent triple, avec une cible réglable) et **🔒 terrains à garder**.
- **« Créer une nouvelle manabase optimisée »** : collez seulement vos sorts, par exemple 37 cartes, et Manabase complète jusqu'à 60 avec des basiques et vos familles de terrains, puis optimise. Le nombre de terrains se règle.
- **Liste incomplète ?** Si votre deck de 60 n'a que 54 cartes, « Lancer l'optimisation » ajoute d'abord les terrains qui manquent (vos familles cochées, puis des basiques), puis optimise sur 60 cartes.
- **« Appliquer à la liste »** réécrit votre liste avec le résultat.

#### Comment il fait ses choix

L'idée de fond est simple : tous les points de jouabilité ne se valent pas. Passer de 97 % à 95 % sur une carte, ça ne se voit presque pas en partie. Passer de 78 % à 80 %, en revanche, ça change vraiment la vie de la carte. L'optimiseur raisonne donc en « coût » : chaque point qui manque à une carte pour atteindre 100 % coûte plus ou moins cher selon la zone où il se trouve.

| Jouabilité de la carte | Coût d'un point manquant |
|---|---|
| 95 à 100 % | 0,1 |
| 90 à 95 % | 0,3 |
| 85 à 90 % | 1 |
| 80 à 85 % | 2 |
| 76 à 80 % | 2,5 |
| sous 76 % | 4 |

Concrètement, un échange qui fait perdre 2 points à une carte à 97 % (coût 0,2) mais en fait gagner 2 à une carte à 78 % (gain 5) est très rentable, et l'optimiseur l'accepte volontiers. Il peut donc baisser un peu les cartes déjà très confortables pour remonter celles qui sont à la traîne, exactement comme on le ferait à la main.

- **Le coût du deck** est la somme des coûts de chaque exemplaire : une carte jouée en 4 exemplaires pèse 4 fois plus lourd.
- **Les cartes ★ comptent triple** : l'optimiseur se bat trois fois plus pour elles.
- **Pas d'échange pour rien** : il ne garde un échange que s'il fait baisser le coût du deck d'au moins 0,2 %.
- **Une cible pour les ★** : si une carte ★ reste sous la cible (80 % par défaut, réglable), il vous propose d'essayer un terrain de plus à la place d'un sort que vous choisissez.
- **Les terrains 🔒 ne sont jamais retirés**, et tous les calculs se font sur les mêmes mains que l'analyse affichée.

### Budget et familles de terrains
- **Trois préréglages** : Économique (max 3 €), Intermédiaire (moyenne 5 €), No-Limit, choisis à l'étape ③ Budget, avec les familles repliées juste en dessous. Jusqu'à 9 familles cochées, toutes testées, rangées en quatre blocs : dégagées, engagées, fetchs, triomes. Le bouton 📌 « Imposer » fait jouer de 1 à 4 terrains engagés pour leur effet (surveil, scry…), jusqu'à 12 artefacts-terrains. Bloc « 5 couleurs » (Mana Confluence, Gemstone Mine…) à cocher soi-même, Command Tower en Commander.
- **Familles cochables et classables** (shocklands, fastlands, fetchlands, triomes…) : Manabase ne propose que ce que vous acceptez de jouer, et votre famille préférée passe devant en cas de quasi-égalité.
- **Alerte checklands** : ⚠ quand un checkland, un snarl ou une battle land de votre liste a trop peu de terrains pour arriver dégagé, avec le conseil de cocher une famille à types de base, comme les nouvelles « Bilands typées » (Irrigated Farmland, Sunlit Marsh…), peu chères.
- **Plus de 20 familles**, des painlands aux duals originales, en passant par les filter lands (calculées pour de vrai : incolore seules, deux couleurs avec un terrain de leur couleur), les Battlebond et les Turbulent lands du Commander.

### Base de cartes
- **Environ 34 500 cartes** intégrées. Une carte inconnue est cherchée sur Scryfall automatiquement.
- **Mise à jour en un clic** depuis Scryfall : les nouveaux terrains sont lus directement depuis leur texte, et leur entrée en jeu est reconnue s'ils reprennent une tournure connue (engagé, fastland, checkland…). Les familles proposées dans l'onglet budget, elles, s'enrichissent avec les mises à jour de l'appli.

### Et aussi
- **Module Domaine** pour les decks qui en jouent : chances d'avoir 4 ou 5 types de base, et meilleurs échanges pour avoir les 5 types aux tours 2 et 3 **sans sacrifier vos sorts ni vos cartes ★**.
- **Français et anglais**, choisis selon votre appareil.
- **Calcul sur votre appareil** : pas de compte, pas d'inscription.
- **Scanner ses cartes** 📷 : posez la carte, cadrez-la en entier : la caméra la repère et lit son nom (français ou anglais), vous choisissez le nombre d'exemplaires, et la liste se remplit toute seule.
- **Mes decks** : enregistrez vos decks avec leurs réglages (★, 🔒, budget…), rechargez-les en un clic, exportez-les en fichier pour changer d'appareil, et **partagez-les** par un lien ou un code.
- **Dans l'APK**, import direct d'un deck Moxfield par son lien.

<details>
<summary><b>🔎 What Manabase can do (English)</b></summary>

### Understand your deck, even without changing anything
- **Automatic format detection**: 60-card deck, or Commander from 99 cards (commander included). In Commander, a dedicated table gives each spell's odds of being cast on time and its average delay, with or without your rocks and dorks (found automatically).
- **Optional ramp in 60-card decks**: check "Count ramp" to see, next to the usual percentage, your odds with your dorks, rocks, Utopia Sprawl, moxen, Lotus Petal and spells that fetch a land. The "?" explains what is counted. Suggestions stay 100% lands.
- **"?" buttons to understand**: next to ramp, land suggestions, too many lands and the optimiser, a button opens a short explanation without leaving the page.
- **A percentage per spell**, coloured from green to purple, plus land drops made, sources per colour and a rating for each land.
- **Same hands from one analysis to the next**: when you change a land, the difference shown next to each percentage comes from your change, not from luck.

### Card by card
- **Tap a spell**: which land would help it most, and what to cut to make room.
- **The effect on the whole deck** is always shown: you see whether a change helps that card at the others' expense, or improves the deck overall.
- **Light signals** on cards that struggle: the colour they lack, or a "+" when the land count is the problem.

### Improve the mana base
- **Suggestions in four points**: missing colours, the land to swap, cards held back by the land count and, when all your cards are comfortable, **too many lands** (how many lands could become spells, and up to which mana value).
- **One more land, two ways**: instead of a spell you pick from a menu, or as a **61st card**. An extra land dilutes your spells a tiny bit but makes them all more castable, and Manabase puts numbers on both options side by side.
- **Fetchlands computed automatically**: their colours depend on the lands they can actually fetch in your list, and on whether those enter tapped or untapped. A target already drawn or already fetched by another fetch is no longer available.
- **Conditional lands handled**: fastlands, slowlands, checklands, Verges, battle lands, pathways…, checked hand by hand.

### The optimiser (60-card decks)
- **Chains land swaps on its own** as long as the deck improves, without sacrificing cards that are already very castable.
- **★ key cards** (they count triple, with an adjustable target) and **🔒 lands to keep**.
- **"Create a new optimised mana base"**: paste only your spells, say 37 cards, and Manabase fills up to 60 with basics and your land families, then optimises. The land count is adjustable.
- **Incomplete list?** If your 60-card deck only has 54 cards, "Run the optimiser" first adds the missing lands (your checked families, then basics), then optimises on 60 cards.
- **"Apply to the list"** rewrites your list with the result.

#### How it makes its choices

The core idea is simple: not all castability points are worth the same. Going from 97% to 95% on a card barely shows in a game. Going from 78% to 80%, on the other hand, really changes that card's life. So the optimiser thinks in terms of "cost": each point a card is missing to reach 100% costs more or less depending on the zone it falls in.

| Card castability | Cost of one missing point |
|---|---|
| 95 to 100% | 0.1 |
| 90 to 95% | 0.3 |
| 85 to 90% | 1 |
| 80 to 85% | 2 |
| 76 to 80% | 2.5 |
| under 76% | 4 |

In practice, a swap that costs a 97% card 2 points (cost 0.2) but gives a 78% card 2 points (gain 5) is a great deal, and the optimiser happily takes it. So it can lower cards that are already very comfortable a little to lift the ones lagging behind, just as you would by hand.

- **The deck's cost** is the sum over every copy: a card played as a 4-of weighs 4 times as much.
- **★ cards count triple**: the optimiser fights three times harder for them.
- **No swaps for nothing**: it only keeps a swap if it lowers the deck's cost by at least 0.2%.
- **A target for ★ cards**: if a ★ card stays under the target (80% by default, adjustable), it offers to try one more land in place of a spell you pick.
- **🔒 lands are never cut**, and every calculation uses the same hands as the analysis on screen.

### Budget and land families
- **Three presets**: Budget (max €3), Mid-range (about €5 on average), No-Limit, picked in step ③ Budget, with the families folded just below. Up to 9 checked families, all tested, in four blocks: untapped, tapped, fetches, triomes. The 📌 "Impose" button plays 1 to 4 tapped lands for their effect (surveil, scry…), up to 12 artifact lands. A "5 colours" block (Mana Confluence, Gemstone Mine…) to check yourself, Command Tower in Commander.
- **Checkland warning**: ⚠ when a checkland, snarl or battle land in your list has too few lands to enter untapped, with a tip to check a family with basic land types, such as the new cheap "Typed duals" (Irrigated Farmland, Sunlit Marsh…).
- **Families you can check and order** (shocklands, fastlands, fetchlands, triomes…): Manabase only suggests what you are willing to play, and your preferred family wins near-ties.
- **Over 20 families**, from painlands to original duals, including filter lands (computed properly: colourless alone, two colours with a land of their colour), and the Battlebond and Turbulent lands of Commander.

### Card database
- **About 34,500 cards** built in. An unknown card is looked up on Scryfall automatically.
- **One-click update** from Scryfall: new lands are read from their text, and how they enter is recognised when they use a known wording (tapped, fastland, checkland…). The families offered in the budget step grow with app updates.

### And also
- **Domain module** for decks that play it: odds of having 4 or 5 basic types, and the best swaps to get all 5 types on turns 2 and 3 **without sacrificing your spells or your ★ cards**.
- **French and English**, chosen from your device.
- **Runs on your device**: no account, no sign-up.
- **Scan your cards** 📷: lay the card down and frame all of it: the camera finds it and reads its name (English or French), you pick the number of copies, and the list fills itself.
- **My decks**: save your decks with their settings (★, 🔒, budget…), reload them in one tap, export them to a file to change device, and **share them** with a link or a code.
- **In the APK**, direct import of a Moxfield deck from its link.

</details>

---

## 📱 Installer l'APK / Install the APK

Téléchargez `Manabase.apk` avec le lien en haut, puis autorisez l'installation depuis votre navigateur ou votre gestionnaire de fichiers. Une nouvelle version s'installe par-dessus l'ancienne sans perdre vos réglages. Depuis la 4.28, l'application vérifie au lancement s'il existe une nouvelle version et propose de la mettre à jour d'un bouton : elle télécharge l'APK puis ouvre l'écran d'installation d'Android (la première fois, Android demande d'autoriser Manabase à installer des applications).

*Download `Manabase.apk` with the link at the top and allow installs from your browser or file manager. A new version installs over the previous one and keeps your settings. Since 4.28, the app checks for a new version at launch and offers a one-tap update: it downloads the APK, then opens Android's installer (the first time, Android asks you to allow Manabase to install apps).*

## ☕ Soutenir / Support

Manabase est gratuit. Si l'outil vous rend service : [PayPal](https://www.paypal.com/paypalme/youdontknowmu/3EUR) · [Ko-fi](https://ko-fi.com/youdontknowmu)

*Manabase is free. If it helps you, you can buy me a coffee with the links above.*
