# 🃏 Manabase

**Vos terrains font-ils vraiment marcher votre deck ?** Collez votre liste Magic: The Gathering : Manabase joue des milliers de mains et vous dit, sort par sort, vos chances de le lancer à temps. Puis il vous dit quel terrain changer, ajouter ou retirer, et peut même construire toute la manabase à votre place. Gratuit, en français et en anglais, sur le web et sur Android.

*Do your lands really make your deck work? Paste your Magic: The Gathering list: Manabase plays thousands of hands and tells you, spell by spell, your odds of casting it on time. Then it tells you which land to swap, add or cut, and can even build the whole mana base for you. Free, in French and English, on the web and on Android.*

**▶ [Ouvrir la page / Open the page](https://youdontknowmu.github.io/munabase/)** · **📱 [Application Android (APK)](https://github.com/youdontknowmu/munabase/raw/main/Manabase.apk)** · **📜 [Historique / Changelog](CHANGELOG.md)**

---

## ✨ Nouveautés de la version 4.16 / What's new

8 familles de terrains en plus dans l'onglet budget, décochées partout (duals originales en 7e position du No-Limit) : duals originales, horizon lands, snarls / reveal lands, battlebond, Turbulent lands, manlands, filter lands, bouncelands. Turbulent lands dégagées dès le tour 4 en Commander (avant : toujours engagées). Filter lands calculées pour de vrai (bug : elles comptaient comme des doubles gratuites). Bouncelands comptées prudemment, avec avertissement. Candidats battlebond correctement dégagés en Commander. En Commander, familles pouvant arriver dégagées et triomes testées d'office, familles toujours engagées seulement si cochées. Base Forge du 03/12/2026. P1 des 4 decks de test inchangés (seules les suggestions Commander changent).

---

## 🚀 Guide rapide

1. **Collez votre liste** (une carte par ligne, comme « 4 Lightning Bolt ») et cliquez sur **Analyser**. Depuis Moxfield : More → Export, un bouton Copy, puis **📋 Coller ma liste** sur la page. Un fichier .txt exporté s'ouvre aussi directement.
2. **Lisez le pourcentage de chaque sort** : sa chance d'être lancé au tour égal à son coût. Vert, ça va ; orange ou rouge, la carte souffre.
3. **Suivez les suggestions** : quel terrain ajouter ou échanger, avec le gain en points. Touchez un sort pour voir ce qui l'aide, lui.
4. **Le plus simple : « Optimiser la manabase »**. Marquez d'une ★ les 2 ou 3 sorts qui comptent le plus, puis lancez l'optimisation. Le 🔒 garde un terrain que vous ne voulez pas retirer.

## 🚀 Quick guide

1. **Paste your list** (one card per line, like "4 Lightning Bolt") and click **Analyse**. From Moxfield: More → Export, a Copy button, then **📋 Paste my list** on the page. An exported .txt file can be opened directly too.
2. **Read each spell's percentage**: its chance of being cast on the turn equal to its cost. Green is fine; orange or red means the card struggles.
3. **Follow the suggestions**: which land to add or swap, with the gain in points. Tap a spell to see what helps that card.
4. **Easiest: "Optimise the mana base"**. Mark the 2 or 3 spells that matter most with a ★, then run it. The 🔒 keeps a land you don't want cut.

---

## 🔎 Ce que Manabase sait faire

### Comprendre son deck, même sans rien changer
- **Détection automatique du format** : deck de 60 cartes, ou Commander dès 99 cartes (commandant compris). En Commander, un tableau dédié donne pour chaque sort ses chances d'être lancé à temps et son retard moyen, avec ou sans vos rocks et dorks (repérés tout seuls).
- **Un pourcentage par sort**, coloré du vert au violet, plus le nombre de land drops réussis, les sources par couleur et une note pour chaque terrain.
- **Mêmes mains d'une analyse à l'autre** : quand vous changez un terrain, l'écart affiché à côté de chaque pourcentage vient de votre changement, pas du hasard.

### Carte par carte
- **Touchez un sort** : quel terrain l'aiderait le plus, et quoi retirer pour lui faire de la place.
- **L'effet sur tout le deck** est affiché à chaque fois : vous voyez si le changement aide cette carte au détriment des autres, ou s'il améliore le deck tout court.
- **Des signaux discrets** sur les cartes qui souffrent : la couleur qui leur manque, ou un « + » quand c'est le nombre de terrains qui coince.

### Améliorer la manabase
- **Suggestions en trois points** : les couleurs qui manquent, le terrain à échanger, et les cartes limitées par le nombre de terrains.
- **Un terrain de plus, deux façons** : à la place d'un sort que vous choisissez dans un menu, ou en **61ᵉ carte**. Un terrain en plus dilue un tout petit peu vos sorts mais les rend tous plus jouables, et Manabase chiffre les deux options côte à côte.
- **Fetchlands calculées automatiquement** : leurs couleurs dépendent des terrains qu'elles peuvent vraiment aller chercher dans votre liste, et de leur entrée en jeu dégagée ou engagée.
- **Terrains conditionnels pris en compte** : fastlands, slowlands, checklands, Verges, battle lands, pathways…, évalués main par main.

### L'optimiseur (decks de 60 cartes)
- **Il enchaîne les échanges de terrains tout seul** tant que le deck s'améliore, sans sacrifier les cartes déjà très jouables.
- **★ cartes urgentes** (elles comptent triple, avec une cible réglable) et **🔒 terrains à garder**.
- **« Construire la manabase »** : collez seulement vos sorts, par exemple 37 cartes, et Manabase complète jusqu'à 60 avec des basiques et vos familles de terrains, puis optimise. Le nombre de terrains se règle.
- **« Appliquer à la liste »** réécrit votre liste avec le résultat.

### Budget et familles de terrains
- **Trois préréglages** : Économique, Intermédiaire, No-Limit.
- **Familles cochables et classables** (shocklands, fastlands, fetchlands, triomes…) : Manabase ne propose que ce que vous acceptez de jouer, et votre famille préférée passe devant en cas de quasi-égalité.
- **Plus de 20 familles**, des painlands aux duals originales, en passant par les filter lands (calculées pour de vrai : incolore seules, deux couleurs avec un terrain de leur couleur), les Battlebond et les Turbulent lands du Commander.

### Base de cartes
- **Environ 34 500 cartes** intégrées. Une carte inconnue est cherchée sur Scryfall automatiquement.
- **Mise à jour en un clic** depuis Scryfall : les nouveaux terrains sont lus directement depuis leur texte, et leur entrée en jeu est reconnue s'ils reprennent une tournure connue (engagé, fastland, checkland…). Les familles proposées dans l'onglet budget, elles, s'enrichissent avec les mises à jour de l'appli.

### Et aussi
- **Module Domaine** pour les decks qui en jouent : chances d'avoir 3, 4 ou 5 types de base, et meilleurs échanges pour les avoir plus tôt.
- **Français et anglais**, choisis selon votre appareil.
- **Calcul sur votre appareil** : pas de compte, pas d'inscription.
- **Dans l'APK**, import direct d'un deck Moxfield par son lien.

<details>
<summary><b>🔎 What Manabase can do (English)</b></summary>

### Understand your deck, even without changing anything
- **Automatic format detection**: 60-card deck, or Commander from 99 cards (commander included). In Commander, a dedicated table gives each spell's odds of being cast on time and its average delay, with or without your rocks and dorks (found automatically).
- **A percentage per spell**, coloured from green to purple, plus land drops made, sources per colour and a rating for each land.
- **Same hands from one analysis to the next**: when you change a land, the difference shown next to each percentage comes from your change, not from luck.

### Card by card
- **Tap a spell**: which land would help it most, and what to cut to make room.
- **The effect on the whole deck** is always shown: you see whether a change helps that card at the others' expense, or improves the deck overall.
- **Light signals** on cards that struggle: the colour they lack, or a "+" when the land count is the problem.

### Improve the mana base
- **Suggestions in three points**: missing colours, the land to swap, and cards held back by the land count.
- **One more land, two ways**: instead of a spell you pick from a menu, or as a **61st card**. An extra land dilutes your spells a tiny bit but makes them all more castable, and Manabase puts numbers on both options side by side.
- **Fetchlands computed automatically**: their colours depend on the lands they can actually fetch in your list, and on whether those enter tapped or untapped.
- **Conditional lands handled**: fastlands, slowlands, checklands, Verges, battle lands, pathways…, checked hand by hand.

### The optimiser (60-card decks)
- **Chains land swaps on its own** as long as the deck improves, without sacrificing cards that are already very castable.
- **★ key cards** (they count triple, with an adjustable target) and **🔒 lands to keep**.
- **"Build the mana base"**: paste only your spells, say 37 cards, and Manabase fills up to 60 with basics and your land families, then optimises. The land count is adjustable.
- **"Apply to the list"** rewrites your list with the result.

### Budget and land families
- **Three presets**: Budget, Mid-range, No-Limit.
- **Families you can check and order** (shocklands, fastlands, fetchlands, triomes…): Manabase only suggests what you are willing to play, and your preferred family wins near-ties.
- **Over 20 families**, from painlands to original duals, including filter lands (computed properly: colourless alone, two colours with a land of their colour), and the Battlebond and Turbulent lands of Commander.

### Card database
- **About 34,500 cards** built in. An unknown card is looked up on Scryfall automatically.
- **One-click update** from Scryfall: new lands are read from their text, and how they enter is recognised when they use a known wording (tapped, fastland, checkland…). The families offered in the budget tab grow with app updates.

### And also
- **Domain module** for decks that play it: odds of having 3, 4 or 5 basic types, and the best swaps to get them sooner.
- **French and English**, chosen from your device.
- **Runs on your device**: no account, no sign-up.
- **In the APK**, direct import of a Moxfield deck from its link.

</details>

---

## 📱 Installer l'APK / Install the APK

Téléchargez `Manabase.apk` avec le lien en haut, puis autorisez l'installation depuis votre navigateur ou votre gestionnaire de fichiers. Une nouvelle version s'installe par-dessus l'ancienne sans perdre vos réglages.

*Download `Manabase.apk` with the link at the top and allow installs from your browser or file manager. A new version installs over the previous one and keeps your settings.*

## ☕ Soutenir / Support

Manabase est gratuit. Si l'outil vous rend service : [PayPal](https://www.paypal.com/paypalme/youdontknowmu/3EUR) · [Ko-fi](https://ko-fi.com/youdontknowmu)

*Manabase is free. If it helps you, you can buy me a coffee with the links above.*
