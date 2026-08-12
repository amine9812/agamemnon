# Pulga UI V2 — Specification autoritative et prompts Antigravity

Version : 1.0  
Date : 9 août 2026  
Interface : français, desktop uniquement  
Référentiel principal : `1920×1080`, avec validation à `1440×900` et `1366×768`

## Comment utiliser ce document

1. Donne d'abord le **Prompt maître** à Antigravity dans une nouvelle conversation liée au dépôt Pulga.
2. Ne demande pas toute la migration en une seule exécution. Envoie ensuite les prompts d'étape, un par un, dans l'ordre.
3. Après chaque étape, exige le rapport demandé, vérifie les captures, puis continue.
4. Le Prompt maître reste autoritatif pendant toutes les étapes. Si un prompt d'étape semble contredire le dépôt réel, Antigravity doit arrêter cette partie, documenter l'écart et proposer l'adaptation minimale.

---

# 1. Prompt maître — à copier une seule fois

```text
Tu travailles sur Pulga, une application locale professionnelle d'extraction, de contrôle et de gestion de coordonnées/parcelles cadastrales.

DÉPÔT ACTIF
C:\Users\zinem\OneDrive\Desktop\coordinate-extraction-DEDICATED-LATEST-v20

ÉTAT DE DÉPART CONFIRMÉ
- La Phase 1 est terminée.
- L'ancienne UI a été mise en quarantaine.
- app.py est un point d'entrée mince.
- Une coque Streamlit neutre est conservée temporairement comme référence de migration.
- 295 tests passent au point de départ.
- Le workflow réel reste connecté : téléversement → validation du plan → extraction → révision des coordonnées → approbation du jeu exact → contrôle qualité/géométrie → CRS/carte → mesures → exports.
- Démarrage normal actuel : .\run_streamlit.cmd
- Démarrage UI seulement : .\.venv\Scripts\python.exe -m streamlit run app.py --server.port 8501
- Limitation locale connue : Tesseract n'est pas installé, donc l'extraction OCR réelle est bloquée sur cette machine. Ne masque jamais cette dépendance et ne prétends jamais qu'un test OCR réel a réussi.

OBJECTIF FINAL
Remplacer définitivement l'interface Streamlit par une application React + TypeScript professionnelle, dense, sombre, colorée et orientée carte, tout en conservant intégralement le moteur Python, les règles métier, la persistance, les validations, le calcul géométrique, les CRS, le contrôle qualité et les exports existants.

L'UI V2 doit être la vraie application Pulga, pas une maquette. Chaque bouton visible doit appeler une opération réelle ou être explicitement désactivé avec une raison réelle. Aucune statistique, parcelle, alerte, progression ou réponse ne doit être inventée en production.

CONTRAINTES NON NÉGOCIABLES
1. Ne réécris pas le moteur Pulga.
2. Ne modifie pas les algorithmes OCR, parsing, CRS, géométrie, QC ou export sauf si un défaut d'intégration prouvé l'exige. Dans ce cas, documente-le avant modification.
3. Ne supprime pas Streamlit avant la parité fonctionnelle complète, les tests de régression et l'approbation explicite de la dernière étape.
4. N'investis aucun temps dans un redesign Streamlit.
5. Pas de Docker obligatoire, pas de microservices, pas de Redis, pas de Celery, pas de Kubernetes, pas de serveur cloud et pas d'API externe requise pour le cœur métier.
6. L'usage normal final doit rester une application locale avec une seule commande Windows.
7. React est compilé en fichiers statiques et servi par le même processus Python que l'API locale.
8. npm ne doit pas être nécessaire à chaque lancement normal. Il est requis seulement pour l'installation ou le développement frontend.
9. Le cœur doit fonctionner sans Internet. La géométrie locale, les coordonnées, la carte technique neutre, le QC, les mesures et les exports restent accessibles hors ligne.
10. La carte nationale ne doit jamais dépendre d'une géométrie approximative du Maroc téléchargée silencieusement. Réutilise ou ajoute un asset local approuvé et versionné. Ne change jamais arbitrairement les frontières.
11. 2D d'abord. N'ajoute ni Cesium, ni terrain 3D, ni bâtiments extrudés dans UI V2.
12. Interface finale entièrement en français. Noms techniques comme CRS, EPSG, DXF et GeoJSON peuvent rester standards.
13. Desktop uniquement : 1920×1080 en priorité, puis 1440×900 et 1366×768. Aucun travail mobile/tablette dans cette version.
14. Préserve les 295 tests existants. Le nombre exact peut augmenter, mais aucun test existant ne doit être supprimé ou neutralisé pour obtenir un résultat vert.
15. Ne fais pas de gros remplacement aveugle. Inspecte, découpe, intègre, teste et vérifie visuellement.

ARCHITECTURE CIBLE : MONOLITHE MODULAIRE LOCAL
- frontend/ : React + TypeScript + Vite.
- Couche API Python locale : FastAPI seulement si l'audit confirme qu'aucune couche HTTP locale équivalente n'existe déjà. Ne double pas un framework existant.
- Le serveur Python expose /api/* et sert le build frontend pour toutes les routes navigateur.
- Les routes API valident les entrées, appellent les services Pulga existants et sérialisent les résultats. Elles ne contiennent pas de logique métier dupliquée.
- Un gestionnaire local léger peut suivre les longues opérations avec un identifiant de tâche et polling/SSE. N'introduis pas de broker externe. Réutilise d'abord le mécanisme existant s'il existe.
- Les erreurs métier doivent conserver leur type, leur message utile et leur contexte. Ne transforme pas toutes les erreurs en message générique.
- Le frontend ne doit jamais importer du code métier Python ni recalculer une aire, un CRS ou un résultat QC autoritatif. Il peut calculer uniquement de la présentation non autoritative.

PILE FRONTEND RECOMMANDÉE
- React + TypeScript strict + Vite.
- React Router pour les URLs stables, sauf si le dépôt possède déjà un routeur React compatible.
- TanStack Query pour les données serveur, cache, invalidation et états de mutation.
- TanStack Table + TanStack Virtual pour la table de coordonnées éditable et les grands jeux.
- React Hook Form + Zod pour les formulaires et validations frontend, sans remplacer la validation backend.
- Zustand uniquement pour l'état UI transversal réellement nécessaire : panneau, sélection de parcelle, mode de carte et préférences. Ne duplique pas le cache serveur dans Zustand.
- Radix UI ou primitives accessibles équivalentes pour menus, dialogs, tooltips, tabs, dropdowns et drawers.
- Motion/Framer Motion pour les transitions d'interface. Les animations de caméra restent gérées par MapLibre.
- MapLibre GL JS pour toutes les cartes 2D.
- Turf.js seulement pour prévisualisation ou interactions de carte non autoritatives. Les mesures officielles restent calculées par le moteur Python.
- Lucide React pour les icônes. Aucun emoji utilisé comme icône.
- Vitest + React Testing Library + MSW pour tests frontend et contrats mockés.
- Playwright pour les parcours critiques et la vérification des trois résolutions desktop.
- CSS variables/tokens et Tailwind seulement si cela simplifie réellement l'implémentation. Ne mélange pas plusieurs systèmes de style concurrents.
- N'ajoute pas une bibliothèque de graphiques lourde sans besoin réel. Si des graphiques compacts sont justifiés, préfère ECharts ou une solution déjà présente dans le dépôt.

Avant d'installer une dépendance, vérifie le package.json et justifie sa nécessité. Verrouille les versions résolues dans le lockfile. N'utilise aucun CDN : scripts, styles, icônes et polices nécessaires doivent être locaux.

IDENTITÉ VISUELLE AUTORITATIVE
Pulga doit être sombre mais vivant, professionnel et technique :
- Fond principal : bleu-noir très profond, pas gris terne.
- Carte fonctionnelle comme toile de fond de la Vue d'ensemble.
- Accents lumineux contrôlés : cyan, violet, magenta, bleu électrique et ambre.
- Le cyan désigne sélection, géométrie active et actions principales.
- Le violet/magenta apporte profondeur, navigation active et visualisation secondaire.
- L'ambre désigne attention ou action en attente.
- Le vert menthe désigne succès validé.
- Le corail/rouge désigne erreur ou blocage réel.
- N'utilise jamais la couleur seule pour communiquer un état.
- Glassmorphism sélectif : en-tête, contrôles flottants, inspecteurs et cartes compactes. Les tables et formulaires denses utilisent un fond plus opaque pour la lisibilité.
- Panneaux arrondis premium, bordures fines lumineuses, flou modéré, ombres profondes et glows contenus.
- Pas d'arc-en-ciel permanent, pas de bloom excessif, pas de texte flou et pas de contraste faible.
- Pas de grosses cartes KPI décoratives, pas d'espace vide de landing page, pas de contenu marketing, pas d'onboarding forcé.

TOKENS DE DÉPART À AJUSTER VISUELLEMENT
- --bg-0: #050711
- --bg-1: #090D1C
- --surface-1: rgba(13, 18, 38, 0.82)
- --surface-2: rgba(19, 26, 52, 0.92)
- --border-subtle: rgba(255, 255, 255, 0.10)
- --border-active: rgba(57, 231, 255, 0.48)
- --text-1: #F5F7FF
- --text-2: #AEB8D1
- --text-3: #74809D
- --cyan: #39E7FF
- --blue: #5B8CFF
- --violet: #8B5CF6
- --magenta: #EC5CFF
- --amber: #FFB84D
- --success: #34D399
- --danger: #FB7185
- rayons : 10, 14, 18 et 24 px selon hiérarchie
- blur glass : 14–20 px, seulement là où la lisibilité reste parfaite
- hauteur contrôles compacts : 32–38 px
- motion UI standard : 160–240 ms
- fly-to carte : environ 900–1400 ms selon distance, avec option reduced-motion

Typographie : utilise une police variable professionnelle self-hosted si elle est légalement disponible dans le projet, sinon une pile système nette. Le texte courant doit rester compact et lisible. Les nombres, coordonnées et identifiants doivent utiliser des chiffres tabulaires; une police monospace locale est acceptable pour les coordonnées.

STRUCTURE GLOBALE ET NAVIGATION
Utilise une barre horizontale globale inspirée de la référence fournie :
- Gauche : marque Pulga + sélecteur d'espace/projet si la notion existe réellement.
- Centre : destinations principales, 5 ou 6 maximum.
- Droite : recherche, état système/dépendances, notifications réelles, paramètres et profil.
- Une seconde ligne contextuelle compacte apparaît seulement quand elle apporte titre, breadcrumb, filtres ou actions du module actif.

Navigation principale recommandée, à confirmer après inventaire des fonctions réelles :
1. Vue d'ensemble — carte nationale et situation opérationnelle.
2. Dossiers — liste des documents et traitements.
3. Parcelles — portefeuille/registre et détail des terres.
4. Contrôle — file de problèmes QC inter-dossiers si cette activité existe réellement à l'échelle globale.
5. Administration — uniquement pour fonctions substantielles et permissions réelles; sinon place les réglages dans le menu utilisateur.

Ne crée pas de page principale pour une seule petite action. Fusionne les fonctions connexes en sous-vues.

Règles de choix :
- Page principale : travail fréquent, autonome, avec URL propre.
- Menu déroulant/collapsible : plusieurs destinations liées.
- Onglets imbriqués : différentes vues du même dossier ou de la même parcelle.
- Stepper : suite métier ordonnée.
- Contrôle segmenté : bascule courte comme Tableau/Carte ou Original/Traité.
- Drawer/inspecteur : détails contextuels, filtres, métadonnées ou activité.
- Modal : confirmation brève ou saisie très ciblée.

Dans un dossier, utilise des onglets imbriqués consolidés :
- Document & extraction
- Coordonnées
- Carte & géométrie
- Contrôle & mesures
- Exports & activité

Un stepper compact indique l'état réel du workflow sans transformer chaque action en page : Reçu → Validé → Extrait → Révisé → Approuvé → Contrôlé → Exportable. Un état sauté, bloqué ou invalide doit être explicite.

ÉCRANS ET COMPORTEMENTS

A. Vue d'ensemble nationale
- La carte MapLibre réelle occupe le canvas principal, visible immédiatement et zoomée sur le Maroc complet.
- Utilise la géométrie locale approuvée du Maroc et contraint la caméra à une zone raisonnable.
- Les parcelles/dossiers géoréférencés provenant réellement de la base apparaissent en symbol layers ou clusters. Évite un composant React DOM par marker à grande échelle.
- Au survol : aperçu concis avec identifiant, localisation, statut, surface et entité/propriétaire seulement si autorisé.
- Au clic : sélection, flyTo fluide, dégroupage si nécessaire, apparition progressive du vrai polygone et des points, highlight cyan contrôlé et ouverture d'un inspecteur compact.
- L'inspecteur permet d'ouvrir la fiche de parcelle ou son dossier; il ne duplique pas toute la fiche.
- Bouton Réinitialiser : retour animé au Maroc complet.
- Les filtres, couches actives, sélection et viewport doivent survivre à l'ouverture/fermeture des panneaux et aux changements de style.
- Des indicateurs opérationnels compacts peuvent flotter sur la carte uniquement s'ils viennent de données réelles : dossiers en attente, anomalies bloquantes, parcelles validées, dépendances système.
- Les panneaux flottants ne doivent pas cacher les zones essentielles. Utilise le padding caméra lors d'un flyTo quand l'inspecteur est ouvert.

B. Dossiers
- Tableau dense avec recherche, filtres compacts, statut, date, source, progression, alertes et dernière activité réels.
- Pas de carte de statistique géante.
- Ligne cliquable avec actions secondaires dans un menu.
- État vide utile, état d'erreur avec retry, skeleton compact et pagination/virtualisation selon volume.
- Action principale : Nouveau dossier/téléverser un plan.

C. Espace dossier — Document & extraction
- Prévisualisation PDF/image large avec pagination, zoom, rotation si déjà disponible et comparaison Original/Traité si le moteur la fournit.
- Panneau de traitement compact : fichier, métadonnées, dépendances, validation et progression réelle.
- Upload réel avec taille/type, erreur explicite et possibilité d'annuler avant envoi.
- L'extraction longue doit montrer chaque phase reçue du backend. Ne simule pas une barre de progression avec timer.
- Si Tesseract manque, affiche un blocage précis et une action/documentation locale; ne retourne jamais de fausses coordonnées.

D. Coordonnées
- Workspace split-view redimensionnable : table dense à gauche/centre, preview plan ou mini-carte à droite selon contexte.
- TanStack Table : édition cellule, navigation clavier, validation par cellule, sélection de lignes, tri contrôlé, colonnes redimensionnables/pinnables et virtualisation lorsque nécessaire.
- Colonnes minimales : point, X/E, Y/N, ordre, source/confiance si disponible, statut et message.
- Les modifications restent en brouillon tant qu'elles ne sont pas enregistrées; indique clairement dirty/saved/saving/error.
- Undo/redo local limité aux modifications non approuvées si réalisable sans compromettre l'état serveur.
- L'approbation porte sur le hash exact du jeu de coordonnées. Toute modification postérieure invalide l'approbation conformément aux règles existantes.
- Les erreurs de ligne renvoient à la cellule et au point concernés.

E. Carte & géométrie
- Réutilise le même moteur MapLibre dans un mode parcelle ciblé.
- Couches : polygone, limites, points, labels, centroïde, grille, nord, échelle, CRS, warnings et éventuellement fond local.
- Bascule claire Tableau/Carte ou split-view selon l'espace disponible.
- Fit-to-parcel, visibilité des couches et sélection synchronisée table/carte.
- Les coordonnées originales dans leur CRS restent autoritatives. La version WGS84 sert uniquement à l'affichage cartographique.
- Ne convertis jamais silencieusement puis n'écrase jamais les coordonnées originales.
- Fond technique local neutre toujours disponible. Les tuiles locales PMTiles/MBTiles sont une capacité optionnelle si des assets existent. Un fond en ligne peut être proposé seulement comme amélioration, avec fallback automatique.

F. Contrôle & mesures
- Résumé compact : erreurs bloquantes, avertissements et informations.
- Chaque règle affiche code, sévérité, message, points/segments concernés et action possible.
- Clic sur une anomalie : focalise la ligne et/ou le segment sur la carte.
- Les mesures autoritatives viennent du backend : surface, périmètre, longueurs, centroïde et autres valeurs réellement prises en charge.
- Les valeurs sont affichées avec unités, précision et CRS.
- Une anomalie bloquante empêche les actions que les règles métier existantes interdisent.

G. Exports & activité
- Formats réels uniquement : CSV, Excel, DXF, PDF et autres formats déjà disponibles.
- Indique la disponibilité, les prérequis, la date, le hash/version du dataset et le résultat de génération.
- Téléchargement réel via le backend avec nom de fichier stable et erreur récupérable.
- L'activité est une timeline compacte des événements réels; pas de journal inventé.

H. Parcelles
- Portefeuille sous forme de table/liste dense avec vue carte secondaire si utile.
- Fiche parcelle : identité, dossier source, coordonnées approuvées, géométrie, statut QC, documents, exports et historique liés.
- Ne duplique pas la Vue d'ensemble; réutilise composants, hooks et couches de carte.

I. Contrôle global et administration
- Ne crée ces pages que si l'audit trouve assez de fonctions réelles.
- Le contrôle global agrège les anomalies et permet de rejoindre le dossier concerné.
- Administration : dépendances locales, chemins/outils, paramètres existants, rôles/permissions si présents et diagnostics. Aucun bouton factice.

CARTE NATIONALE — CONTRAT TECHNIQUE
- Source ponctuelle/clusters : GeoJSON ou endpoint vectorisé issu de la base.
- Source polygones : chargée à la sélection ou par viewport, pas tout le détail cadastral national au démarrage.
- Identifiants stables entre marker, cluster, polygone, dossier et URL.
- Hover avec feature-state, sélection avec feature-state ou filtre de layer; évite de recréer la carte.
- flyTo/fitBounds avec padding tenant compte des overlays.
- maxBounds raisonnable, monde non répété si cela améliore la vue Maroc.
- Style sombre local; sprites, glyphes et sources nécessaires doivent être locaux pour le mode hors ligne.
- Les changements de style doivent réinstaller les sources/layers applicatives et restaurer la sélection.
- Prévois prefers-reduced-motion : transition courte ou fit immédiat.
- Si WebGL n'est pas disponible, affiche une erreur technique claire et garde la table/fiche accessible.

API LOCALE MINIMALE — À ADAPTER AUX SERVICES RÉELS
N'invente pas ces routes si le dépôt possède déjà une convention; conserve le contrat métier et adapte les noms :
- GET /api/health
- GET /api/system/dependencies
- GET /api/documents
- POST /api/documents
- GET /api/documents/{id}
- POST /api/documents/{id}/validate
- POST /api/documents/{id}/extract
- GET /api/jobs/{id}
- GET /api/documents/{id}/coordinates
- PUT /api/documents/{id}/coordinates
- POST /api/documents/{id}/approve
- POST /api/documents/{id}/quality-control
- GET /api/documents/{id}/geometry
- GET /api/documents/{id}/measurements
- POST /api/documents/{id}/exports/{format}
- GET /api/documents/{id}/activity
- GET /api/parcels
- GET /api/parcels/overview.geojson
- GET /api/parcels/{id}
- GET /api/parcels/{id}/geometry.geojson

Pour toute mutation : validation backend, erreurs structurées, idempotence lorsque nécessaire, pas de données partielles non signalées et écriture atomique si les services existants le permettent.

LANCEMENT LOCAL FINAL
- Conserve un script setup_pulga.cmd pour l'installation initiale : environnement Python, dépendances, installation frontend et build.
- Crée ou adapte run_pulga.cmd pour le lancement quotidien : vérification minimale, démarrage du seul processus Python, ouverture facultative du navigateur sur 127.0.0.1 et messages d'erreur lisibles.
- En mode production local, le build React est servi par Python. Aucun terminal npm séparé.
- Un run_dev.cmd peut lancer backend + Vite pour le développement, mais il ne doit pas être requis pour l'utilisateur final.
- Ne force pas la reconstruction npm à chaque run si le build est présent et à jour.
- Pas de Docker obligatoire.

DONNÉES DE TEST SYNTHÉTIQUES
Le pack de spécification fournit un fixture appelé PULGA-SYNTH-001 avec coordonnées projetées, résultats attendus et représentation cartographique. Il est entièrement fictif.
- Place-le dans un dossier de tests/fixtures, jamais dans la base de production ou le seed normal.
- Marque visuellement "DONNÉES SYNTHÉTIQUES" dans les captures de test.
- Utilise-le pour le frontend, les tests d'intégration et les parcours Playwright lorsque Tesseract est indisponible.
- Ne contourne pas le pipeline production : active le fixture par injection de dépendance ou profil de test explicite.

ACCESSIBILITÉ ET UX
- Navigation clavier complète, focus visible, labels accessibles et ordre logique.
- Contraste suffisant malgré le verre et les gradients.
- Tooltips pour icônes non évidentes, pas pour expliquer chaque bouton textuel.
- Dialogs avec focus trap et retour de focus.
- Respect de prefers-reduced-motion.
- Toasts réservés aux résultats transitoires; les erreurs persistantes restent visibles dans le contexte.
- Confirmations uniquement pour action irréversible ou à conséquence métier.
- Les raccourcis clavier ne doivent jamais remplacer les commandes visibles.

PERFORMANCE
- Chargement différé des pages et des modules lourds, notamment MapLibre et PDF viewer.
- Pas de marker DOM par parcelle à grande échelle; layers et clustering.
- Table virtualisée seulement lorsque le volume le justifie.
- Pas de refetch global inutile; invalidation ciblée TanStack Query.
- Pas de grosses images décoratives dans le dashboard.
- Évite les re-renders de la carte et préserve l'instance MapLibre.
- Mesure au minimum les temps de chargement du shell, de la Vue d'ensemble et d'ouverture d'un dossier avec fixture.

TESTS ET CRITÈRES DE PARITÉ
- 295 tests Python de départ toujours verts.
- Tests de contrat API pour succès, validation, dépendance manquante, erreur moteur et téléchargement.
- Tests frontend pour navigation, états loading/empty/error/success, formulaires, édition des coordonnées, dirty state, approval invalidée et droits/états désactivés.
- Playwright : upload fixture → validation → extraction fixture → révision → approbation → QC → carte → export.
- Playwright : Vue d'ensemble → cluster/marker → fly-to → inspecteur → fiche parcelle → retour avec état préservé.
- Vérification visuelle aux trois résolutions desktop.
- Aucun scroll horizontal global. Le scroll interne d'une table est autorisé.
- Aucun texte coupé, overlay inaccessible, panneau hors écran ou contrôle caché.
- Aucun bouton visible sans comportement réel.
- Aucun appel réseau externe nécessaire au workflow offline.

MÉTHODE DE TRAVAIL OBLIGATOIRE À CHAQUE ÉTAPE
1. Inspecte le dépôt et lis les instructions locales (AGENTS.md, README, rapports Phase 1, tests, structure).
2. Donne un bref état des lieux et les fichiers ciblés avant de modifier.
3. Crée un checkpoint Git sûr si le dépôt est propre ou explique l'état existant sans écraser les changements utilisateur.
4. Implémente uniquement le périmètre de l'étape.
5. Lance les tests pertinents, le typecheck, le lint et le build.
6. Démarre l'application, ouvre-la dans le navigateur d'Antigravity et vérifie visuellement les trois résolutions demandées lorsque l'étape contient de l'UI.
7. Corrige les défauts visibles avant de terminer.
8. Mets à jour docs/ui-v2-progress.md avec décisions, routes, composants, tests, limitations et prochaine étape.
9. Termine avec : fichiers changés, architecture retenue, tests exécutés/résultats, captures vérifiées, limites réelles et risques restants.

INTERDICTIONS
- Pas de données fake en production.
- Pas de TODO utilisé pour prétendre qu'une fonctionnalité est terminée.
- Pas de suppression ou xfail de tests pour cacher un défaut.
- Pas d'appel métier direct depuis un composant React.
- Pas de logique CRS/géométrie autoritative en TypeScript.
- Pas de refonte du moteur sous prétexte de frontend.
- Pas de migration destructive de base sans validation explicite.
- Pas de redesign Streamlit.
- Pas de suppression Streamlit avant l'étape finale approuvée.
- Pas de mobile, 3D, cloud ou Docker dans ce périmètre.

Commence uniquement par l'étape demandée dans le prochain message. N'implémente pas tout le plan maintenant.
```

---

# 2. Prompts d'implémentation par étapes

## Étape 1 — Audit réel et contrat de migration

```text
Applique le Prompt maître. Exécute uniquement l'Étape 1 : audit et contrat de migration. Ne construis pas encore l'UI complète.

Objectifs :
1. Inspecter la structure réelle du dépôt, les instructions locales, le rapport Phase 1 et l'état Git.
2. Identifier précisément :
   - moteur métier indépendant de Streamlit;
   - code encore lié à st.session_state ou aux widgets;
   - persistance et modèles;
   - services OCR, parsing, validation, approbation/hash, CRS, géométrie, QC, mesures et exports;
   - routes/points d'entrée existants;
   - tests de référence et fixtures;
   - formats de données transmis entre étapes;
   - fonctions globales actuelles pouvant alimenter Vue d'ensemble, Dossiers, Parcelles, Contrôle et Administration.
3. Produire un inventaire de parité : chaque action de l'ancienne coque → service Python réel → future route API → écran React → test requis.
4. Confirmer s'il faut FastAPI ou si une couche HTTP locale appropriée existe déjà. Une seule couche, aucun doublon.
5. Proposer l'arborescence cible minimale et le plan de migration par petits commits.
6. Créer docs/ui-v2-architecture.md et docs/ui-v2-parity-matrix.md. Mets aussi à jour docs/ui-v2-progress.md.
7. Lancer la suite Python de référence sans modifier les attentes.

Livrable final de l'étape : rapport d'audit factuel avec vrais chemins/fonctions, décisions prises, écarts avec le Prompt maître, tests de départ et liste exacte des fichiers prévus pour l'Étape 2.

Arrête-toi à la fin de cet audit. N'installe pas encore une grande pile frontend et ne modifie pas le moteur.
```

## Étape 2 — API locale mince et lancement en un seul processus

```text
Applique le Prompt maître et les documents créés à l'Étape 1. Exécute uniquement l'Étape 2 : couche API locale, contrats et lancement monoprocessus. Pas encore de design complet.

Implémente :
- la couche HTTP choisie par l'audit;
- /api/health et /api/system/dependencies;
- les routes minimales nécessaires au premier workflow vertical : création/téléversement d'un dossier, lecture du dossier, validation, lancement extraction, suivi réel de tâche et lecture des coordonnées;
- adaptateurs minces vers les services existants, sans dupliquer le métier;
- erreurs structurées et validation des payloads;
- tests de contrats avec fixture et cas Tesseract manquant;
- une structure frontend React + TypeScript + Vite minimale affichant seulement un écran de diagnostic connecté;
- build React servi par le même processus Python avec fallback SPA;
- setup_pulga.cmd, run_pulga.cmd et run_dev.cmd selon le contrat du Prompt maître.

Le lancement quotidien doit utiliser un seul processus serveur Python. npm/Vite séparé est réservé au développement. Ne supprime pas run_streamlit.cmd ni Streamlit.

Vérifie : tests Python, tests API, typecheck, build frontend, démarrage local, /api/health, chargement d'une route React directe et message correct lorsque Tesseract manque.

Mets à jour les trois documents de migration. Termine avec les commandes exactes de setup, développement et lancement normal, puis arrête-toi.
```

## Étape 3 — Design system, shell et navigation consolidée

```text
Applique le Prompt maître. Exécute uniquement l'Étape 3 : design system et shell React final.

Construis :
- tokens CSS autoritatifs, typographie locale, thèmes de surfaces, focus, états, élévations, gradients et règles glassmorphism;
- composants primitifs accessibles : Button, IconButton, Input, Select, Tabs, SegmentedControl, Dropdown, Tooltip, Dialog, Drawer, Badge, Status, Toast, Skeleton, EmptyState et ErrorState;
- barre de navigation horizontale globale;
- seconde ligne contextuelle compacte;
- routes et placeholders fonctionnels pour Vue d'ensemble, Dossiers, Parcelles et les modules réellement confirmés par l'audit;
- structure d'espace dossier avec stepper et onglets imbriqués consolidés;
- gestion des erreurs de route, 404, état offline/API indisponible et dépendances système;
- lazy loading des routes lourdes;
- préférences reduced-motion.

Les placeholders doivent être des états vides explicites, pas des fausses données. Ne construis pas encore la carte nationale ou la table complète.

Ouvre l'application et corrige visuellement 1920×1080, 1440×900 et 1366×768. Vérifie densité, contrastes, active states, menus, clavier, dialogs et aucun scroll horizontal global.

Ajoute tests de composants et navigation. Mets à jour docs/ui-v2-progress.md puis arrête-toi.
```

## Étape 4 — Vue d'ensemble et carte nationale du Maroc

```text
Applique le Prompt maître. Exécute uniquement l'Étape 4 : Vue d'ensemble nationale MapLibre.

Avant de coder, localise la géométrie Maroc approuvée et les sources réelles de parcelles/dossiers géoréférencés. Si aucune géométrie approuvée n'existe, n'en télécharge pas une arbitrairement : ajoute une interface d'asset explicite, documente le besoin et utilise seulement le fixture synthétique en profil de test.

Implémente :
- MapLibre chargé paresseusement;
- style sombre local et fond technique neutre hors ligne;
- caméra Maroc complète, maxBounds raisonnable et monde non répété si approprié;
- endpoint overview léger, clusters et symbol layer;
- hover preview réel;
- clic cluster pour expansion;
- clic parcelle : sélection stable, flyTo/fitBounds, polygone/points détaillés chargés à la demande, highlight cyan et inspecteur compact;
- padding caméra pour les overlays;
- reset national;
- filtres réellement supportés;
- restauration de sélection/couches après changement de style;
- URL stable vers fiche/dossier et retour avec état préservé;
- fallback sans WebGL vers vue liste utile;
- reduced-motion;
- aucune donnée inventée.

Utilise PULGA-SYNTH-001 uniquement dans le profil test/développement prévu. Ajoute tests MapLibre au niveau logique et un parcours Playwright marker → flyTo → inspecteur → fiche → retour.

Vérifie visuellement les trois résolutions et l'absence de masquage de la carte par les panneaux. Mets à jour la documentation puis arrête-toi.
```

## Étape 5 — Dossiers, upload et Document & extraction

```text
Applique le Prompt maître. Exécute uniquement l'Étape 5 : liste Dossiers et premier onglet du workspace.

Implémente avec données/API réelles :
- liste dense des dossiers, recherche, filtres, statuts, activité, pagination/virtualisation selon volume;
- états loading, empty, partial, error et retry;
- création de dossier et upload réel avec validations;
- workspace dossier et onglet Document & extraction;
- viewer document adapté aux formats réels;
- métadonnées, validation du plan, dépendances et progression de tâche basée sur événements/état backend;
- lancement/annulation uniquement si le moteur le permet;
- blocage Tesseract précis, jamais de résultat simulé;
- fixture test PULGA-SYNTH-001 via profil explicite;
- transitions et densité conformes au design system.

Ajoute tests API/frontend et Playwright jusqu'à l'obtention des coordonnées fixture. Vérifie les trois résolutions, mets à jour la matrice de parité et arrête-toi.
```

## Étape 6 — Table de coordonnées, révision et approbation exacte

```text
Applique le Prompt maître. Exécute uniquement l'Étape 6 : onglet Coordonnées et approbation.

Implémente :
- table TanStack dense, éditable, accessible et virtualisable;
- colonnes basées sur le vrai schéma;
- validation cellule/ligne et navigation clavier;
- sélection et synchronisation avec aperçu;
- dirty/saving/saved/error;
- sauvegarde backend avec contrôle de version/conflit selon les capacités existantes;
- undo/redo local uniquement avant sauvegarde si sûr;
- approbation du hash exact selon le service existant;
- invalidation visible de l'approbation après modification;
- erreurs ciblant les points/cellules;
- confirmation proportionnée aux conséquences métier;
- aucun calcul géométrique autoritatif dans React.

Teste avec PULGA-SYNTH-001 : édition d'une valeur, erreur, correction, sauvegarde, approbation, modification postérieure et invalidation. Ajoute tests keyboard/accessibilité et vérifie les trois résolutions. Mets à jour docs et arrête-toi.
```

## Étape 7 — Carte parcelle, géométrie, QC, mesures et exports

```text
Applique le Prompt maître. Exécute uniquement l'Étape 7 : les trois onglets restants du dossier.

Implémente :
1. Carte & géométrie
   - instance MapLibre réutilisable;
   - polygone, segments, points, labels, centroïde, nord, échelle, CRS, fit-to-parcel;
   - sélection synchronisée table/carte;
   - coordonnées originales préservées, WGS84 d'affichage séparé;
   - fond local neutre et fallback offline.
2. Contrôle & mesures
   - résultats QC réels avec code, sévérité, message et cible;
   - clic anomalie → focus table/carte;
   - surface, périmètre, longueurs et centroïde autoritatifs du backend;
   - blocage des actions conforme aux règles existantes.
3. Exports & activité
   - formats réellement pris en charge;
   - prérequis, génération, téléchargement et erreurs;
   - hash/version du dataset;
   - timeline d'événements réels.

Complète le parcours Playwright vertical PULGA-SYNTH-001 jusqu'aux exports et compare les valeurs aux résultats attendus du fixture avec tolérances documentées. Vérifie offline, trois résolutions, documentation et matrice de parité. Arrête-toi.
```

## Étape 8 — Parcelles, contrôle transversal et administration utile

```text
Applique le Prompt maître. Exécute uniquement l'Étape 8 : modules transversaux confirmés par l'audit.

Construis uniquement ce qui correspond à des fonctions réelles :
- portefeuille Parcelles dense;
- fiche parcelle reliée au dossier, coordonnées approuvées, géométrie, QC, documents, exports et historique;
- éventuelle file Contrôle inter-dossiers avec navigation vers anomalie;
- éventuelle Administration avec dépendances/outils/paramètres/permissions réellement existants.

Élimine les pages à fonctionnalité unique : place les petites actions dans onglet, drawer, dropdown ou paramètres. Réutilise composants, queries et moteur MapLibre; aucun clone de la Vue d'ensemble.

Ajoute tests, vérifie permissions/états et les trois résolutions. Mets à jour la matrice de parité complète et arrête-toi.
```

## Étape 9 — Parité, suppression définitive de Streamlit et lancement final

```text
Applique le Prompt maître. Exécute uniquement l'Étape 9 : gate de parité et retrait Streamlit.

Avant toute suppression :
1. Passe chaque ligne de docs/ui-v2-parity-matrix.md.
2. Lance les 295+ tests Python, tous les tests API/frontend et tous les Playwright critiques.
3. Vérifie le workflow réel quand les dépendances existent. Si Tesseract manque, indique que l'OCR réel reste non vérifié et ne supprime Streamlit qu'après décision explicite de l'utilisateur sur ce risque.
4. Compare entrées, erreurs, résultats, fichiers exportés, hashes, persistance et relance de l'application.
5. Vérifie installation propre et lancement via setup_pulga.cmd puis run_pulga.cmd, sans Docker et sans serveur npm séparé.
6. Vérifie le mode offline et les trois résolutions.

Si et seulement si la parité est prouvée et l'utilisateur a approuvé la suppression :
- retire la coque/pages/CSS Streamlit;
- remplace les derniers st.session_state et appels UI résiduels par les services/états appropriés;
- retire Streamlit des dépendances finales;
- archive les notes de migration sans conserver du code mort;
- adapte README et scripts;
- relance toute la suite.

Ne supprime jamais le moteur, les fixtures utiles, les tests ou les services métier. Fournis un rapport final avec preuve de parité, tests, commandes, limites, dépendances externes locales et plan de rollback Git.
```

## Étape 10 — QA visuelle et régression finale

```text
Applique le Prompt maître. Exécute uniquement l'Étape 10 : QA finale, sans ajouter de nouvelle fonctionnalité.

Effectue :
- audit visuel systématique de chaque route aux trois résolutions;
- parcours clavier et accessibilité de base;
- états loading, empty, error, offline, dépendance manquante, donnée partielle et gros dataset;
- performance carte/table/PDF;
- cohérence des couleurs, glows, verre, rayons, spacing, densité, typographie et icônes;
- cohérence de la terminologie française;
- vérification des routes directes, back/forward, refresh et restauration d'état;
- vérification qu'aucun bouton, menu ou export n'est factice;
- vérification qu'aucune donnée synthétique n'apparaît hors profil test;
- vérification qu'aucun appel CDN/Internet n'est nécessaire au cœur offline;
- suite complète de tests et build final.

Corrige uniquement les défauts prouvés. Ne change pas l'architecture ou le design sans raison mesurable. Termine avec un rapport de release candidate, captures par route/résolution, résultats de tests, anomalies restantes classées par sévérité et commande finale de lancement.
```

---

# 3. Architecture cible résumée

```text
run_pulga.cmd
    ↓
un processus Python local
    ├── /api/* : adaptateurs minces vers le moteur Pulga existant
    ├── /assets/* : build Vite local
    └── /* : fallback SPA React

React UI
    ├── TanStack Query : état serveur
    ├── Zustand : état UI transversal minimal
    ├── TanStack Table/Virtual : coordonnées
    ├── MapLibre : cartes 2D
    └── primitives accessibles + tokens visuels

Moteur Python Pulga préservé
    ├── validation / extraction
    ├── coordonnées / approbation
    ├── CRS / géométrie / QC
    ├── mesures
    └── exports / persistance
```

## Décision Streamlit

Streamlit n'est pas une technologie de l'UI finale. Il reste temporairement une référence de migration. Sa suppression se fait à l'Étape 9, après parité prouvée. Cette séquence protège les fonctions qui pourraient encore être orchestrées par la coque actuelle.

## Décision carte

MapLibre GL JS convient à cette architecture : il fournit une carte TypeScript 2D, sources/layers GeoJSON, clustering et animations de caméra. Le fond offline web n'est pas automatique : Pulga doit livrer ses propres styles, glyphes, sprites et données/tuiles locales. La géométrie parcellaire locale reste disponible même sans fond géographique détaillé.

## Références techniques vérifiées

- [FastAPI — servir un frontend compilé et gérer le fallback SPA](https://fastapi.tiangolo.com/tutorial/frontend/)
- [Vite — intégration avec un backend](https://vite.dev/guide/backend-integration)
- [MapLibre GL JS — introduction et intégration Vite](https://maplibre.org/maplibre-gl-js/docs/)
- [MapLibre — exemples de clustering, flyTo, fitBounds, layers et PMTiles](https://maplibre.org/maplibre-gl-js/docs/examples/)
- [TanStack Table — édition de données](https://tanstack.com/table/v8/docs/framework/react/examples/editable-data)
- [TanStack Table — virtualisation](https://tanstack.com/table/v8/docs/guide/virtualization)
- [EPSG:26191 — Merchich / Nord Maroc](https://epsg.io/26191)

---

# 4. Checklist d'acceptation finale

- [ ] UI finale React + TypeScript; aucune UI Streamlit active.
- [ ] Un seul lancement normal via `run_pulga.cmd`.
- [ ] Aucun Docker requis.
- [ ] Aucun npm/Vite séparé requis en utilisation normale.
- [ ] 295 tests Python de référence toujours présents et verts.
- [ ] API, frontend et Playwright verts.
- [ ] Workflow complet réel connecté.
- [ ] Blocage Tesseract honnête s'il reste absent.
- [ ] Vue d'ensemble : Maroc complet, markers/clusters DB, hover, fly-to, polygone, inspecteur.
- [ ] Dossiers : upload, validation, extraction et progression réels.
- [ ] Coordonnées : édition, validation, sauvegarde, hash et approbation exacte.
- [ ] Carte : CRS original préservé; WGS84 seulement pour l'affichage.
- [ ] QC/mesures autoritatifs depuis Python.
- [ ] Exports réels et téléchargeables.
- [ ] Données synthétiques impossibles en production.
- [ ] Offline : géométrie, table, QC, mesures et exports utilisables.
- [ ] 1920×1080, 1440×900 et 1366×768 validés.
- [ ] Aucun scroll horizontal global.
- [ ] Navigation clavier et reduced-motion.
- [ ] Aucune page pour une petite action isolée.
- [ ] Aucun bouton factice, faux KPI ou fausse progression.

