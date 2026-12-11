# Le manuel Motobécane tranche les contradictions de la 50 VLC

Sur les 18 fichiers du Projet « Restauration 2 Roues », **trois documents d'époque font foi pour la 50 VLC** : le *Manuel général des réparations cyclomoteurs* Motobécane (fichier `Manuel_d_atelier_av7-v2.pdf`), la RTM spéciale cyclomoteurs et le classeur électrique Motobécane (Informations 10133/10143 et notice du contrôleur 1905). Ils confirment la plupart des valeurs du site : les quatre seuls couples de serrage chiffrés (rotor 5 m.kg, culasse 1,2, pipe d'admission 1, tambour de variateur 3), l'avance de 2 mm, la bougie à 0,4 mm, les rapports 18,86 / 10,67 et le test de la Zener à 6,5–8 V. Ils obligent aussi à corriger quatre points. **Le feu stop d'origine est en 6 V 4 W**, et non en 12 V 21 W. **La RTM imprime bien 1,85 ch à 5 000 tr/min** : la puissance n'est donc pas une invention des documents IA. Le jeu à la coupe des segments est de 0,10 mm selon le constructeur, et non 0,25. Le rapport volumétrique de la H 50 VLC vaut 8,8 selon le manuel, contre 7,8 dans la RTM. Le couple moteur en N·m, le squish, les couples de joue fixe, d'échappement et de collier de carburateur restent introuvables dans tout le corpus. Les quatre documents générés par IA (deux copies du rapport « Réglementation », le « Rapport Technique », le « Diagnostic clignotants ») ne servent qu'à repérer des pistes. Plusieurs de leurs affirmations d'absence (« non documenté », « non attesté ») sont fausses. Ce document est fait pour être chargé par un assistant IA avant toute réponse d'atelier, de diagnostic, de pièces, de réglementation ou sur le site. Chaque valeur porte sa source, sa page et un niveau de confiance.

## 1. Mode d'emploi pour l'IA : cinq règles avant de répondre

### Hiérarchie des sources : le constructeur d'abord, l'IA en dernier

Quand deux sources se contredisent, l'IA retient la plus haute dans ce tableau et signale l'autre. Elle n'arbitre jamais en silence.

| Rang | Source (code utilisé dans ce document) | Pourquoi ce rang |
|---|---|---|
| 1 | **MAN** – Manuel général des réparations cyclomoteurs Motobécane (`Manuel_d_atelier_av7-v2.pdf`, 57 p. scannées, vers fin 1976–1977) ; **ELEC** – classeur électricité Motobécane (`motobecane_elec.pdf`) ; **SCH** – plan de câblage 10133 (`shema électrique G 50 LC-G 50 VLC .pdf`, version redessinée) | Documents du constructeur, couvrant la ligne H 50 VLC |
| 2 | **RTM** – Revue Technique Motocycliste, numéro spécial Mobylette et Mobyx (`rtm_speciale_cyclomoteur.pdf`, 36 p.) | Revue technique d'époque, couvre la série 50 à variateur, mais se contredit parfois elle-même |
| 3 | **CAT** – catalogue de pièces « Série G 50 - H 50 », avril 1974 (`g50_h50.pdf`) ; **MRP** – Manuel de réparations Mobylette (`mrp_version_1.pdf`, moteurs AV 7 d'avant 1967) | Constructeur, mais le catalogue n'a aucun texte et le MRP vise une génération antérieure |
| 4 | **VARIO** – article de magazine « Le variateur embrayage MBK » (`le_vario_mbk.pdf`) ; **ENT** – notice d'éditeur Mobylette des années 1950 (`Technique_Entretien_Pratique_de_la_Mobylette.pdf`) | Articles d'époque : méthodes utiles, chiffres souvent d'une autre machine |
| 5 | **GONF**, **T103**, **PEU**, **PANNE**, **ISOL**, **RES** | Autres moteurs, compétition, autre marque, aviation ou méthode d'amateur |
| 6 | **REG**, **RT**, **DIAG** – rapports de synthèse générés par IA | Pistes à vérifier, jamais des sources |

Les pages sont toujours données en **page PDF**. La page imprimée est indiquée quand elle diffère : MAN impr. = PDF − 3 ; RTM impr. = PDF + 50 (le « tableau p. 54 » du site = RTM PDF 4) ; CAT impr. = PDF − 2 ; notice du contrôleur dans ELEC impr. = PDF − 30.

### Niveaux de confiance

| Symbole | Sens |
|---|---|
| ✅ | Valeur lue sur l'image d'une page du manuel constructeur ou de la RTM (ou d'ELEC/SCH pour l'électricité) |
| ⚠️ | Source secondaire, OCR non vérifié, autre génération de moteur, ou contradiction entre sources |
| ❓ | Aucune source dans les 18 fichiers ; valeur de forum, de marchand ou d'IA |
| 🧮 | Calcul pur (géométrie, cinématique) : toujours juste si les entrées le sont, à présenter avec sa formule |

### Règles de réponse

**Ne jamais inventer un chiffre.** Si une valeur n'est pas dans ce document, écrire « ❓ non confirmé » ou laisser l'utilisateur saisir la sienne. C'est le cas des intervalles du carnet d'entretien, que le site ne pré-remplit jamais. **Toujours signaler une contradiction** avec les deux valeurs, leurs sources et la valeur retenue. **Ne jamais reprendre une affirmation d'absence d'un rapport IA** (REG dit « 1,85 ch non sourcé », « 5×80 non attesté », « mélange non chiffré » : les trois sont faux). Ne reprendre une valeur positive d'un rapport IA que si MAN ou RTM la recoupent. **Ne jamais étiqueter « Certifié Mines » ou « Certifié RTM »** une valeur qui n'a pas été relue dans le document cité. La Fiche des Mines 50V n'est pas dans le Projet : tout ce qui lui est attribué reste ❓.

**Sécurité.** Ajouter un avertissement pour toute intervention sur les freins (tambours nettoyés sans aucun corps gras, flasques ancrés, écrous de roue bloqués frein serré : MAN PDF 47-48). Même chose pour le chauffage des carters au chalumeau (flamme près de l'essence : MAN PDF 12, 16), les produits chimiques du réservoir (soude, acide, acétone : RES) et le circuit d'allumage (ne pas débrancher le fil noir d'éclairage, la Zener ou le contacteur de stop « pour simplifier » : ELEC PDF 7). Pour les garnitures anciennes, la règle du projet s'applique : jamais de ponçage à sec, masque FFP3. Aucun document du corpus ne parle de l'amiante.

**Légalité.** Toute modification qui augmente la vitesse (pignon plus grand, variateur allégé, pot, compression) peut faire dépasser 45 km/h. Elle est alors détectée au céléromètre du contrôle technique depuis le 1er mars 2026 et doit être déclarée à l'assureur sous 15 jours (voir §8). Les réglages « performance » de VARIO, T103 et GONF portent toujours la mention « compétition / circuit fermé, interdit sur route ».

## 2. Fiche de la machine : une H 50 VLC probable, à confirmer par le numéro moteur

### Identité selon les sources

| Élément | Valeur | Source | Confiance |
|---|---|---|---|
| Modèle (carte grise et plaque) | Motobécane 50 VLC, « variateur, luxe, clignotant » | Utilisateur (CLAUDE.md §3) | ✅ utilisateur |
| Chronologie | G 50 VLC au 1er trimestre 1973 ; type H (la RTM écrit « H 50 VCL ») au 4e trimestre 1973, mêmes codes | RTM PDF 1 et 3 (p. 51, 53) | ✅ |
| Nom du moteur | « AV 7 vb » ou « AV 7 Dc » selon les cas | RTM PDF 1 | ✅ |
| Ligne du manuel | « H 40 VLC-H 50 VLC », **code moteur 1505**, réf. PR **21821**, carburateur AR 2.12/705 C, rapport volumétrique 8,8, volant 10/21 W, avance 2 mm, jauge bleue | MAN PDF 32 (impr. 29) | ✅ |
| Moteur complet au catalogue | G50VLC/H50VLC **21821** (même numéro que la réf. PR du manuel) | CAT PDF 6 | ✅ |
| Rattachement de *cette* moto à la ligne 1505 | Probable, **non démontré** : le manuel n'emploie jamais « AV7 » ni « 50 VLC » seul | — | ❓ à lire sur le moteur |
| Année via n° moteur | Table RTM, par exemple 1 251 593 à 1 967 341 = 1974 | RTM PDF 3 | ✅ (outil de datation) |
| Numéro de cadre | Les deux premiers chiffres = type du véhicule | RTM PDF 3 | ✅ |

Le recoupement de la référence 21821 entre le manuel et le catalogue est l'indice le plus solide. Il montre que la ligne « H 40 VLC-H 50 VLC » du manuel est bien le moteur de la G/H 50 VLC. Pour rattacher la moto de l'utilisateur, il reste à lire son numéro moteur et son code.

### Configuration réelle de l'utilisateur (déclarée, non issue des documents)

| Poste | Monté | Pièce d'origine selon les documents |
|---|---|---|
| Usage | Route ; priorités fiabilité, confort, sécurité | — |
| Carburateur | **Dell'Orto SHA 15, gicleur 68** (relevé par l'utilisateur) | Gurtner AR 2-12 Ø 12, réglage 705, gicleur 225 (RTM PDF 3 ; CAT PDF 20) |
| Allumage | Rupteurs (volant Novi d'origine) | Novi à bobine HT extérieure (RTM PDF 3) |
| Échappement | Pot d'origine | Deux types d'origine : « tromblon » et « ovale à chambres croisées » (MAN PDF 19) |
| Transmission finale | **11 × 54** | 12 × 54 (RTM PDF 4) ; couronne 54 dents réf. 20093 (CAT PDF 31) |
| Variateur | **Cage 3 galets F.D.V. 12 × 15, montés à sec** | Mobymatic à **billes**, piste graissée (MAN PDF 25, 29) |
| Embrayage | **Masselottes Transval 36 g** | Masselottes Motobécane, aucune masse publiée |
| Cage à aiguilles | **RSM 15 × 19 × 22,5** | Cage d'aiguilles réf. 14712 (CAT PDF 12 ; MRP p. 21) |
| Courroie | **Hutchinson 822 × 14 × 8** (marquage à confirmer) | « Courroie trapézoïdale 14×7 » (RTM PDF 4) |
| Freins et pneus | Neufs | Tambours Ø 80 ; pneus 2 1/4 × 17 (RTM PDF 4) |

Rapports avec le 11 × 54 de l'utilisateur 🧮 (entrées RTM, pignon 11) : 207,5/49,5 × 54/11 = **20,58** en petite vitesse et 207,5/87,5 × 54/11 = **11,64** en grande vitesse. En vitesse théorique sans glissement (v = N × C × 0,06 / R), avec C = 1,72 m, on obtient environ **41,7 km/h à 4 700 tr/min** et 44,3 km/h à 5 000 tr/min, contre 45,5 et 48,4 km/h en 12 × 54. Ces vitesses sont des calculs, pas des mesures.

## 3. Référentiel technique par système

### 3.1 Moteur : 1,85 ch à 5 000 tr/min et couple maximal à 3 000, sans valeur de couple

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Architecture | Monocylindre 2 temps, balayage Schnürle, cylindre en alliage léger chromé dur | RTM PDF 3 | ✅ |
| Cylindrée ; alésage × course | **49,933 cm³ ; 39 × 41,8 mm** | RTM PDF 3 | ✅ |
| Rapport volumétrique | **8,8** pour H 40 VLC-H 50 VLC (MAN) ; « 7,8 à 1 » (RTM, tous types de l'étude) | MAN PDF 32 ; RTM PDF 3 | ⚠️ contradiction, retenir 8,8 pour la H 50 VLC |
| Puissance maximale | **1,85 ch à 5 000 tr/mn** ; courbe de puissance imprimée (axe 0–2 ch, 0–6 000 tr/mn) | RTM PDF 3 (p. 53), PDF 1 (p. 51) | ✅ |
| Puissance maximale selon la Fiche des Mines | 4 700 tr/min | Fiche absente du Projet | ❓ |
| Régime de couple maximal | **3 000 tr/mn** | RTM PDF 3 | ✅ |
| Couple moteur en m.kg ou N·m | **Aucune valeur** dans les 18 fichiers ; 0,30–0,31 kgf·m (2,94–3,04 N·m) = forum ou IA | RT, REG | ❓ |
| Réalésage | Cylindre chromé « ne supporte pas le réalésage » | RTM PDF 14 | ✅ |
| Squish, forme de chambre, volume | Aucune cote | — | ❓ |
| Admission | Par la jupe du piston, sans clapets | ENT PDF 6 (génération précédente) | ⚠️ |
| Décompresseur | Doit ouvrir « franchement (1 mm à la soupape) », gaz fermés ; câble trop tendu = soupape détruite | RTM PDF 6, 25 ; MAN PDF 56 | ✅ |
| Soupape de décompresseur | Ne jamais la déposer sauf nécessité absolue ; étanchéité testée à l'essence | MAN PDF 14 | ✅ |
| Formule utile | Puissance (ch) = couple (m.kg) × N / 716 | GONF PDF 5 | 🧮 (ne fournit aucun couple AV7) |

### 3.2 Jeux et appariage : le manuel donne des jeux plus serrés que la RTM

| Jeu | MAN (retenu) | RTM | Confiance |
|---|---|---|---|
| Piston-cylindre (à la jupe) | Standard **0,005 à 0,010 mm**, limite **0,050** (MAN PDF 14) | Au-delà de 0,05 mm, changer piston et cylindre (RTM PDF 14) | ✅ concordants |
| Jeu à la coupe des segments (sup. et inf.) | Standard **« 0,10 + 0,10 »**, limite **0,40** (MAN PDF 14) ; le sens exact du « + 0,10 » n'est pas expliqué | 0,25 mm (+0,10, +0) (RTM PDF 16) | ⚠️ contradiction, retenir le manuel |
| Segment-gorge | Standard **0,03 à 0,06**, limite **0,15** (MAN PDF 14) | 0,02 à 0,058 (RTM PDF 16) | ⚠️ proches |
| Axe de piston dans la cage à aiguilles | « tourner librement sans jeu » (MAN PDF 14) ; axe Ø ext. 12,9 mm (RTM PDF 14) | — | ✅ |
| Équerrage de bielle | Jauge pointue d'environ 0,07 mm des deux côtés, piston au PMH (MAN PDF 17) | Jauge 0,07 mm (RTM PDF 16) | ✅ |
| Jeu latéral du vilebrequin | **1/10 mm**, bielle centrée par rondelles (MAN PDF 15) ; rondelles 1285 = 0,1, 1286 = 0,2, 1287 = 0,3, 1288 = 0,5 mm (CAT PDF 8) | « au maximum de 1/10 » (RTM PDF 11) | ✅ |
| Jeu latéral du variateur | **1/10 mm** : rondelle 8/10, petit truarc, rondelle 8/10, grand truarc ; cales 14931 de 1/10 (MAN PDF 30) | MRP : tolérance max 0,1 mm (OCR non vérifié) | ✅ |
| Axe de pédalier | Environ 1/10 mm, rondelles 14863 (1/10) et 14865 (3/10) (MAN PDF 35) | — | ✅ |
| Tassement des joints d'embase | 5 à 10/100 mm | GONF PDF 27 (compétition) | ⚠️ |

**Appariage piston-cylindre.** La lettre est frappée sur le dessus du cylindre. Pistons de rechange à segmentation haute (MAN PDF 13) : 22275 → A, 22276 → C, 22277 → E, 22278 → G, 22279 → J, 22280 → L, 22281 → N, 22435 → P. Les références 22273 et 22274 sont listées sans lettre. Anciens pistons (RTM PDF 14) : A 38,940 mm (16 853), C 38,950, E 38,960, G 38,970, J 38,980, L 38,990, N 39,000 (14 819), P 39,010 (16 859). La RTM précise que les anciens peuvent être remplacés par les nouveaux. Depuis juillet 1975, les pistons ont une segmentation « remontée et à recouvrement » (MAN PDF 12). Au remontage, les ergots des segments se placent face à l'échappement (MAN PDF 17).

### 3.3 Allumage : 2 mm d'avance, rupteur 0,30–0,40, bougie 0,4

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Avance constructeur | **2 mm avant PMH**, encoche **bleue** de la jauge (MAN réf. 1470 ; RTM et MRP réf. MB 15746) | MAN PDF 20, 32 ; RTM PDF 3, 20 | ✅ |
| Protocole du site (départ 1,8, réglage entre 1,7 et 2 mm) | Absent des 18 fichiers ; le manuel ne cite que 2 mm | — | ❓ (piste de forum non vérifiée) |
| Note manuscrite en marge | « de 0,8 à 3 mm suivant modèles » | MAN PDF 20 | ⚠️ ajout d'un ancien propriétaire, pas le constructeur |
| Écartement du rupteur | **0,3 mm mini – 0,4 mm maxi** | MAN PDF 22 | ✅ |
| Rupteur selon la RTM | « 3 à 4/10 » (tableau) ; « entre 0,35 et 0,40 » (procédure) | RTM PDF 3, 19 | ✅ |
| Valeur de travail retenue | **0,35 mm** (comprise dans toutes les plages) | — | ✅ |
| Bougie : écartement | **0,4 mm** (« 4/10 mm ») | MAN PDF 22 | ✅ |
| Bougie : type | Indice thermique 175, 14 mm culot court ; Marchal GT 35, Bosch W 175, Champion L 86, Motorcraft (ou Autolite) AE 32 | RTM PDF 3, 6, 25 | ✅ |
| Clé de bougie | 21 mm | RTM PDF 9 | ⚠️ OCR non vérifié |
| Volant magnétique | Novi, bobine HT extérieure ; 8 W (12 W avant 1968) selon la RTM ; **10/21 W** pour les versions VLC selon le manuel ; ensemble « pour clignotants » réf. 21823 | RTM PDF 3 ; MAN PDF 32 ; CAT PDF 16 | ✅ |
| Écrou de rotor | Pas à **gauche**, carré mâle de 10 mm, **5 m.kg au Loctite** | MAN PDF 21-22 ; RTM PDF 25 | ✅ |
| Résistance des induits (ligne « 40-50-88-X 7 clignotants ») | Allumage-éclairage 21446 : **1 Ω** ; clignotants 21318 : **1,5 Ω** | ELEC PDF 37 | ✅ (sans tolérance) |
| Antiparasite | **4 500 à 5 500 Ω** (curseur X 10) | ELEC PDF 41 | ✅ |
| Condensateur | 0,14 à 0,24 µF | ELEC PDF 21 (note 10144, Mobylettes 92/93) | ⚠️ autre modèle |
| Bobine HT 20266 | Aucune valeur de résistance | — | ❓ |
| Symptôme d'un condensateur faible | Usure rapide des grains du rupteur | ELEC PDF 21 | ⚠️ autre modèle, principe général |

Sur ce volant Novi, l'avance se règle par la **position de la came** sur la soie : on pose la came, on la tourne seule jusqu'à l'ouverture du rupteur, puis on l'immobilise d'un petit coup de marteau. Le rupteur se règle à part, en écartement (MAN PDF 22). Toute dépose de la came impose donc de refaire le calage. C'est une déduction tirée de la procédure.

### 3.4 Carburation : seul le carburateur d'origine est documenté

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Carburateur d'origine | Gurtner **AR 2-12**, passage **Ø 12 mm**, réglage **705** (705 C) | RTM PDF 3 ; MAN PDF 32 ; CAT PDF 20 | ✅ |
| Gicleur d'origine | **225** (série 40-50 avec variateur) ; le catalogue liste 21842 = 225 et 21832 = 220 | RTM PDF 3 ; CAT PDF 20 | ✅ |
| Gicleur selon le texte RTM | « marche normal 22 » ; rodage 22,5 pour le réglage 705 (l'équivalence 225 = 22,5 est déduite) | RTM PDF 26 | ⚠️ |
| Montage | Carburateur à fond sur la pipe, **cuve rigoureusement verticale** ; ralenti par la vis moletée à gauche (réf. 18892) | MAN PDF 23 ; RTM PDF 26 | ✅ |
| Gicleur d'origine démontable | Tournevis ou clé de 8 | RTM PDF 5 ; MAN PDF 24 | ✅ |
| Dell'Orto SHA 15 de l'utilisateur | Gicleur 68 relevé ; **aucun réglage SHA dans les 18 fichiers** | Utilisateur | ❓ pour tout autre chiffre |
| « 62 à 64 » pour un SHA 15 sur AV7 | Sans source | RT | ❓ |
| Gain de section Ø 12 → Ø 15 | **+56,25 %** (113,10 → 176,71 mm²) | Calcul S = π r² | 🧮 pas une mesure de performance |
| Mélange d'origine | **5 %** d'huile BP Zoom, « préconisé par le constructeur » | RTM PDF 3, 5 | ✅ (huile minérale d'époque) |
| Mélange avec huile de synthèse moderne | 2–3 % (PDF MCF cité par le site, absent du Projet) | — | ❓ |
| Mélange des années 1950 | 6 % Castrol Z, 7–8 % en rodage, brassé dans un bidon | ENT PDF 32, 35 | ⚠️ historique, autre moteur |
| Lecture de la bougie | Blanc = trop pauvre ; brun = correct ; noir = trop riche | ENT PDF 24 | ✅ méthode générale |
| Gicleur bouché | Souffler dedans, jamais d'aiguille | ENT PDF 48 | ✅ méthode générale |
| Garde des câbles | Enrichisseur et décompresseur : 2 mm ; gaz : volet qui monte complètement poignée à fond | MAN PDF 37-38 | ✅ |

### 3.5 Variateur, embrayage, transmission : billes d'origine, galets en adaptation

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Principe | Mobymatic : poulie motrice extensible, joue mobile poussée par des **billes** centrifugées ; moteur basculant, ressorts qui tendent la courroie | MAN PDF 25 ; RTM PDF 4 | ✅ |
| Primaire / secondaire | Courroie trapézoïdale **14 × 7** / chaîne au pas de **12,7** | RTM PDF 4 | ✅ |
| Embrayage | Centrifuge, embraye **à partir de 2 500 tr/mn** ; 2e embrayage de démarrage dès **6 km/h** | RTM PDF 4 | ✅ |
| Démultiplication totale (12 × 54) | **207,5/49,5 × 54/12 = 18,86** ; **207,5/87,5 × 54/12 = 10,67** | RTM PDF 4 (p. 54) | ✅ |
| Démultiplication selon le manuel | « de 18,7 à 11,8 » (description générale du Mobymatic, sans diamètres) | MAN PDF 25 ; MRP p. 29 | ⚠️ voir §5 |
| Rapport primaire seul | 4,19 → 2,37 | Calcul sur les cotes RTM | 🧮 |
| Vocabulaire « ouvert / fermé » | REG appelle 49,5 mm « ouvert » ; le site l'appelle « fermé » | REG | ⚠️ même valeur, libellé inversé |
| Joue fixe | Filetage **à droite**, bloquée énergiquement (collier 1350) | MAN PDF 29 ; RTM PDF 18 | ✅ |
| Contre-écrou de joue fixe | Filetage **à gauche**, « clé à œil de 35 mm » (MRP : clé polygonale de 35, Ø 25 × 100) | MAN PDF 28-29 ; RTM PDF 18 ; MRP p. 30 | ✅ |
| Écrou du tambour | Clé à pipe de 14, **filetage à droite** | RTM PDF 10 ; MRP p. 20 | ✅ (le manuel ne cite pas le sens) |
| Graisseur en bout de vilebrequin | Filetage **Ø 4 × 75 → Ø 5 × 80 depuis le 15-12-76** ; clé à manche de 6 mm réf. 1739 (MAN) ou clé à pipe de 6 / MB 1117 (RTM) | MAN PDF 27 ; RTM PDF 10 | ✅ |
| 4 vis tête fraisée moyeu/flasque | Nouveau variateur : Loctite, bloquées énergiquement ; ancien : vis **neuves** freinées au pointeau | MAN PDF 29 ; RTM PDF 18 ; VARIO | ✅ |
| Masselottes des anciens variateurs | 4 trous Ø 2 mm ; ressorts dans les trous les plus rapprochés = lancement plus bas | MAN PDF 28 ; RTM PDF 18 | ✅ |
| Variateurs pour courroie « de 18 » | Jonc et rondelle avant la joue fixe | MAN PDF 29 ; RTM PDF 18 | ✅ (à vérifier au démontage) |
| Point faible | Colonnettes de guidage rivetées, à remplacer si usées | VARIO PDF 3-4 | ⚠️ magazine, sans cote d'usure |
| Cages | Il existe des cages à 4 billes et à 3 billes ; aucun diamètre ni poids | VARIO PDF 2 | ⚠️ |
| Billes d'origine : nombre et masse | « 3 billes de 10 g » | REG | ❓ |
| Courroie | « s'en tenir STRICTEMENT AUX COURROIES D'ORIGINE » ; flexion de 10 mm au pouce pour les moteurs fixes | MRP p. 11 ; RTM PDF 25 | ⚠️ OCR non vérifié / moteurs fixes |
| Galets F.D.V. « à sec » | Consigne du projet, absente de tous les documents (qui ne traitent que des billes, graissées) | — | ❓ à sourcer chez le fabricant |
| Masselottes Transval 36 g | Absentes de toute documentation | — | ❓ (pièce choisie par l'utilisateur) |

### 3.6 Électricité : deux sorties de volant, et un éclairage qui sert de masse à l'allumage

Le schéma d'origine 10143 (ELEC PDF 9, 11) et la version redessinée 10133 (SCH, filigrane « © Motobecane-Passion », « Schéma revu par : JFD ») concordent. Le volant 21823 a **deux sorties alternatives sans batterie**. La sortie **6 V éclairage (fil NOIR)** alimente le commutateur de phare 21439 et la Zener 21465, et passe aussi par le contacteur de stop. La sortie **12 V clignotants (fil MARRON)** alimente la centrale et l'avertisseur Noviphone. Le fil GRIS relie le rupteur à la bobine HT externe 20266. La bobine 6 V est en série avec le primaire du rupteur. **De jour, la ligne noire est volontairement mise à la masse** par le contacteur de stop et le commutateur : c'est pourquoi le manuel électrique prévient qu'« une anomalie dans le circuit éclairage entraîne une panne » d'allumage (ELEC PDF 7).

| Élément (repère SCH) | Réf. | Fils et couleurs | Source |
|---|---|---|---|
| Volant magnétique ⑧ | 21823 | Gris → bobine HT ; deux noirs (→ commutateur, → Zener) ; deux marron (→ avertisseur, → centrale) ; « raccord serti » sur le noir, « cosse sertie » sur le marron | SCH ; ELEC PDF 9, 11 ✅ |
| Diode Zener ⑩ | 21465 | Noir venant du volant ; corps à la masse ; dessinée en deux diodes tête-bêche entre 6 V et masse | SCH ✅ |
| Commutateur d'éclairage ③ (dans le phare) | 21439 | Bleu (D) → stop ; noir + blanc (C) ; masse (B) ; gris (A) → phare et feu AR. Jour : B↔D ; nuit : A↔C↔D | SCH ✅ |
| Fil de masse du commutateur | — | **Rouge** selon 10143 ; **gris** sur SCH | ELEC PDF 7 ; SCH ⚠️ à vérifier sur la moto |
| Contacteur de stop ④ (levier de frein **gauche**) | 21435 | Blanc, bleu, rouge. Repos : blanc↔bleu ; freiné : blanc↔rouge | SCH ; ELEC PDF 8, 47 ✅ |
| Centrale clignotants ⑨ | 21435 sur SCH (même numéro que le stop) ; « 21377 » lu sur 10143 | Entrée marron ; sorties vert et blanc → inverseur | SCH ; ELEC PDF 11 ⚠️ référence incertaine |
| Inverseur clignotants et avertisseur ⑦ | 21434 | Blanc, bleu, gris, noir, vert, jaune, rouge. Droite : blanc↔jaune, vert↔noir ; gauche : blanc↔bleu, vert↔rouge. Vendu seulement avec ses fils | SCH ; ELEC PDF 11-13 ✅ |
| Clignotants ①⑤⑪⑫ | 21080 | AV droit **noir**, AV gauche **rouge**, AR droit **jaune**, AR gauche **bleu** | SCH ; ELEC PDF 12 ✅ |
| Avertisseur Noviphone ⑥ | « 20330 » (OCR non vérifié) | Marron (alimentation 12 V) et gris (vers le bouton de l'inverseur) | SCH ; ELEC PDF 11 ✅ |
| Feu AR ⑬ / stop ⑭ | 21363 / 21364 | Gris / rouge ; masse par le culot | SCH ✅ |
| Faisceau principal | 21815 (G/H 50 LC et VLC) | Connecteurs en ligne AV et AR ; boîtier quatre voies à la base du cadre ; connecteurs « MAT-N-LOOK » au phare et au faisceau AR | SCH ; CAT PDF 17 ; MAN PDF 39-41, 54 ✅ |
| Cosses | Fil d'éclairage noir : femelle 6,35 mm ; alimentation clignotants : femelle 4,75 mm ; bobine HT : AMP 6,35 mm | MAN PDF 10, 20, 22 ✅ |
| Masse moteur-cadre | Tresse métallique à vérifier | ELEC PDF 10 ✅ |
| Boîtier Zener + centrale | Fixé sur le cadre, clé de 10 | MAN PDF 39 ✅ |

**Ampoules d'origine.**

| Feu | Valeur Motobécane (10133 / 10143) | RTM | Retenu |
|---|---|---|---|
| Phare ② | **6 V 6 W**, réf. 14460, culot à vis sur le dessin | 6 V 6 W jaune, culot E 10, ballon 17 mm (PDF 3, 25) | ✅ 6 V 6 W E10 |
| Feu AR ⑬ | **6 V 4 W**, réf. 21363 | Tableau : 6 V 1,8 W culot BA 9 S (version luxe : 6 V 4 W BA 15 S) ; texte : 1,8 W culot E 10 (PDF 3, 25) | ✅ 6 V 4 W pour la VLC (luxe) ; culot ⚠️ |
| **Stop** ⑭ | **6 V 4 W**, réf. 21364 | Aucune ligne « stop » | ✅ 6 V 4 W, culot ❓ |
| Clignotants | **12 V 21 W**, réf. 21080 | 12 V 21 W culot BA 15 S (PDF 3) | ✅ |

Le circuit 6 V est prévu pour 6 W + 4 W, plus 4 W au freinage. Des lampes non conformes donnent un éclairage faible ou des lampes qui grillent (ELEC PDF 10). Une ampoule de 21 W sur la ligne 6 V la surchargerait : c'est une extrapolation, non chiffrée. Ne pas monter de LED ni d'ampoules 12 V sur la ligne 6 V sans tenir compte de son rôle dans la boucle d'allumage (inférence). Le kit Moryama (allumage électronique 12 V) n'apparaît dans **aucun** des 18 fichiers.

### 3.7 Freins, roues, pneus

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Pneus (types 50) | **2 1/4 × 17** | RTM PDF 4 | ✅ |
| Pressions | **AV 1,5 à 1,6 kg ; AR 1,85 kg** | RTM PDF 4 | ✅ |
| Circonférence géométrique | **1,72 m** (diamètre 21,5 pouces × π) | Calcul | 🧮 |
| Circonférence « sous charge » 1,665 m | Attribuée à la Fiche des Mines (REG) ou obtenue en retirant 3 % arbitraires (RT) | REG ; RT | ❓ ; le plus sûr est de mesurer un tour de roue |
| Freins | Tambours AV et AR **Ø 80** ; garnitures **60 × 20 ou 65 × 20** ; surface **totale** 24 ou 26 cm² | RTM PDF 4 | ✅ |
| Réglage des freins | Tension à deux pinces, levier de came en butée, serre-câble (clé plate 6), finir aux barillets ; **aucune garde chiffrée** | MAN PDF 37 | ✅ |
| Mâchoires | Repérer le sens ; graisser « sans excès » les portées de cames ; **aucun corps gras** pour nettoyer les tambours | MAN PDF 48 | ✅ |
| Ancrage des flasques | AR : encoche sur le point fixe soudé du bras oscillant ; AV : point fixe dans le trou de bas de fourche droit | MAN PDF 47 | ✅ |
| Écrous de roue | AV clé 17, AR clé 19, bloqués **frein serré** ; aucun couple | MAN PDF 47, 49 | ✅ |
| Roue AV | 2 × 11 billes Ø 5,5 mm ; cône neuf à environ 50 mm du bout de l'axe ; doit tourner librement sans jeu | MAN PDF 50 | ✅ |
| Moyeu AR | Roulement Ø 30 côté tambour (tube Ø 28), Ø 26 côté roue libre (tube Ø 23) ; roulement emmanché « parfaitement droit » ; contre-écrou freiné par deux coups de pointeau | MAN PDF 51-52 | ✅ |
| Couronnes | 20090 (44 dents) / **20093 (54 dents)** ; moyeux ATOM ou MOTOBECANE | CAT PDF 31-32 | ✅ |
| Jantes « Rigida 17 × 1,50, 36 rayons » | Non trouvé | RT | ❓ |

### 3.8 Partie cycle

| Donnée | Valeur | Source | Confiance |
|---|---|---|---|
| Suspensions | AV télescopique ; AR oscillante | RTM PDF 4 | ✅ |
| Dimensions (série 50) | Longueur 1 760 mm ; largeur 620 à 640 mm ; garde au sol 80 mm ; **réservoir 3,65 l** ; 43 kg à vide pour la **N 50** seulement | RTM PDF 4 | ✅ (poids VLC ❓) |
| Fixation moteur | Axe supérieur bloqué **après** le remontage de la courroie (position moyenne d'oscillation), sinon « destruction rapide des silentblocs » ; NYLSTOP clé 13, axe tenu clé 12 ; boulon inférieur clé 10 | MAN PDF 9-10 ; RTM PDF 25 | ✅ |
| Silentblocs supérieurs | Outil 16753 « indispensable » ; sortis et rentrés de l'intérieur vers l'extérieur | MAN PDF 36 | ✅ |
| Direction | 25 billes en bas + 25 en haut ; cône serré **à la main** ; frein (arrêtoir) neuf sur la vis inférieure de pivot | MAN PDF 42, 46 | ✅ |
| Fourche | Ressorts graissés ; écrous de bas de fourche serrés modérément ; fils de masse sous la vis inférieure gauche du phare | MAN PDF 41, 43 | ✅ |
| Alignement des roues | Contrôle face à la roue AV ; cas non réglable = fourche, cadre ou bras faussés | MAN PDF 53 | ✅ |
| Amortisseurs | Visser le contre-écrou de l'axe inférieur droit **avant** l'axe | MAN PDF 55 | ✅ |
| Cadre neuf | Frapper le numéro machine au même endroit | MAN PDF 40 | ✅ |
| Robinet d'essence | Filetage 8 mm au pas de 100 pour les « av 6X, 7X, 88 » | RES p. 2 | ⚠️ à vérifier sur la moto |
| Peintures de retouche « Moby-Spray » | 26 références P.D. → teinte (par ex. 1466 Bleu M1PR, 1817 Orange), sans correspondance avec les modèles | MAN PDF 57 | ✅ |

### 3.9 Lubrification et intervalles : les seuls intervalles d'époque viennent de la RTM

Le manuel constructeur ne donne **aucun** lubrifiant, aucune quantité et aucun intervalle (MAN, §6 des notes). Il dit seulement où huiler, graisser, dégraisser ou mettre du Loctite. Les intervalles ci-dessous sont des repères d'époque, pour des huiles d'époque. Le site ne les pré-remplit pas dans le carnet. L'IA peut les citer avec leur source si l'utilisateur les demande.

| Opération | Intervalle et produit d'époque | Source | Confiance |
|---|---|---|---|
| Graisseur variateur/embrayage | « tous les 1 000 km » à la pompe (BP Energrease C 3 G) ; le schéma dit « 1000 à 2000 kms » | RTM PDF 5, 6 | ✅ (écart interne mineur) |
| Fourche, démultiplicateur de compteur, poulie | 1 000 km | RTM PDF 6 | ✅ |
| Chaîne | 1 000 km (BP Energol SAE 50) | RTM PDF 6 | ✅ |
| Moyeux AV et AR | 6 000 km (Energrease L2) | RTM PDF 6 | ✅ |
| Décalaminage de l'échappement et de la lumière | Tous les 6 000 km | RTM PDF 6 | ✅ |
| Décalaminage de la culasse et de la calotte de piston | Tous les 12 000 km | RTM PDF 6 | ✅ |
| Resserrage des écrous non freinés après remontage | Après environ 200 km puis 1 000 km, culasse en croix et jamais très chaude | ENT PDF 44 | ⚠️ autre machine, bonne pratique |
| Rodage | 500 km, pleine puissance après environ 1 000 km | MRP p. 44 (OCR non vérifié) ; ENT PDF 34 | ⚠️ |
| Où graisser (MAN) | Film de graisse sur la piste des **billes** ; intérieur du moyeu (cage à aiguilles) **sans excès** ; rondelles et truarcs « légèrement gras » | MAN PDF 29-30 | ✅ |
| Où ne rien mettre (MAN) | Filetage du vilebrequin « dégraisser parfaitement » avant repose ; tambours de freins | MAN PDF 30, 48 | ✅ |
| Loctite (MAN) | Écrou de rotor ; écrou du tambour ; 4 vis d'un variateur neuf | MAN PDF 22, 29, 30 | ✅ |

### 3.10 Couples de serrage : quatre valeurs constructeur, tout le reste « bloquer »

| Pièce | Couple | Clé / outil | Source | Confiance |
|---|---|---|---|---|
| Écrou de rotor (volant) | **5 m.kg ≈ 49 N·m**, Loctite, pas à gauche | Carré mâle 10 (embout 1918, clé 16733) | MAN PDF 22 ; RTM PDF 25 ; MRP p. 18 | ✅ |
| Écrous de culasse | **1,2 m.kg ≈ 11,8 N·m**, progressivement en diagonale, jamais de resserrage au-delà | Pipe de 10 | MAN PDF 17 ; RTM PDF 16 ; MRP p. 28 | ✅ |
| Écrous de pipe d'admission | **1 m.kg ≈ 9,8 N·m** | Douille de 10 | MAN PDF 23 ; RTM PDF 25 | ✅ |
| Écrou du tambour de variateur | **3 m.kg ≈ 29 N·m**, Loctite, piston en butée sur le limiteur | Pipe de 14 | MAN PDF 30 | ✅ (MRP : 2,2 m.kg, voir §5) |
| Joue fixe / contre-écrou de joue fixe | Aucun ; « bloquer énergiquement » | Collier 1350 / clé à œil 35 | MAN PDF 29 ; RTM PDF 18 | ❓ non trouvé |
| 4 vis moyeu/flasque | Aucun | Tournevis à choc 1356 | MAN PDF 29 | ❓ |
| Écrou d'échappement au cylindre, colliers | Aucun ; joint neuf | Clé plate 32 (réf. 1766) ; colliers 11 et 10 ou 10 | MAN PDF 12, 19 | ❓ |
| Collier de carburateur | Aucun | Clé à manche ou à pipe de 8 | MAN PDF 9, 23 | ❓ |
| Écrous NYLSTOP du stator | Aucun ; serrage progressif, 4 rondelles Belleville | Clé de 8 | MAN PDF 21 | ❓ |
| Boulons de carter, fixations moteur, roues, bras oscillant, amortisseurs, direction | Aucun (« bloquer », « à la main » pour le cône) | 10, 13, 17, 19… | MAN PDF 9-10, 16, 46-55 | ❓ |
| Bougie | Aucun | 21 | — | ❓ |
| « 2 ou 3 boulons de carter à environ 1 m.kg » | Pré-serrage de montage d'un moteur de compétition, pas un couple AV7 | — | GONF PDF 25 | ⚠️ ne pas reprendre |

Conversion : 1 m.kg ≈ 9,81 N·m.

## 4. Procédures clés résumées

### 4.1 Variateur : écrou du tambour, puis graisseur, puis extraction

**Dépose (MAN PDF 27, impr. 24).**

| Étape | Action | Outil |
|---|---|---|
| 1-2 | Carter latéral gauche, carter de protection du variateur, courroie | Tournevis |
| 3-4 | Bougie, puis limiteur de course (piston arrêté à mi-course, jamais sur un piston à dessus plat : MAN PDF 7) | 1179 |
| 5 | Tourner le moteur **sens anti-horaire (face au variateur)** jusqu'à la butée | À la main |
| 6 | Dévisser l'écrou du tambour « sans à-coups » (filetage à droite : RTM PDF 10) | Pipe de 14 |
| 7 | Dévisser le graisseur (vérifier 4 × 75 ou 5 × 80) | Clé à manche de 6, réf. 1739 |
| 8 | Tourner **sens horaire** jusqu'à la butée | — |
| 9 | Extraire le tambour | Extracteur 15141 (24 × 100), clé 17 |
| 10-13 | 1er truarc, rondelles de calage, 2e truarc, tirer le variateur | Pinces 987 et 988, extracteur magnétique 1323 |

**Démontage à l'établi (MAN PDF 28).** Variateur sur l'outil-support 1322 pris à l'étau. L'astuce « deux boulons de diamètre 8 dans l'étau » vient de l'article VARIO (PDF 1-2), pas du manuel. Dévisser le contre-écrou au **pas à gauche** (sens horaire pour desserrer, VARIO PDF 4) à la clé à œil de 35. Dévisser la joue fixe au pas à droite (collier 1350). Déposer la joue mobile, la cage et les billes ou galets, les 4 vis tête fraisée, le moyeu et les masselottes, puis les rondelles ressorts « onduflex ».

**Remontage et repose (MAN PDF 29-30).**

| Étape | Action | Point de contrôle |
|---|---|---|
| a | Masselottes sur les colonnettes ; deux rondelles ressorts ; cloche ; 4 vis (Loctite, ou vis neuves + pointeau) | Masselottes qui s'écartent librement ; colonnettes rivetées non usées (VARIO) |
| b | Joue mobile, cage, billes (film de graisse sur la piste des billes d'origine) | Galets F.D.V. : consigne « à sec » du projet ❓ à sourcer |
| c | Jonc + rondelle si variateur « de 18 » ; joue fixe bloquée (1350) ; contre-écrou pas à gauche (clé à œil 35) | Aucun couple publié |
| d | Filetage du vilebrequin **dégraissé** (brosse 1564) ; gorge du petit truarc vérifiée | — |
| e | Cage à aiguilles, rondelle 8/10, petit truarc, rondelle 8/10, grand truarc | **Jeu latéral 1/10 mm** (cales 14931) ; doit tourner librement sans jeu |
| f | Graisser sans excès l'intérieur du moyeu ; embout pilote 1347 ; pousser franchement | — |
| g | Piston en butée sur le limiteur ; tambour (joint présent sur son moyeu) ; écrou + Loctite à **3 m.kg** | Clé dynamométrique 1884 |
| h | Graisseur ; retirer le limiteur ; bougie ; courroie, carters | — |

L'article VARIO décrit le même empilage dans l'autre sens de lecture (cage à aiguilles, rondelle, circlips extérieur, rondelles de calage, circlips intérieur). Il ajoute qu'on peut ajouter une rondelle de calage si le jeu est trop grand (VARIO PDF 4). Pour bloquer le moteur, la sangle sur le volant est jugée « encore mieux » que le bloque-piston (VARIO PDF 2). Ne jamais tenir la cloche à la main en frappant sur la clé (méthode citée dans T103 p. 9).

### 4.2 Calage de l'avance sans déposer le rotor (MAN PDF 20, 22)

| Étape | Action |
|---|---|
| Préparation | Carter latéral droit ; débrancher le fil **gris** (volant → bobine HT) et le fil d'éclairage **noir** ; antiparasite et bougie déposés |
| 1 | Jauge 1470 vissée à la place de la bougie |
| 2 | Piston au PMH en tournant **sens horaire** par le rotor |
| 3-4 | Aligner le bas de l'encoche bleue (2 mm) sur le haut du corps de jauge, puis tourner doucement **en sens inverse** jusqu'à faire disparaître l'encoche |
| 5 | Préciphone (réf. 1755) ou ohmmètre (curseur X 1, ELEC PDF 45) entre le fil gris et la masse : contact fermé |
| 6-7 | Tourner doucement **sens horaire** jusqu'au changement de son (ouverture du rupteur) : le réglage est correct si le bleu commence alors à apparaître |
| Correction | Rupteur réglé à 0,3–0,4 mm ; came posée sans forcer, tournée seule jusqu'au changement de son, immobilisée par un petit coup de marteau sur le tube 1486 ; rotor reposé, écrou au Loctite à 5 m.kg ; **recontrôler** |
| Remontage | Rebrancher le gris (bobine HT), le noir (cosse 6,35 mm), l'alimentation des clignotants (cosse 4,75 mm) ; bougie à 0,4 mm |

La RTM propose un contrôle au papier à cigarette entre les grains (RTM PDF 20). Le départ à 1,8 mm du site n'est pas une valeur du manuel (❓).

### 4.3 Décalaminage sans dépose complète (MAN PDF 18-19 ; RTM PDF 6)

Déposer l'échappement et les carters latéraux. Débloquer les écrous de culasse, chasser l'axe supérieur à moitié et basculer le moteur sur une **cale** (pour protéger le silentbloc inférieur), puis déposer la culasse (clé de 10). **Aucun objet métallique risquant de rayer** la culasse ou la calotte de piston : un grattoir en cuivre est conseillé (ENT PDF 24). Gratter la lumière d'échappement piston au PMB. Pot « tromblon » : déboucher les trous de chicane et les tubes de sortie. Pot « ovale » : ramoner avec un câble d'acier de Ø 7 mm et d'environ 250 mm, puis secouer le pot verticalement. **Joints de culasse et d'échappement neufs** à chaque remontage, culasse à 1,2 m.kg en diagonale. Le « bain de soude » d'ENT ne convient qu'à l'acier du pot : jamais de soude sur une pièce en alliage léger (connaissance générale, absente de la source).

### 4.4 Tests électriques (ELEC, propres aux G 50 LC/VLC)

| Test | Méthode | Valeur attendue | Source |
|---|---|---|---|
| **Boucle de masse (pas d'étincelle)** | Fil volant entre la borne d'éclairage (noir) et la masse | Si le moteur repart, chercher dans le stop, le commutateur, la Zener, la cosse sertie, le phare et le fil de masse ; sinon, chercher dans le volant (induit, rupteur, condensateur) ou la bobine HT | ELEC PDF 7 ✅ |
| **Zener** | Voltmètre sur l'échelle **alternative** 15 V, entre la Zener (**restée branchée**) et la masse ; moteur entre **3 000 et 4 500 tr/min**, **éclairage allumé** | **6,5 à 8 V** ; en dehors, Zener à remplacer (l'édition d'octobre 1973 disait 6 à 7,5 V) | ELEC PDF 52, 51, 10 ✅ |
| Fil noir en position jour | Fil débranché, ohmmètre X 1 entre le fil et la masse | Aiguille à zéro (mise à la masse voulue) | ELEC PDF 49 ⚠️ OCR |
| Contacteur de stop 21435 | Ohmmètre X 1 | Blanc–bleu = 0 au repos ; blanc–rouge = 0 freiné ; rouge–bleu = ∞ toujours | ELEC PDF 47 ✅ |
| Alimentation des clignotants | V ~ 15 entre la masse et la cosse marron de la centrale (branchée), environ 3 000 tr/min | **9 à 12 V** | ELEC PDF 53 ✅ |
| Centrale | Borne verte reliée à la masse, mesure sur la borne blanche débranchée, 3 000 tr/min | Aiguille qui **oscille de 0 à environ 10 V** ; valeur fixe = centrale HS | ELEC PDF 54 ✅ |
| Inverseur 21434 | Préciphone ou ohmmètre | Position 1 : vert–noir et jaune–blanc ; position 2 : rien ; position 3 : vert–rouge et blanc–bleu | ELEC PDF 13, 50 ✅ |
| Induit clignotants | Faire sonner l'avertisseur moteur tournant | S'il sonne, l'induit 12 V est bon | ELEC PDF 12 ✅ |
| Essai global des clignotants | 12 V appliqué sur la cosse AMP d'alimentation (source Bermascope) | Si ça clignote : centrale, inverseur et fils bons | ELEC PDF 12 ⚠️ fait avec une batterie, c'est du continu dans un circuit alternatif |

**Ordre conseillé pour une panne de clignotants** (déduit des tableaux 10143, ELEC PDF 12) : klaxon moteur tournant ; 9–12 V au marron de la centrale ; test de la centrale ; inverseur ; fils et lampes du côté en panne (AV noir ou rouge, AR jaune ou bleu) ; masse des culots. Pour lire les symptômes : « AR allumés fixes, AV éteints » = centrale ou fil AV ; « un seul côté HS » = lampe, fil AR ou inverseur ; « calée au ralenti en freinant à gauche » = rupteur mal réglé ou fils du stop inversés (ELEC PDF 8). Les tests se font moteur tournant : béquille, roue arrière libre (prudence de bon sens, non écrite dans les sources).

### 4.5 « Manque de rendement » : vérifier les réglages avant d'ouvrir le moteur (MAN PDF 56)

Le manuel insiste : la perte de puissance vient le plus souvent de causes extérieures au moteur. Il liste dix points, dans cet ordre : câble de décompresseur trop tendu ; volet de gaz qui ne s'ouvre pas en entier ; chaînes trop tendues (régler machine chargée d'un pilote d'environ 75 kg) ; variateur ; alignement de la courroie ; frein qui traîne ; mise à l'air du bouchon d'essence obstruée ; bougie non conforme ; calaminage du pot et surtout du coude du cintre ; **reblocage exagéré des écrous de culasse**, qui déforme le cylindre (« très important »).

## 5. Contradictions entre sources et ce qu'il faut retenir

| Sujet | Valeur A | Valeur B | À retenir |
|---|---|---|---|
| Bougie | RTM tableau : 0,6 mm (PDF 3) | MAN : 4/10 mm (PDF 22) ; RTM texte : 3 à 4/10 (PDF 6) ; MRP 4/10 | **0,4 mm** ✅ |
| Puissance maximale | RTM : 1,85 ch à **5 000** tr/mn (PDF 3) | Fiche des Mines (selon le site et REG) : **4 700** tr/min | Garder les deux avec leur source ; 4 700 = ❓ tant que la fiche n'est pas dans le Projet |
| Démultiplication | RTM : 18,86 → 10,67 avec diamètres (PDF 4) | MAN / MRP : 18,7 → 11,8 sans diamètres (PDF 25 ; p. 29) | **RTM pour le simulateur** (11,8 impliquerait un variateur d'environ 79 mm au lieu de 87,5) ; signaler l'écart dans les Sources |
| Couple de l'écrou du tambour | MAN : **3 m.kg** + Loctite (PDF 30) | MRP : 2,2 m.kg (p. 22, moteurs AV 7 d'avant 1967) | **3 m.kg** pour une 50 VLC (source la plus récente) ; mentionner 2,2 comme valeur d'une autre génération |
| Ordre graisseur / écrou | RTM : graisseur puis écrou (PDF 10) | MAN, MRP, VARIO : écrou puis graisseur | **Écrou, puis graisseur** (constructeur) ; les deux ordres sont praticables |
| Rupteur | MAN 0,30–0,40 ; RTM tableau 3 à 4/10 | RTM procédure 0,35–0,40 ; MRP 35–40/100, mais « 3/10 maximum » en diagnostic | Plage constructeur **0,30–0,40**, réglage à **0,35** |
| Feu stop | 10133 et 10143 : **6 V 4 W** (21364) | Site : « 12 V 21 W ou 4 W » ; RTM : pas de ligne stop | **6 V 4 W** ✅ |
| Feu AR | 10133/10143 : 6 V 4 W | RTM : 1,8 W (BA 9 S au tableau, E 10 au texte) ; 4 W BA 15 S en version luxe | **6 V 4 W** pour la VLC ; culot à vérifier sur la douille |
| Graissage du variateur | MAN / RTM / VARIO : graisse sur la joue de roulement des **billes** | Projet : galets F.D.V. **à sec** | Pas de contradiction formelle (pièces différentes) ; ne jamais recopier « graisser » pour des galets ; consigne « à sec » ❓ à sourcer |
| Rapport volumétrique | RTM : 7,8 | MAN : **8,8** pour H 50 VLC (7,8 pour 85 L / 88 L) | **8,8** pour la H 50 VLC ⚠️ |
| Puissance du volant | RTM : 8 W (12 W avant 1968) | MAN : 10/21 W pour les VLC (version avec clignotants) | 10/21 W pour la VLC |
| Jeu à la coupe des segments | RTM : 0,25 (+0,10, +0) | MAN : 0,10 + 0,10, limite 0,40 | **Manuel** |
| Jeu segment-gorge | RTM : 0,02–0,058 | MAN : 0,03–0,06, limite 0,15 | Manuel |
| Clé de l'écrou d'échappement | RTM : 35 mm (OCR non vérifié, PDF 8) | MAN : clé plate **32 mm** réf. 1766 (relu) | **32 mm** |
| Collier de silencieux | RTM : pipe de 12 (OCR non vérifié) | MAN : 11 et 10 (tromblon) ou 10 (ovale) | Manuel |
| Jauge d'avance | MAN : réf. 1470 | RTM / MRP : MB 15746 | Même cote (bleu = 2 mm), deux références d'outil |
| Clé du graisseur | MAN : clé **à manche** de 6, réf. 1739 | RTM : clé **à pipe** de 6 ou MB 1117 | Les deux conviennent |
| Extracteur de roulement de roue | Planche outillage : Ø 12 = 16902, Ø 10 = 16787 (MAN PDF 6) | Texte du moyeu AR : « réf. 16902 Ø 10 mm » (MAN PDF 51) | Contradiction interne du manuel ; la planche semble plus fiable |
| Référence 21435 | SCH : centrale **et** contacteur de stop | ELEC : 21435 = contacteur de stop ; centrale lue « 21377 » (OCR non vérifié) | 21435 = stop ; centrale ❓ |
| Fil de masse du commutateur | 10143 : rouge | SCH : gris | Vérifier sur la moto |
| Tension de la Zener | Notice du contrôleur : 6,5–8 V | 10143 (octobre 1973) : 6–7,5 V | **6,5–8 V** ; signaler l'ancienne valeur |
| Pressions des pneus | RTM : AV 1,5–1,6 / AR 1,85 kg | ENT : 1 / 1,2 ou 1,3 kg (pneu 600 × 50, années 1950) | **RTM** |
| Avance d'autres sources | ENT 3,5 mm (années 1950) ; GONF 1,1 mm (compétition) ; RT 1,5–1,8 mm (IA) ; MRP 1,5 mm (moteurs 2,5 ch) | MAN / RTM : 2 mm | **2 mm** |
| Gicleur « 230 » | REG l'associe au réglage 729 | RTM : 230 = série 40-50 **sans** variateur | 225 pour la VLC |
| Écartement d'avance AV 89 | REG : 1,6 mm | MAN PDF 32 : 2 mm | MAN |

## 6. Écarts avec le site et le projet actuel à corriger

Ces écarts concernent `claude/faits-techniques-av7.md`, CLAUDE.md et les onglets correspondants. Chaque ligne donne la correction et sa source. **Appliqués au site le 11/12/2026 (`v33`)** ; l'utilisateur a confirmé deux circuits : 12 V pour les clignotants et l'avertisseur, 6 V pour le reste (stop compris).

| # | Ce que dit le projet aujourd'hui | Correction proposée | Source |
|---|---|---|---|
| 1 | Feu stop « 12 V 21 W ou 4 W (BA15S) » ; feu AR « 6 V 4 W ou 1,8 W » | **Stop 6 V 4 W** (réf. 21364, ligne 6 V) ; **feu AR 6 V 4 W** (21363) pour la VLC ; culots à vérifier. Demander à l'utilisateur ce qui est réellement monté : une 21 W sur la ligne 6 V la surchargerait | SCH ; ELEC PDF 9 |
| 2 | « 1,85 ch » classé parmi les valeurs IA non vérifiables (CLAUDE.md §2) ; « RTM : aucune courbe » | **1,85 ch à 5 000 tr/mn est imprimé dans la RTM** ; la RTM contient une **courbe de puissance** (pas de couple). Seuls le couple en N·m et la plage 2,40–1,36 restent sans source | RTM PDF 3, 1 |
| 3 | Puissance max « ~4 700 tr/min (Fiche des Mines) » ; repère 4 700 du graphique | Ajouter « RTM : 5 000 tr/mn » ; 4 700 = Fiche des Mines non présente dans le Projet (❓) | RTM PDF 3 |
| 4 | Jeux piston/segments absents du référentiel ; REG reprend le 0,25 de la RTM et dit le jeu piston-cylindre « absent » | Jeu à la coupe **0,10 (+0,10), limite 0,40** ; jeu piston-cylindre **0,005–0,010, limite 0,050** ; segment-gorge **0,03–0,06, limite 0,15** | MAN PDF 14 |
| 5 | Graisseur « clé à pipe de 6 mm » | Ajouter « clé à manche de 6 mm, réf. 1739 (manuel) ou clé à pipe de 6 (RTM) » | MAN PDF 27 ; RTM PDF 10 |
| 6 | Alternative « deux boulons M8 à l'étau » placée au même niveau que l'outil 1322 | La présenter comme **astuce d'atelier publiée** (magazine VARIO), pas comme méthode constructeur | VARIO PDF 1-2 |
| 7 | « Ne pas confondre avec les rupteurs (0,35–0,40 mm) » | Plage constructeur **0,30–0,40**, réglage à 0,35 | MAN PDF 22 |
| 8 | Couple du rotor attribué à la RTM seule | Ajouter le manuel et le **Loctite** | MAN PDF 22 |
| 9 | Chaîne « tolérée jusqu'à 1,5 cm si étirée » | 1,5 cm ❓ (aucune source) ; ajouter « réglée en charge, pilote d'environ 75 kg » | MAN PDF 49, 56 |
| 10 | Rapport volumétrique non mentionné ou 7,8 | **8,8** (manuel, H 50 VLC) / 7,8 (RTM) | MAN PDF 32 |
| 11 | Démultiplication RTM présentée seule | Mentionner dans l'onglet Sources « manuel : 18,7 à 11,8 » ; ne pas changer le simulateur | MAN PDF 25 |
| 12 | Écrou de joue fixe « clé à œil ou plate de 35 » | « Clé à œil de 35 » (manuel, RTM) ou polygonale (MRP) ; « plate » n'est dans aucune source | MAN PDF 28 |
| 13 | « Tambour : pas à droite » cité dans le même bloc que le manuel p. 30 | Le sens est écrit dans la **RTM et le MRP**, pas dans le manuel | RTM PDF 10 ; MRP p. 20 |
| 14 | « Galets F.D.V. à sec » présenté comme fait validé | Consigne du fabricant des galets ❓ ; les sources d'époque graissent la piste des **billes** | MAN PDF 29 |
| 15 | Test Zener « 6,5–8 V entre 3 000 et 4 500 tr/min » | Préciser : échelle **alternative**, Zener **branchée**, éclairage **allumé** ; ancienne valeur 6–7,5 V | ELEC PDF 52, 10 |
| 16 | Assurance : « déchéance de garantie » | « Déclaration sous **15 jours** ; sanction légale : **nullité** si fausse déclaration intentionnelle (L113-8) ou **réduction proportionnelle** de l'indemnité (L113-9) ; une déchéance peut venir du contrat » | Légifrance L113-2 |
| 17 | « Contrôle technique en vigueur depuis le 1er mars 2026 (céléromètre, 50–80 €) » | CT des deux-roues depuis le **15 avril 2024** ; pour un véhicule d'avant 2017, 1er contrôle dû **avant le 31/12/2024**, puis tous les 3 ans ; **céléromètre** depuis le 1er mars 2026 ; **prix libre**, aucun barème officiel | service-public F2880, F37538 ; info.gouv.fr |
| 18 | « Vitesse homologuée 44–45 km/h » | 45 km/h = limite L1e ✅ ; 44 km/h = Fiche des Mines ❓ | F37538 |
| 19 | Hiérarchie : « Fiche des Mines PDF MCF » parmi les documents primaires | Elle n'est pas dans le Projet : ses valeurs restent ❓ tant qu'elle n'y est pas | — |
| 20 | Huile de synthèse 2–3 % « (PDF MCF) » | Source absente du Projet : ❓ ; seul le 5 % (huile minérale, RTM) est sourcé | RTM PDF 3 |
| 21 | Clé de bougie 21 mm | Garder, avec la mention « RTM, OCR non vérifié » | RTM PDF 9 |
| 22 | Onglet Sources : rapport « Réglementation » | Signaler ses faux « non documenté » (1,85 ch, 5 %, 5 × 80, couples rotor/pipe, contre-visite) | §9 |

## 7. Pièces et références constructeur (catalogue avril 1974 et manuels)

Le catalogue CAT n'a **aucun texte** : les noms de pièces ci-dessous sont déduits des dessins, sauf quand le MRP, le manuel ou ELEC nomment le même numéro. Seules les références réellement relues sont listées.

| Sous-ensemble (G/H 50 VLC) | Références | Source |
|---|---|---|
| Moteur complet | **21821** (G50VLC/H50VLC) ; jeu de joints 16912 (joints 14854 culasse, 14895 embase, 16910 carter, 17073) ; jeu de vis 18568 | CAT PDF 6, 8 |
| Haut moteur | Culasse 19885 ; cylindre-piston 19478 ; segments 14821 ; axe 15094 ; cage à aiguilles 15855 ; vilebrequin 19609 ; carters 19608 ; roulement 19089 ; décompresseur 14721 | CAT PDF 8 (noms déduits) |
| Ensembles cylindre-piston appariés | A 21240, C 21242, E 21244, G 21246, J 21248, L 21250, N 21252, P 21254 | CAT PDF 9 |
| Pistons de rechange (segmentation haute) | 22275 (A) à 22281 (N), 22435 (P) | MAN PDF 13 ; RTM PDF 14 |
| Pipe d'admission « VS-VLC » | **16619** (avec 22154, 1176, 1172, joint 17073, goujon 796) | CAT PDF 8 |
| Fixation moteur | Patte « VS / VLC » 17354 ; ressorts 15933 | CAT PDF 7 |
| Variateur | Ensemble entouré 21056 ; tambour 21051 ; contre-écrou 16845 ; joue fixe 19262 ; cage à billes 20638 ; bille 16723 ; joue mobile 20683 ; masselottes 16542 ; moyeu/flasque 20456 ; cage d'aiguilles **14712** ; joue latérale 5/10 **14562** ; petit truarc **14561** ; grand truarc **14563** ; 14587 (probablement le graisseur 4 × 75) | CAT PDF 12 ; MRP p. 21 |
| Cales de jeu latéral du variateur | 14931 (1/10 mm) | MAN PDF 30 |
| Échappement VS-VLC | Complet **19869** ; collier 19890 | CAT PDF 13 |
| Carburateur AR 2-12 réglage 705 | Ensemble 20026 ; gicleurs **21842 (225)** et **21832 (220)** ; vis de ralenti 18892 ; filtre 18355/18356 | CAT PDF 20 |
| Volant pour clignotants | **21823** ; rupteur 16635 / 16637 ; condensateur 16561 ; induits **21446** (allumage-éclairage) et **21318** (clignotants) ; rotor 17628 ; bobine HT **20266** ; plateau 21845 | CAT PDF 16 ; ELEC PDF 37 |
| Électricité (hors volant) | Faisceau **21815** ; Zener **21465** ; commutateur 21439 ; inverseur **21434** ; contacteur de stop 21435 ; avertisseur 20330 (OCR) | CAT PDF 17 ; SCH ; ELEC |
| Ampoules | Phare **14460** (6 V 6 W) ; feu AR **21363** (6 V 4 W) ; stop **21364** (6 V 4 W) ; clignotants **21080** (12 V 21 W) | SCH ; ELEC PDF 9, 11 |
| Commandes | Commande gauche « vs-vlc » 20957 ; commande droite « lc-vlc » 21456 | CAT PDF 21 |
| Pédalier / courroie | Courroie (dessin) 14756 ; ensemble 18939 ; tendeur 16891 | CAT PDF 23 |
| Roue AR | Couronne **20093 (54 dents)** ; moyeu ATOM : ensemble 20287, roue 21149, mâchoires 17285, flasque 18489 ; moyeu MOTOBECANE : ensemble 21728, flasque 21729, mâchoires 21730 | CAT PDF 31-32 |
| Volants Novi (RTM) | 1er modèle 12 W : complet 17625, plateau 17627 ; 2e modèle 8 W : complet 20240, plateau 20241 | RTM PDF 19-20 |

**Outillage Motobécane le plus utile** (MAN PDF 5-6, 20-30) : limiteur 1179 ; support de variateur 1322 ; collier de joue fixe 1350 ; extracteur de tambour 15141 (24 × 100) ; extracteur de came 15142 ; clé carrée de rotor 16733 et embout carré 1918 ; jauge d'avance 1470 ; préciphone 1755 ; contrôleur 1905 ; clé dynamométrique 1884 ; clé à manche de 6 (1739) ; embout pilote 1347 ; pinces à truarc 987 (fermante) et 988 (ouvrante) ; extracteur magnétique 1323 ; outil de silentblocs 16753. Les pages du catalogue consacrées aux moyeux avant, à la fourche, au cadre, au guidon, au compteur et aux feux (CAT PDF 24-38) n'ont pas été transcrites : les relire sur image avant de citer une référence de ces sous-ensembles.

## 8. Réglementation au 11/12/2026 : ce qui est vérifié sur des sources officielles

| Point | Règle | Source | Confiance |
|---|---|---|---|
| Catégorie | **L1e** : deux-roues de 6 à 45 km/h, ≤ 50 cm³, ≤ 4 kW ; cartes grises CL et CYCL concernées par le contrôle technique | [service-public F37538](https://www.service-public.gouv.fr/particuliers/vosdroits/F37538?createur_id=121) | ✅ |
| Contrôle technique des deux-roues | Obligatoire pour la catégorie L depuis le **15 avril 2024** | [service-public F2880](https://www.service-public.gouv.fr/particuliers/vosdroits/F2880?createur_id=121) | ✅ |
| Calendrier pour la 50 VLC | Véhicule mis en circulation avant 2017 : premier contrôle **avant le 31/12/2024**, puis **tous les 3 ans** | [info.gouv.fr](https://www.info.gouv.fr/actualite/controle-technique-obligatoire-pour-les-deux-roues) | ✅ |
| Contrôle | 80 points (freins, direction, éclairage, pneus, châssis, avertisseur, pollution, bruit) ; original de la carte grise ; **prix libre** affiché | [F37538](https://www.service-public.gouv.fr/particuliers/vosdroits/F37538?createur_id=121) | ✅ |
| Contre-visite et sanctions | Contre-visite sous **2 mois** ; défaut critique = validité limitée au jour même ; défaut de CT : amende forfaitaire de **135 €** (jusqu'à 750 €), immobilisation possible | [F37538](https://www.service-public.gouv.fr/particuliers/vosdroits/F37538?createur_id=121) | ✅ |
| Vitesse au céléromètre | Entrée en vigueur décalée du 1er juin 2025 au **1er mars 2026** | [synthèse de consultation, ministère](https://www.consultations-publiques.developpement-durable.gouv.fr/IMG/pdf/synthese_consultation.pdf) ; [eplaque](https://www.eplaque.fr/infos/controle-technique-scooter-cyclo) | ✅ / ⚠️ (eplaque cite l'arrêté du 24 janvier 2025) |
| Permis | 14 ans minimum ; nés **en 1988 ou après** : permis AM (au moins 8 h sur 2 jours) ; nés avant 1988 : rien ; BSR d'avant le 19/01/2013 valable à vie ; titulaire du permis B dispensé | [service-public F2890](https://www.service-public.gouv.fr/particuliers/vosdroits/F2890?lang=en) | ✅ |
| Carte grise de collection | 30 ans ou plus, plus produit, **sans modification des caractéristiques techniques**, attestation du constructeur ou de la FFVE | [service-public F1925](https://www.service-public.gouv.fr/particuliers/vosdroits/F1925?createur_id=121) ; [formulaire FFVE](https://www.FFVE.org/IMG/pdf/formulaire_de_demande_d_attestation_motos_et_cyclomoteurs_.pdf) | ✅ |
| Plaque | **210 × 130 mm** depuis le 1er juillet 2017, fixe, inclinaison 0 à 30° ; non conforme = contravention de 4e classe | [préfecture du Doubs](https://www.doubs.gouv.fr/index.php/contenu/telechargement/19868/136807/file/depliantplaquesmoto2017_exe-1.pdf) | ✅ |
| Immatriculation | Tous les cyclomoteurs immatriculés au 31/12/2010 | [L'Argus](https://www.largus.fr/actualite-automobile/immatriculation-obligatoire-pour-les-50cc-329366.html) | ⚠️ presse |
| Équipement | Casque homologué attaché (forfait 135 €, 3 points) ; gants CE (forfait 68 €, 1 point) ; clignotants facultatifs sur un cyclomoteur | [justice.fr](https://www.justice.fr/fiche/equipements-obligatoires-conduire-moto) | ⚠️ page « motos », reprise de service-public |
| Débridage par un professionnel | **2 ans de prison et 30 000 €** (L317-5) ; suspension du permis, confiscation, interdiction d'exercer (L317-7) | [Légifrance L317-5 à L317-8](https://www.legifrance.gouv.fr/codes/id/LEGISCTA000006159529/) | ✅ |
| Débridage par l'utilisateur | Contravention de 4e classe, 135 € ; +2 × 135 € si bruit ou fumées anormaux ; immobilisation, confiscation possible | [MAIF](https://www.maif.fr/conseils-prevention/la-route/deux-roues/debridage-deux-roues.html) | ⚠️ assureur, aucun article cité |
| Assurance | Déclarer une aggravation du risque **sous 15 jours** (L113-2 3°) ; nullité si intentionnel (L113-8), réduction proportionnelle sinon (L113-9) | [Légifrance L113-2](https://www.legifrance.gouv.fr/codes/id/LEGIARTI000006792058/2018-11-09/) | ✅ |

**Points non résolus.** Le contrôle technique d'un cyclomoteur sous **carte grise de collection** (dispense ou 5 ans ?) n'est pas tranché par les pages consultées : il faudrait lire l'arrêté du 23 octobre 2023 sur Légifrance. La tolérance du céléromètre et le classement du défaut de vitesse ne sont pas trouvés. L'article exact de la contravention de débridage pour un particulier n'est pas vérifié. Le « décret 2025-1180 » cité par REG n'est pas vérifié. Le conseil de forum « présenter la Feuille des Mines au contrôle » n'est pas vérifié.

## 9. Évaluation des 18 fichiers du Projet (17 documents distincts)

| Fichier du Projet (code) | Nature | Fiabilité | Ce qu'il apporte | Limites |
|---|---|---|---|---|
| `Manuel_d_atelier_av7-v2.pdf` (MAN) | Manuel général des réparations cyclomoteurs Motobécane, 57 p. scannées, vers 1976–1977 | ⭐ Constructeur | Code moteur 1505, 4 couples, jeux, outillage, toutes les procédures moteur, variateur et partie cycle, page « manque de rendement » | Ne dit jamais « AV7 » ; carburateur AR seul ; aucun lubrifiant ni intervalle ; aucune procédure électrique ; note manuscrite PDF 20 |
| `rtm_speciale_cyclomoteur.pdf` (RTM) | Revue Technique Motocycliste, numéro spécial, 36 p. | Haute | Tableau des caractéristiques (49,933 cm³, 1,85 ch à 5 000, rapports 18,86/10,67, 225, pneus, freins, lampes, 5 %), intervalles, procédures | Contradictions internes (bougie 0,6/0,4 ; culot BA 9 S/E 10) ; certaines pages seulement en OCR |
| `motobecane_elec.pdf` (ELEC) | Classeur Motobécane : Information 10143 (oct. 1973), note 10144 (autres modèles), notice du contrôleur 1905 | ⭐ Constructeur | Schémas d'origine, arbres de panne G 50 LC/VLC, test Zener, clignotants, stop, inverseur, résistances d'induits | Valeurs rupteur et condensateur de la 10144 pour d'autres modèles ; notice non datée |
| `shema électrique G 50 LC-G 50 VLC .pdf` (SCH) | Plan 10133 (avril 1973) **redessiné** et colorisé (« © Motobecane-Passion », « revu par JFD ») | Haute, mais copie | Couleurs de fils, positions du commutateur et du stop, ampoules, références | Pas le scan d'origine ; 21435 en double ; fil de masse gris contre rouge |
| `g50_h50.pdf` (CAT) | Catalogue de pièces Série G 50 - H 50, avril 1974, sans texte | Haute pour les numéros | Références moteur 21821, variateur, carburateur 705, volant 21823, couronne 54 | Noms de pièces déduits des dessins ; une anomalie (21832 en double) |
| `mrp_version_1.pdf` (MRP) | Manuel de réparations Mobylette, Motobécane-Motoconfort, vers 1963–1966 | Moyenne pour la VLC | Procédures Mobymatic proches ; écrou d'embrayage 2,2 m.kg ; jauge rouge/bleue/blanche | Génération AV 7 antérieure ; ne couvre pas la série 50 |
| `le_vario_mbk.pdf` (VARIO) | Article de magazine (*Mobchop*), 4 p. photo | Moyenne (direct sur le variateur à billes) | Pas des écrous, boulons de 8 à l'étau, ordre écrou → graisseur, empilage, colonnettes rivetées | Aucun chiffre ; conseils « performance » ; une coquille sur les circlips |
| `Technique_Entretien_Pratique_de_la_Mobylette.pdf` (ENT) | Notice d'éditeur (C. Lacome), Mobylette des années 1950 | Moyenne pour les méthodes, faible pour les chiffres | Lecture de bougie, décalaminage, chaînes, resserrage, lavage, tableau des bruits | Autre moteur (avance 3,5 mm, 6 %, SD 10) ; pas de variateur |
| `Le Gonflage des cyclomoteurs V2 - Didier Thomas.pdf` (GONF) | Extrait de 30 p. d'un livre de préparation, moteurs Groupe 3 | Faible pour l'AV7 | Principes de montage, contrôle du rapport volumétrique, risque de détonation | Compétition (15 000 tr/min, 20:1) ; chapitre G1 absent |
| `La Transmission technique et démontage 103.pdf` (T103) | Guide d'amateur Peugeot 103 (Mat Mathieu), reprend *Mobchop* | Faible (autre marque) | Principe des masses centrifuges, empilage, blocage, logique de démultiplication | Variateur et embrayage différents ; une méthode dangereuse |
| `Dépannages_électriques_peugeot.pdf` (PEU) | Peugeot, février 1975, 8 p. | Faible (autre marque) | Méthode de dépannage, principe de la centrale thermique, lampe témoin | Batterie et avertisseur sur la ligne éclairage : ne pas transposer |
| `recherche panne 1.pdf` (PANNE) | Organigrammes génériques, France Mobylettes, 2016 | Faible | Arbres « ne démarre pas », « ratés », « s'arrête » | Mélange de causes 4 temps et de magnétos à charbons |
| `Tester_isolement_fil.pdf` (ISOL) | Notice n° 030, magnétos d'**avion**, 2008 | Hors sujet | Principe : isolant HT qui vieillit, défaut à chaud | Testeur à 20 000 V à ne pas fabriquer pour un cyclo |
| `TRAITER EFFICACEMENT UN RESERVOIR POUR PAS CHER.pdf` (RES) | Méthode d'amateur (S. Dubreux), 6 p. | Moyenne pour la méthode | Soude, acide phosphorique, résine époxy ; filetage de robinet 8 × 100 ; dix jours avant l'essence | Ne parle ni de l'inflammabilité de l'acétone, ni du risque d'explosion en soudant |
| `Motobécane 50 VLC et Réglementation.pdf` + copie `(c021f3f6)` (REG) | **Généré par IA** (Google Docs Renderer, résidus LaTeX, 57 URL surtout de forums) | Faible | Calendrier du CT pour 2020+, céléromètre, recopie correcte des rapports RTM | **Faux « non documenté »** sur 1,85 ch, 5 %, 5 × 80, couples rotor/pipe, contre-visite ; valeurs « Fiche des Mines » invérifiables |
| `Rapport Technique Motobécane 50 VLC AV7.pdf` (RT) | **Généré par IA** (Chromium, 13/11/2026), le « document A » déjà écarté | Très faible | Données de base recoupées par la RTM ; gain de section | Couple attribué à tort aux Mines/RTM ; plage 2,50–0,90 fausse ; matrice de vitesses incohérente ; avance 1,5–1,8 ; pousse au-delà de 45 km/h |
| `Diagnostic des problèmes électriques ... Clignotants et Klaxon.pdf` (DIAG) | **Généré par IA** (Google Docs Renderer, 44 sources web de 2025) | Faible | Méthode générale (masses, douilles, commodo) | Ignore la boucle de masse ; suppose une batterie ; ignore les sorties AV/AR de la centrale |

Le « Manuel de Restauration » généré par Gemini, évoqué dans CLAUDE.md, ne fait **pas** partie des 18 fichiers actuels.

## 10. Lacunes, questions ouvertes et prochaine action

**Valeurs introuvables dans les 18 fichiers (rester ❓).** Couple moteur en N·m. Squish et volume de chambre. Couples de la joue fixe et de son contre-écrou, des vis du flasque, de l'échappement, du collier de carburateur, des roues, de la direction et des carters. Nombre et masse des billes d'origine. Longueur de courroie d'origine (seule la section 14 × 7 est donnée). Tension chiffrée de la courroie sur moteur basculant. Garde des freins. Tension d'écrêtage de la Zener. Résistances de la bobine HT. Culot de l'ampoule de stop. Tout réglage du Dell'Orto SHA 15 hors le 68 relevé. Toute consigne Moryama. Huile de synthèse à 2–3 %. Tolérance de la flèche de chaîne à 1,5 cm. Poids à vide de la VLC. Ces valeurs ne doivent jamais être inventées, même sous la forme d'une « fourchette courante ».

**Questions à poser à l'utilisateur** (non bloquantes, à ranger dans `claude/questions-utilisateur.md`) :

| Question | Pourquoi |
|---|---|
| Quel numéro et quel code sont frappés sur le moteur ? (1505 ?) | Rattacher la moto à la ligne H 50 VLC du manuel et la dater par la table RTM |
| Quelle ampoule de stop est réellement montée, sur quel fil (rouge, ligne 6 V) ? | Le site dit 12 V 21 W, le constructeur 6 V 4 W : risque de surcharge et de panne d'allumage |
| Quels culots sur le feu AR et le stop ? | Les sources donnent BA 9 S, E 10 ou BA 15 S selon les versions |
| Y a-t-il un jonc et une rondelle avant la joue fixe (variateur « de 18 ») ? | À noter au prochain démontage |
| Le fil de masse du commutateur dans le phare est-il rouge ou gris ? | Les deux schémas divergent |
| Quel marquage exact porte la courroie Hutchinson ? | 822 × 14 × 8 à confirmer, origine 14 × 7 |
| La moto a-t-elle une carte grise normale ou de collection ? | Le calendrier du contrôle technique en dépend |
| Le fabricant des galets F.D.V. impose-t-il le montage à sec (notice) ? | Seule source possible pour cette consigne |

**Prochaine action concrète : ajouter au Projet le PDF de la Fiche des Mines 50V.** Le site et REG y renvoient pour au moins six valeurs : 4 700 tr/min, 44 km/h, 9,35 km/h aux 1 000 tr/min, circonférence 1,665 m, pot avec tube de fuite de 10 mm, 69 dBA. Aucune de ces valeurs n'a pu être lue dans les 18 fichiers. Ce seul document ferait passer plusieurs ❓ en ✅, ou les ferait retirer du site.

## Conclusion

Ce corpus change surtout le statut de la preuve. Jusqu'ici, le projet s'appuyait sur la RTM et traitait comme suspect tout chiffre qu'elle ne montrait pas clairement. Le manuel constructeur et le classeur électrique Motobécane deviennent maintenant l'arbitre. Ils tranchent la bougie, les jeux et le rapport volumétrique. Ils révèlent aussi une erreur qui touche la sécurité : le feu stop de 21 W sur une ligne 6 V qui sert aussi de masse à l'allumage. Ils montrent enfin qu'une partie des chiffres jugés « IA » (1,85 ch) était en réalité imprimée dans la RTM. Le danger principal n'est donc plus le chiffre inventé, que le projet sait déjà repérer. C'est la **fausse absence** : un rapport IA qui affirme qu'une valeur n'existe pas, alors qu'elle se trouve à une page précise d'un scan.

Pour l'usage quotidien, la règle pratique tient en une ligne : **manuel Motobécane d'abord, RTM ensuite, et pour l'électricité les schémas 10133/10143 avant toute autre chose**. Les écarts entre sources d'époque (démultiplication 11,8 contre 10,67, régime de puissance 4 700 contre 5 000, couple de l'écrou du tambour 2,2 contre 3) ne sont pas des erreurs à effacer. Ils reflètent des générations de moteurs et des documents différents, et l'IA doit les citer comme tels. Les grandes inconnues (couple en N·m, squish, couples de joue fixe et d'échappement) ne se résoudront pas en relisant ce corpus. Seule une nouvelle source primaire, en premier lieu la Fiche des Mines, peut les faire avancer.
