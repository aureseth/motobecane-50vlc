# Référentiel Technique & Sécurité — Motobécane 50 VLC (AV7)

> **Lien architecture :** Ce fichier complète `CLAUDE.md` (qui régit le code, `currentProfile` et le simulateur `#speed-torque-canvas`).
> **Gestion des questions :** Toute nouvelle question technique non bloquante identifiée lors de l'utilisation de ce référentiel doit être ajoutée dans `claude/questions-utilisateur.md` (section « En attente »).

## 1. Profil Utilisateur, Sécurité & Hiérarchie des Sources
- **Utilisateur :** Mécanicien de niveau moyen à guider. Poser des questions si une info manque ; s'il ne sait pas répondre, rechercher puis proposer des options. Priorités : fiabilité, confort, sécurité (légalité traitée dans l'onglet `securite`).
- **Avertissements obligatoires :**
  - Toute opération dangereuse (freins, allumage, garnitures anciennes contenant potentiellement de l'amiante : **jamais de ponçage à sec**, masque FFP3).
  - Modification lourde ou coûteuse (ex. changement moteur) : vérifier freins et solidité du cadre, et rappeler l'interdiction de circuler sur la voie publique en cas de dépassement du cadre légal.
- **RÈGLE STRICTE — Zéro invention :** Ne jamais inventer un chiffre (couple, gicleur, cote, intervalle). Si non sourcé : écrire « ❓ non confirmé ». Distinguer systématiquement un **calcul pur** (formule, géométrie, cinématique : intégrable avec légende explicite) d'une **donnée empirique** non vérifiable.
- **Hiérarchie des sources :**
  1. **Documents primaires (font foi) :** `Manuel général des réparations cyclomoteurs` (Motobécane, constructeur, 57 p., prioritaire sur la RTM), `RTM spéciale cyclomoteurs (36 p.)`, classeur électricité et schémas Motobécane `10143`/`10133`, `Le Vario MBK` (article). La Fiche des Mines (PDF MCF) n'est PAS dans le Projet : ses valeurs restent ❓. Ils l'emportent sur tout document IA ou forum.
  2. **Documents d'autres IA / extraits de forums :** Hypothèses à évaluer, jamais des vérités. Croiser la cohérence interne avec les sources primaires et les valeurs déjà calculées sur le site. Une valeur identique entre deux documents IA déjà écartés = origine commune probable, pas une confirmation.
  3. **Certification :** Ne jamais étiqueter une valeur « Certifié Mines/RTM » sur la seule affirmation d'un document — vérifier directement dans le PDF source cité, sinon refuser explicitement et expliquer en direct.
- **Questions utilisateur :** Non bloquantes → `claude/questions-utilisateur.md`. Bloquantes (danger, coût important, choix irréversible) → en direct, groupées, avec une option recommandée.

## 2. Configuration Réelle de la Moto (50 VLC)
- **Identification & Usage :** Motobécane `50 VLC` (confirmé sur carte grise et plaque constructeur — « variateur, luxe, clignotant »), usage route.
- **Moteur & Carburation :** Carburateur Dell'Orto `SHA 15` (**gicleur 68**, relevé par l'utilisateur), allumage à rupteurs, pot d'origine, freins et pneus neufs.
- **Transmission & Variateur :** Pignon/couronne `11×54`, cage 3 galets F.D.V. `12×15` (montage à sec), masselottes d'embrayage Transval `36 g`, cage à aiguilles RSM `15×19×22.5`, courroie Hutchinson `822×14×8` (marquage réel à confirmer par l'utilisateur).
- **Éclairage & Signalisation (schémas Motobécane, revu 11/12/2026 ; répartition confirmée par l'utilisateur) :**
  - Circuit `12V` (fil marron) : clignotants `12V 21W` (`BA15S`, réf. 21080) + **avertisseur** (klaxon Noviphone).
  - Circuit `6V` (fil noir, Zener) : phare `6V 6W` (`E10`, réf. 14460), feu arrière `6V 4W` (réf. 21363, VLC luxe), **feu stop `6V 4W`** (réf. 21364). Culots AR et stop : ❓.
  - ⚠️ Jamais d'ampoule `12V 21W` sur la ligne 6V (surcharge ; cette ligne sert aussi de retour de masse à l'allumage). L'ancien « stop 12V 21W » du site était faux.

## 3. Faits Techniques Validés (Ne Pas Contredire)

### Moteur, Cinématique & Simulateur
- **Cylindrée & Régimes :** Moteur AV7 `49,93 cm³` (alésage `39,0 mm` × course `41,8 mm`). **Couple max à `3 000 tr/min`, puissance max `1,85 ch` à `5 000 tr/min`** ✅ RTM (courbe de puissance imprimée, pas de couple). `4 700 tr/min` = Fiche des Mines ❓. Rapport volumétrique `8,8` (manuel, H 50 VLC) / `7,8` (RTM). Jeux (manuel) : coupe segments `0,10` (limite `0,40`), segment-gorge `0,03–0,06` (limite `0,15`), piston-cylindre `0,005–0,010` (limite `0,050`). Aucune valeur en N·m n'est fiable (`3,04 N·m` / `2,94 N·m` des forums/IA = non vérifié) → jamais de courbe de couple chiffrée.
- **Poulies & Variateur :** Poulie réceptrice `207,5 mm`, diamètre primitif variateur `49,5 mm` (fermé) à `87,5 mm` (ouvert) selon RTM. Remplace l'ancien calcul `210 / 50–95 mm` (`4,20–2,21`).
- **Circonférence pneu `2 1/4 × 17` (revu 11/12/2026) :** `1,72 m` = calcul géométrique (diamètre nominal 17 + 2×2,25 = 21,5 pouces) — valeur par défaut du simulateur. `≈ 1,665 m` sous charge (option du simulateur) : redonne 44 km/h à 4 700 tr/min avec les démultiplications RTM, plausible mais estimée. L'ancien `1,76 m` (22 pouces) était trop grand. Le plus sûr : mesurer un tour de roue.
- **Chaîne secondaire :** Flèche `~1 cm` (RTM), réglée machine chargée d'un pilote d'environ 75 kg (manuel). « Jusqu'à 1,5 cm » = ❓ non constructeur.

### Variateur, Embrayage & Couples de Serrage
- **Graisseur de vilebrequin :** Situé en bout de vilebrequin, à retirer **avant** d'extraire le tambour avec une **clé à pipe de `6 mm`** (filetage `4×75` avant fin 1976, `5×80` après).
- **Ordre de démontage du variateur :**
  1. Tambour d'embrayage : **clé à pipe de `14 mm`**, pas à droite ; **ordre du manuel Motobécane : écrou du tambour, puis graisseur (clé à manche de 6 réf. 1739 selon le manuel, ou clé à pipe de 6 / MB 1117 selon la RTM), puis extraction**. Le sens « pas à droite » vient de la RTM et du MRP, pas du manuel. Repose : frein-filet et **`3 m.kg` (≈ 29 N·m)** ✅ manuel d'atelier Motobécane p. 30.
  2. Circlips et rondelles de calage.
  3. Écrou de joue fixe : **pas à gauche** (desserrage sens **HORAIRE**), **clé à œil de `35 mm`** (manuel, RTM ; polygonale selon le MRP ; jamais une douille).
  4. Joue fixe : **pas à droite** (filetage classique).
  5. Billes ou galets (galets F.D.V. montés **à sec** = consigne d'usage des galets composites, ❓ non constructeur ; les manuels graissent la piste des billes d'origine).
- **Blocage du canon de variateur :** Outil-support d'origine réf. `1322` (serré à l'étau, manuel). Astuce d'atelier (article Vario, non constructeur) : deux boulons `M8` dans les trous de fixation serrés à l'étau.
- **Rotor du volant magnétique :** **Pas à gauche**, **clé carrée mâle de `10 mm`**, couple **`5 m.kg` (`≈ 49 N·m`)** avec Loctite (manuel p. 22 + RTM).
- **Couples RTM confirmés :** Culasse **`1,2 m.kg` (`≈ 11,8 N·m`)** en croix ; pipe d'admission **`1 m.kg` (`≈ 9,8 N·m`)**.
- **Couples non sourcés :** Écrou de joue fixe du variateur, collerette d'échappement, collier de carburateur → indiquer un serrage ferme raisonnable, sans valeur chiffrée inventée. (L'écrou d'embrayage est sourcé depuis le 11/12/2026 : 3 m.kg.)

### Allumage, Carburation & Mélange
- **Avance à l'allumage (décision du propriétaire, 12/12/2026) :** **`1,8 mm` avant PMH recommandé en 2026** (essence et huile actuelles, ⚠️ non issu du constructeur) ; **`2 mm` = valeur d'origine** ✅ (manuel PDF 20, 32 ; RTM PDF 3, 20). Sur le site : afficher 1,8 mm avec une info-bulle « i » qui donne les deux valeurs. Revenir vers 2 mm en cas de cliquetis ou d'essoufflement. Ne pas descendre à `1,5 mm` (valeur d'infographie IA erronée pour l'AV7).
- **Rupteurs :** Écartement **`0,30–0,40 mm`, réglé à `0,35`** (manuel p. 22).
- **Bougie (revu 11/12/2026) :** écartement électrodes **`0,4 mm`** ✅ manuel d'atelier Motobécane p. 22 (« 4/10 mm ») et texte RTM p. 6 (« 3 à 4/10 ») ; le tableau RTM p. 3 indique `0,6 mm` → contradiction interne de la RTM, le manuel constructeur tranche. Indice thermique 175, culot court 14 mm, clé de `21 mm`. Ne pas confondre avec les rupteurs (`0,35–0,40 mm`).
- **Gicleur :** Pas de chiffre universel → relever l'existant (`68` sur le SHA 15 actuel), varier d'un seul cran à la fois, relire la bougie. Gain de section `Ø12 → Ø15` : `+56 %` (calcul géométrique pur, pas une mesure de puissance).
- **Mélange & Carburant :** Huile 100 % synthèse moderne **`2–3 %`** (PDF MCF absent du Projet : ❓ non constructeur, suivre la fiche de l'huile), `3 %` en rodage ; huile minérale d'époque **`5 %`** (RTM, BP Zoom) ; `1,5 %` = risque de serrage. `SP98` conseillé (protection des joints anciens contre l'éthanol).

### Électricité & Réglementation
- **Circuits électriques :** Circuit `6V` éclairage régulé par diode Zener ; circuit `12V` clignotants indépendant (**sans Zener**), qui alimente aussi l'avertisseur. Test pratique de la Zener (classeur Motobécane) : **`6,5–8 V` entre `3 000` et `4 500 tr/min`, échelle alternative, Zener branchée, éclairage allumé** (ancienne version : 6–7,5 V ; tension d'écrêtage exacte non confirmée). La bobine d'allumage possède une masse externe via le circuit d'éclairage : ne pas tout débrancher sans schéma exact (info N° 10133).
- **Cadre légal (novembre 2026) :** Catégorie `L1e` (`50 cm³`, `4 kW`, `45 km/h` ; les `44 km/h` = Fiche des Mines ❓). Permis AM obligatoire pour les personnes nées à partir de 1988. **Contrôle technique obligatoire depuis le 15/04/2024** ; véhicule d'avant 2017 : 1er contrôle avant le 31/12/2024, puis tous les 3 ans ; céléromètre depuis le 1er mars 2026 ; prix libre ; défaut = `135 €`. **L'utilisateur ne l'a jamais passé (échéance dépassée).** Débridage : amende de `135 €` ; assurance : déclaration sous 15 jours (L113-2), nullité si intentionnel (L113-8) ou réduction proportionnelle (L113-9).

## 4. Zones Grises (Ne Jamais Présenter Comme Données Constructeur)
- **Cotes non sourcées :** Squish de culasse AV7 (fourchette généraliste 2T `1,0–1,4/1,5 mm` mentionnée à titre indicatif uniquement), modifications du pot d'échappement (`-15 mm`, trous `Ø5 mm`, gain `+3–5 km/h`) et rabotage/pistes de culasse → présenter uniquement comme pratiques courantes non confirmées, par petits incréments, en signalant le caractère irréversible.
- **Recherches épuisées :** Ne pas relancer de recherche web ou PDF sur le squish, le pot, les couples manquants ou la valeur N·m du couple moteur tant qu'une nouvelle source primaire ou un extrait de forum exploitable n'est pas fourni.
- **Joints (12/12/2026, manuel relu) :** joints de culasse et d'échappement à remplacer à chaque remontage (MAN PDF 18) ; pot « joint neuf » à la repose, ordre « inverse de la dépose » donc écrou de 32 avant les colliers (MAN PDF 19) ; SPI lèvres vers l'extérieur (MAN PDF 16) ; pipe : joint neuf si déposée (MAN PDF 23). Recuit d'un joint cuivre : ⚠️ pratique d'atelier, non constructeur. Couple de l'écrou de pot : ❓.
