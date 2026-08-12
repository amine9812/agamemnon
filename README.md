# Pulga — Guide complet du projet

> Documentation du code actuel de `C:\Users\zinem\OneDrive\Desktop\coordinate-extraction-DEDICATED-LATEST-v20`  
> Version applicative déclarée : `1.0.0-dev.1`  
> Révision de schéma : `0001_initial_platform`  
> Mise à jour de ce guide : 12 août 2026

## Comment lire ce guide

Ce document part d’une présentation simple, puis descend progressivement vers le frontend, l’API, les services, la base et les fichiers. Le code actif est la source de vérité. Les anciennes spécifications sont utiles pour comprendre l’origine du projet, mais elles ne prouvent pas qu’une fonction existe.

Quand une idée apparaît dans une spécification sans équivalent dans les dépendances, imports, routes ou composants actuels, elle est signalée ainsi :

> **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.**

La fixture `PULGA-SYNTH-001` est fictive et réservée aux tests. Elle ne doit jamais être comprise comme une parcelle, une extraction OCR ou une donnée de production.

## 1. Présentation générale

Pulga est une application locale de traitement de plans et de gestion de parcelles. Son point de départ est généralement un plan image ou PDF contenant un tableau imprimé de coordonnées. Ces coordonnées décrivent les points d’une limite parcellaire, mais elles ne sont pas encore structurées ni directement utilisables par une base de données ou une carte.

L’utilisateur téléverse le document dans un projet. Pulga conserve le fichier original, vérifie qu’il est lisible et qu’il possède les caractéristiques d’un plan technique, puis utilise Tesseract pour lire le texte. Des règles déterministes transforment ensuite ce texte en lignes contenant un identifiant de point, une coordonnée X et une coordonnée Y.

L’extraction n’est pas considérée comme une décision finale. L’utilisateur relit et corrige les valeurs dans une table. Le jeu de coordonnées est sauvegardé dans une version, soumis à révision et approuvé avec une empreinte SHA-256 correspondant au contenu exact. Une modification postérieure crée une nouvelle version brouillon au lieu de réécrire la version approuvée.

Une version approuvée peut être associée à une parcelle. Pulga propose des systèmes de coordonnées plausibles, mais l’utilisateur doit confirmer explicitement le code EPSG. Le backend construit alors une géométrie, la transforme vers WGS84 pour l’affichage web, exécute des contrôles qualité et calcule surface, périmètre et centroïde.

L’application présente deux cartes MapLibre : une Vue d’ensemble dans un contexte mondial, centrée sur le Maroc, et une carte détaillée de la parcelle. L’utilisateur peut aussi enregistrer des mesures entre points et produire des exports CSV, XLSX, DXF et PDF.

Le public exact n’est pas nommé comme une organisation précise dans le code. Les concepts, rôles et écrans indiquent un usage professionnel de gestion de projets fonciers : opérateurs, réviseurs, superviseurs, administrateurs et lecteurs.

L’interface est en français et cible les postes Windows desktop. En utilisation normale, un seul processus Python sert l’API FastAPI et le build React. PostgreSQL/PostGIS, le stockage local et Tesseract sont des dépendances requises. La carte peut afficher les limites marocaines et les géométries locales sans Internet, mais le fond mondial détaillé CARTO ou MapLibre nécessite un accès au fournisseur configuré. Ollama/Qwen est facultatif.

### Pulga en quelques lignes

Pulga transforme un plan image ou PDF en un ensemble de coordonnées révisable.  
Tesseract lit le texte ; un parseur déterministe recherche les lignes Point/X/Y.  
L’utilisateur corrige les valeurs puis approuve une version exacte, identifiée par hash.  
Le CRS n’est jamais accepté silencieusement : une confirmation humaine est obligatoire.  
Le backend construit et contrôle la géométrie, puis calcule ses métriques.  
Les parcelles sont distinctes de leurs documents sources, mais reliées par des liens persistants.  
MapLibre affiche le portefeuille national et chaque parcelle détaillée.  
CSV, XLSX, DXF, PDF, mesures et audit proviennent des données persistées par le backend.

## 2. Fonctionnement global

### 2.1 Parcours réel

| Étape | Utilisateur et frontend | Route API | Service backend | Données lues ou modifiées | Résultat et suite |
|---|---|---|---|---|---|
| Projet | Le sélecteur de `AppShell.tsx` choisit un projet autorisé | `GET /api/projects` | `ProjectService.list_projects()` | `projects`, `project_memberships` | L’identifiant du projet est conservé dans l’état React/localStorage |
| Import | `DocumentsPage.tsx` envoie un `FormData` | `POST /api/documents?project_id=…` | `DocumentService.upload_document()` | `stored_files`, éventuellement `file_blobs`, `documents`, audit | Le document apparaît dans Dossiers et peut être ouvert |
| Source/pages | `DocumentPage.tsx` charge le workspace et `DocumentViewer.tsx` la source | `GET /api/documents/{id}`, `GET /api/documents/{id}/source` | `WorkspaceService.load()`, `DocumentService.retrieve_verified_file()` | Document, pages, hash du fichier | Aperçu image/PDF et état du workflow |
| Validation | Bouton Valider le plan | `POST /api/documents/{id}/validate` | `WorkflowRuntimeService.validate_document()` et `ProcessingService` | `document_pages`, `validation_runs`, `validation_page_results` | Plan valide ou rejet motivé |
| Extraction | Bouton Extraire les coordonnées | `POST /api/documents/{id}/extract` | `WorkflowRuntimeService.extract_coordinates()` | Lots/runs OCR, artefacts, première version de coordonnées | Brouillon Point/X/Y ou échec explicite |
| Suivi | Le workspace se rafraîchit toutes les 2,5 s si un lot est actif | `GET /api/jobs/{id}`, `GET /api/documents/{id}` | `ProcessingRepository`, `WorkspaceService` | États du lot et jalons | Progression persistée, sans timer simulé |
| Révision | `CoordinateEditor.tsx` valide et édite les cellules | `PATCH /api/datasets/{id}/coordinates` | `DatasetService.apply_corrections()` | `coordinate_records`, `dataset_changes`, tête active | Brouillon sauvegardé ou nouvelle version si la source était protégée |
| Ajout/suppression | Boutons Ajouter ou corbeille | `POST /api/dataset-parts/{id}/coordinates`, `DELETE /api/coordinates/{id}` | `DatasetService.add_record()`, `delete_record()` | Lignes et changements | Table rafraîchie |
| Soumission | Bouton Soumettre en révision | `POST /api/datasets/{id}/submit` | `DatasetService.submit_for_review()` | Dataset et événement d’approbation | Le jeu complet passe à `awaiting_review` |
| Approbation | Bouton Approuver ce jeu | `POST /api/datasets/{id}/approve` | `DatasetService.approve()` | Hash canonique, dataset, `dataset_approval_events` | Version exacte `approved` et verrouillée |
| Révocation | Bouton Révoquer l’approbation | `POST /api/datasets/{id}/revoke` | `DatasetService.revoke_approval()` | Événement append-only et statut | Réouverture motivée sans suppression de l’histoire |
| CRS | L’utilisateur évalue puis choisit un candidat | `POST /api/dataset-parts/{id}/crs/assess`, `/confirm` | `PortfolioService.assess_crs()`, `confirm_crs()` | Évaluation, candidats, confirmation et tête CRS | EPSG courant explicitement confirmé |
| Parcelle/lien | Création dans Dossiers ou Parcelles, puis association | `POST /api/parcels`, `POST /api/parcels/{id}/link` | `PortfolioService.create_parcel()`, `link_dataset_part()` | `parcels`, liens document/dataset | La preuve approuvée alimente une parcelle |
| Géométrie | Bouton Construire la géométrie | `POST /api/parcels/{id}/geometry` | `PortfolioService.build_geometry()` | Versions et points de géométrie, tête courante | Polygone source et WGS84 persisté |
| QC | Bouton Lancer le contrôle | `POST /api/parcels/{id}/qc` | `PortfolioService.run_quality_control()` | `quality_runs`, `quality_findings` | Statut `ready`, `review_required` ou `invalid` |
| Dérogation | Justification et option d’export professionnel | `POST /api/quality-runs/{id}/override` | `PortfolioService.override_quality_control()` | `quality_overrides` | Décision motivée, sans modifier les constats |
| Carte | Vue nationale ou carte détaillée | `GET /api/overview`, `/parcels/overview.geojson`, `/parcels/{id}/geometry.geojson` | `OverviewService`, `PortfolioService` | Géométries PostGIS et limites locales | Carte, clusters, sélection et inspecteur |
| Mesures | Choix de deux points | `POST /api/analysis/measurements` | `PortfolioService.save_measurement()` | `measurements` | Distance persistée dans le CRS confirmé |
| Exports | Bouton Générer puis Télécharger | `POST /api/exports`, `GET /api/exports/{id}` | `ExportService` | Version approuvée, CRS/QC, fichier et audit | CSV, XLSX, DXF ou PDF vérifié |

### 2.2 Diagramme du workflow

~~~mermaid
flowchart LR
    A[Projet] --> B[Import du document]
    B --> C[Validation du plan]
    C -->|valide| D[Tesseract et parsing]
    C -->|rejeté| C1[Diagnostic et nouvelle source]
    D --> E[Version brouillon]
    E --> F[Révision et sauvegarde]
    F --> G[Soumission]
    G --> H[Approbation du hash exact]
    H --> I[Association à une parcelle]
    I --> J[Évaluation et confirmation CRS]
    J --> K[Géométrie source et WGS84]
    K --> L[QC]
    L --> M[Carte et mesures]
    L --> N[Exports]
    B --> O[Audit]
    F --> O
    H --> O
    J --> O
    L --> O
    N --> O
~~~

### 2.3 Documents, versions et parcelles

Ces trois notions ne sont pas interchangeables :

- un **document** est un fichier reçu et ses pages ;
- un **dataset de coordonnées** est une interprétation versionnée de ce document ;
- une **parcelle** est l’objet foncier suivi dans le registre.

`parcel_documents` relie une parcelle à ses preuves documentaires. `parcel_dataset_links` relie une parcelle à une partie précise d’une version approuvée. Les tables de tête désignent la version ou le lien actuellement actif sans effacer l’historique.

## 3. Fonctionnalités complètes

### 3.1 Vue d’ensemble

**Objectif.** Donner la situation du portefeuille autorisé : compteurs, carte nationale, filtres et alertes.

**Ce que voit l’utilisateur.** `OverviewPage.tsx` affiche le nombre de parcelles, dossiers, actions à contrôler et la surface suivie. `NationalMap.tsx` affiche le Maroc dans son contexte mondial, les limites ADM0/ADM1, les parcelles publiables et un inspecteur.

**Actions.** Filtrer par région/statut, déplacer et zoomer, sélectionner une parcelle, revenir à la Vue nationale, ouvrir la parcelle ou le dossier source.

**Chaîne interne.** `GET /api/overview` appelle `OverviewService.load()` et `OverviewRepository` ; `GET /api/parcels/{id}/geometry.geojson` charge le détail après sélection. MapLibre rend les sources et layers, pas un composant DOM par parcelle.

**Fichiers/tables.** `frontend/src/pages/OverviewPage.tsx`, `frontend/src/components/NationalMap.tsx`, `frontend/src/mapStyle.ts`, `src/services/overview_service.py`, `src/database/repositories/overview.py` ; tables `parcels`, géométries, documents, qualité et audit.

### 3.2 Dossiers, documents et import

**Objectif.** Conserver, rechercher et traiter les sources documentaires d’un projet.

**UI.** `DocumentsPage.tsx` fournit recherche, filtre de statut, pagination, tableau dense et import de plusieurs fichiers. Chaque fichier est envoyé séparément et produit un document.

**Interne.** `DocumentService` contrôle type, taille, nom, hash et doublon, place le contenu en staging, écrit la transaction puis finalise le stockage. `WorkspaceService` agrège tout le contexte d’un document.

**Fichiers/tables.** `documents`, `document_pages`, `stored_files`, `file_blobs` ; `src/services/document_service.py`, `src/storage/*`, repositories `documents.py` et `workspace.py`.

### 3.3 Visualiseur d’images et PDF

`DocumentViewer.tsx` affiche les images avec ajustement page/largeur, zoom, rotation et pan. Pour les PDF, l’application utilise une `iframe` vers le visualiseur du navigateur, avec navigation bornée et fragments `page-fit`/`page-width`. Le backend renvoie les octets uniquement après vérification du hash.

Le visualiseur ne possède pas de moteur PDF.js embarqué ni de comparaison Original/Traité.  
**Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle : comparaison Original/Traité.**

### 3.4 Validation du plan

`src/plan_validator.py` mesure six critères : intégrité/résolution, densité de traits, structure géométrique, annotations, répartition sur la page et sémantique propre à un plan. Le dernier critère utilise Tesseract pour rechercher du vocabulaire, une notation d’échelle ou des nombres ressemblant à des coordonnées. Les résultats détaillés sont persistés par page.

Un document peut donc être techniquement net mais rejeté si aucune sémantique de plan fiable n’est détectée. Le frontend affiche chaque contrôle au lieu d’un simple statut générique.

### 3.5 Détection de tableaux et prétraitement

`src/image_processor.py` crée des masques horizontaux/verticaux par morphologie OpenCV, recherche jusqu’à trois grilles et prépare des crops de titres et de cellules. En l’absence de grille fiable, quatre grandes régions de page qui se chevauchent servent de repli. CLAHE, accentuation et réduction des lignes améliorent les variantes OCR.

### 3.6 OCR, parsing et extraction

`src/tesseract_ocr.py` utilise plusieurs modes PSM pour lire table entière, titres et cellules. `src/qwen_coordinate_parser.py` tente d’abord des stratégies déterministes : lignes complètes, colonnes, fusion et normalisation. Ollama/Qwen est seulement un dernier recours local. Les valeurs ambiguës restent incomplètes ; le système ne doit pas les inventer.

`WorkflowRuntimeService` orchestre la chaîne et `ProcessingService` conserve lots, runs, progression, heartbeat, erreurs, version Tesseract, langue, stratégie et nombre de lignes. Une extraction terminée sans coordonnées possède un état `completed_empty` ; elle n’est pas présentée comme un succès contenant des données.

### 3.7 Révision, sauvegarde et versionnement

`CoordinateEditor.tsx` maintient un brouillon local par cellule, affiche les erreurs numériques, bloque la sauvegarde si nécessaire et distingue dirty/saving/saved/error. `DatasetService` valide de nouveau côté backend.

Une version non approuvée est modifiée dans son cycle contrôlé. Une version approuvée n’est jamais réécrite : `DatasetService._clone_as_draft()` crée une nouvelle version et copie les lignes. `dataset_changes` conserve les ajouts, modifications, suppressions et copies.

La table active est une table HTML manuelle. Elle ne dispose pas de TanStack Table, TanStack Virtual, colonnes pinnables/redimensionnables, undo/redo ni navigation complète de type tableur.  
**Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle : table TanStack/virtualisée et undo/redo.**

### 3.8 Soumission, approbation et révocation

La soumission exige que toutes les lignes actives aient un identifiant, X et Y. L’approbation calcule dans `dataset_content_sha256()` une représentation canonique des parties et lignes, puis enregistre ce hash dans le dataset et l’événement.

La migration installe des triggers PostgreSQL qui interdisent les mutations de dataset, partie ou ligne dès qu’une approbation existe. La révocation exige une raison et ajoute un événement ; elle ne supprime pas l’approbation historique.

### 3.9 CRS et conversions

`src/parcel_map.py` sait reconnaître un EPSG explicite et classer plusieurs CRS marocains/UTM par plausibilité. `PortfolioService.assess_crs()` persiste l’évaluation et les candidats. `confirm_crs()` exige une sélection explicite et conserve la confirmation et sa preuve.

PyProj transforme ensuite le CRS projeté confirmé vers EPSG:4326. Les coordonnées originales ne sont pas remplacées par WGS84 : les deux représentations sont conservées pour des usages distincts.

### 3.10 Géométrie et contrôle qualité

Le moteur essaie l’ordre du dataset, l’ordre des identifiants, l’ordre angulaire puis une enveloppe convexe de repli. Shapely construit et valide le polygone. `PortfolioService.build_geometry()` persiste une version immuable, ses points projetés/WGS84 et une tête active.

`src/quality_control.py` contrôle nombre de points, doublons, ordre, segments nuls ou trop longs, auto-intersection, validité, aire, périmètre, centroïde et compacité. Les constats ont une sévérité, un titre, un message, une cible et une résolution éventuelle.

### 3.11 Mesures

`QualityWorkspace.tsx` charge les points approuvés et les mesures existantes. `PortfolioService.save_measurement()` calcule une distance euclidienne entre deux points dans le même CRS projeté confirmé. Une mesure inter-jeux exige une justification. La mesure, sa méthode, son unité, ses points et l’acteur sont persistés.

Il n’existe pas d’outil d’annotation libre dessiné sur la carte.  
**Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle : annotations cartographiques libres.**

### 3.12 Parcelles et relation Documents–Parcelles

`ParcelsPage.tsx` propose registre, recherche, filtres et création. `ParcelPage.tsx` montre identité, carte, métriques, dossier source et exports. Une parcelle peut être modifiée ou archivée avec justification.

`PortfolioService.link_dataset_part()` n’accepte qu’une partie d’un dataset approuvé appartenant au même projet. Les liens contextuels permettent d’ouvrir la parcelle depuis le dossier, puis de revenir, et inversement.

### 3.13 Carte générale et carte de parcelle

Les deux cartes utilisent MapLibre GL JS et la configuration fournie par `GET /api/system/map-configuration`. La carte nationale utilise clusters et chargement du détail à la demande. `ParcelGeometryMap.tsx` dessine polygone, contour, points étiquetés, centroïde, échelle, nord et contrôles.

Les limites marocaines locales sont des références cartographiques, non des limites juridiques. Aucun satellite, cadastre voisin, nature de terrain ou occupation du sol n’est intégré.

### 3.14 Recherche, filtres, tableaux et pagination

La recherche et les filtres existent pour documents, parcelles, overview, audit, constats et utilisateurs. Documents utilise une pagination par page ; les services d’analyse, parcelles et audit utilisent limite/décalage. Les tableaux sont des éléments HTML et listes React, sans bibliothèque de table avancée ni virtualisation.

### 3.15 Rapports, exports et téléchargement

CSV contient les coordonnées ; XLSX ajoute selon le contexte résumé de parcelle, constats QC, CRS et métadonnées ; DXF contient points/labels et ferme la limite seulement si le QC est prêt ; PDF produit un rapport de levé avec provenance, table, métriques, QC, segments et données géographiques.

`ExportService` exige une version approuvée hashée. DXF et PDF exigent en plus un CRS confirmé et un QC prêt, ou une dérogation motivée autorisant l’export professionnel. Le téléchargement recalcule le hash du fichier et journalise l’action.

### 3.16 Historique et audit

Les événements d’audit enregistrent acteur, type, entité, projet, document/parcelle/dataset, date, description, états avant/après et métadonnées techniques. L’onglet Exports et activité affiche la timeline du document. Administration fournit un journal transversal et son CSV.

### 3.17 Paramètres et diagnostics

Administration présente neuf contrôles : configuration, dépendances Python, PostgreSQL, PostGIS, schéma, stockage, Tesseract, Ollama/Qwen et carte. Les contrôles sont `Available`, `Degraded` ou `Unavailable`, et distinguent les dépendances obligatoires des facultatives.

Les paramètres persistants sont des clés avec valeur JSON, catégorie et description. Ils peuvent être listés, ajoutés, modifiés et supprimés selon permission.

### 3.18 Authentification, utilisateurs et rôles

Le moteur d’authentification existe : mots de passe Argon2, sessions à jeton opaque, expiration/révocation, cinq rôles, vingt-trois permissions et scoping par projet. Administration gère comptes, rôles et mots de passe.

L’application React active ne fournit toutefois ni écran ni endpoint de connexion. En développement local, `src/api/dependencies.py` résout l’utilisateur configuré dans `.env` et crée un cookie HttpOnly ; l’auto-login est interdit en production. `AuthService.authenticate()` existe mais n’est pas exposé par `src/api/routes.py`.

> **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle : parcours de connexion React/API pour la production.**

### 3.19 Import historique

`LegacyMigrationService` et la commande `python -m src.cli migrate-legacy` importent de façon contrôlée les fichiers récupérables de l’ancienne application. Le service calcule les hashes, supporte un dry-run, est idempotent et n’invente pas les relations irrécupérables. Cette fonction n’a pas d’écran React.

## 4. Écrans, pages, onglets et navigation

| Écran ou onglet | Objectif | Informations affichées | Actions disponibles | Fichiers frontend | API et backend associés |
|---|---|---|---|---|---|
| Vue d’ensemble `/` | Pilotage du portefeuille | KPI, carte, filtres, alertes | Filtrer, sélectionner, zoomer, ouvrir | `OverviewPage.tsx`, `NationalMap.tsx` | `/api/overview`, géométrie parcelle ; `OverviewService` |
| Dossiers `/dossiers` | Bibliothèque documentaire | Nom, type, validation, statut, pages, date | Rechercher, filtrer, paginer, importer, ouvrir | `DocumentsPage.tsx` | `/api/documents` ; `DocumentService` |
| Espace dossier `/dossiers/:documentId` | Workflow complet | Fichier, statut, stepper, prochaine action | Archiver, changer d’onglet | `DocumentPage.tsx` | Workspace `/api/documents/{id}` ; `WorkspaceService` |
| Document et extraction | Lire et traiter la source | Viewer, critères, dépendances, lot OCR | Valider, extraire, zoomer, tourner | `DocumentPage.tsx`, `DocumentViewer.tsx` | validate/extract/source/jobs ; `WorkflowRuntimeService` |
| Coordonnées | Réviser une version | Version, hash, Point/X/Y, source, confiance, erreurs | Modifier, enregistrer, ajouter, supprimer, soumettre, approuver, révoquer | `CoordinateEditor.tsx` | routes datasets/coordinates ; `DatasetService` |
| Carte et géométrie | Confirmer le référentiel et construire | Candidats EPSG, parcelles liées, carte | Évaluer/confirmer CRS, créer/lier, construire | `DocumentPage.tsx`, `ParcelGeometryMap.tsx` | routes CRS/parcelles/géométrie ; `PortfolioService` |
| Contrôle et mesures | Contrôler le polygone | QC, constats, métriques, points, mesures | Lancer QC, déroger, mesurer | `QualityWorkspace.tsx` | routes QC/analysis ; `PortfolioService`, `AnalysisService` |
| Exports et activité | Produire les livrables | Formats, historique d’exports, timeline | Générer, télécharger | `DocumentPage.tsx` | `/api/exports`, activité ; `ExportService` |
| Parcelles `/parcelles` | Registre foncier | Référence, nom, localisation, statuts | Rechercher, filtrer, créer, ouvrir | `ParcelsPage.tsx` | `/api/parcels` ; `PortfolioService` |
| Fiche parcelle `/parcelles/:parcelId` | Consulter l’objet foncier | Identité, carte, métriques, preuves, exports | Modifier, archiver, suivre le lien dossier | `ParcelPage.tsx`, `ParcelGeometryMap.tsx` | détail/patch/archive/geometry ; `PortfolioService` |
| Contrôle `/controle` | File transverse | Alertes, constats QC, CRS à revoir | Filtrer et rejoindre l’objet | `ControlPage.tsx` | overview/findings/crs-reviews ; `AnalysisService` |
| Administration `/administration` | Exploitation | Santé, audit, comptes, rôles, réglages | Rafraîchir, exporter, gérer comptes/réglages | `AdministrationPage.tsx` | system/audit/admin ; `HealthService`, `AdministrationService`, `AuthService` |
| 404 | Expliquer une URL inconnue | Message de page introuvable | Retour à l’accueil | `AppShell.tsx` (`NotFoundPage`) | Aucun |

### Navigation

`frontend/src/App.tsx` utilise `createBrowserRouter`. Les sept pages sont chargées paresseusement avec `React.lazy` et un `Suspense` commun. `AppShell.tsx` fournit la barre horizontale, le projet actif, la recherche, l’état système et la zone de profil.

Le stepper du dossier représente le workflow ; il n’est pas un routeur séparé. Les cinq onglets conservent le même workspace et changent la vue interne. L’encart « Prochaine action » vient de `WorkspaceService`, donc du statut persistant, pas d’une déduction purement visuelle.

Les paramètres de requête `retour`, `document`, `project` et `parcel` assurent les retours contextuels entre dossier et parcelle. La Vue d’ensemble sélectionne une parcelle dans l’inspecteur et propose des liens vers les deux objets.

## 5. Frontend

### 5.1 Organisation

Le frontend est une application React TypeScript sous `frontend/`. Son point d’entrée `frontend/src/main.tsx` crée le `QueryClient`, monte `App` et importe les styles. `App.tsx` définit les routes. Il n’existe pas de répertoire `hooks/` ou `stores/`, ni de store Zustand : chaque page utilise directement `useQuery`, `useMutation`, `useState` et le contexte fourni par `AppShell`.

`frontend/src/api.ts` est le client HTTP central. Il ajoute les options `fetch`, vérifie le type de réponse et transforme le contrat d’erreur backend en `ApiError`. Les fonctions `query`, `formatDate`, `formatNumber` et `formatArea` évitent de répéter le formatage.

TanStack Query conserve l’état serveur. Les mutations invalident les clés concernées : `workspace`, `parcels`, `overview`, `users` ou `settings`. Les calculs métier autoritatifs ne sont pas effectués en TypeScript.

### 5.2 Pages et composants

- `pages/OverviewPage.tsx` : compteurs, filtres, carte et situation opérationnelle ;
- `pages/DocumentsPage.tsx` : liste et import ;
- `pages/DocumentPage.tsx` : workspace et sous-vues d’onglets ;
- `pages/ParcelsPage.tsx` : registre et création ;
- `pages/ParcelPage.tsx` : détail, édition, archivage et relations ;
- `pages/ControlPage.tsx` : constats et revues CRS ;
- `pages/AdministrationPage.tsx` : système, audit, accès et paramètres ;
- `components/AppShell.tsx` : navigation et contexte projet ;
- `CoordinateEditor.tsx` : édition/version/approbation ;
- `DocumentViewer.tsx` : images/PDF ;
- `NationalMap.tsx` et `ParcelGeometryMap.tsx` : cartes MapLibre ;
- `QualityWorkspace.tsx` : QC, dérogations et mesures ;
- `Primitives.tsx` : boutons, statuts, modale et états génériques.

### 5.3 Formulaires et validation

Les formulaires utilisent des inputs contrôlés React. Il n’y a ni React Hook Form ni Zod. Les validations simples côté client servent l’ergonomie : champ obligatoire, nombre valide, mot de passe de huit caractères dans l’écran de réinitialisation. Les schémas de `src/api/schemas.py` et les services restent la validation définitive.

### 5.4 Viewer, cartes et tableaux

Le viewer image est développé en React/CSS ; le PDF s’appuie sur l’iframe navigateur. Les cartes utilisent une instance MapLibre conservée par composant, des sources/layers GeoJSON, le clustering et les attributs de diagnostic `data-pulga-*` utilisés par Playwright.

Les tables sont écrites en HTML dans les pages. Documents possède une pagination ; Parcelles et les listes d’analyse sont limitées côté backend. Aucune virtualisation n’est implémentée.

### 5.5 Styles, états et build

`frontend/src/styles.css` contient les variables de couleur, surfaces, focus, typographie, panneaux, tables, cartes et media queries desktop. Les accents cyan/violet/ambre/vert/rouge complètent le fond bleu-noir. `prefers-reduced-motion` est respecté.

`Primitives.tsx` fournit `PageLoading`, `EmptyState` et `ErrorState`. Les pages traitent `isLoading`, `error`, données vides et retry. La modale possède `role="dialog"` et `aria-modal`, mais ne met pas en œuvre de focus trap ou de fermeture Échap.

Vite compile dans `frontend/dist`. En production locale, FastAPI sert ce build et renvoie `index.html` pour les routes navigateur. `vite.config.ts` proxifie `/api` vers le port 8000 en développement.

### 5.6 Technologies frontend

| Technologie frontend | Version résolue | Rôle dans Pulga | Pourquoi elle est utilisée | Configuration | Fichiers principaux |
|---|---:|---|---|---|---|
| React / React DOM | 19.2.8 | Composants et rendu | Interface modulaire | `package.json`, `main.tsx` | Tous les `.tsx` |
| TypeScript | 5.9.3 | Typage strict | Contrats plus sûrs | `tsconfig*.json` | `frontend/src` |
| Vite | 7.3.6 | Développement et build | Serveur rapide et chunks | `vite.config.ts` | `frontend/dist` généré |
| React Router | 7.18.2 | URLs et navigation | Routes desktop stables | `App.tsx` | Pages et liens |
| TanStack Query | 5.101.4 | Cache et mutations | État serveur/invalidation | `main.tsx` | Pages/composants métier |
| MapLibre GL JS | 5.24.0 | Cartographie WebGL | Sources, layers, cluster, caméra | `mapStyle.ts` | Deux composants de carte |
| Lucide React | 0.468.0 | Icônes | Jeu cohérent sans emoji | Dépendance directe | Pages/composants |
| Testing Library | 16.3.2 | Tests composants | Interactions accessibles | `vitest.config.ts` | Tests `.test.tsx` |
| Vitest | 3.2.7 | Tests unitaires | Intégré à Vite | `vitest.config.ts` | 5 fichiers de tests |
| Playwright | 1.62.1 | Tests E2E/visuels | Pilote Chrome et API réelle | `playwright.config.ts` | `frontend/e2e/*.spec.ts` |
| ESLint | 10.8.1 | Analyse statique | Règles TS/React | `eslint.config.js` | `src`, `e2e`, configs |
| CSS natif | Projet | Design system | Une seule source de styles | `styles.css` | Toute l’interface |

Zustand, TanStack Table/Virtual, React Hook Form, Zod, Radix UI, Framer Motion, Turf et MSW ne sont pas des dépendances directes ni des imports actifs.

## 6. Backend et moteur métier

### 6.1 Entrée serveur et API

`app.py` est actuellement un alias mince qui importe l’application depuis `src.web` ; ce n’est plus le lanceur de l’ancienne UI. `src/web.py` expose l’instance FastAPI et lance Uvicorn sur `127.0.0.1:8000` par défaut.

`src/api/application.py` crée l’application, inclut le routeur `/api`, configure CORS pour le serveur Vite local, transforme les erreurs 403/404/409/422 et sert `frontend/dist`. `src/api/dependencies.py` ouvre une session SQLAlchemy par requête, résout l’acteur et son audit, puis commit ou rollback.

Les 55 handlers de `src/api/routes.py` sont des adaptateurs : ils lisent les schémas, construisent les services, appellent une méthode puis sérialisent. Les règles de version, approbation, CRS ou export restent dans les services.

### 6.2 Services métier

| Service | Responsabilité principale | Méthodes publiques importantes |
|---|---|---|
| `AuthService` | Authentifier, résoudre/révoquer une session, gérer comptes/rôles | `authenticate`, `resolve_session`, `create_user`, `deactivate_user`, `reset_password`, `assign_role` |
| `ProjectService` | Projets et membres | `create_project`, `list_projects`, `update_project`, `archive_project`, `add_member`, `remove_member` |
| `DocumentService` | Upload, intégrité, source, pages, runs de validation | `upload_document`, `retrieve_verified_file`, `persist_pages`, `start_validation_run` |
| `WorkflowRuntimeService` | Décodage, validation réelle et OCR | `load_source`, `validate_document`, `extract_coordinates` |
| `ProcessingService` | État persistant des jobs, idempotence, heartbeat | `request_extraction`, `complete_extraction_batch`, `fail_extraction_batch` |
| `ProcessingRecoveryService` | Marquer les lots abandonnés | `fail_stale_batches` |
| `DatasetService` | Versions, lignes, corrections et approbation | `create_draft`, `apply_corrections`, `submit_for_review`, `approve`, `revoke_approval` |
| `WorkspaceService` | Agrégat complet d’un dossier et prochaine action | `load` |
| `PortfolioService` | Parcelles, liens, CRS, géométrie, QC, mesures | `create_parcel`, `confirm_crs`, `build_geometry`, `run_quality_control`, `save_measurement` |
| `OverviewService` | Vue nationale, limites et alertes | `load` |
| `AnalysisService` | Files QC/CRS et points/mesures | `findings`, `crs_reviews`, `measurement_points`, `saved_measurements` |
| `ExportService` | Éligibilité, rendu, stockage et téléchargement | `generate_export`, `retrieve_verified_export` |
| `AdministrationService` | Audit, CSV, préférences, paramètres, annuaire | `list_audit_events`, `export_audit_events_csv`, `list_users`, `list_roles`, `save_system_setting` |
| `HealthService` | Santé des dépendances | `check_all` |
| `LegacyMigrationService` | Import contrôlé des preuves historiques | `run` |

`DocumentWorkspaceController` orchestre encore les vues Streamlit historiques de `src/ui` ; il n’est pas appelé par le frontend React. Il reste utile aux tests de non-régression de Phase 1.

### 6.3 Persistance et gestion de fichiers

Les modèles SQLAlchemy sont répartis par domaine dans `src/database/models`. Les repositories regroupent les requêtes et le scoping. `src/database/connection.py` construit l’engine et fournit `session_scope`.

`src/storage/base.py` définit staging, finalisation, lecture, suppression compensatoire et vérification. `local_storage.py` stocke sous le répertoire configuré ; `database_storage.py` utilise `file_blobs`. `factory.py` choisit le mode.

### 6.4 OCR, géospatial et exports

- OCR : `image_processor.py`, `tesseract_ocr.py`, `plan_validator.py`, `qwen_coordinate_parser.py` ;
- coordonnées/version : `coordinate_validation.py`, `dataset_service.py` ;
- CRS/géométrie : `parcel_map.py`, `portfolio_service.py` ;
- QC : `quality_control.py` ;
- export tabulaire/CAO : `exporters.py` ;
- PDF : `report_generator.py`.

### 6.5 Erreurs et communication frontend

Les services définissent des erreurs métier ciblées : document introuvable, upload invalide, conflit, état de dataset, éligibilité d’export, intégrité, etc. Les routes traduisent ces erreurs en réponses structurées contenant un code, un message et parfois un détail. `frontend/src/api.ts` crée un `ApiError`, que `ErrorState` ou les formulaires affichent dans le contexte.

### 6.6 Technologies backend

| Technologie backend | Version déclarée/résolue | Rôle dans Pulga | Pourquoi elle est utilisée | Configuration | Fichiers principaux |
|---|---:|---|---|---|---|
| Python | 3.12 ciblé | Langage du moteur | Écosystème OCR/SIG | `setup_pulga.cmd` | `src/**/*.py` |
| FastAPI | `>=0.116,<1` | API et validation HTTP | ASGI, schémas et handlers | `application.py` | `src/api` |
| Uvicorn | `>=0.35,<1` | Serveur | Runtime local léger | `src/web.py` | `run_pulga.cmd` |
| SQLAlchemy | `>=2,<3` | ORM/transactions | Modèles et requêtes | `connection.py` | models/repositories |
| Alembic | `>=1.13,<2` | Migrations | Schéma reproductible | `alembic.ini` | `alembic/` |
| psycopg | `>=3.2,<4` | Pilote PostgreSQL | Accès natif moderne | `DATABASE_URL` | `connection.py` |
| GeoAlchemy2 | `>=0.16,<1` | Types PostGIS | Géométries ORM | Modèles portfolio | `portfolio.py` |
| PostgreSQL/PostGIS | 16 / image Docker 16-3.5 | Base autoritative/SIG | Transactions, contraintes, index spatial | `.env`, compose | Tous repositories |
| pytesseract/Tesseract | 0.3.13 / système | OCR | Lecture locale | `TESSERACT_CMD`, `OCR_LANGUAGE` | OCR et santé |
| OpenCV | 4.10.0.84 | Détection/prétraitement | Morphologie et contours | requirements | `image_processor.py` |
| Pillow | 12.3.0 | Images | Décodage et transformations | requirements | chaîne OCR |
| PyMuPDF | 1.28.0 | Pages PDF | Rendu PDF vers image | requirements | `workflow_runtime.py` |
| Shapely | 2.1.2 | Géométrie/QC | Polygones et métriques | requirements | `parcel_map.py`, QC |
| PyProj | 3.7.2 | CRS | Définitions EPSG/transformation | requirements | SIG/exports |
| pandas | 3.0.3 | Données tabulaires | CSV/XLSX | requirements | `exporters.py` |
| openpyxl | 3.1.5 | Excel | Feuilles et styles | requirements | `exporters.py` |
| ezdxf | 1.4.4 | DXF | Entités CAO | requirements | `exporters.py` |
| ReportLab | 4.4.9 | PDF | Rapport déterministe | requirements | `report_generator.py` |
| pypdf | 6.10.0 | Lecture PDF/tests | Vérification des rapports | requirements | tests |
| Argon2-cffi | `>=23.1,<26` | Mots de passe | Hash résistant | auth | `password.py` |
| python-dotenv | `>=1,<2` | Configuration | Charge `.env` | `config.py` | Runtime |

## 7. Technologies et dépendances du projet

### 7.1 Vue d’ensemble

Pulga est un monolithe modulaire local : un frontend React compilé est servi par le même processus Python que l’API FastAPI. PostgreSQL/PostGIS porte l’état autoritatif ; les fichiers sont conservés soit sur disque local, soit dans la base selon la configuration. Tesseract, et éventuellement Ollama, sont des processus locaux externes au code.

| Couche | Technologies principales | Fonction |
|---|---|---|
| Interface | React 19, TypeScript 5.9, React Router 7, TanStack Query 5 | Écrans, navigation et cache serveur |
| Cartographie | MapLibre GL JS 5, Lucide React | Carte nationale, géométrie et icônes |
| Build/test frontend | Vite 7, Vitest 3, Testing Library, Playwright 1.62, ESLint 10 | Compilation, tests et QA navigateur |
| API | FastAPI, Uvicorn, python-multipart | HTTP local, upload et fichiers statiques |
| Métier | Python 3.12, Pydantic via FastAPI | Workflow cadastral et validation |
| Données | SQLAlchemy 2, Alembic, psycopg 3, PostgreSQL 16, PostGIS | Persistance transactionnelle et spatiale |
| OCR/image | Tesseract, pytesseract, OpenCV, Pillow, PyMuPDF | Lecture de plans et prétraitement |
| SIG | Shapely, PyProj, GeoAlchemy2 | Géométrie, CRS, QC et stockage spatial |
| Exports | pandas, openpyxl, ezdxf, ReportLab, pypdf | CSV, XLSX, DXF et PDF |
| Sécurité/configuration | Argon2-cffi, python-dotenv | Mots de passe et environnement |

### 7.2 Dépendances Python installées et déclarées

Les versions « résolues » ci-dessous proviennent de l’environnement virtuel inspecté. Les bornes de compatibilité sont celles de `requirements.txt` ou `requirements-dev.txt`.

| Paquet | Version résolue | Déclaration | Rôle | Portée |
|---|---:|---|---|---|
| `fastapi` | 0.141.1 | `>=0.116,<1` | API ASGI et validation des schémas | Production |
| `uvicorn` | 0.52.1 | `>=0.35,<1` | Serveur HTTP local | Production |
| `python-multipart` | 0.0.32 | `>=0.0.20,<1` | Upload multipart | Production |
| `SQLAlchemy` | 2.0.51 | `>=2,<3` | ORM et transactions | Production |
| `alembic` | 1.19.0 | `>=1.13,<2` | Migrations | Production |
| `psycopg` | 3.3.4 | `>=3.2,<4` | Pilote PostgreSQL | Production |
| `GeoAlchemy2` | 0.20.0 | `>=0.16,<1` | Colonnes PostGIS | Production |
| `pandas` | 3.0.3 | `>=2.2,<4` | Tables et exports | Production |
| `numpy` | 2.3.2 | `>=2,<3` | Calcul numérique/image | Production |
| `Pillow` | 12.3.0 | `>=10,<13` | Images | Production |
| `PyMuPDF` | 1.28.0 | `>=1.24,<2` | Rasterisation PDF | Production |
| `opencv-python-headless` | 4.10.0.84 | `==4.10.0.84` | Détection de structures | Production |
| `pytesseract` | 0.3.13 | `>=0.3.13,<1` | Adaptateur Tesseract | Production |
| `Shapely` | 2.1.2 | `>=2,<3` | Géométrie | Production |
| `pyproj` | 3.7.2 | `>=3.7,<4` | CRS et transformations | Production |
| `openpyxl` | 3.1.5 | `>=3.1,<4` | XLSX | Production |
| `ezdxf` | 1.4.4 | `>=1.4,<2` | DXF | Production |
| `reportlab` | 4.4.9 | `>=4.2,<5` | PDF | Production |
| `pypdf` | 6.10.0 | `>=5,<7` | Lecture/contrôle PDF | Production et tests |
| `argon2-cffi` | 25.1.0 | `>=23.1,<26` | Hash des mots de passe | Production |
| `python-dotenv` | 1.2.2 | `>=1,<2` | Chargement de `.env` | Production |
| `pytest` | 9.1.1 | `>=8,<10` | Tests Python | Développement |
| `pytest-cov` | 7.1.0 | `>=5,<8` | Couverture | Développement |
| `httpx` | 0.28.1 | `>=0.27,<1` | Client des tests API | Développement |
| `streamlit` | 1.59.1 | `>=1.36,<2` | Compatibilité UI historique | Développement/historique |
| `streamlit-folium` | 0.27.2 | `>=0.22,<1` | Carte UI historique | Développement/historique |
| `folium` | 0.20.0 | dépendance de compatibilité | Carte HTML historique | Développement/historique |
| `pydeck` | 0.9.1 | dépendance Streamlit | Visualisation historique | Développement/historique |

`requirements.txt` correspond au runtime React/FastAPI. `requirements-dev.txt` ajoute tests et compatibilité Streamlit ; ces paquets historiques ne sont pas nécessaires au lancement normal par `run_pulga.cmd`.

### 7.3 Dépendances npm directes

| Paquet | Version résolue | Type | Rôle | Utilisation principale |
|---|---:|---|---|---|
| `react` | 19.2.0 | runtime | Composants | Tout le frontend |
| `react-dom` | 19.2.0 | runtime | Rendu DOM | `main.tsx` |
| `react-router-dom` | 7.18.2 | runtime | Routes et navigation | `router.tsx` |
| `@tanstack/react-query` | 5.101.4 | runtime | Requêtes, cache et mutations | Pages et shell |
| `maplibre-gl` | 5.24.0 | runtime | Carte WebGL | Cartes nationale/parcelle |
| `lucide-react` | 0.468.0 | runtime | Icônes SVG | Interface |
| `vite` | 7.3.6 | développement | Build/dev server | `vite.config.ts` |
| `typescript` | 5.9.3 | développement | Typage strict | Frontend |
| `@vitejs/plugin-react` | 5.2.0 | développement | Transform React | Vite |
| `vitest` | 3.2.7 | développement | Tests unitaires | `*.test.tsx` |
| `jsdom` | 26.1.0 | développement | DOM de test | Vitest |
| `@testing-library/react` | 16.3.2 | développement | Tests composants | Frontend |
| `@testing-library/jest-dom` | 6.9.1 | développement | Matchers DOM | Setup tests |
| `@playwright/test` | 1.62.1 | développement | Parcours navigateur | `frontend/e2e` |
| `eslint` | 10.0.1 | développement | Analyse statique | Frontend |
| `@eslint/js` | 10.0.1 | développement | Configuration ESLint | `eslint.config.js` |
| `eslint-plugin-react-hooks` | 7.1.1 | développement | Règles Hooks | ESLint |
| `eslint-plugin-react-refresh` | 0.5.3 | développement | HMR sûr | ESLint/Vite |
| `typescript-eslint` | 8.66.0 | développement | ESLint TypeScript | ESLint |
| `globals` | 17.9.0 | développement | Globals navigateur/node | ESLint |
| `@types/react` | 19.2.18 | développement | Types React | TypeScript |
| `@types/react-dom` | 19.2.4 | développement | Types DOM React | TypeScript |

### 7.4 Outils et services externes

| Élément | Obligatoire | Usage | Mode de détection/configuration |
|---|---|---|---|
| PostgreSQL + PostGIS | Oui | Données, géométries et transactions | `DATABASE_URL`, healthcheck |
| Tesseract | Oui pour l’OCR réel | Reconnaissance du texte | `TESSERACT_CMD`, `OCR_LANGUAGE` |
| Node.js/npm | Installation et développement seulement | Installer/compiler React | `setup_pulga.cmd` |
| Navigateur avec WebGL | Pour les cartes interactives | Rendu MapLibre | Détection côté navigateur |
| Ollama/Qwen | Optionnel | Aide locale au parsing de coordonnées | Variables `QWEN_*` et diagnostic |
| Fond cartographique en ligne | Optionnel | Contexte cartographique détaillé | Configuration de carte ; fallback local |

## 8. Architecture

### 8.1 Architecture simple

~~~mermaid
flowchart LR
    U[Utilisateur] --> R[React TypeScript]
    R --> A[API FastAPI locale]
    A --> S[Services métier Python]
    S --> DB[(PostgreSQL PostGIS)]
    S --> FS[(Stockage fichiers)]
    S --> OCR[Tesseract local]
    S --> SIG[Shapely et PyProj]
    S --> EX[Exports]
    A --> R
~~~

### 8.2 Architecture détaillée et flux de dépendances

~~~mermaid
flowchart TB
    subgraph Client
        Browser[Navigateur desktop]
        Shell[AppShell et Router]
        Pages[Pages React]
        Query[TanStack Query]
        Maps[MapLibre]
    end

    subgraph Processus_Python["Processus Python unique"]
        Web[src.web]
        App[src.api.application]
        Routes[src.api.routes]
        Schemas[src.api.schemas]
        Deps[src.api.dependencies]
        Services[src.services]
        Core[src core OCR SIG exports]
        Repos[src.database.repositories]
        Storage[src.storage]
    end

    subgraph Infrastructure
        PG[(PostgreSQL 16)]
        PostGIS[(PostGIS)]
        Files[(Répertoire ou file_blobs)]
        Tess[Tesseract]
        Ollama[Ollama optionnel]
    end

    Browser --> Shell --> Pages --> Query
    Pages --> Maps
    Query -->|JSON et fichiers| Web
    Web --> App --> Routes
    Routes --> Schemas
    Routes --> Deps
    Routes --> Services
    Services --> Core
    Services --> Repos
    Services --> Storage
    Repos --> PG
    Repos --> PostGIS
    Storage --> Files
    Core --> Tess
    Core -. facultatif .-> Ollama
    Web -->|frontend/dist et fallback SPA| Browser
~~~

### 8.3 Règles de séparation

- React affiche et orchestre ; il n’est pas la source autoritative pour CRS, aire, QC ou approbation.
- Les routes HTTP adaptent les entrées/sorties ; elles ne reproduisent pas les règles métier.
- Les services délimitent les transactions métier et utilisent les repositories.
- Les repositories concentrent les lectures/écritures SQLAlchemy et le scoping par projet.
- Les modèles définissent les contraintes et relations persistantes.
- Le stockage est abstrait afin de garder les mêmes services en mode disque ou base.
- `src/core` contient les algorithmes réutilisables sans dépendance à React.
- `legacy_ui` et `src/ui` sont historiques et ne se trouvent pas sur le chemin de lancement normal.

### 8.4 Déploiement local

Le build Vite est copié dans `frontend/dist`. FastAPI sert `/assets/*` puis renvoie `index.html` pour les routes navigateur qui ne commencent pas par `/api`. Une seule commande quotidienne démarre Uvicorn ; Vite n’est lancé séparément que par `run_dev.cmd`.

## 9. Base de données

### 9.1 Principes

La base PostgreSQL/PostGIS est autoritative. Les identifiants sont persistants, les opérations sensibles sont auditées et les versions de coordonnées ne sont pas écrasées en place. Les fichiers ont des métadonnées d’intégrité et peuvent être stockés sur disque ou en BLOB. Les géométries publiées sont versionnées et reliées à une tête courante.

### 9.2 Dictionnaire des 43 tables

| Domaine | Table | Entité / objectif | Champs et relations essentiels |
|---|---|---|---|
| Projets | `projects` | Espace de travail | nom, description, statut, archivage |
| Auth | `roles` | Rôle utilisateur | nom, description, rôle système |
| Auth | `permissions` | Permission atomique | code, libellé |
| Auth | `role_permissions` | Association rôle-permission | FK rôle et permission |
| Auth | `users` | Compte | rôle, nom, username, email, hash, actif |
| Auth | `user_preferences` | Préférences personnelles | utilisateur, clé, valeur |
| Auth | `auth_sessions` | Session authentifiée | hash token, identifiant, expiration, révocation |
| Auth | `project_memberships` | Accès utilisateur-projet | utilisateur, projet, rôle |
| Documents | `documents` | Fichier source | projet, nom, type, hash, stockage, statut |
| Documents | `document_pages` | Page rendue | document, numéro, dimensions, fichier image |
| Validation | `validation_runs` | Exécution de validation | document, état, début/fin, synthèse |
| Validation | `validation_page_results` | Résultat par page | run, page, verdict, métriques, détails |
| Extraction | `extraction_batches` | Job logique/idempotent | document, clé, état, heartbeat, erreur |
| Extraction | `extraction_runs` | Tentative d’extraction | lot, timing, moteur, résultat |
| Extraction | `extraction_artifacts` | Artefact OCR/traitement | run, type, stockage, métadonnées |
| Coordonnées | `coordinate_datasets` | Version du jeu | document, version, statut, hash, verrou |
| Coordonnées | `coordinate_dataset_parts` | Partie logique | dataset, libellé, ordre |
| Coordonnées | `coordinate_records` | Point extrait/corrigé | partie, point, X, Y, ordre, origine, confiance, erreurs |
| Coordonnées | `dataset_changes` | Modification traçable | dataset, type, avant/après, acteur |
| Coordonnées | `dataset_approval_events` | Historique d’approbation | dataset, action, hash exact, acteur |
| Coordonnées | `document_dataset_heads` | Version courante du document | document vers dataset |
| Parcelles | `parcels` | Entité parcellaire | projet, identifiant, libellé, région, province, statut |
| Parcelles | `parcel_documents` | Documents d’une parcelle | parcelle, document, rôle du lien |
| Parcelles | `parcel_dataset_links` | Partie de dataset liée | parcelle, partie, version/lien |
| Parcelles | `parcel_dataset_heads` | Lien actif | parcelle vers lien/dataset courant |
| CRS | `crs_assessments` | Analyse de CRS | parcelle/partie, état, raison |
| CRS | `crs_candidates` | Hypothèse EPSG | assessment, EPSG, score, justification |
| CRS | `crs_confirmations` | Choix autoritatif | assessment, EPSG confirmé, acteur |
| CRS | `dataset_part_crs_heads` | CRS actif d’une partie | partie vers confirmation |
| Géométrie | `parcel_geometry_versions` | Version de géométrie | parcelle, CRS source, géométrie PostGIS, métriques |
| Géométrie | `parcel_geometry_points` | Points de la version | géométrie, ordre, point, X/Y source |
| Géométrie | `parcel_geometry_heads` | Géométrie active | parcelle vers version |
| Qualité | `quality_runs` | Exécution QC | parcelle/géométrie, état, synthèse |
| Qualité | `quality_findings` | Anomalie | run, code, sévérité, message, cible |
| Qualité | `quality_overrides` | Décision humaine | finding, décision, justification, acteur |
| Mesures | `measurements` | Mesure sauvegardée | parcelle, type, valeur, unité, cible |
| Exports | `exports` | Fichier généré | projet, format, état, prérequis, hash, stockage |
| Audit | `audit_events` | Journal immuable | acteur, action, ressource, résultat, contexte |
| Système | `system_settings` | Réglage administré | clé, valeur, sensibilité, portée |
| Migration | `migration_runs` | Exécution de migration historique | état, timing, résumé |
| Migration | `migration_items` | Élément migré | run, source, cible, statut, erreur |
| Stockage | `stored_files` | Métadonnées fichier | clé, nom, MIME, taille, SHA-256, backend |
| Stockage | `file_blobs` | Contenu en base | fichier, données binaires |

### 9.3 Relations principales

~~~mermaid
erDiagram
    PROJECTS ||--o{ PROJECT_MEMBERSHIPS : autorise
    USERS ||--o{ PROJECT_MEMBERSHIPS : appartient
    ROLES ||--o{ USERS : attribue
    ROLES ||--o{ ROLE_PERMISSIONS : contient
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : accorde

    PROJECTS ||--o{ DOCUMENTS : contient
    DOCUMENTS ||--o{ DOCUMENT_PAGES : produit
    DOCUMENTS ||--o{ VALIDATION_RUNS : valide
    VALIDATION_RUNS ||--o{ VALIDATION_PAGE_RESULTS : détaille
    DOCUMENTS ||--o{ EXTRACTION_BATCHES : extrait
    EXTRACTION_BATCHES ||--o{ EXTRACTION_RUNS : tente
    EXTRACTION_RUNS ||--o{ EXTRACTION_ARTIFACTS : produit

    DOCUMENTS ||--o{ COORDINATE_DATASETS : versionne
    COORDINATE_DATASETS ||--o{ COORDINATE_DATASET_PARTS : divise
    COORDINATE_DATASET_PARTS ||--o{ COORDINATE_RECORDS : contient
    COORDINATE_DATASETS ||--o{ DATASET_CHANGES : trace
    COORDINATE_DATASETS ||--o{ DATASET_APPROVAL_EVENTS : approuve

    PROJECTS ||--o{ PARCELS : contient
    PARCELS ||--o{ PARCEL_DOCUMENTS : relie
    DOCUMENTS ||--o{ PARCEL_DOCUMENTS : source
    PARCELS ||--o{ PARCEL_DATASET_LINKS : relie
    COORDINATE_DATASET_PARTS ||--o{ PARCEL_DATASET_LINKS : alimente
    COORDINATE_DATASET_PARTS ||--o{ CRS_ASSESSMENTS : évalue
    CRS_ASSESSMENTS ||--o{ CRS_CANDIDATES : propose
    CRS_ASSESSMENTS ||--o{ CRS_CONFIRMATIONS : confirme
    PARCELS ||--o{ PARCEL_GEOMETRY_VERSIONS : versionne
    PARCEL_GEOMETRY_VERSIONS ||--o{ PARCEL_GEOMETRY_POINTS : ordonne
    PARCEL_GEOMETRY_VERSIONS ||--o{ QUALITY_RUNS : contrôle
    QUALITY_RUNS ||--o{ QUALITY_FINDINGS : signale
    QUALITY_FINDINGS ||--o{ QUALITY_OVERRIDES : arbitre
    PARCELS ||--o{ MEASUREMENTS : conserve
    PROJECTS ||--o{ EXPORTS : génère
    STORED_FILES ||--o| FILE_BLOBS : contient
~~~

### 9.4 Migrations et intégrité

`alembic/versions` construit le schéma par migrations successives. Le setup exécute `alembic upgrade head`. Les services utilisent des transactions, des contraintes d’unicité et des hashes SHA-256 pour éviter les substitutions silencieuses. Les suppressions métier sont généralement des archivages ou de nouvelles versions, pas des suppressions physiques arbitraires.

## 10. API HTTP complète

Préfixe : `/api`. Sauf mention contraire, les réponses sont JSON et la résolution de l’acteur/projet est effectuée côté backend. Les payloads de mutation sont définis dans `src/api/schemas.py`.

### 10.1 Santé, session, projets et vue d’ensemble

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| GET | `/api/health` | — | `HealthService.check_all` | État global et dépendances requises | Diagnostic/lanceur |
| GET | `/api/system/dependencies` | `force` optionnel | `HealthService.check_all` | Détail des outils/services | Shell, Administration |
| GET | `/api/system/map-configuration` | — | configuration | Style/source et mode de carte autorisés | Cartes |
| GET | `/api/session` | — | résolution de session | Acteur, permissions et mode auth | `AppShell` |
| GET | `/api/projects` | `search` optionnel | `ProjectService.list_projects` | Projets accessibles | `AppShell` |
| GET | `/api/overview` | région, province, statut, parcelle sélectionnée | `OverviewService.load` | Résumé, filtres et objets cartographiques | Vue d’ensemble, Contrôle |

### 10.2 Documents, upload, validation et extraction

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| GET | `/api/documents` | projet, recherche, statuts, validation, pagination | `DocumentService.list_documents` | Liste paginée | Dossiers |
| POST | `/api/documents` | `project_id` + `UploadFile` | `DocumentService.upload_document` | Document persisté | Dossiers |
| GET | `/api/documents/{document_id}` | document, projet | `WorkspaceService.load` | Workspace agrégé | Espace dossier |
| GET | `/api/documents/{document_id}/source` | document, projet | `DocumentService.retrieve_verified_file` | Flux original vérifié | Viewer |
| POST | `/api/documents/{document_id}/archive` | raison | `DocumentService.archive_document` | Archivage | Dossiers/dossier |
| POST | `/api/documents/{document_id}/validate` | projet | `WorkflowRuntimeService.validate_document` | Validation et pages | Document & extraction |
| POST | `/api/documents/{document_id}/extract` | options d’extraction | `ProcessingService` + `WorkflowRuntimeService` | Lot/job et dataset éventuel | Document & extraction |
| GET | `/api/jobs/{job_id}` | identifiant de lot | `ProcessingService` | État persistant, progression réelle, erreur | Client de suivi/diagnostic |
| GET | `/api/documents/{document_id}/coordinates` | document, projet | workspace/dataset | Dataset et lignes | API utilitaire |
| GET | `/api/documents/{document_id}/geometry` | document, projet | portfolio/workspace | Géométrie associée | API utilitaire |
| GET | `/api/documents/{document_id}/measurements` | document, projet | analysis/workspace | Mesures associées | API utilitaire |
| GET | `/api/documents/{document_id}/activity` | document, projet | audit/workspace | Activité du dossier | API utilitaire |

L’interface React charge principalement l’agrégat `GET /documents/{id}` pour garder un snapshot cohérent. Les quatre routes granulaires restent disponibles pour des consommateurs ciblés.

### 10.3 Coordonnées et cycle d’approbation

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| PATCH | `/api/datasets/{dataset_id}/coordinates` | corrections + projet | `DatasetService.apply_corrections` | Nouvelle version corrigée | Coordonnées |
| POST | `/api/dataset-parts/{dataset_part_id}/coordinates` | point, X, Y, ordre | `DatasetService.add_record` | Ligne ajoutée/versionnée | Coordonnées |
| DELETE | `/api/coordinates/{record_id}` | raison | `DatasetService.delete_record` | Suppression logique/versionnée | Coordonnées |
| POST | `/api/datasets/{dataset_id}/submit` | projet, commentaire | `DatasetService.submit_for_review` | Passage en revue | Coordonnées |
| POST | `/api/datasets/{dataset_id}/approve` | projet, commentaire | `DatasetService.approve` | Approbation du hash exact | Coordonnées |
| POST | `/api/datasets/{dataset_id}/revoke` | projet, raison | `DatasetService.revoke_approval` | Révocation tracée | Coordonnées |

### 10.4 Parcelles, CRS, géométrie et qualité

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| GET | `/api/parcels` | projet, recherche, région, province, statut, pagination | `PortfolioService.list_parcels` | Portefeuille | Parcelles |
| GET | `/api/parcels/overview.geojson` | projet/filtres | `OverviewService` | FeatureCollection légère | Carte/QA |
| POST | `/api/parcels` | identité/localisation | `PortfolioService.create_parcel` | Parcelle créée | Parcelles/dossier |
| GET | `/api/parcels/{parcel_id}` | parcelle, projet | `PortfolioService.get_parcel` | Fiche agrégée | Fiche parcelle |
| GET | `/api/parcels/{parcel_id}/geometry.geojson` | parcelle, projet | `PortfolioService` | Géométrie détaillée | Cartes |
| PATCH | `/api/parcels/{parcel_id}` | champs modifiables | `PortfolioService.update_parcel` | Parcelle mise à jour | Fiche parcelle |
| POST | `/api/parcels/{parcel_id}/archive` | raison | `PortfolioService.archive_parcel` | Archivage | Fiche parcelle |
| POST | `/api/parcels/{parcel_id}/link-dataset-part` | partie de dataset | `PortfolioService.link_dataset_part` | Lien source actif | Espace dossier |
| POST | `/api/parcels/{parcel_id}/quality-control` | options/raison | `PortfolioService.run_quality_control` | Run QC et findings | Contrôle & mesures |
| POST | `/api/quality-findings/{finding_id}/override` | décision + justification | `PortfolioService.override_quality_finding` | Override audité | Contrôle |
| POST | `/api/dataset-parts/{dataset_part_id}/crs/assess` | options | `PortfolioService.assess_crs` | Candidats CRS | Carte & géométrie |
| POST | `/api/dataset-parts/{dataset_part_id}/crs/confirm` | EPSG + justification | `PortfolioService.confirm_crs` | CRS autoritatif | Carte & géométrie |
| POST | `/api/parcels/{parcel_id}/build-geometry` | projet | `PortfolioService.build_geometry` | Nouvelle version géométrique | Dossier/parcelle |

### 10.5 Analyse et mesures

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| GET | `/api/analysis/findings` | projet et filtres | `AnalysisService.findings` | Anomalies transversales | Contrôle |
| GET | `/api/analysis/crs-reviews` | projet et filtres | `AnalysisService.crs_reviews` | CRS à revoir | Contrôle |
| GET | `/api/analysis/measurement-points` | parcelle/projet | `AnalysisService.measurement_points` | Points mesurables | Contrôle & mesures |
| GET | `/api/analysis/measurements` | parcelle/projet | `AnalysisService.saved_measurements` | Mesures sauvegardées | Contrôle & mesures |
| POST | `/api/analysis/measurements` | type, cibles, valeur/contexte | `PortfolioService.save_measurement` | Mesure persistée | Contrôle & mesures |

### 10.6 Exports et audit

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| POST | `/api/parcels/{parcel_id}/exports` | format, options, projet | `ExportService.generate_export` | Export généré ou refus explicite | Exports & activité |
| GET | `/api/exports/{export_id}` | export, projet | `ExportService.retrieve_verified_export` | Téléchargement vérifié | Dossier/parcelle |
| GET | `/api/audit` | projet, action, ressource, acteur, dates, pagination | `AdministrationService.list_audit_events` | Événements filtrés | Administration |
| GET | `/api/audit/export` | mêmes filtres autorisés | `AdministrationService.export_audit_events_csv` | CSV d’audit filtré | Administration |

### 10.7 Administration

| Méthode | Route | Entrée | Service / méthode | Sortie ou effet | Écran consommateur |
|---|---|---|---|---|---|
| GET | `/api/admin/users` | recherche/pagination | `AdministrationService.list_users` | Annuaire | Administration |
| GET | `/api/admin/roles` | — | `AdministrationService.list_roles` | Rôles disponibles | Administration |
| POST | `/api/admin/users` | identité, login, rôle, mot de passe | `AuthService.create_user` | Compte créé | Administration |
| POST | `/api/admin/users/{user_id}/deactivate` | raison | `AuthService.deactivate_user` | Compte désactivé | Administration |
| POST | `/api/admin/users/{user_id}/role` | rôle | `AuthService.assign_role` | Rôle modifié | Administration |
| POST | `/api/admin/users/{user_id}/password` | nouveau mot de passe | `AuthService.reset_password` | Secret remplacé | Administration |
| GET | `/api/admin/settings` | catégorie/recherche | `AdministrationService.list_system_settings` | Réglages visibles/autorisés | Administration |
| PUT | `/api/admin/settings/{key}` | valeur et métadonnées | `AdministrationService.save_system_setting` | Réglage créé/modifié | Administration |
| DELETE | `/api/admin/settings/{key}` | raison | `AdministrationService.delete_system_setting` | Réglage supprimé/audité | Administration |

### 10.8 Contrats d’erreur et sécurité

- `422` : payload ou transition métier invalide ;
- `403` : permission insuffisante ;
- `404` : ressource absente ou hors périmètre ;
- `409` : conflit de version, état ou idempotence ;
- les erreurs internes ne doivent pas être déguisées en succès ;
- les téléchargements sont revalidés par hash et périmètre avant envoi ;
- le mode de développement peut créer/résoudre un acteur local ; le mode production refuse l’auto-login.

## 11. OCR, validation de plan et parsing

### 11.1 Chaîne complète

| Étape | Entrée | Traitement réel | Sortie | Persistance | Erreurs/limites |
|---|---|---|---|---|---|
| Upload | PDF/JPEG/PNG et métadonnées | Taille, extension/MIME, SHA-256, stockage atomique | `Document` | `documents`, `stored_files` | Type/taille/intégrité refusés explicitement |
| Décodage | Octets vérifiés | Pillow pour images, PyMuPDF pour PDF | Pages PIL | `document_pages` après traitement | PDF/image illisible |
| Validation visuelle | Jusqu’aux 3 premières pages | OpenCV : résolution, variance, Canny, Hough, composantes, distribution | 6 critères et score | `validation_runs`, `validation_page_results` | Ce contrôle décide si le document ressemble à un plan, pas si ses coordonnées sont correctes |
| Sémantique | Image grise | Tesseract `--psm 11`, mots-clés, échelle, nombres de type coordonnées | Preuve sémantique | Résultat de validation | Tesseract absent rend ce critère faux |
| Détection de table | Page validée | Lignes horizontales/verticales, contours et classement des boîtes | Jusqu’à 3 candidats | Artefact/runtime | Table sans grille : régions de repli |
| Prétraitement | Candidat de table | Redimensionnement, CLAHE, netteté, Otsu, retrait/conservation de grille | Images « clean » et « grid » | Artefacts d’extraction selon run | Qualité dépend du scan |
| OCR global | Image clean | Tesseract OEM 3, PSM 6 | Texte de table | `extraction_artifacts`/run | Colonnes parfois désalignées |
| OCR ciblé | Titres/régions | PSM 11 pour localiser « liste », puis PSM 4 | Texte focalisé | Run | Dépend de la reconnaissance du titre |
| OCR cellule | Grille | Projections des lignes puis PSM 10 avec whitelist | Lignes séparées par cellules | Run | Exige au moins 4 lignes verticales et 3 horizontales détectées |
| Parsing déterministe | Ensemble des textes OCR | Parseur de lignes, fusion des cellules, parseur colonnes/grille, regex | `point_id`, `x`, `y`, stratégie | Dataset draft | Aucune valeur n’est estimée |
| Parsing Qwen | Texte non résolu | Appel local Ollama, température 0, schéma JSON strict | Coordonnées structurées | Dataset draft | Seulement après les stratégies déterministes ; Ollama est optionnel |
| Validation des lignes | Coordonnées candidates | Normalisation, champs requis, doublons et erreurs | Lignes valides/invalides | `coordinate_records` | Les erreurs restent liées à la ligne |
| Création du dataset | Extraction terminée | Hash du contenu, version et tête du document | Dataset brouillon | Tables dataset | Aucun « succès » sans dataset persistant |

### 11.2 Règle réelle de validation d’un plan

La validation analyse six critères :

| Clé | Critère | Condition principale |
|---|---|---|
| `file_integrity` | Fichier lisible et résolution exploitable | côté minimal ≥ 500 px et variation visuelle suffisante |
| `technical_linework` | Densité de tracé technique | densité d’arêtes entre 2,5 % et 24 % |
| `geometric_segments` | Structure géométrique droite | au moins 200 segments, 4 groupes directionnels et 6 % de diagonales |
| `structured_annotations` | Annotations structurées | au moins 450 composantes de taille compatible |
| `distributed_layout` | Mise en page distribuée | contenu technique dans au moins 14 des 16 régions et densité suffisante |
| `plan_semantics` | Sémantique propre à un plan | mot-clé, notation d’échelle ou au moins 4 nombres de type coordonnées détectés par OCR |

Le verdict est positif uniquement si l’intégrité, le tracé et la géométrie passent, si la sémantique passe, et si au moins 5 critères sur 6 passent. Le meilleur résultat des trois premières pages est retenu. Cela explique qu’une image techniquement très dense puisse être rejetée lorsque `plan_semantics` échoue : Tesseract absent, texte trop petit ou vocabulaire non reconnu.

Le message « No reliable plan terminology or coordinate notation was detected » ne signifie pas que les cinq autres contrôles ont échoué ; il désigne précisément le sixième critère obligatoire. La correction opérationnelle consiste à vérifier le diagnostic Tesseract, la langue OCR, la lisibilité de la zone textuelle et la présence d’un vocabulaire/une échelle/des nombres réellement imprimés. Le système ne doit pas être contourné en inventant une preuve sémantique.

### 11.3 Stratégie de parsing

`parse_coordinates_with_strategy` suit cet ordre :

1. parseur déterministe de lignes complètes ;
2. fusion de l’ensemble OCR par cellules ;
3. lecture de colonnes ;
4. fusion de la grille ;
5. Qwen local si les approches précédentes n’aboutissent pas ;
6. regex déterministe finale si Qwen est indisponible.

Le prompt Qwen interdit de calculer, compléter ou estimer une valeur et demande `null` en cas d’incertitude. La résolution des confusions `1/I/l` dans les identifiants n’est permise que si la séquence rend la correction non ambiguë.

### 11.4 Configuration OCR

| Variable | Défaut d’exemple | Fonction |
|---|---|---|
| `TESSERACT_CMD` | `C:\Program Files\Tesseract-OCR\tesseract.exe` | Exécutable Tesseract |
| `OCR_LANGUAGE` | `eng` | Langue OCR configurée dans le runtime |
| `OLLAMA_BASE_URL` | `http://127.0.0.1:11434` | Serveur Ollama local |
| `OLLAMA_QWEN_MODEL` | `qwen3-vl:4b-instruct-q4_K_M` | Modèle de parsing optionnel |

## 12. Cartographie, CRS et fonctions géospatiales

### 12.1 Fonctions disponibles

| Fonction | Entrée | Calcul/source | Sortie | Écran | Autorité |
|---|---|---|---|---|---|
| Limite nationale | GeoJSON ADM0 local vérifié | Asset versionné + SHA-256 fixe | Polygone du Maroc | Vue d’ensemble | Asset local approuvé |
| Limites régionales | GeoJSON ADM1 local vérifié | Asset versionné + SHA-256 fixe | Régions | Vue d’ensemble | Asset local approuvé |
| Points de portefeuille | Parcelles géoréférencées | Requête overview/PostGIS | GeoJSON ponctuel | Vue d’ensemble | Backend |
| Clusters | Points GeoJSON | Source MapLibre clusterisée | Cercles/compteurs | Vue d’ensemble | Présentation |
| Sélection | Identifiant stable de parcelle | Requête géométrie détaillée à la demande | Polygone/points mis en évidence | Vue d’ensemble | Backend |
| Ajustement caméra | Bounds GeoJSON | `fitBounds` avec padding | Vue parcelle/nationale | Cartes | Présentation |
| Indice CRS explicite | Métadonnées | Regex EPSG ou nom complet connu | Candidat fort | Dossier | Backend |
| Auto-détection CRS | Coordonnées projetées | Aire d’usage et position Maroc de CRS connus | Candidats classés | Dossier/Contrôle | Backend, à confirmer |
| Confirmation CRS | Candidat ou EPSG saisi | Action humaine autorisée et auditée | Tête CRS active | Dossier | Autoritative |
| Construction géométrie | Partie approuvée + CRS confirmé | Ordre des points, Shapely, PyProj | Polygone source et WGS84 | Dossier/parcelle | Autoritative |
| Métriques | Géométrie dans le CRS source | Shapely | Aire, périmètre, centroïde | Contrôle | Backend |
| Géométrie d’affichage | Polygone source | PyProj vers EPSG:4326 | GeoJSON WGS84 | MapLibre | Dérivée, jamais source |
| QC topologique | Polygone/points | Shapely et règles Pulga | Findings ciblés | Contrôle | Backend |
| Mesure entre points | Points et CRS confirmé | Distance euclidienne projetée | Valeur/unité persistée | Contrôle | Backend |

### 12.2 Assets du Maroc

| Fichier | Niveau | Identifiant source documenté | Millésime | SHA-256 attendu |
|---|---|---|---:|---|
| `assets/maps/morocco_adm0_geoboundaries.geojson` | ADM0 | `MAR-ADM0-5654995` | 2017 | `03fe92c371a04a1c9e396d86e9462089b6e65f164e63a4a66ca02a404ace5d53` |
| `assets/maps/morocco_adm1_geoboundaries.geojson` | ADM1 | `MAR-ADM1-70788906` | 2017 | `21841ea5810305a2c6c25300e4b295e59a9706a5ae0da03b50ae3cfd2ddc5849` |

Le chargeur compare les octets au hash attendu, décode strictement en UTF-8 et exige une `FeatureCollection` non vide. Une substitution silencieuse ou une frontière modifiée échoue.

### 12.3 Modes de fond de carte

| `MAP_MODE` | Comportement |
|---|---|
| `offline` | Vecteurs locaux seulement ; aucun fond Internet nécessaire |
| `auto` | Tente le fournisseur configuré puis garde le style technique local en repli |
| `online` | Exige une configuration de fournisseur utilisable |

`MAP_PROVIDER` accepte notamment `carto`, `maplibre`, `openstreetmap` ou `none`. `MAP_STYLE_URL` fournit un style institutionnel MapLibre ; `OFFLINE_MAP_PATH` pointe vers les limites approuvées. `MAP_ACCESS_TOKEN` est chargé comme métadonnée mais n’est pas injecté actuellement dans les requêtes : le renseigner seul n’authentifie aucun fournisseur.

La carte React crée un style local bleu-noir minimal si le fond distant est absent. Les couches Pulga — ADM0, ADM1, clusters, points, géométrie sélectionnée — restent disponibles. Le cœur métier ne dépend donc pas d’Internet, même si un fond routier détaillé peut en dépendre.

### 12.4 CRS et sécurité des coordonnées

- les valeurs X/Y originales sont conservées dans leur CRS projeté ;
- un CRS doit être explicitement confirmé avant publication de la géométrie ;
- l’auto-détection produit un candidat et une justification, pas une vérité silencieuse ;
- la transformation WGS84 sert à l’affichage web ;
- modifier directement la géométrie WGS84 n’est pas un moyen de corriger les données ;
- DXF/PDF professionnels exigent un CRS confirmé courant ;
- une confirmation remplacée demande un motif et une permission spécifique.

### 12.5 Fonctionnalités documentées mais absentes

- dessin libre, édition de sommets ou annotations cartographiques persistantes : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.**
- tuiles locales PMTiles/MBTiles détaillées : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.**
- injection automatique de `MAP_ACCESS_TOKEN` dans les fournisseurs : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.**

## 13. Rapports, exports et fichiers produits

### 13.1 Formats

| Format | Générateur | Contenu | Prérequis principaux | Type MIME / extension |
|---|---|---|---|---|
| CSV | `dataframe_to_csv` | Coordonnées éditées, représentation tabulaire sans perte | Dataset courant éligible | `text/csv` / `.csv` |
| XLSX | `dataframe_to_excel` | Coordonnées et feuilles de métadonnées formatées | Dataset courant éligible | OpenXML / `.xlsx` |
| DXF R2010 | `dataframe_to_dxf` | Points, labels, limite fermée si géométrie vérifiée, métadonnées | Approbation, CRS confirmé, géométrie/QC selon règles | `application/dxf` / `.dxf` |
| PDF | `generate_survey_report` | Rapport professionnel, métadonnées, métriques, table, dessin et QR | Approbation, CRS confirmé, géométrie/QC selon règles | `application/pdf` / `.pdf` |
| CSV d’audit | `export_audit_events_csv` | Événements dans le périmètre et les filtres visibles | Permission audit/export | `text/csv` |

### 13.2 Cycle d’un export

~~~mermaid
flowchart LR
    R[Requête format] --> E{Éligibilité}
    E -->|refus| X[Erreur métier explicite]
    E -->|ok| S[Snapshot dataset géométrie CRS QC]
    S --> G[Générateur déterministe]
    G --> H[SHA-256 et taille]
    H --> P[Stockage + ligne exports]
    P --> A[Audit]
    A --> D[Téléchargement vérifié]
~~~

`ExportService` prend un snapshot des objets autoritatifs, vérifie l’état du dataset, du CRS, de la géométrie et du QC, puis appelle le générateur adapté. Il persiste le format, le nom, le MIME, la taille, le SHA-256 et le lien de stockage. Au téléchargement, taille et hash sont recalculés ; une différence devient une erreur d’intégrité.

Les formats professionnels `dxf` et `pdf` sont soumis à des règles plus strictes que les formats tabulaires. Le DXF accepte les unités mètre, millimètre, pied ou sans unité selon le CRS. Le PDF est généré depuis les données validées, sans modifier la session ni le dataset.

### 13.3 Rapport PDF

Le rapport contient selon les données disponibles :

- identité Pulga et métadonnées du dossier/parcelle ;
- version et SHA-256 du dataset ;
- CRS confirmé et unités ;
- métriques de géométrie ;
- table des coordonnées ;
- schéma de parcelle ;
- informations de QC et traçabilité ;
- pied de page et QR/code de référence.

### 13.4 Fichiers internes

Les sources, pages rendues, artefacts OCR et exports sont tous référencés par `stored_files`. En mode `local`, le contenu se trouve sous `FILE_STORAGE_ROOT` dans une arborescence d’objets ; en mode base, il est dans `file_blobs`. Les fichiers sous `storage/objects` du dépôt actif sont des objets locaux déjà produits, pas du code source.

## 14. Index des processus métier et opérationnels

| N° | Processus | Déclencheur | Étapes principales | Résultat persistant |
|---:|---|---|---|---|
| 1 | Résolution de session | Chargement de l’application | token/dev actor, permissions, périmètre | session/acteur |
| 2 | Sélection de projet | Navigation globale | liste autorisée, sélection, invalidation des queries | contexte projet |
| 3 | Upload document | Nouveau dossier | validation type/taille, hash, staging, finalisation, audit | document + fichier |
| 4 | Rendu des pages | Validation | décodage PDF/image, pages numérotées | `document_pages` |
| 5 | Validation du plan | Action utilisateur | six critères, meilleur des trois pages | run et résultats |
| 6 | Rejet/archivage document | Verdict/action autorisée | transition d’état, raison, audit | document mis à jour |
| 7 | Demande d’extraction | Bouton Extraire | contrôle état/idempotence, création lot | extraction batch |
| 8 | OCR | Lot actif | candidats, prétraitement, OCR global/cellule | run et artefacts |
| 9 | Parsing | Texte OCR | stratégies déterministes, Qwen optionnel | lignes structurées |
| 10 | Création dataset | Extraction aboutie | parties, records, hash, tête du document | dataset draft |
| 11 | Correction de coordonnées | Édition | validation, nouvelle version, changement audité | nouveau dataset |
| 12 | Revue et approbation | Actions Coordonnées | submit, contrôle état, hash exact | événement d’approbation |
| 13 | Création de parcelle | Portefeuille/dossier | identité, localisation, audit | parcelle |
| 14 | Liaison dataset-parcelle | Dossier | partie approuvée, lien/tête active | lien parcellaire |
| 15 | Évaluation CRS | Dossier | indices explicites/aire d’usage, candidats | assessment/candidates |
| 16 | Confirmation CRS | Choix humain | permission, EPSG, justification | confirmation/tête |
| 17 | Construction géométrique | CRS confirmé | ordre, polygone source, WGS84, métriques | version/tête géométrie |
| 18 | Contrôle qualité | Action ou reconstruction | règles topologiques/métier, findings | run QC |
| 19 | Override QC | Décision autorisée | justification et audit | override |
| 20 | Mesure | Sélection de points | vérification même CRS, calcul backend | measurement |
| 21 | Génération export | Format choisi | éligibilité, rendu, hash, stockage | export |
| 22 | Téléchargement | Clic fichier | scoping, lecture, taille/hash | audit de téléchargement |
| 23 | Vue d’ensemble | Ouverture/filtres | agrégats, limites vérifiées, points | lecture seule |
| 24 | Contrôle transversal | Ouverture Contrôle | findings/CRS reviews filtrés | lecture/navigation |
| 25 | Gestion utilisateurs | Administration | création, rôle, mot de passe, désactivation | users + audit |
| 26 | Réglages système | Administration | lecture/écriture/suppression protégée | system_settings |
| 27 | Export d’audit | Administration | mêmes filtres et périmètre que la vue | CSV + audit |
| 28 | Récupération des jobs | CLI | recherche lots sans heartbeat, échec explicite | batches corrigés |
| 29 | Migration historique | CLI | scan, fingerprint, dry-run/import contrôlé | migration runs/items |
| 30 | Santé | Launcher/API/Administration | DB, PostGIS, stockage, Tesseract, options | diagnostic, pas de donnée fake |

## 15. Arborescence expliquée

~~~text
coordinate-extraction-DEDICATED-LATEST-v20/
├── app.py                         Alias de compatibilité vers src.web
├── run_pulga.cmd                  Lancement quotidien monoprocessus
├── setup_pulga.cmd                Installation, migration et build
├── run_dev.cmd                    FastAPI + Vite en développement
├── requirements*.txt              Dépendances Python runtime/dev
├── docker-compose.yml             PostgreSQL/PostGIS optionnel via Docker
├── alembic.ini
├── alembic/
│   ├── env.py                     Contexte de migration
│   └── versions/                  Historique du schéma
├── src/
│   ├── web.py                     Application/serveur
│   ├── cli.py                     Santé, admin, recovery, migration
│   ├── config.py                  Configuration validée
│   ├── api/                       Routes, schémas, dépendances, sérialisation
│   ├── auth/                      Mots de passe, sessions, permissions
│   ├── services/                  Cas d’usage métier
│   ├── database/
│   │   ├── models/                43 tables SQLAlchemy
│   │   └── repositories/          Accès persistant par domaine
│   ├── storage/                   Fichiers locaux ou BLOB
│   ├── ui/                        UI Streamlit historique
│   └── *.py                       OCR, validation, SIG, QC et exports
├── frontend/
│   ├── src/
│   │   ├── pages/                 7 pages routées
│   │   ├── components/            Shell, viewer, cartes, édition, QC
│   │   ├── api.ts                 Client HTTP central
│   │   ├── types.ts               Contrats TypeScript
│   │   └── styles.css             Design system et layouts
│   ├── e2e/                       Parcours Playwright
│   └── dist/                      Build produit, généré
├── assets/maps/                   Frontières Maroc locales vérifiées
├── tests/                         Tests Python
│   └── fixtures/pulga/            Fixture synthétique explicite
├── docs/                          Documentation architecture/exploitation
├── legacy_ui/                     Coque Streamlit archivée
├── storage/objects/               Contenus du stockage local
├── outputs/                       Journaux et captures de validation
└── PULGA-SYNTH-001_*              Copie racine de la fixture synthétique
~~~

Les répertoires `frontend/dist`, `frontend/node_modules`, `.venv`, les caches et les objets de `storage/objects` sont générés ou locaux. Ils ne constituent pas une seconde implémentation métier.

## 16. Dictionnaire détaillé des fichiers

### 16.1 Racine, lancement et configuration

| Fichier | Responsabilité précise |
|---|---|
| `app.py` | Point d’entrée de compatibilité ; réexporte `app` et `main` depuis `src.web`. |
| `README.md` | Présentation actuelle, commandes, architecture et état de vérification documenté. |
| `.env.example` | Modèle de configuration sans secrets valides. |
| `.gitignore` | Exclusions des secrets, builds, environnements, caches et données locales. |
| `requirements.txt` | Dépendances du runtime React/FastAPI. |
| `requirements-dev.txt` | Runtime + tests + compatibilité Streamlit historique. |
| `setup_pulga.cmd` | Crée `.venv`, installe Python, migre la base, installe npm, build React et contrôle les services requis. |
| `run_pulga.cmd` | Vérifie l’installation/build, ouvre le navigateur et lance `python -m src.web`. |
| `run_dev.cmd` | Lance l’API locale et le serveur Vite de développement. |
| `docker-compose.yml` | Service PostgreSQL/PostGIS optionnel ; Docker n’est pas imposé. |
| `alembic.ini` | Paramètres Alembic et journalisation. |
| `pytest.ini` | Découverte et options des tests Python. |
| `Pulga_UI_V2_Master_Spec_and_Antigravity_Prompts.md` | Spécification de migration et identité UI ; document de conception, pas runtime. |
| `PULGA-SYNTH-001_coordinates.csv` | Coordonnées fictives de démonstration/test. |
| `PULGA-SYNTH-001_display.geojson` | Représentation WGS84 fictive correspondante. |
| `PULGA-SYNTH-001_expected.json` | Résultats attendus de la fixture. |

### 16.2 Entrée Python, configuration et cœur algorithmique

| Fichier | Responsabilité précise |
|---|---|
| `src/web.py` | Construit l’application FastAPI et lance Uvicorn. |
| `src/cli.py` | Commandes `health`, `launch-config`, `create-admin`, `recover-jobs` et `migrate-legacy`. |
| `src/config.py` | Lit/valide environnement, base, auth, stockage, OCR et cartes ; masque les secrets dans les diagnostics. |
| `src/diagnostics.py` | Produit les diagnostics système consommables par CLI/UI. |
| `src/version.py` | Version applicative. |
| `src/coordinate_validation.py` | Normalisation et validation des lignes de coordonnées. |
| `src/image_processor.py` | Détecte les tables et prépare des variantes d’image OCR. |
| `src/tesseract_ocr.py` | Exécute OCR global, ciblé et cellule ; renvoie du texte, jamais des coordonnées métier. |
| `src/plan_validator.py` | Calcule les six critères de validation structurelle/sémantique d’un plan. |
| `src/qwen_coordinate_parser.py` | Transforme prudemment le texte OCR en lignes via parseurs déterministes puis Qwen optionnel. |
| `src/parcel_map.py` | Détection/validation CRS, ordre des points, transformation WGS84 et générateur Folium historique. |
| `src/quality_control.py` | Règles de qualité géométrique et résultats ciblés. |
| `src/exporters.py` | Sérialisation CSV/XLSX/DXF. |
| `src/report_generator.py` | Génération du rapport PDF professionnel. |

### 16.3 API

| Fichier | Responsabilité précise |
|---|---|
| `src/api/application.py` | Fabrique FastAPI, middleware, exceptions, router, fichiers statiques et fallback SPA. |
| `src/api/routes.py` | Déclare les 55 endpoints et adapte services/réponses. |
| `src/api/schemas.py` | Modèles d’entrée des mutations et contraintes HTTP. |
| `src/api/serialization.py` | Convertit modèles/dataclasses/dates/UUID/décimaux en contrats JSON. |
| `src/api/dependencies.py` | Session DB par requête, acteur, audit, autorisation, commit/rollback. |
| `src/api/__init__.py` | Marque et exports du paquet API. |

### 16.4 Authentification et autorisation

| Fichier | Responsabilité précise |
|---|---|
| `src/auth/password.py` | Hash et vérification Argon2, règles de secrets. |
| `src/auth/permissions.py` | Enum des permissions et contrôles d’accès. |
| `src/auth/session.py` | Création/résolution des contextes de session et autorisation. |
| `src/auth/__init__.py` | Exports du domaine auth. |

### 16.5 Services métier

| Fichier | Responsabilité précise |
|---|---|
| `src/services/auth_service.py` | Comptes, sessions, rôles et mots de passe. |
| `src/services/project_service.py` | CRUD projet et membres. |
| `src/services/document_service.py` | Upload, source vérifiée, pages, validation et archivage/rejet. |
| `src/services/workflow_runtime.py` | Décodage, validation de plan, OCR, parsing et production du dataset. |
| `src/services/processing_service.py` | État/idempotence/heartbeat des lots d’extraction et récupération des jobs abandonnés. |
| `src/services/dataset_service.py` | Versions de coordonnées, corrections, lignes, hash et approbation. |
| `src/services/workspace_service.py` | Agrège l’espace dossier, ses capacités et sa prochaine action. |
| `src/services/portfolio_service.py` | Parcelles, liens, CRS, géométrie, QC, overrides et mesures. |
| `src/services/overview_service.py` | Agrégats nationaux, limites vérifiées, carte et filtres. |
| `src/services/analysis_service.py` | Files transversales de findings/CRS et mesures. |
| `src/services/export_service.py` | Éligibilité, génération, persistance et intégrité des exports. |
| `src/services/administration_service.py` | Audit, CSV audit, préférences, paramètres, utilisateurs et rôles. |
| `src/services/health_service.py` | Vérifie les dépendances obligatoires et optionnelles. |
| `src/services/legacy_migration_service.py` | Scan/import contrôlé des données historiques avec fingerprint. |
| `src/services/document_workspace_controller.py` | Contrôleur de l’ancienne UI Streamlit, hors frontend actif. |
| `src/services/__init__.py` | Exports du paquet services. |

### 16.6 Base, modèles et repositories

| Fichier | Responsabilité précise |
|---|---|
| `src/database/base.py` | Base déclarative SQLAlchemy et convention de métadonnées. |
| `src/database/connection.py` | URL, engine, session factory et contexte transactionnel. |
| `src/database/models/_common.py` | Mixins UUID, timestamps et helpers communs. |
| `src/database/models/auth.py` | Projets, rôles, permissions, utilisateurs, sessions, préférences et memberships. |
| `src/database/models/documents.py` | Documents, pages, validation et extraction. |
| `src/database/models/datasets.py` | Datasets, parties, coordonnées, changements et approbations. |
| `src/database/models/portfolio.py` | Parcelles, liens, CRS et géométries PostGIS. |
| `src/database/models/quality.py` | Runs QC, findings, overrides et mesures. |
| `src/database/models/operations.py` | Exports, audit, paramètres et migration historique. |
| `src/database/models/storage.py` | Métadonnées et BLOB de fichiers. |
| `src/database/models/__init__.py` | Importe les modèles pour Alembic et les consommateurs. |
| `src/database/repositories/base.py` | Primitives de repository et requêtes communes. |
| `src/database/repositories/unit_of_work.py` | Coordination des repositories dans une transaction. |
| `src/database/repositories/auth.py` | Requêtes comptes, rôles, sessions et accès projet. |
| `src/database/repositories/projects.py` | Requêtes projets/membres. |
| `src/database/repositories/documents.py` | Requêtes documents/pages/validation. |
| `src/database/repositories/processing.py` | Requêtes extraction et états de jobs. |
| `src/database/repositories/datasets.py` | Requêtes versions, lignes, têtes et approbations. |
| `src/database/repositories/portfolio.py` | Requêtes parcelles, liens, CRS, géométries, QC et mesures. |
| `src/database/repositories/overview.py` | Agrégats et GeoJSON pour la vue nationale. |
| `src/database/repositories/analysis.py` | Requêtes de contrôle transversal et mesures. |
| `src/database/repositories/exports.py` | Requêtes exports et fichiers associés. |
| `src/database/repositories/audit.py` | Écriture/lecture des événements d’audit. |
| `src/database/repositories/administration.py` | Requêtes annuaire, rôles et paramètres. |
| `src/database/repositories/workspace.py` | Chargement cohérent du dossier agrégé. |
| `src/database/repositories/migrations.py` | Runs/items et déduplication de migration historique. |
| `src/database/__init__.py`, `repositories/__init__.py` | Initialisation et exports de paquets. |

### 16.7 Stockage

| Fichier | Responsabilité précise |
|---|---|
| `src/storage/base.py` | Contrat staging/finalisation/lecture/suppression/vérification. |
| `src/storage/local_storage.py` | Implémentation sur disque. |
| `src/storage/database_storage.py` | Implémentation via `file_blobs`. |
| `src/storage/factory.py` | Sélection du backend selon `FILE_STORAGE_MODE`. |
| `src/storage/__init__.py` | Exports du stockage. |

### 16.8 Frontend React

| Fichier | Responsabilité précise |
|---|---|
| `frontend/src/main.tsx` | Monte React, QueryClient, router et styles. |
| `frontend/src/App.tsx` | Déclare les routes et leur chargement paresseux. |
| `frontend/src/api.ts` | Client `fetch`, erreurs structurées, JSON et téléchargements. |
| `frontend/src/types.ts` | Interfaces des contrats API et états métier. |
| `frontend/src/mapStyle.ts` | Sélection du style en ligne ou du fallback local MapLibre. |
| `frontend/src/styles.css` | Tokens, composants visuels, layouts, densité, responsive desktop et reduced-motion. |
| `frontend/src/components/AppShell.tsx` | Navigation, projets, session, dépendances et outlet. |
| `frontend/src/components/Primitives.tsx` | Boutons, badges, status, tabs, skeleton, empty/error et primitives accessibles. |
| `frontend/src/components/DocumentViewer.tsx` | Viewer PDF/image, pagination, zoom, rotation et source vérifiée. |
| `frontend/src/components/CoordinateEditor.tsx` | Table éditable, ajout/suppression, sauvegarde, submit/approve/revoke. |
| `frontend/src/components/NationalMap.tsx` | Carte Maroc, limites, clusters, sélection, détail et caméra. |
| `frontend/src/components/ParcelGeometryMap.tsx` | Carte ciblée d’une géométrie active et fit-to-parcel. |
| `frontend/src/components/QualityWorkspace.tsx` | QC, findings, overrides et mesures entre points. |
| `frontend/src/pages/OverviewPage.tsx` | Vue d’ensemble nationale et inspecteur. |
| `frontend/src/pages/DocumentsPage.tsx` | Liste, filtres, pagination et upload. |
| `frontend/src/pages/DocumentPage.tsx` | Workspace, stepper, onglets et mutations dossier/parcelle/export. |
| `frontend/src/pages/ParcelsPage.tsx` | Portefeuille, filtres et création. |
| `frontend/src/pages/ParcelPage.tsx` | Fiche, édition, archivage, carte et relations. |
| `frontend/src/pages/ControlPage.tsx` | Anomalies et revues CRS transversales. |
| `frontend/src/pages/AdministrationPage.tsx` | Dépendances, audit, utilisateurs, rôles et paramètres. |
| `frontend/src/test/setup.ts` | Matchers et setup global Vitest. |
| `frontend/src/vite-env.d.ts` | Types Vite. |

### 16.9 Configuration et tests frontend

| Fichier | Responsabilité précise |
|---|---|
| `frontend/package.json` / `package-lock.json` | Scripts et versions npm résolues. |
| `frontend/vite.config.ts` | Build Vite, proxy/dev et sortie. |
| `frontend/vitest.config.ts` | Environnement et découverte Vitest. |
| `frontend/playwright.config.ts` | Serveur, navigateurs, traces et projets E2E. |
| `frontend/eslint.config.js` | Règles JavaScript/TypeScript/React. |
| `frontend/tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | Typage du projet, application et outils. |
| `frontend/index.html` | Conteneur HTML de la SPA. |
| `frontend/src/api.test.ts` | Client HTTP et erreurs. |
| `frontend/src/components/Primitives.test.tsx` | États et accessibilité des primitives. |
| `frontend/src/components/DocumentViewer.test.tsx` | Viewer image/PDF et contrôles. |
| `frontend/src/components/NationalMap.test.ts` | Transformations GeoJSON/bounds de la carte nationale. |
| `frontend/src/components/ParcelGeometryMap.test.ts` | Extraction et bounds de géométrie parcellaire. |
| `frontend/e2e/workflow-critical.spec.ts` | Workflow vertical upload jusqu’aux résultats/exports. |
| `frontend/e2e/national-map.spec.ts` | Carte, cluster/sélection/détail/retour. |
| `frontend/e2e/document-viewer.spec.ts` | Viewer de plan image. |
| `frontend/e2e/pdf-viewer.spec.ts` | PDF une/deux pages. |
| `frontend/e2e/document-parcel-links.spec.ts` | Liaison dossier-dataset-parcelle. |
| `frontend/e2e/visual-smoke.spec.ts` | Routes et résolutions desktop de référence. |

### 16.10 Tests Python

| Fichiers | Responsabilité couverte |
|---|---|
| `test_config.py`, `test_diagnostics.py`, `test_health_service.py`, `test_launcher.py`, `test_cli.py` | Configuration, secret, diagnostics, dépendances et scripts/CLI. |
| `test_auth_primitives.py`, `test_auth_service.py` | Passwords, sessions, permissions, comptes et rôles. |
| `test_project_service.py` | Projets et memberships. |
| `test_document_repository.py`, `test_document_service.py`, `test_processing_service.py` | Documents, intégrité, validation et jobs. |
| `test_workflow_runtime.py`, `test_parser_strategy.py` | Décodage, OCR/parsing, stratégies et erreurs réelles. |
| `test_dataset_service.py` | Versioning, corrections, hash et approbation. |
| `test_workspace_service.py`, `test_document_workspace_controller.py` | Agrégat React et contrôleur historique. |
| `test_auto_crs.py`, `test_parcel_map.py` | Détection CRS, ordre, transformation et géométrie. |
| `test_portfolio_service.py`, `test_quality_control.py` | Parcelles, CRS, géométrie, QC, mesures et overrides. |
| `test_analysis_service.py`, `test_overview_repository.py`, `test_overview_service.py`, `test_overview_map.py` | Vue nationale, files de contrôle et données spatiales. |
| `test_exporters.py`, `test_report_generator.py`, `test_export_repository.py`, `test_export_service.py` | CSV/XLSX/DXF/PDF, éligibilité, intégrité et persistance. |
| `test_administration_service.py` | Audit, utilisateurs, rôles, réglages et CSV. |
| `test_local_storage.py`, `test_database_storage.py`, `test_storage_factory.py` | Backends de fichiers et sélection. |
| `test_schema_migration_contract.py`, `test_legacy_migration_service.py` | Schéma Alembic et migration historique. |
| `test_api_contract.py` | Contrats HTTP, erreurs, permissions et téléchargements. |
| `test_phase1_neutral_shell.py`, `test_platform_shell.py`, `test_ui_foundation.py`, `test_ui_views.py` | Caractérisation de l’ancienne coque et fondations UI. |
| `test_documents_view.py`, `test_administration_view.py`, `test_analysis_adapters.py`, `test_portfolio_quality_views.py` | Vues/adaptateurs Streamlit historiques. |

### 16.11 Assets, documentation et artefacts

| Chemin | Responsabilité |
|---|---|
| `assets/maps/*.geojson` | Frontières ADM0/ADM1 approuvées et vérifiées. |
| `assets/maps/README.md` | Provenance et procédure de remplacement des frontières. |
| `tests/fixtures/pulga/PULGA-SYNTH-001_*` | Fixture synthétique réservée aux tests. |
| `images/plan_13.jpeg` | Image locale d’exemple/validation ; ne constitue pas une donnée production seedée. |
| `legacy_ui/app_legacy.py`, `legacy_ui/theme.py` | Ancienne application et thème mis en quarantaine. |
| `legacy_ui/README.md`, `src/ui/README.md` | Statut et limites du code UI historique. |
| `src/ui/*.py` | Shell, vues, cartes et protocoles Streamlit historiques, hors application active. |
| `docs/ARCHITECTURE.md` | Architecture métier et frontières de couches. |
| `docs/DATABASE_ENTITIES.md` | Entités, états et relations persistantes. |
| `docs/OPERATIONS.md` | Exploitation, diagnostics et incidents. |
| `docs/BACKUP_RESTORE.md` | Sauvegarde/restauration DB et fichiers. |
| `docs/ROLE_PERMISSION_MATRIX.md` | Rôles et permissions. |
| `docs/MAP_CONFIGURATION.md` | Fournisseurs, offline, assets et limites carte. |
| `docs/LEGACY_MIGRATION.md` | Procédure de migration des preuves historiques. |
| `docs/UI_V2_FOUNDATION.md` | Fondations de la migration UI. |
| `docs/ui-v2-architecture.md` | Contrat d’architecture React/FastAPI. |
| `docs/ui-v2-parity-matrix.md` | Parité fonctionnelle entre l’historique et V2. |
| `docs/ui-v2-progress.md` | Journal de progression, tests et limites. |
| `docs/PULGA_PROJECT_FULL_REPORT.md` | Rapport de projet antérieur. |
| `outputs/*.log`, `outputs/ui-v2/*.png` | Logs et captures de vérification ; artefacts, pas runtime. |
| `storage/objects/**` | Fichiers gérés par le backend local ; ne pas éditer manuellement. |

## 17. Où trouver quoi ?

| Besoin pratique | Point de départ | Complément |
|---|---|---|
| Comprendre le parcours complet | `src/services/workspace_service.py` | `frontend/src/pages/DocumentPage.tsx` |
| Ajouter/lire une route | `src/api/routes.py` | `schemas.py`, `serialization.py` |
| Comprendre un payload frontend | `frontend/src/types.ts` | `src/api/serialization.py` |
| Trouver un appel HTTP React | `frontend/src/api.ts` puis recherche `/api/` | Page/composant concerné |
| Modifier la navigation | `frontend/src/App.tsx` | `components/AppShell.tsx` |
| Modifier un style/token | `frontend/src/styles.css` | `Primitives.tsx` |
| Diagnostiquer un upload | `document_service.py` | modèle `documents.py`, stockage |
| Comprendre un rejet de plan | `src/plan_validator.py` | `workflow_runtime.py` et Administration > dépendances |
| Comprendre l’OCR | `image_processor.py` puis `tesseract_ocr.py` | `qwen_coordinate_parser.py` |
| Comprendre une coordonnée | `coordinate_validation.py` | `dataset_service.py` et modèles dataset |
| Comprendre le versioning/hash | `dataset_service.py` | `datasets.py` et repository |
| Comprendre l’approbation | `DatasetService.approve` | `dataset_approval_events` |
| Comprendre un statut de dossier | `WorkspaceService.load` | `DocumentPage.tsx` |
| Comprendre les jobs | `processing_service.py` | repository `processing.py` |
| Comprendre une parcelle | `portfolio_service.py` | modèles/repository portfolio |
| Comprendre le CRS | `parcel_map.py` | `PortfolioService.assess_crs/confirm_crs` |
| Comprendre aire/périmètre | `PortfolioService.build_geometry` | `parcel_geometry_versions` |
| Comprendre une anomalie QC | `quality_control.py` | `quality.py` et `QualityWorkspace.tsx` |
| Comprendre une mesure | `PortfolioService.save_measurement` | `AnalysisService` |
| Comprendre la carte nationale | `NationalMap.tsx` | `OverviewService`, repository overview |
| Changer le fond de carte | `frontend/src/mapStyle.ts` | `MAP_CONFIGURATION.md` et variables `MAP_*` |
| Vérifier les frontières Maroc | `assets/maps/README.md` | `overview_service.py` |
| Comprendre un export | `export_service.py` | `exporters.py` / `report_generator.py` |
| Comprendre un refus d’export | `ExportService._prepare_export` | état dataset/CRS/QC |
| Trouver une permission | `src/auth/permissions.py` | `ROLE_PERMISSION_MATRIX.md` |
| Trouver un événement d’audit | `audit.py` repository | `AdministrationService` |
| Ajouter un réglage système | `AdministrationService` | `system_settings` et page Administration |
| Comprendre la base | `docs/DATABASE_ENTITIES.md` | `src/database/models` |
| Ajouter une migration | `alembic/versions` | `alembic/env.py` |
| Diagnostiquer le démarrage | `python -m src.cli health --required` | `HealthService` et `OPERATIONS.md` |
| Récupérer un job interrompu | `python -m src.cli recover-jobs` | `ProcessingRecoveryService` |
| Sauvegarder/restaurer | `docs/BACKUP_RESTORE.md` | configuration DB/stockage |
| Trouver les tests d’un domaine | `tests/test_<domaine>.py` | `frontend/src/*.test*` et `frontend/e2e` |
| Distinguer actif/historique | `README.md` | `legacy_ui/README.md` et `src/ui/README.md` |

## 18. Installation, configuration et lancement

### 18.1 Prérequis Windows

- Python 3.12 avec le launcher `py` ;
- PostgreSQL 16 avec PostGIS compatible ;
- Tesseract et les données de langue requises ;
- Node.js/npm pour l’installation initiale et le développement ;
- un navigateur desktop moderne avec WebGL pour MapLibre ;
- Ollama/Qwen seulement si le parsing déterministe doit être complété.

Docker Desktop est facultatif : `docker-compose.yml` ne lance que la base. PostgreSQL/PostGIS natif convient.

### 18.2 Préparer la base

Option Docker :

~~~powershell
docker compose config
docker compose up -d database
docker compose ps
~~~

Option PostgreSQL natif, depuis un compte administrateur :

~~~sql
CREATE ROLE land_platform LOGIN PASSWORD 'secret-a-remplacer';
CREATE DATABASE government_land OWNER land_platform;
\c government_land
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
~~~

Le compte applicatif n’a pas besoin d’être superuser ; il doit pouvoir utiliser le schéma et exécuter les migrations prévues.

### 18.3 Créer la configuration

~~~powershell
Copy-Item .env.example .env
~~~

Valeurs à remplacer ou confirmer :

| Groupe | Variables |
|---|---|
| Application | `APP_ENV`, `APP_VERSION`, `APP_SECRET_KEY` |
| Serveur | `WEB_HOST`, `WEB_PORT` |
| Développement local | `AUTO_LOGIN_USERNAME`, `AUTO_LOGIN_PASSWORD` |
| Base | `DATABASE_URL` ou `POSTGRES_HOST/PORT/DB/USER/PASSWORD` |
| OCR | `TESSERACT_CMD`, `OCR_LANGUAGE` |
| Qwen optionnel | `OLLAMA_BASE_URL`, `OLLAMA_QWEN_MODEL` |
| Fichiers | `FILE_STORAGE_MODE`, `FILE_STORAGE_ROOT`, `MAX_UPLOAD_SIZE_MB` |
| Carte | `MAP_MODE`, `MAP_PROVIDER`, `MAP_STYLE_URL`, `MAP_ACCESS_TOKEN`, `OFFLINE_MAP_PATH` |

`DATABASE_URL` prévaut sur les variables `POSTGRES_*`. Utiliser un `APP_SECRET_KEY` unique d’au moins 32 caractères en production. Ne pas committer `.env` et ne pas placer le stockage géré dans le code source ou un dossier synchronisé non protégé.

### 18.4 Installation automatisée

~~~powershell
.\setup_pulga.cmd
~~~

Le script :

1. exige `.env` ;
2. crée `.venv` avec Python 3.12 ;
3. installe `requirements.txt` ;
4. applique `alembic upgrade head` ;
5. exécute `npm install` puis `npm run build` dans `frontend` ;
6. lance `python -m src.cli health --required`.

Une installation ne termine donc pas en succès si une dépendance requise comme Tesseract, PostGIS, le stockage ou les assets cartographiques n’est pas prête.

### 18.5 Installation manuelle équivalente

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m alembic upgrade head
Push-Location frontend
npm.cmd install
npm.cmd run build
Pop-Location
.\.venv\Scripts\python.exe -m src.cli health --required
~~~

### 18.6 Lancement quotidien

~~~powershell
.\run_pulga.cmd
~~~

URL par défaut : `http://127.0.0.1:8000`. Le script lance un seul processus Python qui sert l’API et le build React. Pour ne pas ouvrir automatiquement le navigateur :

~~~powershell
$env:PULGA_NO_BROWSER = '1'
.\run_pulga.cmd
~~~

Lancement direct, utile sous un superviseur :

~~~powershell
$env:WEB_HOST = '127.0.0.1'
$env:WEB_PORT = '8000'
.\.venv\Scripts\python.exe -m src.web
~~~

### 18.7 Développement frontend

~~~powershell
.\run_dev.cmd
~~~

API : `http://127.0.0.1:8000`. Vite : `http://127.0.0.1:5173`. Ce mode exige `frontend/node_modules` et n’est pas le lancement utilisateur final.

### 18.8 Administration initiale et diagnostics

Créer le premier administrateur, sans mot de passe par défaut :

~~~powershell
.\.venv\Scripts\python.exe -m src.cli create-admin --username admin --full-name 'Administrateur Pulga' --email 'admin@example.gov'
~~~

Le secret est demandé sans l’accepter en argument en clair. Commandes utiles :

~~~powershell
.\.venv\Scripts\python.exe -m src.cli health
.\.venv\Scripts\python.exe -m src.cli health --required
.\.venv\Scripts\python.exe -m src.cli recover-jobs --stale-minutes 30
.\.venv\Scripts\python.exe -m alembic current
~~~

`launch-config` existe encore mais son aide mentionne Streamlit ; pour le serveur actif, préférer `health` et les variables `WEB_HOST/WEB_PORT`.

### 18.9 Tests et build

Sur un poste de développement :

~~~powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m compileall -q app.py src tests
Push-Location frontend
npm.cmd run lint
npm.cmd run typecheck
npm.cmd test
npm.cmd run build
npx.cmd playwright test
Pop-Location
~~~

Ces commandes sont documentées ici mais n’ont pas été exécutées pour produire ce guide, conformément à la mission d’inventaire en lecture seule.

### 18.10 Arrêt, sauvegarde et reprise

Arrêter l’application avec `Ctrl+C` lorsque aucune extraction/export/migration n’est active. En base Docker, arrêter sans supprimer les volumes :

~~~powershell
docker compose stop database
~~~

Une sauvegarde complète comprend toujours PostgreSQL et, lorsque `FILE_STORAGE_MODE=local`, une copie cohérente de `FILE_STORAGE_ROOT`. Consulter `docs/BACKUP_RESTORE.md` avant toute restauration. Ne jamais utiliser `docker compose down --volumes` ni `alembic downgrade base` comme dépannage ordinaire.

## 19. Limites, dépendances externes et points d’incertitude

### 19.1 Limites confirmées par l’implémentation

| Sujet | État réel | Conséquence |
|---|---|---|
| Tesseract | Processus système requis pour validation sémantique et extraction | Son absence peut rejeter un plan malgré 5 contrôles visuels réussis et bloque l’OCR réel |
| Langue OCR | `OCR_LANGUAGE` est vérifiée par le healthcheck et persistée dans le run, mais les appels `image_to_string` inspectés ne lui passent pas explicitement `lang=` | La langue réellement utilisée peut rester celle par défaut de Tesseract |
| Validation multipage | Seules les trois premières pages sont évaluées ; le meilleur résultat est retenu | Un plan pertinent plus loin dans un PDF ne sauve pas la validation |
| Extraction longue | Jobs, états et heartbeats sont persistés, mais l’exécution OCR se fait dans le processus web, sans worker/broker externe | Une interruption nécessite `recover-jobs` puis une relance délibérée |
| Qwen | Ollama est optionnel et local | Le parsing déterministe reste actif ; certains scans ambigus peuvent exiger le modèle |
| Connexion utilisateur | Backend auth complet, mais aucune page React de connexion ni endpoints login/logout publics | L’accès courant repose sur l’auto-identité locale de développement ; ce mode est refusé en production |
| Production réseau | Pas de TLS, reverse proxy, rate limiting ou déploiement durci fourni | Ne pas exposer directement à un réseau non fiable |
| Cartes offline | Limites ADM0/ADM1 et géométries locales, pas de fond détaillé national livré en tuiles | Le cœur fonctionne offline, le contexte routier détaillé peut manquer |
| Token carte | `MAP_ACCESS_TOKEN` n’est pas injecté | Aucun fournisseur n’est authentifié par cette variable seule |
| Frontières | Assets 2017 protégés par hash | Le code prouve l’intégrité, pas l’approbation juridique/institutionnelle actuelle |
| Table coordonnées | Édition réelle mais implémentation maison | Pas de TanStack Table/Virtual, pinning avancé ni virtualisation explicitement trouvés |
| Historique d’édition | Versioning serveur réel | Undo/redo local interactif : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.** |
| Viewer | Source, PDF/image, zoom/rotation | Comparaison Original/Traité : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.** |
| Carte avancée | Sélection, clusters, géométrie et fit | Édition de sommets/annotations et PMTiles/MBTiles : **Fonctionnalité documentée ou prévue, mais non trouvée dans l’implémentation actuelle.** |
| Responsive | Trois résolutions desktop ciblées | Mobile/tablette hors périmètre |
| Monitoring | Logs console/fichiers et audit métier | Pas de collecte centralisée, métriques, traces ou alerting intégré |
| Sauvegardes | Runbook détaillé | Pas de planification automatique, PITR, chiffrement ou rétention fournis |
| Upload | Limite configurable, 200 Mo dans l’exemple | Les reverse proxies éventuels doivent avoir une limite cohérente |
| Alembic | Une révision initiale visible | `downgrade base` supprime le schéma `app` et n’est pas un rollback sûr |

### 19.2 Code et documentation historiques

`legacy_ui` et `src/ui` demeurent pour la caractérisation et les tests historiques ; ils ne doivent pas être confondus avec l’interface active. Certains textes dans `docs/OPERATIONS.md`, `docs/BACKUP_RESTORE.md` et l’aide de `launch-config` mentionnent encore Streamlit/PyDeck alors que `run_pulga.cmd` utilise React/FastAPI/MapLibre. Le code et les scripts actifs sont la source de vérité pour le lancement.

### 19.3 Points non prouvés par cet inventaire

Ce guide décrit le code et les fichiers présents. La mission interdisait les tests et changements fonctionnels ; elle ne prouve donc pas, à la date du document :

- que les services externes de la machine sont actuellement démarrés ;
- que toutes les migrations sont appliquées à la base visée par `.env` ;
- que Tesseract dispose réellement de la langue configurée ;
- que le fournisseur de fond de carte est joignable ;
- que les preuves de tests antérieures restent vertes après d’éventuels changements ultérieurs ;
- que les frontières 2017 correspondent à la référence institutionnelle juridiquement approuvée en 2026.

Les commandes de la section 18 permettent cette vérification sans ambiguïté.

## 20. Glossaire

| Terme | Définition dans Pulga |
|---|---|
| ADM0 / ADM1 | Limite nationale / limites administratives de premier niveau. |
| API | Interface HTTP locale `/api/*` entre React et les services Python. |
| Approbation | Événement autorisé portant sur le SHA-256 exact d’une version de dataset. |
| Artefact | Fichier ou donnée intermédiaire produit par validation/extraction. |
| Audit | Événement persistant décrivant acteur, action, ressource, résultat et contexte sûr. |
| Batch / lot | Groupe persistant d’extractions demandé de façon idempotente. |
| BLOB | Contenu binaire stocké dans PostgreSQL. |
| Brouillon | Dataset modifiable qui n’est pas encore approuvé. |
| Cluster | Regroupement visuel MapLibre de plusieurs points de parcelles. |
| Coordonnée source | Valeur X/Y originale dans le CRS projeté autoritatif. |
| CRS | Système de référence de coordonnées. |
| Dataset | Version immuable/logiquement versionnée d’un ensemble de coordonnées. |
| Dataset part | Sous-ensemble logique, souvent une page ou partie, lié à une parcelle. |
| DXF | Format d’échange CAO généré par Pulga. |
| EPSG | Identifiant normalisé d’un CRS, par exemple `EPSG:26191`. |
| FeatureCollection | Conteneur GeoJSON de géométries et propriétés. |
| Finding | Anomalie ou information produite par une règle QC. |
| GeoJSON | Format JSON de géométries utilisé entre backend et MapLibre. |
| Géométrie active | Version de polygone pointée par la tête courante d’une parcelle. |
| Hash / SHA-256 | Empreinte cryptographique utilisée pour intégrité et approbation exacte. |
| Heartbeat | Horodatage attestant qu’un job long est encore vivant. |
| Idempotence | Même demande identifiée ne crée pas plusieurs résultats concurrents. |
| MapLibre | Moteur cartographique WebGL 2D du frontend actif. |
| Ollama | Serveur local optionnel qui héberge Qwen. |
| OCR | Reconnaissance optique de caractères réalisée par Tesseract. |
| Override | Décision motivée et auditée qui traite une anomalie QC sans la supprimer. |
| Parcelle | Entité foncière opérationnelle liée aux documents, coordonnées et livrables. |
| PostGIS | Extension PostgreSQL pour géométries, index et fonctions spatiales. |
| Projet | Périmètre organisationnel qui scope données, utilisateurs et permissions. |
| QC | Quality Control, contrôle qualité des coordonnées/géométries. |
| Qwen | Modèle local optionnel de structuration conservatrice du texte OCR. |
| Repository | Couche de requêtes et persistance SQLAlchemy. |
| Run | Exécution persistée d’une validation, extraction ou règle QC. |
| Service | Couche Python qui porte un cas d’usage et ses règles métier. |
| SPA | Application React à page unique avec routes navigateur. |
| Stored file | Métadonnée persistante d’un fichier géré et vérifié. |
| Tête / head | Pointeur persistant vers la version courante d’un dataset, CRS ou géométrie. |
| Tesseract | Moteur OCR local externe appelé par pytesseract. |
| Uvicorn | Serveur ASGI qui exécute FastAPI. |
| WGS84 | CRS géographique EPSG:4326 utilisé pour l’affichage web, pas pour écraser la source. |
| Workspace dossier | Agrégat backend et écran qui consolident le workflow d’un document. |

---

Ce guide a été produit par inspection du dépôt actif, sans modification du code applicatif, sans changement de dépendance et sans exécution de tests ou de workflow.
