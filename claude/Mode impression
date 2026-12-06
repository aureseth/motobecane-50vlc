# Mode impression — Fiche A4 « pas-à-pas » (proposition A)

Décision utilisateur du 03/12/2026 : la proposition A (parmi A fiche pas-à-pas, B planche des 7 pièces, C aide-mémoire d'établi) est retenue et doit s'appliquer à TOUS les tutoriels.

## Utilisation
Onglet « Tutoriels Imagés » → choisir un tutoriel → « Imprimer la fiche A4 de ce tutoriel » → dans la fenêtre d'impression, destination « Enregistrer au format PDF » (ou imprimante A4 portrait, marges par défaut).

## Fonctionnement (app.js §6b, styles.css bloc « FICHE A4 PAS-À-PAS »)
1. Clic → `buildPrintTutoView(panneau actif)` remplit `#print-tuto-view`, ajoute `body.print-mode-tuto`, puis `window.print()` après 50 ms.
2. `@media print` : tout `body > *` sauf `#print-tuto-view` est masqué ; `page: tuto` applique `@page tuto` (A4 portrait, marges 10/9/14 mm).
3. `afterprint` → `cleanupPrintTuto()` vide la vue et retire la classe.

## Structure HTML attendue d'un tutoriel (pour qu'il soit imprimable sans code)
- `.tutorial-panel#tuto-xxx` > `.tuto-overview-card` (`.sub-heading`, `.tuto-overview-title`, `.meta-badge`×n, `.tool-tag`×n, `.step-box-alert` optionnel) puis `.tuto-step-card`×n.
- `.tuto-step-card` : `.step-circle`, `h3`, `.tuto-step-header small`, `.tuto-svg-wrap svg` + `.svg-caption`, `.step-instruction` (phrases « 1. … » séparées par `<br>`), `.step-box-alert`/`.step-box-tip` dans `.tuto-step-details`, `input[data-tuto-task]`.
- Un tutoriel sans `.tuto-overview-card` ou sans étape : toast « Aucun tutoriel à imprimer ».

## Points techniques à ne pas casser
- Les SVG sont clonés avec `fill`/`stroke` figés en style inline `!important` : nécessaire car `body.theme-dark svg text[fill=…]` (styles.css ~L2340) recolore tous les SVG de la page.
- Le reset des marges `.print-tuto-view` utilise `:where()` pour ne pas écraser les marges des classes `.pt-*`.
- Les pictogrammes ! / i des alertes et astuces sont dessinés en CSS ; le pictogramme emoji de tête du `<strong>` est retiré par le JS. Les ✅/⚠️/❓ dans le corps du texte sont conservés (police emoji du système).
- Légende de pied de page : « ✅ confirmé par une source citée sur le site » — ne jamais écrire « certifié ».

## Vérification (04/12)
Script Playwright (`page.emulate_media('print')` + `page.pdf(prefer_css_page_size=True)`) sur les 10 panneaux en thème clair et sombre ; rasterisation `pdftoppm` ; contrôle du nombre d'étapes et des débordements. Pages obtenues : vario 4, pot 3, embrayage 3, carbu 2, squish 2-3, rupteurs 3-4, broute 6, décalaminage 3, freins 3, mélange pauvre 3.

## Limites connues
- Étapes jamais coupées → blancs possibles en bas de page (surtout rupteurs : grand bandeau d'alerte en page 1).
- Texte des schémas petit (~5-6 pt).
- Non testé sur Firefox/Safari ni sur papier.
