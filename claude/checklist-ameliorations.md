# Checklist de suivi — Guide Motobécane 50 VLC (AV7)

Liste initiale du 7 novembre 2026, remise à jour le 11 décembre 2026.

## État au 11/12/2026 (à lire en premier)
- **Ce fichier est la liste de départ du 07/11.** Le suivi détaillé ultérieur cité dans `CLAUDE.md` (entrées A12–A23, F1–F6, G1–G5, H1–H2, I1) et le fichier `claude/audit-web-review-24-11-2026.md` **ne sont pas dans le dépôt** : ils vivaient dans le Projet claude.ai, aujourd'hui vide. Ne pas les rechercher ici.
- Les sections A et B ci-dessous sont **traitées selon `CLAUDE.md` §5** (étapes 1 à 6 et brainstorm A-C faits entre le 10/11 et le 04/12). Elles n'ont pas été revérifiées ligne par ligne le 11/12 ; contrôles ponctuels faits ce jour : plus de « Certitude 98 % », de « Fiabilité 4,9/5 », de couple « M10 3,8 m.daN » ni de « 50 VCL » dans le site ; page « Règles d'or » présente.
- Questions de la section C : réponses connues depuis (clignotants 12 V et ampoules → `CLAUDE.md` §3 ; pas de notice F.D.V. ; gicleur 68 ; graisseur en bout de vilebrequin, clé à pipe de 6).

## Lot du 18/12/2026 (`v45`) — audit visuel, lots C (système visuel) et D (schémas)
- [x] Couleurs : les 99 couleurs de styles.css ramenées à 19 (script de rapprochement sur la palette : orange #CA3900 et #FF7A1A (sombre), 10 gris ardoise, rouge #B91C1C/#FEE2E2, ambre #B45309/#FEF3C7, vert #15803D/#DCFCE7, bleu #0369A1). Les couleurs entre guillemets (sélecteurs `[fill="…"]` des schémas) ne sont pas touchées. Thème sombre : fond #0F172A, cartes #1E293B, zones « subtiles » #0F172A.
- [x] Texte : 6 tailles d'écran (12, 14, 16, 20, 24, 32 px ; les pt d'impression et les `em` relatifs gardés). Police machine à écrire retirée (`--font-mono` = police normale). 17 dégradés retirés (2 fondus de défilement gardés), ombres ramenées à `--shadow-sm`.
- [x] Encadrés : 3 types (Danger rouge, À savoir gris bleuté, Astuce vert pâle), bordure gauche fine, plus de bloc bleu nuit dans le contenu (en-tête des tutoriels, carte huile, jauge, total budget). Badges : confiance (« Avis », ✅ ❓), statut, numéro d'étape ; outils (liste à puces), durées, marchands, prix et codes en texte simple ; « Fiche ↗ » en lien. Bloc CSS « LOT C » en fin de styles.css.
- [x] Emojis décoratifs retirés du texte (168 dans index.html, 17 dans app.js) ; gardés : ✅ ❓ ⚠️ 🧮 👤, ↗, ❌, 🌙/☀️ du bouton thème. 📦 de l'inventaire → ○.
- [x] Lot D : numéros posés sur les pièces, avec trait, dans les 5 schémas où la liste nomme une pièce dessinée (tambour : écrou 14 / graisseur ; remontage : joue fixe / écrou 35 ; cuve : vis / cuve ; rupteurs ×2). Les 13 autres listes numérotées sont un ordre d'opérations sans pièce à désigner : laissées en liste. Groupe `<g class="part-num">` en fin de SVG, statique.
- [x] « Étape faite » : la pastille du titre devient une case à cocher en fin d'étape (`label.step-validate-btn.step-done-check`, 49 étapes, même `data-tuto-task`).
- Contrôle : axe-core 0 violation (390 et 1280 px, clair et sombre, après 4 corrections de contraste du thème sombre), console sans erreur, fiches courtes toutes sur 1 page, budget 241,30 €.
- À signaler au propriétaire (non traité, hors lot) : les messages du mélangeur (« Dosage conseillé », « Standard Motobécane », « Plein de rodage ») ne sont pas sourcés.

## Lot du 18/12/2026 (`v44`) — audit visuel, lot B (navigation)
- [x] En-tête : sur téléphone une seule ligne (logo, titre, loupe, Mode Établi, menu, burger), 140 → 59 px ; la recherche s'ouvre sous l'en-tête par la loupe (`#btn-search-toggle`, `body.search-open`). Tablette et ordinateur : deux lignes (marque + actions, puis menu).
- [x] Menu « Imprimer ou exporter » (`#btn-tools` / `#tools-menu`) : Imprimer, Exporter le résumé PDF, Mémo réglages ; les boutons gardent leurs id (`#btn-print`, `#btn-export-pdf`, `#btn-memo`). Flèches, Échap, clic ailleurs ; le focus revient au bouton du menu à la fermeture du mémo.
- [x] Bandeau machine (`.specs-ribbon`) seulement sur l'accueil et le simulateur (`body[data-tab]`, posé par app.js).
- [x] Générique, aucun code par onglet : `[data-fold]` → carte repliable fermée ; `.tab-pane[data-auto-toc]` → sommaire « Dans cet onglet » construit à partir des blocs `[data-toc="Libellé"]`. Appliqué à Sources (18,3 → 3,8 écrans), Pannes & Pièges (18,0 → 7,7 ; la liste des pièges s'ouvre dès qu'on la filtre), Sécurité (7,2 → 5,2), Atelier (sommaire seul), Références. La recherche rapide et l'impression rouvrent les sections.
- [x] Références (19,7 → 8,4 écrans) : barre de recherche réparée (280 px vides sur téléphone), filtres de catégorie sur une ligne défilante, chiffres clés en 2 × 2, chaque carte montre statut, prix, nom et références (le reste dans « Détails et marchands »), Budget et Annuaire des marchands repliés.
- Non traité volontairement : Tutoriels (13,9 écrans, un tutoriel à la fois, étapes à lire dans l'ordre) et Glossaire (7,8, déjà filtrable).
- Contrôle : axe-core 0 violation (390 et 1280 px, clair et sombre), console sans erreur, pas de débordement horizontal, budget 18 pièces / 241,30 €, filtres, sommaires, mémo, fiche A4 OK.

## Lot du 18/12/2026 (`v43`) — audit visuel, lot A + fusion d'onglets (validé par le propriétaire le 18/12)
- [x] ⚠️ réservé au danger : 82 marques de source « ⚠️ » remplacées par une pastille grise « Avis » (`.conf-avis`, source secondaire, non issue du constructeur) dans index.html, et libellés « avis : … » dans app.js (fiche A4, résumé PDF, légende). L'amiante et les autres risques gardent ⚠️.
- [x] Tutoriel 2 renommé « Pot Tromblon : Décalaminage & Remontage » (plus de « Débridage Furtif ») ; encadré en tête : étapes 3-4 (raccourcir le tube, percer la chicane) = débridage, interdit sur route, circuit fermé ; titres des étapes 3-4 préfixés « Hors route : ».
- [x] Onglet Améliorations → groupe de menu « Hors route », titre « Améliorations moteur : circuit fermé uniquement », rappel légal (45 km/h, CT, assurance 15 jours).
- [x] Mode Établi : la bulle de 9 s qui cachait l'encadré Sécurité est remplacée par une ligne dans la page (`.theme-hint-bar`, en tête de `<main>`), marquée vue seulement au clic (« Activer », « Plus tard » ou bouton thème), car la 1re installation du service worker recharge la page.
- [x] 18 → 16 onglets : Pièges & Astuces fusionné dans « Pannes & Pièges » (`tab-diagnostic`, section `#pieges`), Archives & Mines dans « Sources, Inconnues & Mines » (`tab-sources`, section `#archives-mines`). Anciens liens `#tab-tips` / `#tab-archives` redirigés (`TAB_ALIASES`, app.js), recherche rapide redirigée. Simulateur déplacé dans « Je règle ».
- [x] Liens de texte lisibles en sombre (`a:not([class])`), bandeau de configuration en `role="region"`.
- Contrôle : 16 onglets, axe-core 0 violation (390 et 1280 px, clair et sombre), console sans erreur, filtre des pièges OK, fiche A4 du pot 4 pages avec l'encadré hors route, résumé PDF renvoie vers « Sources, Inconnues & Mines ».
- Reste de l'audit visuel du 18/12 : lots B-D (Références, bandeau fixe, grammaire des encadrés/badges).

## Lot du 11/12/2026
- [x] Tutoriel variateur : les 6 schémas refaits (classe `.vsch`) — vues de face pour les étapes où l'on tourne une pièce (sens de desserrage/serrage, clés 6/14/35), avant/après pour les étapes où l'on dépose une pièce. Faits validés respectés (graisseur avant tambour, écrou 35 pas à gauche, joue fixe pas à droite, couple ❓). Thème sombre remappé dans `styles.css` (bloc `.vsch`), impression A4 vérifiée (couleurs en attributs, donc figées correctement).
- [x] PWA réparée : `service-worker.js` et `manifest.webmanifest` étaient dans `claude/` alors que `index.html`/`app.js` les appellent à la racine → 404 sur GitHub Pages, site non installable ni hors ligne. Remis à la racine, doublon `manifest.webmanifest.txt` supprimé, `CACHE_VERSION` → `v27` (la copie du dépôt était en `v17`, pas en `v26` comme l'indiquait `CLAUDE.md`). Test local : SW actif, cache `v27`, rechargement hors ligne OK.
- [x] Notes renommées en `.md` propres : `mode-impression.md`, `sources-de-confiance.md`, `audit-web-2026-11-15.md`, `chantier-couleurs-css.md`.
- [x] Libellé d'onglet « Tutoriels Imégés » → « Tutoriels Imagés ».

- [x] (2e lot) Les 43 schémas des 9 autres tutoriels refaits dans le même style (vue de face pour ce qui se tourne, avant/après ou mauvais/bon pour ce qui se dépose ou se contrôle, listes numérotées pour les ordres d'opération). Seuls les chiffres déjà écrits dans les étapes sont repris. Légendes réécrites ; tutoriel « Broute » renuméroté FIG 7.x (il portait par erreur FIG 10.x comme « Mélange pauvre »).
- [x] (2e lot) Mobile : texte des schémas plus grand (15-16 px dans le dessin) et largeur minimale de 460 px sous 600 px d'écran, avec défilement horizontal dans le cadre du schéma (la page, elle, ne déborde pas). `CACHE_VERSION` → `v28`.

- [x] (3e lot) Animations des gestes : bouton « ▶ Voir le geste » sous 48 schémas (rotation dans le bon sens pour ce qui se visse/dévisse, pièce qui sort ou se pose, étapes qui s'allument dans l'ordre, cadre « Après » qui apparaît). Jouées au clic seulement ; statiques à l'impression et si l'appareil demande moins d'animations. `CACHE_VERSION` → `v30`.
## Points ouverts
- [x] (11/12) Sources vérifiées dans le manuel d'atelier Motobécane et la RTM : bougie 0,4 mm (au lieu de 0,6), couple écrou du tambour 3 m.kg, ordre écrou → graisseur, pneu 1,72 m par défaut. `v32`.
- [x] (11/12) 18 PDF du Projet lus en détail → `claude/reference-ia-motobecane-50vlc.md`.
- [x] (11/12) Les 22 écarts de la section 6 de la référence appliqués au site (`v33`). Réponses de l'utilisateur intégrées : deux circuits (12 V = clignotants + avertisseur ; 6 V = le reste, dont le stop 6 V 4 W), contrôle technique jamais passé (encart « Votre cas » dans Sécurité & Légalité), mention « ⚠️ non issue du constructeur » sur les données sans source Motobécane/RTM.
- [x] (12/12) Fiche rupteurs corrigée (`v34`) : avance **1,8 mm = norme du site** (choix du propriétaire : essence et huile actuelles meilleures ; 2 mm d'époque cité ✅ manuel p. 20/32 + RTM ; mention ⚠️ non constructeur), avance réglée par la came (manuel p. 22), Loctite 5 m.kg sur le rotor, encart d'ouverture raccourci → fiche A4 de 4 à 3 pages sous Chromium. Audit : `audit-site-2026-12-11` (dans le Projet claude.ai).
- [x] (12/12) **Audit UX lot 1** (`v35`, rapport « Audit UX et interface » dans le Projet claude.ai) : Zener 21465 ✅ (plan 10133, repère ⑩, relu), centrale 21435 ⚠️ à confirmer (même n° que le stop ; « 21377 » sur 10143), « 85 pulsations » et LED → ❓/⚠️ ; bandeau « configuration déclarée » avec badge 👤/❓ par valeur ; accueil sans slogans de performance ; simulateur ouvert à 5 000 tr/min (44,3 km/h 🧮, formule affichée), « +7 % » compteur retiré (❓), alerte légale dès 45 km/h ; 5 passages à la 1re personne réécrits ; liens directs `#tab-…` + retour arrière (D4 fermé).
- [x] (12/12) **Avance tranchée** (`v36`) : 1,8 mm recommandé en 2026, 2 mm d'origine, partout avec une info-bulle « i » ; composant `.tip-wrap`/`.info-tip` générique (voir `CLAUDE.md` §1) appliqué aussi à la bougie (0,4/0,6), au rapport volumétrique (8,8/7,8) et à la Zener (6,5-8/6-7,5 V). Testé : survol (ordinateur), toucher (390 px), recalage dans l'écran, impression, console sans erreur.
- [x] (12/12) **Audit UX lots 2-3** (`v37`) : onglet **Sources & Inconnues** (`tab-sources`, menu Démarrer) avec la section Sources sortie de Références (16 700 px au lieu de 26 600 sur téléphone) et la carte « ❓ Ce qu'on ne sait pas » ; onglet Carnet relié au carnet privé, « 1 000 à 2 000 km » non sourcé retiré, **sauvegarde / restauration JSON** de toutes les clés `motobecane_50vcl_*` (format vérifié, confirmation avant écrasement) ; lecture du kilométrage protégée contre une donnée abîmée ; en-tête téléphone sur une ligne (recherche + 3 boutons-icônes, 140 px) ; bulle Mode Établi fermée seule après 9 s ; fiches A4 : ligne « Sources citées dans cette fiche » + rappel « décocher En-têtes et pieds de page » ; accessibilité : 2 champs étiquetés, 12 SVG titrés ou masqués ; titre « Guide de Restauration & d'Entretien » ; hiérarchie des sources corrigée dans la section Sources (manuel > RTM).
- [ ] Fiche rupteurs, étape 3 : décrit un calage au comparateur ; le manuel utilise la jauge 1470 (PDF 20, non relu) — attendre l'outil réellement utilisé.
- [ ] Références électriques à vérifier : Zener « 23145 », centrale « 23146 », « 85 pulsations/min » (introuvables dans les 18 PDF ; Zener = 21465 selon SCH).
- [ ] Impression : tester la fiche A4 sous Firefox (page blanche signalée, boîtes `@page` non gérées) ; décocher « En-têtes et pieds de page ».
- [ ] Passer le contrôle technique (échéance dépassée) : préparer ampoules d'origine, klaxon, clignotants, freins, pot avec chicane.
- [ ] Relever les culots du feu arrière et du stop, et le numéro/code moteur (1505 ?).
- [ ] Ajouter la Fiche des Mines 50V au Projet (valeurs 4 700 tr/min, 44 km/h, 1,665 m, 69 dBA encore ❓).
- [ ] **Audit du 11/12/2026** (`claude/audit-2026-12-11.md`) — défauts D1 impression du Mémo, D2 en-tête mobile (23 % de l'écran), D3 recherche silencieuse (« bougie », « écrou ») et message périmé, D4 liens directs `#tab-…` ignorés, D5 mention « 100 % compatibilité garantie » ; améliorations A1 à A10 (cibles tactiles, Références, impressions atelier, sauvegarde des données, polices hors ligne, tableaux au clavier).
  - [x] Corrigés le 11/12 : D1 (Mémo imprimé sur 1 page A4 avec date/km et notes), D2 (en-tête mobile replié au défilement, 77 px), D3 (recherche dans tous les onglets et tutoriels, message systématique), D5 (compteur factuel), A1 (cibles tactiles 44 px). Puis D4 (12/12, `v35`), A3/A4/A9 et une partie de A2 (12/12, `v37`), A8 (`v33`).
  - [x] (17/12, `v40`) A5 bouton « Imprimer » de l'en-tête réparé (il ne faisait plus rien depuis le 06/12), A10 tableaux défilants au clavier, titres du glossaire en h3, résumé PDF aligné sur la décision d'avance. A7 fait le 18/12 (voir ci-dessous).
  - [x] (18/12, `v41`) A6 : cadre « Notes d'atelier » à lignes en fin de chaque fiche A4 (pièces posées, valeurs/couples appliqués, observations). « Mélange pauvre » passe de 3 à 4 pages, les 9 autres fiches gardent leur nombre de pages.
  - [x] (18/12, `v42`) A7 : bouton « Fiche courte (1 page) » : outils, une ligne par étape, phrases ✅ chiffrées reprises telles quelles, titres des alertes. Les 10 fiches tiennent sur une page. **Audit du 11/12 entièrement traité.**
- [x] (11/12) Optimisation : polices locales hors ligne (A8), favicon en fichier, icônes −62 %, correctif du service worker (une 404 n'écrase plus index.html en cache). `v33`.
- [x] Site en ligne vérifié par l'utilisateur le 11/12 (nouveaux schémas visibles, site installable).
- [x] « Moryama » (précisé par l'utilisateur le 11/12 : allumage électronique, passage du circuit en 12 V, ampoules à changer) : déjà présenté comme piste lourde et non indispensable dans l'onglet Électricité ; mention complétée dans le diagnostic, fiche ajoutée au glossaire, puissances d'ampoules 12 V non sourcées remplacées par « selon le kit ».

---

# Historique — liste initiale du 07/11/2026

Légende : ✅ confirmé par une source · ⚠️ contradiction à corriger · ❓ non vérifié, ne pas laisser tel quel sans source

## Contexte retenu
- Usage : route. Monté : SHA 15, rupteurs, pot « patate » d'origine, freins et pneus neufs.
- Priorités : fiabilité, confort, sécurité, puis légalité (légalité mise de côté dans cette analyse, comme demandé).
- Sources : les 3 PDF du projet (lus par OCR) et une recherche web. **Les forums Motobécane (MCF, Tobec, Mobcustom, Ventilxp) bloquent mon accès** : tout ce qui dépend d'eux reste ❓.
- Réserve : « L'Énigme électrique » et « Manuel de Restauration » sont des infographies générées (pied de page « Gemini Notebook »). Elles sont utiles mais pas officielles. L'article « le vario MBK » est une vraie page de magazine (variateur MBK 51 à billes, proche mais pas identique à la 50 VLC).

---

## A. Ce que la vérification a trouvé (par ordre de gravité)

### A1. ⚠️ Électricité : l'onglet du site contredit tes PDF (sécurité + fiabilité)
| Le site dit | Tes PDF disent |
|---|---|
| Volant « Novi » qui fait du 12 V pour les clignotants ; la Zener protège des ampoules 12 V 21 W | Éclairage en **6 V** ; la Zener écrête les surtensions du circuit 6 V ; les clignotants ont **leur propre bobine 12 V indépendante** |
| « Débranchez formellement la Zener » (conversion Moryama) | Test de régulation : moteur entre 3 000 et 4 500 tr/min, la tension doit se stabiliser **entre 6,5 V et 8 V**. Au-delà, la Zener est HS et les ampoules grillent |
| Pas de notion de boucle de masse | Sur la VLC, la bobine d'allumage a une **masse externe** : le courant doit traverser les ampoules ou le commutateur pour revenir à la masse du cadre. **Pas de boucle = pas d'étincelle** |
| Rien sur le feu stop | Contacteur de stop **3 fils**. De jour, phares éteints, **ampoule de stop grillée + freinage = le moteur cale** |

À faire sur le site :
- [ ] Réécrire l'onglet Électricité (schémas, avertissement Zener, ampoules 6 V, test 6,5–8 V, boucle de masse, contacteur 3 fils).
- [ ] Corriger les cartes « Ampoules qui grillent », « Clignotants fixes » et « Cale quand on allume le phare » (onglet Diagnostic et Mécano).
- [ ] Ajouter la **matrice de diagnostic rapide** (PDF Énigme, p. 13) : relier la sortie 6 V jaune à la masse du moteur. Si ça démarre, le défaut est dans le faisceau externe ; sinon, il est dans le moteur.
- [ ] Mettre un **avertissement** : ne rien débrancher ni modifier avant d'avoir le schéma exact de TON faisceau (le PDF cite l'« Information N° 10133 »).
- [ ] Retirer ou différer le contenu Moryama : tu as gardé les rupteurs, et la conversion 12 V n'est pas validée par tes PDF.
- ❓ Vérifier sur la moto : puissance de l'ampoule de phare (un PDF dit 6 V 15 W, un autre 6 V 6 W) et ampoules arrière (6 V 2–4 W).

### A2. ⚠️ Démontage du variateur (tutoriel 1) : sens de filetage et outils
| Le site dit | Tes PDF disent |
|---|---|
| Écrou « M10 », clé de 14, **sens anti-horaire**, « pas à droite » | **Écrou de joue fixe = pas à gauche : on desserre dans le sens horaire**. La joue fixe elle-même est à pas à droite. Douille de **35 mm** (le manuel dit « écrou de 35 mm ») |
| Arrache « 24x100 » sur le variateur | L'article : on dépose d'abord le **tambour d'embrayage** (bloquer le moteur, retirer le graisseur, extracteur), puis circlips et rondelles de calage, puis le variateur |
| Couple « 3,8 m.daN » | Aucune valeur dans les sources lues → ❓ |

- [ ] Réécrire le tutoriel 1 dans l'ordre : embrayage → circlips et rondelles → variateur → écrou de joue fixe (pas à gauche).
- [ ] Ajouter un avertissement : forcer dans le mauvais sens abîme l'outil et le filetage.
- [ ] Noter l'astuce « maison » du manuel : deux vis dans l'étau, ou une clé à chaîne, pour bloquer le canon.
- [ ] Supprimer les couples non sourcés (M10 3,8 m.daN, M32 3,2 m.daN, etc.) ou les marquer « à confirmer au manuel d'atelier ».
- Le web confirme seulement que des douilles de 35 et 36 mm existent pour cet écrou (selon les catalogues lamobylette.net et AV88&Cie). Vérifier laquelle va sur ta pièce.

### A3. ⚠️ « Montage à sec » du variateur : en contradiction avec tes sources
- Le site répète plusieurs fois « jamais de graisse » (onglet Variateur, tutoriel 1, fiche 18362A, mémo). L'article MBK dit de graisser la cage à aiguilles et les rampes de la joue mobile au remontage (variateur à billes). Le manuel dit de passer par le graisseur du vilebrequin.
- Pour **ta cage à galets F.D.V.**, je n'ai trouvé aucune notice. C'est une décision qui peut coûter cher (patinage ou usure).
- [ ] Question pour toi : as-tu la notice du vendeur de la cage 18362A / des galets M60 ? Sinon on écrit : « suivre la notice du fabricant ; en tout cas, jamais de graisse sur les flancs de joues ni sur la courroie ».

### A4. ✅ Allumage à rupteurs : à compléter (utile pour ta moto)
- ✅ Avance **1,5 mm avant le PMH** (confirmé par le manuel).
- ❓ Manquant sur le site : **écartement des rupteurs 0,35 mm** (manuel, p. 11 et 14), méthode de la pige, **papier à cigarette** pour caler la came, serrage de la came.
- [ ] Ajouter le tutoriel « Rupteurs + calage 1,5 mm » en 3 phases (écartement, point mort haut, papier à cigarette) + checklist finale.
- [ ] Ajouter la mention « un condensateur fatigué = panne des 10 minutes » avec le test d'étincelle, sans pourcentage de certitude.

### A5. ❓ Carburation : deux affirmations clés non vérifiées
- Le site affirme que l'AV7 n'a pas de clapets (admission par la jupe du piston) et que tout gicleur **≥ 68 est « strictement trop riche »**, avec **62 comme cible**. Je n'ai pas pu le confirmer : les forums bloquent l'accès. Une infographie de ton manuel écrit même « admission par clapets » sur sa couverture, donc elle contredit le site. Ce PDF est peu fiable, mais le doute est réel.
- Risque : un gicleur trop petit appauvrit le mélange et peut serrer le moteur.
- [ ] Remplacer « cible 62 » par un protocole prudent : partir plus riche, réduire par lecture de bougie, sans promettre de chiffre unique.
- [ ] Remplacer « ≥ 68 strictement trop riche » par « à ne monter que si la bougie le justifie ».
- [ ] À faire par toi si possible : relever le gicleur actuellement monté dans ton SHA 15 et la référence gravée sur le carburateur.
- [ ] Corriger le texte « blanche = montez de 2 à 4 points » par « montez d'un cran à la fois et vérifiez la prise d'air avant ».

### A6. ⚠️ Modifications irréversibles ou risquées à encadrer
- [ ] Rabotage de culasse : retirer « sans aucun risque pour le bas-moteur », « couple décuplé », « +15 % » ; ajouter les risques (cliquetis, serrage), la vérification au fil d'étain et un avertissement coût.
- [ ] Raccourcir le tube de fuite du pot, percer des trous Ø 5 mm, **chauffer la chicane au chalumeau** : irréversibles. Retirer « +3 à +5 km/h » et « 20 % plus vite », qui n'ont pas de source. Ajouter un avertissement feu et essence.
- [ ] Limer la jupe du piston de 1,5 mm : irréversible, chiffre non sourcé, avertissement coût.
- [ ] « Stop carburation » : retirer « débrayer » (pas de levier d'embrayage) et « couper le décompresseur ». Ajouter : terrain privé, casque, gants.
- [ ] Les garnitures d'embrayage et de frein anciennes peuvent contenir de l'amiante : pas de ponçage à sec, masque FFP3, humidifier.

### A7. ❓ Autres chiffres à sourcer ou retirer
- [ ] Remplacer « Certitude 98 % » du « Mécano IA » : c'est un filtre par mots-clés. Renommer en « Assistant de diagnostic » et supprimer les pourcentages.
- [ ] Supprimer « Fiabilité 4,9/5 », « Livraison 48 h », « Qualité aérospatiale », « 100 % compatibilité garantie ».
- [ ] SP98 « exclusivement » : l'éthanol est un vrai sujet pour les joints anciens, mais « vaporise à 78 °C » et « mortel » sont exagérés. Reformuler et sourcer.
- [ ] Dosage 2 % : à confirmer avec la fiche de l'huile choisie. Garder 3 % pour le rodage.
- [ ] Fiche des Mines : le site affiche des numéros et un tampon « PV N° 45.892 ». Marquer clairement « document de synthèse non officiel ».
- [ ] « Plage de rendement 5 000–6 200 tr/min », « 11x54 = +9 % de couple » : à confirmer ou présenter comme estimation.
- [ ] Nom du modèle : « VCL » sur le site, « VLC » dans le projet et tes PDF. Harmoniser (à vérifier sur la plaque ou la carte grise).

---

## B. Plan de travail (ordre accepté)

### Étape 1 — Bugs bloquants (code)
- [ ] Tutoriels 2 à 5 inaccessibles : aucun code pour les boutons `.tuto-pill-btn`.
- [ ] Cases « Étape réalisée » sans effet (pas de sauvegarde, la carte ne passe jamais en « terminé »).
- [ ] Flèches des schémas absentes : `marker-end="url(#arrow)"` sans définition du marqueur.
- [ ] Formule `\(F = m \cdot \omega^2 \cdot r\)` affichée en code brut : écrire F = m × ω² × r.
- [ ] CSS : `--transition-fast` non définie ; classes manquantes `.btn-primary`, `.btn-xs`, `.w-100`, `.mt-2`, `.text-orange`, `.text-xs`.
- [ ] Mode sombre : `--motobecane-blue` devient blanc, donc texte blanc sur fond blanc (boutons actifs, menu mobile).
- [ ] Impression : « Imprimer » sort tous les onglets ; « Imprimer ce mémo » imprime tout le guide.
- [ ] Compteurs du catalogue : transmission (7 → 8), outillage (2 → 3), « 88,10 € déjà acheté » → **110,00 €** (8 pièces). Badge « 8 composants identifiés » pour 5 lignes.
- [ ] Bécher du mélangeur : graduations 150/100/50 mL non alignées sur le niveau.
- [ ] Recherche rapide : sans gestion des accents, sans message « rien trouvé », « variateur » absent des mots-clés.
- [ ] `localStorage` sans `try/catch` (plante en navigation privée).
- [ ] Règles responsive qui visent des classes inexistantes (`.sim-grid`, `.speed-gauge-row`, `.memo-modal-box`, etc.).

### Étape 2 — Sécurité et coûts
- [ ] Badge de risque par opération (sécurité, coût, réversible ou non).
- [ ] Page « Règles d'or d'atelier » : lunettes, gants, extincteur, ventilation, moto stable, bougie débranchée.
- [ ] Alerte vitesse dans le simulateur et le calculateur de galets (freins, pneus, cadre, transmission).
- [ ] Encadré « Avant de continuer » pour les opérations lourdes (moteur, cylindre, piston).
- [ ] Amiante, essence et feu, électricité (fusible, pas de moteur sans régulation).

### Étape 3 — Chiffres et contradictions
- [ ] Tout le bloc A ci-dessus.
- [ ] Vitesses : 11×56 « bridé à 45 km/h » dans la vue d'ensemble contre 56,3 km/h dans le simulateur.
- [ ] Galets « 15x12 » ou « 12x15 » selon les pages.
- [ ] Mélange : « jamais l'huile directement dans le réservoir » contre « versez d'abord l'huile » (fiche éprouvette).
- [ ] Ajouter une section « Sources et niveau de confiance ».

### Étape 4 — Navigation et mobile
- [ ] Regrouper les 13 onglets en 4 ou 5 familles.
- [ ] Navigation par URL (`#tab-…`), glossaire, `<h1>`, ARIA des onglets, schéma accessible au clavier.
- [ ] Revoir les points de rupture mobiles.

### Étape 5 — PWA (hors ligne)
- [ ] Manifest, service worker, polices en local, mode atelier (écran allumé, gros boutons).

### Étape 6 — Vérification finale
- [ ] Ouvrir chaque onglet (bureau et mobile), console sans erreur, calculs refaits, liens marchands testés.

---

## C. Questions pour toi
1. Peux-tu **rattacher `index.html`, `app.js` et `styles.css`** dans la conversation ? Mon espace de travail n'a pas de copie du site, donc je ne peux pas encore les modifier proprement.
2. Ta moto a-t-elle bien des **clignotants** ? Quelles ampoules de phare et de feu arrière (valeurs inscrites sur les culots) ? oui avec clignotants en 12v. 
3. As-tu une **notice** de la cage à galets F.D.V. (vendeur) ? non.
4. Quel **gicleur** est monté dans ton SHA 15 aujourd'hui ? Je ne sais pas encore.
5. Sais-tu si ta moto a un **graisseur** en bout de vilebrequin ? Je ne sais pas encore.
