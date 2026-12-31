# Changelog

Historique complet de Manabase, du plus récent au plus ancien. Les APK des versions à partir de la 4.9 sont dans le dossier [versions](versions/) ; la dernière est toujours [Manabase.apk](https://github.com/youdontknowmu/munabase/raw/main/Manabase.apk).

*Full version history (in French). APKs from 4.9 onwards are in the versions folder.*

## 4.59

**Starting Town et Glimmervoid** dans le bloc « 5 couleurs » de l'étape Budget (décochées par défaut, avec le réglage « au plus N ») : l'optimiseur peut maintenant les proposer. **Glimmervoid : son sacrifice est compté**, partout (P1, ⚡, Commander, optimiseur). Avant, elle valait une City of Brass. Le tour où elle est posée, elle donne toujours son mana ; ensuite, elle ne reste que si un artefact est en jeu à la fin de chaque tour : un artefact-terrain, ou un artefact posé quand la case ⚡ est cochée. Une Bauble est gardée si elle est le seul artefact. Starting Town est comptée comme une fastland, le PV payé n'est pas compté. Vérifié contre une simulation séparée qui essaie tous les ordres de pose : 0,6 point d'écart au plus aux tours 1 et 2, jusqu'à 1,4 au tour 3 dans un deck extrême (6 Glimmervoid et 6 artefacts-terrains). Les 32 decks de test, sans Glimmervoid, gardent leurs chiffres.

Télécharger / Download : [Manabase-4.59.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.59.apk)

## 4.58

**Mishra's Bauble et Urza's Bauble : la carte piochée est comptée** dans le P1 ⚡ (deck 60 et Commander, optimiseur compris). Posée dès qu'elle est piochée, une Bauble reste un artefact tout le tour, puis elle est sacrifiée : une carte de plus au tour suivant, sans jamais permettre de poser deux terrains le même tour. L'outil en garde une quand Spire of Industry ou Mox Opal manque d'autres artefacts, ou quand elle rend un sort affinity jouable au tour suivant. **Lotus Petal est un artefact en jeu** tant qu'il n'est pas utilisé : il allume Spire of Industry, baisse le coût des sorts affinity et compte pour Mox Opal, tout en donnant son mana. **Sorts affinity : un terrain-artefact encore en main ne compte plus**, seulement ceux avec lesquels le sort est payé ; les chances aux tours 1 et 2 baissent un peu (Thoughtcast au tour 2 : 23,5 → 20,6 % dans un deck Affinity). Sans la case ⚡, seul ce dernier point change. Vérifié contre une simulation séparée qui essaie tous les ordres de pose (0,4 point d'écart au plus) ; les decks sans ces cartes gardent leurs chiffres.

Télécharger / Download : [Manabase-4.58.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.58.apk)

## 4.57

**Bloom Tender et Faeburrow Elder comptées** dans l'accélération ⚡ et en Commander : un mana de chaque couleur parmi vos permanents en jeu (Bloom Tender seule donne {G}, Faeburrow Elder {G}{W}), dès le tour qui suit leur arrivée. L'outil pose aussi, avec le mana qui reste, les permanents de la main qui apportent une nouvelle couleur. Avant, elles ne donnaient aucun mana. **Terrains cherchés par un sort** (Rampant Growth, Farseek, Cultivate…) : comme pour les fetchs depuis la 4.56, ils ne peuvent plus être piochés ensuite, et une carte qui n'a plus rien à chercher n'apporte rien. **Commander : même accélération qu'en deck 60.** Enchantements de terrain, Arbor Elf, Mox, Lotus Petal, cartes qui mettent un terrain en jeu, réducteurs de coût et Chromatic Lantern comptent maintenant dans la colonne « Avec accélération », où seuls les rocks et les dorks comptaient ; chaque carte peut y être ignorée, et les couleurs sont vérifiées avant de poser une carte d'accélération. Jusqu'à 1,7 point de moins pour un sort à 6 manas dans un deck de 14 terrains qui en joue 12. **Analyse 2 à 3 fois plus rapide** : suggestions de terrains, « Terrains en trop ? » et courbe Commander utilisent plusieurs cœurs, comme l'optimiseur (sur 4 cœurs : 35 s → 11 s, 15 s → 7 s selon le deck), avec exactement les mêmes résultats. Les decks sans ces cartes gardent leurs chiffres.

Télécharger / Download : [Manabase-4.57.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.57.apk)

## 4.56

**Fetchs : le terrain cherché ne peut plus être pioché ensuite.** Avant, l'outil continuait à piocher comme si ce terrain était toujours dans la bibliothèque, ce qui rendait les sorts chers un peu trop faciles dans les decks à fetchs. Corrigé partout : P1, accélération ⚡, domaine, Commander, optimiseur. Avec 11 fetchs, un sort à 4 manas perd environ 1 point ; avec 8 fetchs, un sort à 5 manas un peu moins de 2. La moyenne d'un deck baisse de 0,1 à 0,4 point. Sans fetch, chiffres strictement identiques. Vérifié contre des parties simulées à part, avec une bibliothèque vraiment remélangée après chaque fetch.

Télécharger / Download : [Manabase-4.56.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.56.apk)

## 4.55

**Liste modifiée prise en compte par l'optimiseur** et **mulligans plus justes**. (1) Modifier la liste puis lancer l'optimiseur sans refaire l'analyse le faisait travailler sur l'ancienne liste : une liste passée de 60 à 55 cartes n'était pas complétée, et les échanges étaient appliqués à la nouvelle. Au clic, l'outil compare maintenant la liste à celle analysée ; si elle a changé, il refait l'analyse, complète à 60 si besoin, puis optimise. Pareil pour « Créer la manabase » et le compromis domaine. Liste inchangée : départ immédiat, comme avant. (2) Au mulligan, le terrain remis sous la bibliothèque est toujours le plus en double, mais les doublons sont comptés par couleurs produites (une fetch par ce qu'elle cherche) et, à égalité, c'est le premier de la main ; avant, c'était le premier de la liste interne, ce qui avantageait les terrains ajoutés par l'optimiseur (Godless Shrine échangée contre Caves of Koilos sans raison). Moyenne des decks de test : 0,2 point d'écart au plus.

Télécharger / Download : [Manabase-4.55.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.55.apk)

## 4.54

**Sanctum of Fruitful Harvest et Sanctum Weaver** dans l'accélération ⚡. Fruitful Harvest donne un mana par shrine en jeu (elle comprise), tout d'une seule couleur, dès le tour qui suit son arrivée ; l'outil pose aussi les shrines de la main avec le mana qui reste, si bien que la quantité varie d'une partie à l'autre, comme pour Overgrown Battlement. Règle des légendaires respectée, jetons de Go-Shintai of Life's Origin comptés. La carte n'était pas comptée du tout. **Sanctum Weaver** : même principe avec les enchantements en jeu (shrines, Fertile Ground et jetons compris), au lieu d'un seul mana. Aussi : cinq cartes à mana fixe au début de la phase principale (Eladamri's Vineyard, Magus of the Vineyard, Hulking Raptor, Glóin the Mighty, Cosmic Crucible). Deck 60 et Commander. Les decks sans ces cartes donnent les mêmes chiffres qu'en 4.53.

Télécharger / Download : [Manabase-4.54.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.54.apk)

## 4.53

**Terrains mieux lus et petits pièges corrigés.** (1) Tableau Commander : la seconde couleur des Verges est comptée quand un terrain du bon type est en jeu (elle ne l'était jamais). (2) 37 terrains relus : mana réservé à certains sorts (Plaza of Heroes, Ancient Ziggurat, Sliver Hive, Haven of the Spirit Dragon…) compté seulement pour ces sorts, au lieu de 5 couleurs pour tout ; Multiversal Passage, Thran Portal et Cryptic Spires ne donnaient aucun mana ; Ba Sing Se, Abandoned Air Temple, Agna Qel'a, Fire Nation Palace et Realm of Koh arrivent dégagées avec un terrain de base ; Mystic Sanctuary et les terrains du même cycle avec trois autres terrains du type. (3) Tous les manas d'Ancient Tomb, Eldrazi Temple, Mishra's Workshop, des terrains d'Urza et de Temple of the False God (rien avant 5 terrains). (4) Liste collée avec des lignes vides et sans titres : les groupes restent dans le deck, seul un dernier groupe qui a la taille d'une réserve est mis de côté, avec un message. (5) Lien ↩ Annuler après « Appliquer à la liste », « Créer la manabase » et le complément à 60 cartes. Les 20 decks de test sont inchangés, sauf un deck Commander qui joue une Verge ; nouveaux terrains vérifiés contre un calcul complet de tous les ordres de pose, main par main.

Télécharger / Download : [Manabase-4.53.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.53.apk)

## 4.52

**Terrains engagés mieux comptés** : l'outil acceptait n'importe quel terrain dégagé de la main comme « le terrain posé ce tour-ci », même quand le seul terrain encore à poser était celui tout juste pioché, engagé. Les terrains engagés paraissaient donc meilleurs qu'ils ne le sont. Désormais un terrain n'est jamais posé avant d'être pioché (`freshOf`, `mustPlay`) : P1, P1 ⚡, tableau Commander, sorts à domaine, suggestions, optimiseur, terrains en trop. Les P1 baissent un peu dans les listes qui ont des terrains engagés (de 0,5 à 2,5 points en moyenne sur les decks de test, jusqu'à 4 points sur les sorts à 4 manas) et ne bougent pas dans les autres ; l'optimiseur remplace plus souvent un triome par des shocklands. Vérifié contre un calcul complet de tous les ordres de pose, main par main, sur 17 decks (en commençant et en piochant), et pour Commander contre un calcul indépendant. En Commander, un tour sans terrain à poser ne demande plus de terrain dégagé (retards un peu plus justes) ; en ⚡, un terrain posé engagé ne bloque plus un sort que les autres terrains suffisent à payer (réducteurs de coût). **Optimiseur plus rapide** : les simulations de chaque étape sont réparties sur plusieurs cœurs du processeur (`driveOpt`, `makePool`, 6 au plus ; `optimize` les donne par lots, `stateScore`, `packTask` ; le moteur sert aussi de worker), pour l'optimiseur, « Créer la manabase » et le compromis domaine. Le résultat est le même quel que soit le nombre de cœurs, et tout tourne dans la page comme avant si le navigateur ne le permet pas. Combinaisons de terrains énumérées sans générateur (`someMultiset`) et cibles de fetchs calculées seulement quand il le faut. Sur un PC à 4 cœurs : 86 → 22 s et 54 → 12 s sur deux decks de test. Correctif : une famille imposée 📌 pouvait ressortir pendant la passe de nettoyage quand une autre famille avait un « au plus N ».

Télécharger / Download : [Manabase-4.52.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.52.apk)

## 4.51

**Triomes : « au plus N en tout dans le deck »** (étape ③ Budget, ligne Triomes) : sans limite par défaut (résultats strictement identiques à la 4.50.1), 0 à 8, 0 = aucun. Le menu est visible même triomes décochés, car le compromis « Accélérer le domaine » les teste cochés ou non, et le plafond vaut partout : optimiseur, « Créer la manabase », compromis domaine, Commander compris. Même mécanisme que les fetchs de la 4.50 (`famTotal`, `famCaps` même famille décochée, `triLimHTML`) : une liste au-dessus du plafond est d'abord ramenée (étape « au-delà du « au plus » », terrains 🔒 gardés), puis un triome peut encore être échangé contre un autre. Avec 📌 Imposer, le menu ne descend jamais sous le nombre imposé et le nombre imposé ne dépasse jamais le plafond ; avec « au plus 0 », 📌 Imposer est grisé. Rappel « Triomes : au plus N » dans le panneau du compromis domaine, aides « ? » complétées. Les tri-lands sans type ne sont pas concernés. Correctif du moteur (étape « au-delà du « au plus » », `optimize`) : les 3 terrains essayés pour ramener une liste au plafond sont désormais les 3 meilleurs qui peuvent entrer, une fetch qui laisserait trop peu de cibles étant sautée au lieu de prendre une place (un deck plein de fetchs avec 5 triomes et « au plus 3 » restait à 5) ; ces étapes sont aussi marquées « au-delà du « au plus » » dans le compromis domaine. Passe de nettoyage (`optimize`, `wasFull`/`cleanup`) : si une famille plafonnée a été pleine pendant la recherche et ne l'est plus à la fin (un terrain entré faute de place, comme une Cinder Glade sans basique alors que 3 triomes étaient déjà là, reste sinon, l'optimiseur ne retirant jamais un terrain qu'il a ajouté), jusqu'à 4 tours de plus où les terrains ajoutés peuvent ressortir ; sans plafond ou sans place libérée, rien ne change (vérifié identique). Les terrains mis pendant l'étape de réduction ne sont plus marqués « ajoutés » : la suite de la recherche peut les remplacer (Jetmir's Garden → Watery Grave → Scorched Geyser sur un deck zoo, au plus 2, ★ domaine). Tests : analyse des 4 decks de référence et deck_zoo, compromis domaine et optimiseur sur deck_zoo sans réglage identiques à la 4.50.1 ; plafonds 0, 1 et 2 respectés (compromis domaine et optimiseur), réglage personnalisé enregistré relu sans erreur.

Télécharger / Download : [Manabase-4.51.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.51.apk)

## 4.50.1

**Correctif** : avec un réglage de familles personnalisé enregistré contenant un « au plus » (5 couleurs, duals originales, fetchs), la 4.50 plantait au chargement (« Cannot access 'famPrefs' before initialization » à l'analyse) : la liste des familles à plafond total était une constante déclarée plus bas que sa première utilisation au chargement. Elle est devenue une fonction (`famTotal`). Calculs inchangés.

Télécharger / Download : [Manabase-4.50.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.50.1.apk)

## 4.50

**Cavern of Souls** et **plafonds des fetchs**. (1) Nouvelle ligne « Cavern of Souls » dans le bloc 5 couleurs, juste sous Unclaimed Territory (Terra Nullius), décochée, avec « au plus N » (1 à 4) : même calcul que Terra Nullius (toutes les couleurs pour les créatures du type choisi, l'effet anti-contresort n'est pas compté) ; si les deux sont cochées, Cavern passe devant (testée la première, elle gagne le départage). L'alerte 👥 de l'étape ③ propose aussi Cavern sous Terra Nullius. (2) Fetchlands : « au plus N en tout dans le deck » (sans limite par défaut, 1 à 20), comme les duals originales ; Prismatic Vista : son propre « au plus N » (1 à 4). La vie perdue n'étant pas comptée, l'optimiseur aimait beaucoup les fetchs. (3) Optimiseur (et compromis domaine) : une liste au-dessus d'un plafond de famille (fetchs, duals originales, Prismatic Vista) est d'abord ramenée au plafond, un terrain à la fois, par l'échange qui coûte le moins (étape « au-delà du « au plus » ») ; plafond atteint, un terrain de la famille peut encore être échangé contre un autre de la même famille (une fetch contre une meilleure quand de nouveaux terrains changent les cibles), y compris un terrain que l'optimiseur avait lui-même ajouté (`capSwapOk`, `remF`, 3 essais par tour en plus des 5 habituels). La règle « jamais plus de fetchs que de cibles » reste. Sans plafond réglé : résultats strictement identiques à la 4.49.1 (8 scénarios d'optimiseur sur 6 decks, mêmes échanges, même coût, même nombre de simulations).

Télécharger / Download : [Manabase-4.50.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.50.apk)

## 4.49.1

**APK de nouveau installable** : Google Play Protect bloquait la 4.49 (« Appli dangereuse bloquée »), même clé de signature que la 4.48. Deux causes probables corrigées : (1) l'appli téléchargeait et installait elle-même ses mises à jour (permission REQUEST_INSTALL_PACKAGES, `ApkProvider`) : le bandeau « Nouvelle version » propose désormais un bouton **Télécharger** qui ouvre l'APK dans le navigateur, on l'installe ensuite depuis la notification de téléchargement ; (2) l'APK visait Android 14 (targetSdk 34, plus de deux versions de retard) : elle vise maintenant Android 16 (targetSdk 36). Avec Android 16, l'appli s'affiche bord à bord : la page est gardée hors des barres du téléphone et du clavier (marges `WindowInsets`), et le bouton Retour passe par `OnBackInvokedCallback`. Calculs inchangés.

Télécharger / Download : [Manabase-4.49.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.49.1.apk)

## 4.49

**Terra Nullius (Unclaimed Territory), Cavern of Souls** et **Overgrown Battlement**. (1) Unclaimed Territory, Cavern of Souls, Secluded Courtyard, Echoing Cavern et Eclipsed Realms étaient comptées comme des terrains 5 couleurs pour tous les sorts : elles donnent désormais de l'incolore, et toutes les couleurs seulement pour les créatures du type choisi (champ `tr` des terrains, `reqs.tr` posé dans analyze, `landMasks`). Le type est celui que le deck joue le plus en créatures (exemplaires, commandant exclu) ou celui choisi dans la page (`accIgn.chosen['#tribe']`, enregistré avec les autres types choisis, dans Mes decks et les liens) ; il sert aussi par défaut aux réducteurs « du type choisi » (Urza's Incubator…) quand il est choisi. (2) Nouvelle ligne « Unclaimed Territory (Terra Nullius) » dans le bloc 5 couleurs, décochée ; alerte 👥 à l'étape ③ (pas en Pauper) si le deck a 3 couleurs ou plus et qu'un type fait au moins un tiers des créatures et au moins 8 exemplaires, avec bouton « Oui, au plus N » et lien pour changer le type (Cavern of Souls jamais proposée, calcul identique). Types de créature affichés en français (table `CTYPE_FR`, anglais sinon). (3) Overgrown Battlement ({G}) et Axebane Guardian (toutes couleurs) dans l'accélération ⚡ : 1 mana par créature avec défenseur en jeu, elles comprises, dès le tour qui suit leur arrivée ; la simulation pose aussi les défenseurs de la main avec le mana restant, en deck 60 comme en Commander (champ `df` = défenseur, 312 cartes, `TRIBAL` type `def`). Sans ces cartes, calculs strictement identiques à la 4.48 (16 decks de test). Deck de test `decks/deck_defender.txt`.

Télécharger / Download : [Manabase-4.49.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.49.apk)

## 4.48

**Mana par Elfe** dans l'accélération ⚡ : Priest of Titania et Elvish Archdruid donnent un {G} par Elfe en jeu (eux compris, Elfes adverses jamais comptés), Circle of Dreams Druid un {G} par créature, Wirewood Channeler (valeur 4, désormais comptée) X mana d'une seule couleur par Elfe (mécanisme « une seule couleur » de la Glistening Sphere). Pas de célérité : mana dès le tour qui suit leur arrivée. Comme pour Mox Opal / Ferocious, la simulation pose aussi les Elfes (ou créatures pour Circle) de la main avec le mana restant, dorks Elfes et changelins compris ; en Commander aussi (commandant Elfe en main dès le départ). `TRIBAL` dans engine.js. Heritage Druid écartée (trop spécifique). Sans ces cartes, calculs strictement identiques à la 4.47.

Télécharger / Download : [Manabase-4.48.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.48.apk)

## 4.47

**Glistening Sphere** comptée dans l'accélération ⚡ (elle était ignorée). Elle arrive engagée : posée au tour 3, elle donne du mana à partir du tour 4. Hors deck poison : 1 mana de n'importe quelle couleur. Dans un deck poison (au moins une carte qui donne des marqueurs poison : toxic, infect, poisonous, « gets N poison counters » ; champ `px` de la base, `gives_poison` dans extract.py, `givesPoison` dans fromScryfall), Corrupted est pondéré : dans une partie sur deux (tirage à part, mêmes mains), elle donne 3 mana d'une seule couleur au lieu de 1, jamais les deux (`payX` dans computeAccel essaie chaque couleur). Mention « 3 mana une partie sur deux (deck poison) » dans la liste des accélérations. Même règle en Commander (tableau avec pierres : 3 mana d'une couleur une partie sur deux dans un deck poison, `payOneColour`). Aussi : (1) les rochers et dorks qui arrivent engagés (Coldsteel Heart, Diamonds, Worn Powerstone…) produisent dès le tour suivant leur pose, comme les autres (avant : un tour plus tard), en deck 60 comme en Commander ; (2) une capacité « Activate only » n'écarte plus toute la carte, seulement cette capacité : 31 cartes reconnues en plus (Llanowar Loamspeaker, Whisperer of the Wilds, Fanatic of Rhonas compté à 1 {G}, Magus of the Library, Bobbleheads, The Celestus, Bounty Board…), `mana_producer` / `sfManaProducer` ; (3) Ferocious : Fanatic of Rhonas ({G}{G}{G}{G}) et Whisperer of the Wilds ({G}{G}) donnent plus les tours où une créature de force 4+ est en jeu (sinon 1 {G}, jamais les deux) ; comme pour Mox Opal, la simulation pose alors aussi les créatures de force 4+ de la main avec le mana restant (champ `p4` = force imprimée ≥ 4, `FEROCIOUS` dans engine.js ; en Commander aussi, commandant de force 4+ compris, en main dès le départ ; case « Compter comme une créature de force 4 ou plus » dans le sort déplié d'une créature sans force 4 imprimée quand le deck a une carte Ferocious, `p4f` enregistré avec le deck et dans les liens). Sans ces cartes, calculs strictement identiques à la 4.46 (et case ⚡ décochée, P1 d'un deck 60 identique).

Télécharger / Download : [Manabase-4.47.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.47.apk)

## 4.46

**Pioche en plus** : un compteur « Pioche en plus − 0 + » (0, 1, 2, 3…) dans les réglages avancés, repris en petit sous « Lancer l'optimisation » (les deux sont reliés). Un « et si ? » pour les decks qui piochent (cantrips, cartes qui font piocher) : N cartes de plus sont vues dès le début de la partie, après les mulligans, prises dans le reste de la bibliothèque (ce peut être des terrains). Tous les P1 / P1 ⚡, les land drops, les suggestions et l'optimiseur en tiennent compte ; les mains et les pioches restent les mêmes qu'à 0 (tirage à part, `xdOf` / `dealHand` dans engine.js), et les petits écarts colorés montrent le gain par rapport à l'analyse précédente. Un encadré rappelle que les chiffres sont optimistes et que la référence reste 0, aide « ? ». Le compteur revient toujours à 0 : jamais enregistré (ni réglages, ni Mes decks, ni liens de partage), remis à 0 au chargement d'un deck enregistré. À 0, calculs strictement identiques à la 4.45.3.

Télécharger / Download : [Manabase-4.46.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.46.apk)

## 4.45.3

Les alertes 💎 (Pillar of the Paruns), 🗼 (Spire of Industry) et la ligne Spire de l'alerte Affinity ont le compteur « au plus − N + » (1 à 4, 4 par défaut) : « Oui, au plus − 4 + » avant de cocher, « testée, au plus − N + · Ne plus proposer » ensuite. C'est le même réglage que « au plus N exemplaires » de la ligne dans le bloc 5 couleurs (`limCtr`, `data-limd`). Aucun calcul ne change.

Télécharger / Download : [Manabase-4.45.3.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.45.3.apk)

## 4.45.2

Étape ③ : nouvelle alerte 🗼 quand au moins 40 % des sorts (exemplaires comptés, créatures-artefacts comprises) sont des artefacts et que les sorts ont au moins deux couleurs : « essayer Spire of Industry ? » avec un bouton « Oui » (`artShare`, `spireHTML`). Pas dans un deck Affinity (la Spire est déjà proposée dans son alerte) ni en Pauper. Aucun calcul ne change.

Télécharger / Download : [Manabase-4.45.2.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.45.2.apk)

## 4.45.1

Alerte Affinity : la proposition de tester Spire of Industry a le même style que la question principale (texte normal, « 🗼 Spire of Industry : toutes les couleurs avec un artefact. Tester ? » et bouton « Oui » arrondi, sous un trait), au lieu d'un petit texte gris avec un lien. L'avertissement « Checklands ou snarls cochés avec moins de deux familles ⛰ » passe aussi dans le même encadré que les autres alertes de l'étape ③ (texte inchangé). Aucun calcul ne change.

Télécharger / Download : [Manabase-4.45.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.45.1.apk)

## 4.45

**Pillar of the Paruns et Spire of Industry** dans le bloc « 5 couleurs » (décochées par défaut, jamais imposées : le moteur ne les garde que si elles aident). Pillar of the Paruns : dégagée, toutes les couleurs, mais seulement pour les sorts multicolores (au moins deux couleurs dans le coût, hybrides compris) ; elle ne paie rien pour les autres sorts, générique compris. Spire of Industry : dégagée, incolore, toutes les couleurs si vous contrôlez un artefact (un artefact-terrain en jeu, ou un artefact posé quand « Compter l'accélération ⚡ » est cochée) ; le PV payé n'est pas compté (⚠ un peu optimiste). Avec une Spire (dans la liste ou cochée) et des artefacts parmi les sorts, l'optimiseur travaille sur P1 ⚡ même sans carte d'accélération (`spireArt` dans `accFor`), car les decks Affinity n'en ont souvent aucune. Étape ③ : nouvelle alerte 💎 quand au moins 55 % des sorts sont multicolores (« essayer Pillar of the Paruns ? »), et l'alerte Affinity propose aussi de tester Spire of Industry. Aucun autre calcul ne change : chiffres identiques à la 4.44 sur 11 decks.

Télécharger / Download : [Manabase-4.45.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.45.apk)

## 4.44

**P2 masqué par défaut** : P2 suppose que tous les terrains ont été posés, c'est donc le cas favorable, alors que l'outil cherche à sécuriser les mauvaises parties ; il troublait plus qu'il n'aidait. La colonne « P2 si land drops », la tuile « P2 moyen », la ligne P2 de l'encadré au-dessus des sorts et son paragraphe dans « Comment lire les chiffres » n'apparaissent plus. Une case « Afficher P2 (couleurs, si tous les terrains sont posés) », tout en bas des réglages avancés et décochée par défaut, les fait revenir. C'est une préférence de l'appareil (`mb.showP2`, `p2On()`), qui n'est pas enregistrée dans Mes decks ni dans les liens partagés ; un tri sur P2 repasse sur P1 quand on la décoche. Aucun calcul ne change (P2 toujours calculé) : chiffres identiques à la 4.43 sur 7 decks avec la case cochée. **Une seule colonne de pourcentages** dans le tableau des sorts : « P1 ⚡ » si « Compter l'accélération ⚡ » est cochée, « P1 global » sinon ; la colonne « P1 sans ⚡ » est supprimée (elle ne revient pas avec la case P2) et les textes qui en parlaient (aide « ? » de l'accélération, « Comment lire les chiffres ») sont reformulés. Les suggestions de terrains restent calculées sur le P1 sans accélération, comme avant.

Télécharger / Download : [Manabase-4.44.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.44.apk)

## 4.43

**Decks neige** (étape ③) : avec au moins 4 exemplaires de cartes qui utilisent le mana neigeux {S} ou comptent les permanents neigeux (91 cartes, liste en dur `SNOW` d'après Scryfall, sans celles qui ne regardent que les terrains neigeux adverses ; Commander compris, commandant et terrains comme Faceless Haven comptés, `snowN`), une alerte ❄️ « jouer des terrains neigeux ? [Oui, au moins − 4 +] ». Le Oui passe les basiques de la liste en basiques neigeuses et impose les bilands neigeuses (au moins N en tout) ; deck d'une couleur : basiques seulement ; Commander : basiques neigeuses + bilands neigeuses et terrains de Coldsnap cochés (proposés). Les basiques proposées sont neigeuses quand toutes celles de la liste le sont (ou, sans basique, quand un deck neige a ses bilands neigeuses cochées). Les bilands neigeuses ne sont plus réservées au mode Pauper ; nouvelle famille engagée « Terrains neigeux (Coldsnap) » (Boreal Shelf, Frost Marsh, Tresserhorn Sinks, Highland Weald, Arctic Flats ; pas en Pauper). Case « Tout en neige » dans l'alerte (décochée par défaut, `snowOnly`, réglage global mb.snowOnly) : dans un deck neige, seuls des terrains neigeux sont proposés (buildCandidates, startingLands, fillLands, pickCandidate ; familles imposées et terrains de la liste gardés), basiques proposées neigeuses et basiques de la liste converties en la cochant. Shimmerdrift Vale non ajoutée (toujours moins bonne qu'une basique neigeuse). Deck de test : decks/deck_snow.txt.

Télécharger / Download : [Manabase-4.43.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.43.apk)

## 4.42

**Mode Pauper** (étape ③) : une case « Deck Pauper » ne laisse proposer que des terrains légaux en Pauper (vérifiés sur Scryfall) : gainlands, guildgates, campus de Strixhaven, bilands neigeuses, bilands typées des paires ennemies, Thriving lands, bridges, bouncelands, artefacts-terrains dégagés, Evolving Wilds / Terramorphic Expanse, Landscapes (MH3), Panoramas, basiques. Les nouvelles familles n'apparaissent qu'en mode Pauper. Toutes cochées d'office (sauf les artefacts-terrains dégagés, réservés aux decks Affinity), et en Pauper une famille engagée cochée n'est plus imposée : l'optimiseur décide combien en jouer (📌 pour imposer). Le mode garde ses propres réglages ; le réglage habituel revient tel quel quand on le décoche, et Mes decks l'enregistre. Base : les Thriving lands (et les Gates de Baldur's Gate) ne comptent plus comme 5 couleurs mais comme leur couleur + la couleur choisie, prise comme l'autre couleur la plus présente dans les coûts des sorts (`th`, `thrivingPick`) ; les Landscapes, Panoramas et sacs-terrains de New Capenna ne vont plus chercher que des basiques (`fb`), plus les terrains typés non basiques. Decks de test : decks/deck_pauper.txt, decks/deck_pauper3.txt.

Télécharger / Download : [Manabase-4.42.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.42.apk)

## 4.41.1

La section « Sorts affinity » apparaît dès **une seule** carte affinity dans un deck de 60 cartes (une Thoughtcast seule n'est plus jugée comme un sort à 5). L'alerte « jouer des terrains-artefacts ? » de l'étape ③ demande toujours au moins 4 exemplaires de cartes affinity.

Télécharger / Download : [Manabase-4.41.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.41.1.apk)

## 4.41

Decks Affinity : nouvelle section **« Sorts affinity : jouables au plus tard au tour… »** (T1 à T6), comme celle du domaine. Le coût des cartes *affinity for artifacts* baisse de 1 par artefact en jeu : terrains-artefacts et artefacts de la liste, posés dès que possible, les moins chers d'abord (le mana de couleur reste à payer). Cette réduction est toujours comptée ; le mana des artefacts (rocks, Mox…) seulement si l'accélération ⚡ est cochée. Ces cartes sortent du P1 moyen et de l'optimiseur, comme les sorts de domaine, et leur ligne renvoie vers la section. Avec Mox Opal et ⚡, les cartes affinity posées pour la condition de Mox Opal profitent aussi de la réduction. Détection inchangée : au moins 4 cartes affinity, deck 60. Aucun changement pour les autres decks.

Télécharger / Download : [Manabase-4.41.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.41.apk)

## 4.40

Decks Affinity : quand la liste contient au moins 4 cartes avec *affinity for artifacts* (Frogmite, Myr Enforcer, Thoughtcast, Sojourner's Companion…), une alerte apparaît à l'étape ③ Budget : « 🤖 Deck Affinity détecté : jouer des terrains-artefacts ? [Oui, au moins − 4 +] ». Rien n'est coché d'office. « Oui » coche et impose les artefacts-terrains dégagés, au moins N en tout (1 à 12, terrains-artefacts déjà dans la liste compris), avec le même compteur que la famille plus bas ; « Ne plus imposer » la décoche. Aucun changement pour les autres decks, ni pour un deck Affinity tant qu'on ne clique pas sur « Oui ».

Télécharger / Download : [Manabase-4.40.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.40.apk)

## 4.39

Réducteurs de coût : la tournure « Each spell you cast that's … costs {N} less to cast » est maintenant reconnue (base intégrée et base Scryfall). **Goblin Anarchomancer** (sorts rouges ou verts, −1) et **Ancient Cellarspawn** (sorts Demon, Horror ou Nightmare, −1) comptent donc dans l'accélération ⚡, comme les autres réducteurs (actifs au tour suivant). Seules ces 2 cartes de la base utilisaient cette tournure ; le reste de la base est identique. Calculs inchangés pour les decks sans ces cartes.

Télécharger / Download : [Manabase-4.39.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.39.apk)

## 4.38

Réglages par défaut plus justes pour qui ne touche pas aux réglages avancés : mains gardées de **2 à 4 terrains** (au lieu de 2 à 5), **1er mulligan gratuit** coché, **accélération ⚡ comptée** (deck 60 ; sans effet en Commander). Mulligans toujours simulés par défaut. Un réglage déjà choisi sur l'appareil est gardé ; un deck de Mes decks ou un lien partagé d'avant la 4.38 se recharge avec les réglages de l'époque (2 à 5, sans mulligan gratuit, sans ⚡), et les decks enregistrés désormais gardent toujours ces réglages explicitement. **Optimisation renforcée toujours active** : la case disparaît (optimiseur et compromis domaine). Calculs inchangés à réglages égaux (7 decks de test identiques à la 4.37 avec l'ancienne combinaison).

Télécharger / Download : [Manabase-4.38.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.38.apk)

## 4.37

Chiffres expliqués en un coup d'œil : petit encadré sous le titre « Sorts » (étape ②) : **P1** = % de parties où le sort est jouable à temps (terrains piochés et bonnes couleurs), le chiffre crucial (viser en général plus de 75 %, 3 parties sur 4) ; **P2** = bonnes couleurs obtenues au bon tour, en supposant un terrain posé à chaque tour, indicatif seulement ; **symbole entouré** = les couleurs disponibles dans vos terrains sont ce qui pénalise le plus ce sort ; **+** = c'est surtout le nombre de terrains qui limite la carte (avec un vrai symbole entouré et un vrai « + » en exemple, `keyHTML`). Étape ③ Budget : phrase qui dit que chaque budget coche des familles efficaces pour ce prix et qu'on peut les modifier plus bas, puis la liste « Actuellement, pourront vous être proposés » des familles cochées, dans l'ordre de préférence (📌 pour les imposées, « 3 couleurs et plus » pour les triomes, mention Commander), mise à jour à chaque changement ; toucher un nom ouvre son bloc et met la famille en évidence (`famSummaryHTML`). Calculs inchangés.

Télécharger / Download : [Manabase-4.37.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.37.apk)

## 4.36

Scanner ses cartes : bouton 📷 « Scanner mes cartes » dans l'étape ①. On cadre toute la carte, posée à plat (de travers, à l'envers ou dans un card slinger, c'est accepté). Repérage du contour (`scFindCard`, code maison) : image réduite à 320 px, contours (Sobel), droites (Hough, vote seulement près de la direction du contour), paires de droites presque parallèles (≤ 11°), quadrilatère de forme carte (rapport 0,6-0,84, ≥ 6 % de l'image) dont chaque côté a un contour ET le bord noir juste à l'intérieur ; le plus grand et le plus central gagne. La carte est redressée (`scHomog`, `scWarp`), la ligne du nom lue à sa place (bande serrée et bande large), à l'endroit puis à l'envers si besoin. Lecture lancée dès que la carte ne bouge plus entre deux images. Contour dessiné sur la vidéo, flash vert + son (case « 🔊 Son », `mb.scSound`) + petite vibration quand une carte est reconnue. Lecture sur l'appareil (tesseract.js 7, données anglais + français `4.0.0_best_int`), rapprochement avec le nom le plus proche, anglais ou français (sans accents ni espaces, trigrammes puis distance d'édition). Carte affichée quand la lecture est sûre (≥ 0,93) ou quand la même carte sort deux fois. Boutons 1 · 2 · 3 · 4 (un toucher ajoute et passe à la suivante) et « Autre… » ; si la caméra reconnaît une autre carte pendant qu'une carte est affichée, celle-ci est ajoutée en 1 exemplaire, et « Terminer » compte aussi la dernière (scan rapide d'un deck Commander) ; « Ce n'est pas elle », 2 autres propositions, nom à taper (français ou anglais), photo si pas de caméra. Noms français : fichier de traduction de Forge (`ocr_src/cardnames-fr-FR.txt`, 29 881 noms). Fichiers de lecture dans `ocr/` (`ocr_pack.py`) : intégrés à l'APK (servis à `https://appassets.androidplatform.net/ocr/` par `shouldInterceptRequest`, autorisation caméra par `onPermissionRequest`, permission VIBRATE, bouton Retour qui ferme les fenêtres de la page), publiés dans le dépôt GitHub pour la page web (environ 5 Mo téléchargés au premier scan, puis gardés). Essai sur 11 vraies photos (foils, français, carte de travers, card slinger, cartes voisines) : 11 reconnues, en vidéo simulée comme en photo. Une première version qui demandait de viser la ligne du nom a été jugée trop peu pratique et remplacée avant publication. Calculs inchangés : résultats identiques à la 4.35 sur les 4 decks de test.

Télécharger / Download : [Manabase-4.36.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.36.apk)

## 4.35

Mes decks : sous la decklist (étape ①), trois boutons 💾 Enregistrer, 📂 Mes decks et 🔗 Partager (aide « ? » dans chaque panneau). Enregistrer garde la liste et ses réglages (★, sorts ignorés, 🔒, budget et familles, position, mulligans, X, MDFC, accélération et ses choix, domaine ★, commandant choisi) ; nom proposé : le commandant, ou « Deck du JJ/MM » ; un nom déjà pris est remplacé. Mes decks : Charger, Renommer, Supprimer (confirmation dans la ligne) ; si la liste actuelle n'est enregistrée nulle part, une confirmation s'affiche avant de la remplacer. Charger remet tout en place comme à l'ouverture de la page, sans la recharger. Decks gardés sur l'appareil (localStorage `mb.decks`, `mb.curDeck`). Export de tous les decks en un fichier .json, import qui ajoute sans écraser (doublons ignorés, nom déjà pris → « (2) »). Partager : code compact `mb1z…` (JSON compressé deflate-raw, base64url ; `mb1p…` sans compression si le navigateur ne sait pas compresser) et lien `https://youdontknowmu.github.io/munabase/#d=<code>` qui propose d'ouvrir le deck sur la page web ; le code se colle dans Mes decks → « Recevoir un deck partagé » (le lien entier aussi). Le deck reçu est ajouté à Mes decks. Données reçues nettoyées (clés et types connus seulement). APK : `saveFile` (écran « Enregistrer sous » d'Android, `ACTION_CREATE_DOCUMENT`) et `shareText` (partage d'Android, bouton 📤 Envoyer…) dans `MainActivity`. Calculs inchangés : résultats identiques à la 4.34 sur les 4 decks de test.

Télécharger / Download : [Manabase-4.35.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.35.apk)

## 4.34

Liste incomplète en deck 60 : quand la liste a moins de 60 cartes, « Lancer l'optimisation » garde les terrains de la liste et ajoute d'abord ceux qui manquent pour arriver à 60, d'abord des terrains des familles cochées (dans l'ordre des familles, un par paire de couleurs à tour de rôle, jamais plus de 4 d'un même terrain avec ceux de la liste, duals originales dans leur plafond), puis des basiques des couleurs du deck ; ils sont écrits dans la liste, puis l'optimiseur tourne sur 60 cartes et les retravaille comme les autres (`fillLands`, `addLands`, `startFill`). Une note l'annonce dans le bloc de l'optimiseur (« Si vous comptez ajouter des sorts, mettez-les dans la liste avant ») et le résultat rappelle les terrains ajoutés. Avant, l'optimiseur calculait et répondait sur la liste incomplète. « Créer la manabase » inchangé ; listes de 60 cartes ou plus et Commander : inchangés, résultats identiques à la 4.33. « Collez votre decklist. » passe du haut de la page à l'étape ① Mon deck, sous le titre Decklist.

Télécharger / Download : [Manabase-4.34.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.34.apk)

## 4.33

Accélération ⚡ : réducteurs de coût comptés (Goblin Electromancer, Baral, Medallions, Dragonspeaker Shaman, Heartless Summoning, Foundry Inspector…, 112 cartes détectées automatiquement ; seulement le mana générique ; conditions et compteurs écartés). Herald's Horn, Urza's Incubator, Gathering Stone, Cloud Key : type le plus joué du deck, modifiable (« Cliquez ici pour modifier le type »). Mox Opal, Mox Amber, Mox Jasper comptés quand leur condition est remplie. Un légendaire ne donne jamais deux fois son mana. Base de cartes enrichie des types (+0,5 Mo). Case décochée et decks sans ces cartes : chiffres identiques à la 4.32.

Télécharger / Download : [Manabase-4.33.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.33.apk)

## 4.32

Appli découpée en quatre étapes, dans l'ordre où l'on s'en sert, pour guider qui débute : ① Mon deck · ② Diagnostic · ③ Budget · ④ Améliorer, avec un bouton « Étape suivante » en bas de chaque écran et une barre d'étapes pour aller directement à n'importe laquelle (pas de mode débutant séparé). Sur ordinateur, la liste reste à gauche et l'étape choisie s'affiche à droite ; sur téléphone, un écran par étape. Étape ① : liste, import, position ; mulligans, simulations, accélération, X et MDFC repliés dans « Réglages avancés » ; « Analyser mon deck → » passe au diagnostic. Étape ② : résumé, alertes, sorts, types, land drops, domaine (inchangé ; en deck à domaine, un lien « Accélérer le domaine → » sous l'optimiseur y ramène et l'ouvre). Étape ③ : les trois préréglages en grand avec une phrase chacun, puis « Personnaliser les familles de terrains » avec chaque bloc de familles replié (ouvert d'office s'il contient une alerte). Étape ④ : optimiseur (ouvert par défaut, avec un encadré « Avant de lancer » qui invite à marquer ☆ les sorts à jouer à temps et « ignorer » ceux joués autrement, en général des sorts chers, et un lien vers le tableau des sorts du diagnostic ; même rappel en une ligne au-dessus du tableau ; le champ « Cible des cartes urgentes », qui ne changeait que l'affichage, est retiré : un seul seuil de 75 % pour la phrase « Encore sous… », avec ou sans ★), créer la manabase, terrain de plus, terrains en trop, suggestions, terrains 🔒 ; en Commander, sans optimiseur. Le bloc budget de la 4.31 laisse la place à l'étape ③. Calculs identiques à la 4.31.

Télécharger / Download : [Manabase-4.32.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.32.apk)

## 4.31

Budget visible dès la première page : bloc « Budget des terrains » juste au-dessus de l'optimiseur, avec les trois préréglages (synchronisés avec l'onglet « Terrains suggérés ») et un lien « Personnaliser les familles de terrains ». Liste des sorts plus légère : le gain « une source de plus / un terrain de plus » n'apparaît que quand on déplie le sort. Alerte ⚠ quand un checkland ou un snarl de la liste a moins d'un tiers des autres terrains qui lui donnent le bon type (les fetchs comptent pour les types qu'elles peuvent chercher), ou une battle land moins de la moitié de basiques ; en réglage personnalisé, Checklands ou Snarls cochés avec moins de deux familles ⛰ (hors basiques) : note sur ces familles dans l'onglet des familles et dans le bloc budget de la première page, quelle que soit la liste (utile aussi pour « Créer la manabase »). Le préréglage Économique, sans famille ⛰ par choix de budget, n'affiche pas cette note. Les basiques ne peuvent plus être décochées (et se recochent seules) tant que Prismatic Vista ou Fabled Passage sont cochées (elles cherchent une vraie basique), ou que Checklands, Snarls ou Fetchlands sont cochées avec moins de deux familles ⛰. Pas d'alerte pour fastlands et slowlands (elles ne dépendent que du nombre de terrains, déjà simulé). Nouvelle famille ⛰ « Bilands typées » (bloc des engagées, décochée partout ; cochée, elle est seulement proposée, et le bouton 📌 permet de l'imposer, 1 à 4 exemplaires : d'après les mesures, des basiques font en général mieux pour les checklands) : deux types de base, toujours engagées ; cycling lands d'Amonkhet pour les paires alliées (Irrigated Farmland…), bilands typées sans effet pour les paires ennemies (Sunlit Marsh, Molten Tributary, Haunted Mire, Sacred Peaks, Tangled Islet). Calculs inchangés avec les réglages existants.

Télécharger / Download : [Manabase-4.31.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.31.apk)

## 4.30

Passe de lisibilité. Sous le titre, seulement « Collez votre decklist. ». Le choix des cartes double-face (MDFC) n'apparaît que si la liste en contient. Menu « Suggestions d'amélioration » retiré : les suggestions de terrains donnent toujours la priorité aux cartes peu jouables (c'était déjà le réglage par défaut ; l'optimiseur n'en dépendait pas). Optimiseur : « Terrains proposés » au lieu de « Candidats », plus de mention du domaine. « Repartir de zéro » devient « Créer une nouvelle manabase optimisée » (bouton plein, texte plus court, « (pour arriver à 60) » à côté du nombre de terrains). Textes aérés : une idée par ligne. Calculs inchangés.

Télécharger / Download : [Manabase-4.30.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.30.apk)

## 4.29

« Construire la manabase » complète la liste jusqu'à 60 cartes : en deck 60, le champ « Nombre de terrains » vaut par défaut les terrains de la liste plus les cartes manquantes, soit 60 moins le nombre de sorts (une liste de 59 cartes avec 24 terrains propose 25), avec une note « Votre liste fait N cartes : X terrains par défaut pour arriver à 60 ». Avant, il reprenait le nombre de terrains de la liste, donc un sort retiré sans remplaçant donnait une base de 59 cartes (et l'option « Essayer avec un terrain de plus » ne s'active qu'à 60 pile). Liste de sorts seule : inchangé (37 sorts → 23). Commander et listes de 60 cartes ou plus : inchangé. Accélération ⚡ : Chromatic Lantern rend aussi tous les terrains de toutes les couleurs une fois en jeu (avant, seulement son mana à elle) ; même effet pour Joiner Adept, Prismatic Omen et Dryad of the Ilysian Grove, ajoutées aux accélérateurs détectés (« terrains toutes couleurs »), jamais suggérées. Dès le tour qui suit leur arrivée, un sort passe si les terrains dégagés donnent assez de mana, les couleurs venant des terrains ou du mana en plus (`PRISM`, `prismPay` dans engine.js). Sans ces cartes, ou case ⚡ décochée : calcul strictement identique. Chiffres identiques à la 4.28 sur les 4 decks de test.

Télécharger / Download : [Manabase-4.29.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.29.apk)

## 4.28

Mise à jour depuis l'application Android : à chaque lancement, l'appli lit `version.json` dans le dépôt GitHub (généré par `make_github.py` à partir de `AndroidManifest.xml`) ; si une version plus récente existe, un bandeau « Nouvelle version X disponible » propose **Mettre à jour** (ou Plus tard, ou Quoi de neuf ?). L'appli télécharge l'APK elle-même avec la progression, vérifie qu'il s'agit bien de Manabase en version plus récente, puis ouvre l'écran d'installation d'Android : un clic pour confirmer, réglages conservés (même clé `manabase.jks`). La première fois, Android demande d'autoriser Manabase à installer des applications (permission `REQUEST_INSTALL_PACKAGES`, petit `ApkProvider` qui ne sert que `update.apk`). En cas d'échec, lien pour télécharger l'APK avec le navigateur. Rien ne change sur la page web ni dans les calculs.

Télécharger / Download : [Manabase-4.28.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.28.apk)

## 4.27

Cocher une famille toujours engagée (gainlands, temples, surveil, manlands, bouncelands, bridges) ou les artefacts-terrains dégagés l'impose d'office, avec un seul compteur − / + : un minimum pour toute la famille, de 1 à 12 (4 par défaut), jamais plus de 4 d'un même terrain (en 3 couleurs, 6 surveil = par exemple 4 + 2) ; l'optimiseur choisit la répartition et n'en ajoute presque jamais d'autres de lui-même. À l'inverse, 5 couleurs et duals originales gardent un maximum : « au plus 1 à 4 » pour chaque terrain 5 couleurs, et pour les duals originales un plafond total pour toute la famille, « au plus N en tout dans le deck » (1 à 20, aucun par défaut ; duals déjà dans la liste comprises ; suggestions et optimiseur, `famCaps`/`cfg.caps`) : cochées sans être imposées, elles n'étaient presque jamais proposées face aux dégagées. Le bouton 📌 séparé ne reste que pour les triomes avec types. Sans famille engagée cochée, chiffres et optimiseur identiques à la 4.26.

Télécharger / Download : [Manabase-4.27.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.27.apk)

## 4.26

Accélération ⚡ : avec « Compter l'accélération ⚡ » cochée, la colonne P1 devient « P1 ⚡ » (accélération comprise) et le P1 sans accélération passe dans une dernière colonne à droite, « P1 sans ⚡ » ; tuile « P1 moyen ⚡ ». L'optimiseur (avec « Essayer avec un terrain de plus ») et « Terrains en trop ? » travaillent alors sur le P1 ⚡ (simulation de l'accélération sur la liste modifiée, mêmes mains avant et après), en ne proposant toujours que des terrains : un sort que les dorks et rocks rendent jouable ne pousse plus à ajouter des terrains. Environ 5 fois plus lent dans ce cas ; case décochée, ou deck sans accélération reconnue : calcul et résultats strictement identiques à la 4.25. Les suggestions de terrains restent sur le P1 sans accélération. Pourcentage et écart d'une même cellule gardés sur une ligne (ils pouvaient déborder sur la colonne voisine sur mobile). Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.26.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.26.apk)

## 4.25

Nouvelles familles. Artefacts-terrains dégagés (Ancient Den, Seat of the Synod, Vault of Whispers, Great Furnace, Tree of Tales ; Darksteel Citadel quand on les impose) et engagés (bridges de MH2), imposables jusqu'à 12 au total pour les decks artefacts, jamais plus de 4 d'un même terrain. Bloc « 5 couleurs » tout en bas, une ligne par terrain (Mana Confluence, City of Brass, Gemstone Mine, Exotic Orchard, Forbidden Orchard, Reflecting Pool), jamais coché d'office et hors des 9, car ces terrains passent devant tout le reste dès qu'ils sont cochés ; ⚠ calcul optimiste signalé (vie perdue, 3 utilisations de Gemstone Mine, couleurs adverses d'Exotic Orchard). Réglage « au plus 1 à 4 exemplaires » sur ces terrains et sur les duals originales (prix). Command Tower et Path of Ancestry affichées et proposées seulement en Commander (Command Tower testée d'office, Path of Ancestry si cochée), jamais en 60 cartes. Sans ces familles, chiffres et optimiseur identiques à la 4.24.

Télécharger / Download : [Manabase-4.25.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.25.apk)

## 4.24

Bouton « 📌 Imposer » sur les familles engagées (gainlands, temples, surveil lands, manlands, bouncelands) et les triomes avec types, avec un nombre d'exemplaires de 1 à 4 (4 par défaut). Le calcul ne voit que le mana, pas l'effet (surveil, scry, vie, cycling) : une famille engagée n'était presque jamais proposée face aux dégagées, même jouée pour son effet. L'optimiseur met d'abord les meilleurs terrains de la famille pour les couleurs du deck, un par un, jusqu'au nombre voulu (ceux déjà dans la liste comptent, il peut doubler un même terrain), puis optimise le reste autour ; ces terrains ne sont plus jamais retirés (optimiseur, domaine, « Terrains en trop ? »). « Construire la manabase » les laisse choisir par l'optimiseur. Une famille imposée compte dans les 9. Note et aide « ? » dans le bloc des engagées. Sans famille imposée, chiffres et optimiseur identiques à la 4.23.

Télécharger / Download : [Manabase-4.24.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.24.apk)

## 4.23

Onglet « Terrains suggérés (budget) » revu. Préréglages renommés avec leur budget, prix indicatif à l'unité : « Économique (max 3 €) » (painlands, checklands, slowlands, fastlands, snarls, filter lands, Fabled Passage en dernier), « Intermédiaire (moyenne 5 €) » (shocks, painlands, verges, fastlands, horizon, pathways, checklands, slowlands, Fabled Passage), « No-Limit (…) » (shocks, painlands, verges, pathways, checklands, fastlands, fetchlands, Prismatic Vista ; duals originales montrées haut mais décochées). Plus aucun terrain engagé coché d'office : on les coche pour leur effet. Triomes cochés dans chaque préréglage, utilisés dès 3 couleurs : sans types en Économique, avec types au-dessus. Familles rangées en quatre blocs (dégagées ou sous conditions, engagées avec manlands et bouncelands, fetchs, triomes), flèches à l'intérieur d'un bloc. Jusqu'à 9 familles bicolores cochées, toutes testées (avant : les 5 premières), compteur « x/9 » toujours visible et pastille jaune sur les cochées ; en cas de quasi-égalité, dégagées puis fetchs puis engagées. Prismatic Vista et Fabled Passage grisées, avec un « ? », quand la liste n'a aucune basique. Optimiseur : quand plus de 5 familles ont un terrain pour une paire, un premier tri rapide (un tiers des mains de l'étape de tri) garde les 5 meilleures de la paire, puis la recherche habituelle tourne sans changement (renforcée comprise). Aide « ? » sur l'onglet. Avec les anciens réglages, chiffres et optimiseur identiques à la 4.22 sur les decks de test ; en Commander, seul l'ordre de quelques quasi-égalités change (slowland avant surveil).

Télécharger / Download : [Manabase-4.23.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.23.apk)

## 4.22

Passe de nettoyage des textes et de l'affichage. Réglages : « Valeur de X » masquée tant qu'aucun sort à X n'est dans la liste ; « Cartes double-face sort/terrain (MDFC) » (et « MDFC » dans le tableau des terrains) ; une case « Mulligans simulés » au lieu du menu ; « Suggestions d'amélioration ». Haut de page plus compact : terrains/cartes, P1 et P2 dans une seule tuile, sources et types côte à côte sur mobile. Liste des sorts : petit bouton « ⊘ ignorer » sous le nom, sans déplier la ligne (déplier lance la recherche de terrains pour ce sort) ; légendes des couleurs retirées (liste des sorts et tableau Commander), le « P1 encadré » est expliqué dans « Comment lire les chiffres ». Suggestions de terrains : placées sous l'optimiseur et repliées (ouvertes en Commander, où l'optimiseur n'existe pas), sous-titre court, le détail passe dans le « ? », textes des points 1 à 3 simplifiés. Optimiseur : « Appliquer / Effacer » juste sous le tableau, puis une section « Essayer avec un terrain de plus » (aide « ? ») toujours proposée : le terrain qui aide le plus, chiffré carte par carte sur les mêmes mains à la place d'un sort choisi ou en 61<sup>e</sup> carte (remplace l'ancienne case « Proposer aussi un terrain en 61<sup>e</sup> carte »), avec le coût du deck des deux options ; plafond = formule de Frank Karsten, 19,6 + 1,9 × CMC moyen des sorts, arrondi (hors cartes à coût 0, sorts à domaine et cartes ignorées ; deck de test Domaine : 2,76 → 25), car un terrain de plus est rarement la solution au-delà. Deck landfall (une carte avec « Landfall », marque `lf` ajoutée à la base depuis Forge et la conversion Scryfall, rien d'autre ne change dans la base) : pas de plafond ni de « Terrains en trop ? ». « Terrains en trop ? » passe au pied de l'optimiseur. « Terrains détectés dans votre liste » (où se mettent les 🔒) et « Types de terrain et cibles des fetchs » repliables, repliés par défaut ; nombre de basiques entre parenthèses, « 5 (1) ». Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.22.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.22.apk)

## 4.21.2

Base Scryfall : la section Domaine (et « Accélérer le domaine ») n'apparaissait plus après une mise à jour, car la conversion Scryfall ne repérait pas les cartes à domaine (Scion of Draco comptée à plein coût). Elle les repère maintenant comme extract.py. Avec une base Scryfall, la lecture Scryfall de chaque carte compte (nouvelles cartes, errata) et la base intégrée complète ce qu'elle aurait raté (dork, rock, accélération, domaine) ; les bases déjà importées en profitent sans les retélécharger. Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.21.2.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.21.2.apk)

## 4.21.1

Mise à jour de la base Scryfall réparée : Scryfall ne fournit plus le grand fichier JSON (`download_uri`) mais un fichier JSON Lines compressé (`jsonl_download_uri`, environ 25 Mo). Le bouton et la méthode par fichier lisent maintenant .jsonl.gz, .jsonl et l'ancien .json, en flux (moins de mémoire). Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.21.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.21.1.apk)

## 4.21

« Terrains en trop ? » (point 4 des suggestions, decks de 60 cartes, aide « ? ») : le miroir de la 61<sup>e</sup> carte. L'outil remplace un terrain à la fois par un sort, sur les mêmes mains, en gardant chaque fois celui dont le retrait coûte le moins sur l'échelle de l'optimiseur (★ triples, 🔒 jamais retirés). Il s'arrête quand le coût du deck a monté de plus de 8, qu'une carte passerait sous 90 % (une carte déjà sous 90 % ne doit rien perdre), après 4 terrains, ou à 17 terrains (la mesure ne voit pas le besoin de lancer plusieurs sorts dans le même tour). Il indique aussi le CMC max des sorts à mettre à la place (jouables à temps dans 90 % des parties). Affiché seulement quand des terrains peuvent partir : en pratique, decks à sorts de 1-2 mana. Chiffres identiques sur les 4 decks de test. Bouton « Télécharger la dernière base Scryfall » : si Scryfall renvoie une page web au lieu des données (erreur « Unexpected token '<' »), l'outil essaie la liste complète des fichiers Scryfall, puis dit clairement quelle étape a échoué.

Télécharger / Download : [Manabase-4.21.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.21.apk)

## 4.20

Optimiseur : case « Optimisation renforcée » (cochée par défaut) qui ajoute une seconde passe plus large (12 candidats au lieu de 5) avant de s'arrêter, et les fetchs refusées par la règle des cibles ne prennent plus de place. Sur le deck Domaine de test, coût du deck 333 → 313 (457 → 405 avec 3 cartes ★), calcul environ 3 fois plus long. Le compromis domaine en profite aussi (plus long). Chiffres de l'analyse identiques.

Télécharger / Download : [Manabase-4.20.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.20.apk)

## 4.19

Module Domaine : « Accélérer le domaine » devient en 60 cartes un compromis domaine et jouabilité (l'optimiseur avec une ligne « 5 types aux tours 2 et 3 » comptée comme une carte en 4 exemplaires, ★ et 🔒 respectés, case « ★ Priorité au domaine »), aide « ? » ; l'ancienne recherche « domaine seul » est supprimée, et rien n'est proposé en Commander. « Accélérer le domaine » teste tous les terrains à types de base, cochés ou non (duals originales et Turbulent lands si cochées). Battle lands : 5 paires ennemies ajoutées. Fetchs : la cible quitte la bibliothèque, chaque fetch prend son exemplaire, une fetch sans cible ne produit rien ; les recherches ne laissent jamais plus de fetchs que de cibles. Pictogramme de montagne sur les familles à types de base. Tableau du domaine : ligne « 3 types ou plus » retirée. Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.19.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.19.apk)

## 4.18

Case « Compter l'accélération » en 60 cartes (décochée par défaut, aide « ? ») : colonne « P1 avec accélération » sur les mêmes mains, avec dorks, rocks, enchantements de terrain (Utopia Sprawl…), Arbor Elf, Mox, Lotus Petal et cartes qui mettent un terrain en jeu (Rampant Growth, Cultivate…). Cartes détectées listées, chacune ignorable. Suggestions et optimiseur restent 100 % terrains. Boutons « ? » qui ouvrent une aide courte (accélération, suggestions de terrains, optimiseur avec le tableau des coûts par paliers), en plus des textes déjà présents ; « Comment lire les chiffres » complété. Reflecting Pool, Horizon of Progress et Cactus Preserve ne produisent plus que les couleurs des autres terrains en jeu (avant : 5 couleurs d'office). P1 inchangés sur les decks de test sans ces terrains ; en Commander, seuls les decks avec Horizon of Progress bougent un peu.

Télécharger / Download : [Manabase-4.18.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.18.apk)

## 4.17

Fabled Passage : la basique arrive dégagée à partir du 4e terrain (code `late4` sur la fetch ; avant : comptée comme Evolving Wilds, toujours engagée). Elven Passage comptée dégagée (on suppose qu'un deck Elfes a un Elfe à montrer) ; elle reste hors des suggestions, aucune famille ne la contient. Fabled ajoutée aux familles testées d'office en Commander. Effet léger dans un deck normal, car le modèle suppose déjà qu'on pose la fetch tôt.

Télécharger / Download : [Manabase-4.17.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.17.apk)

## 4.16

8 familles de terrains en plus dans l'onglet budget, décochées partout (duals originales en 7e position du No-Limit) : duals originales, horizon lands, snarls / reveal lands, battlebond, Turbulent lands, manlands, filter lands, bouncelands. Turbulent lands dégagées dès le tour 4 en Commander (avant : toujours engagées). Filter lands calculées pour de vrai (bug : elles comptaient comme des doubles gratuites). Bouncelands comptées prudemment, avec avertissement. Candidats battlebond correctement dégagés en Commander. En Commander, familles pouvant arriver dégagées et triomes testées d'office, familles toujours engagées seulement si cochées. Base Forge du 03/12/2026. P1 des 4 decks de test inchangés (seules les suggestions Commander changent).

Télécharger / Download : [Manabase-4.16.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.16.apk)

## 4.15

Cartes à deux sorts (split, aventure) : la seconde face s'affiche « Ice (Fire // Ice) », « Stomp (Bonecrusher Giant // Stomp) » au lieu de « Fire — Ice », qui laissait croire qu'on lançait les deux. Chaque face était déjà calculée à part ; chiffres inchangés.

Télécharger / Download : [Manabase-4.15.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.15.apk)

## 4.14

Onglet renommé « Terrains suggérés (budget) » / « Suggested lands (budget) » pour qu'on trouve tout de suite le choix du budget.

Télécharger / Download : [Manabase-4.14.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.14.apk)

## 4.13

Import simplifié : bouton « Coller ma liste », ouverture ou glisser-déposer d'un fichier .txt, aide quand on colle un lien Moxfield (import direct par le lien dans l'APK). Chiffres identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.13.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.13.apk)

## 4.12

Interface en anglais : anglais automatique si l'appareil n'est pas en français, sélecteur FR/EN en haut à droite (mémorisé). Chiffres identiques en français sur les 4 decks de test.

Télécharger / Download : [Manabase-4.12.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.12.apk)

## 4.11.1

Pied de page : numéro de version (à mettre à jour à chaque version) et liens de dons PayPal et Ko-fi (ouverts dans le navigateur depuis l'APK).

Télécharger / Download : [Manabase-4.11.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.11.1.apk)

## 4.11

« Construire la manabase » : N terrains à partir des seuls sorts (basiques + familles cochées, puis optimisation).

## 4.10.2

Palier 80-85 % à 2 par point (au lieu de 2,5).

## 4.10.1

Cadenas 🔒 sur les terrains, optimiseur masqué en Commander.

## 4.10

Optimiseur de manabase : cartes urgentes ★, recherche itérative d'échanges de terrains, terrain de plus à la place d'un sort au choix, « Appliquer à la liste ». Chiffres existants inchangés sur les 4 decks de test.

## 4.9.1

Reprise du projet (3/12/2026) : HTML et APK reconstruits depuis les sources, sans changement. HTML identique octet pour octet à la 4.9, résultats identiques sur les 4 decks de test.

Télécharger / Download : [Manabase-4.9.1.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.9.1.apk)

## 4.9

Sélecteur de commandant, case 61e carte corrigée et masquée en Commander.

Télécharger / Download : [Manabase-4.9.apk](https://github.com/youdontknowmu/munabase/raw/main/versions/Manabase-4.9.apk)

## 4.8

Urborg / Yavimaya, Smothering Tithe.

## 4.7

Tableau Commander : retard moyen, rocks et dorks détectés. Battlebond dégagés en Commander.

## 4.4-4.6

« Accélérer le domaine » : bouton, triomes et bilands séparés, classement domaine + jouabilité (un échange gagnant-gagnant doit toujours passer devant).

## 4.3

Tri-lands sans type en Économique.

## 4.1-4.2

Parties sur 10 commencées avec une bonne main, à 7, 6 ou 5 cartes.

## 4.0

Nouvelle échelle de couleurs, P1 encadré quand les deux problèmes se cumulent.

## 3.9

« + » sous 76 % seulement à partir de 3 mana. Option 61e carte.

## 3.8

Fourchette de terrains réglable, 1er mulligan gratuit.

## 3.7

Mulligans simulés : l'outil était trop pessimiste sans eux.

## 3.6

Seuils des signaux : 90 % (2 mana et moins) / 85 % (3 mana et plus).

## 3.5

Règle du « + » alignée sur celle du point 3 (cas Questing Beast).

## 3.4

Top 5 / réserve / badges dans l'onglet.

## 3.3

Les terrains suggérés deviennent des cibles de fetch (erreur de calcul corrigée).

## 3.2

Point 3 « Cartes les plus limitées par le nombre de terrains ».

## 3.1

Liste « aide » triée par gain × poids (Shardless Agent remonte).

## 3.0

Couleurs d'abord, nombre de terrains ensuite.

## 2.9

Couleurs classées sur le gain au-delà d'un terrain quelconque (les 4-drops limités par les terrains tiraient vers rouge/vert).

## 2.8

Suggestions regroupées par combinaison de couleurs, premier tri plus précis (le bruit inversait le classement).

## 2.7

Une seule couleur entourée, demandé pour la lisibilité.

## 2.6

Rond et « + » affichables ensemble.

## 2.5

Ordre fixe des cartes : mêmes chiffres sur PC et téléphone.

## 2.4

Nouvel ordre de la page, types de terrain en haut.

## 2.3

Préréglages Économique / Intermédiaire / No-Limit, mode Commander, 5 000 mains par défaut.

## 2.2

4 familles par combinaison, familles fetchlands et fetchs de basiques.

## 2.1

Onglet « Terrains suggérés » : familles cochables et classables.

## 2.0

Section « Types de terrain » et cibles des fetchs. Correction du départage des égalités (seuil de 0,15 pt).

## 1.9

Section « Suggestions de terrains » en 2 blocs clairs.

## 1.8

Test direct de vrais terrains : l'outil proposait Karplusan Forest à tort, car il choisissait la paire couleur par couleur. Domaine replié.

## 1.7

Objectif « priorité aux cartes peu jouables », cartes ignorées, section Domaine.

## 1.6

Détail par carte : quoi ajouter, quoi retirer.

## 1.5

Échanges avec painland, puis shockland, puis basique pour la paire limitante (decks avec peu de basiques).

## 1.4

Échanges de terrains (remplacement par des basiques).

## 1.3

Symbole entouré / « + » par sort, bilan « ce qui aiderait ».

## 1.2

Conditions des cibles de fetch évaluées main par main.

## 1.1

Fetchs : couleurs dégagées / engagées selon les cibles.

## (entre 1.0 et 1.1)

Verges : seconde couleur seulement si un terrain du bon type est en jeu (plus juste que « à partir du T2 »). Import de la base Scryfall par fichier. Fichier HTML autonome. APK avec import Moxfield.

## 1.0

Première page : base Forge, P1/P2 Monte-Carlo, terrains conditionnels, fetchs, correction manuelle des entrées, écarts entre analyses.
