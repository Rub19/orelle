<!-- ░░ HEADER ░░ -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:38BDF8,100:0d1117&height=110&section=header" width="100%" />

  <p>
    <img src="resources/brand/png/wordmark-dark-800.png" alt="Orelle" width="320" />
  </p>

  <p><strong>Couche d'expérience desktop premium pour Windows 11 — Dock, Launcher, Widgets, Centre de contrôle, Fichiers &amp; Moniteur</strong></p>

  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&pause=1400&color=38BDF8&center=true&vCenter=true&width=480&lines=Une+meilleure+fenetre+sur+Windows+11;Reversible%2C+sans+droits+administrateur;Dock+%7C+Launcher+%7C+Mission+Control+%7C+Automatisations" alt="Orelle" />

  <br/><br/>

  <p>
    <a href="https://github.com/Rub19/orelle/releases">
      <img src="https://img.shields.io/badge/Releases-Télécharger-0d1117?style=for-the-badge&logo=github&logoColor=38BDF8&labelColor=161b22" alt="Releases" />
    </a>
    <img src="https://img.shields.io/badge/Windows-11-0d1117?style=for-the-badge&logo=windows&logoColor=38BDF8&labelColor=161b22" alt="Windows 11" />
    <img src="https://img.shields.io/badge/TypeScript-Desktop%20App-0d1117?style=for-the-badge&logo=typescript&logoColor=38BDF8&labelColor=161b22" alt="TypeScript" />
  </p>

  <p>
    <img src="https://skillicons.dev/icons?i=ts,js,powershell,html,css,nodejs" alt="Stack" />
  </p>
</div>

<br/>

**Orelle** est une couche d'expérience premium pour Windows 11. Elle réunit une barre supérieure, un Dock inspiré de macOS, un menu Orelle, un launcher universel (avec IA facultative), des widgets, un centre de contrôle et de notifications, la gestion des fenêtres, des profils d'activité, des extensions, des automatisations et ses propres applications (**Fichiers**, **Moniteur d'activité**). Elle fonctionne au-dessus de Windows, sans le remplacer ni le modifier de façon irréversible.

> Le nom vient d'*oriel*, une fenêtre en baie qui s'avance hors de la façade : une meilleure fenêtre sur Windows.
> Documentation : [Feuille de route](docs/ROADMAP.md) · [Architecture et limites](docs/ARCHITECTURE.md) · [À faire](TODO.md)

<br/>

## Démarrer

```bash
npm install
npm start
```

Au premier lancement, Orelle indexe vos applications, construit un Dock identique à votre barre des tâches Windows (mêmes applications épinglées, même ordre), place deux widgets et ouvre les Préférences. Orelle reste ensuite en arrière-plan via la zone de notification.

| Script | Rôle |
| :--- | :--- |
| `npm start` | Compile puis lance Orelle |
| `npm run dev` | Lance Orelle avec journaux détaillés dans la console |
| `npm test` | Tests unitaires (Vitest) |
| `npm run smoke` | Lance Orelle dans un profil temporaire et vérifie 43 intégrations réelles (Win32, Core Audio, PDH, AppBar, miniatures DWM, Dock, barre supérieure, menu, notifications, launcher, extensions, profils, stockage, Fichiers, Moniteur…) |
| `npm run check` | Typecheck + tests unitaires + smoke test |
| `npm run measure` | Démarre Orelle dans un profil isolé et mesure le démarrage, la RAM par fenêtre et la réouverture (`--orelle-idle=<s>`) |
| `npm run dist` | Construit l'installateur Windows par utilisateur (`release/Orelle Setup <version>.exe`, sans droits admin) |
| `npm run brand` | Régénère les ressources graphiques depuis `resources/brand/*.svg` |

**Options de ligne de commande :**
- `--orelle-open=files[:chemin]`, `monitor[:onglet]`, `control`, `launcher`, `menu`, `notifications` : ouvrent directement une surface.
- `--orelle-section=dock` : ouvre une page spécifique des Préférences.
- `--orelle-quit` : arrête proprement l'instance en cours.
- `--orelle-restore-taskbar` : restaure la barre des tâches Windows d'origine (utilisé par le désinstalleur).
- `--orelle-user-data=<dossier>` : exécute Orelle dans un profil isolé.

<br/>

## Modules inclus

| Module | Accès | Points clés |
| :--- | :--- | :--- |
| **Barre supérieure** | Haut de l'écran | Menu Orelle, application active (actions de fenêtre et dispositions), profil actif, médias, CPU, réseau, volume (molette), batterie, notifications, recherche, centre de contrôle, aperçu barre des tâches, horloge (réordonnables) |
| **Menu Orelle** | Logo barre, touche Windows *(option)* | Recherche, apps épinglées et récentes, liste A–Z, profils, verrouiller / veille / redémarrer / arrêter (confirmés), accès au menu Démarrer Windows |
| **Notifications** | Horloge ou cloche | Historique local des notifications Orelle, calendrier mensuel, mode concentration, lien vers le centre Windows |
| **Dock** | Toujours visible | Miroir initial de la barre des tâches, piles de dossiers, grossissement, indicateurs, réorganisation par glisser-déposer, dépôt de fichiers, menus contextuels, réservation d'espace, masquage auto et plein écran |
| **Launcher** | `Alt+Espace` | Apps, fenêtres, fichiers, Paramètres Windows, calculs, conversions, commandes, scripts autorisés, presse-papiers, favoris |
| **Centre de contrôle** | `Ctrl+Alt+C`, Dock, tray | Volume réel (Core Audio), micro, luminosité, Wi-Fi, batterie, médias, thème, barre des tâches, modules réordonnables |
| **Widgets** | Bureau (`Win+D`) | 13 widgets, mode édition, opacité, persistance |
| **Fichiers** | Dock, launcher, centre | Onglets, double panneau, favoris, étiquettes couleur, 3 vues à taille réglable, aperçu redimensionnable, renommage par lot, tri, regroupement, filtres, recherche par nom et contenu, Corbeille, archives `.zip` |
| **Moniteur d'activité** | Launcher, centre, Fichiers | CPU, RAM, GPU, disque, réseau avec historique ; processus ; démarrage réversible ; services ; rapport de diagnostic |
| **Mission Control** | `Ctrl+Alt+O`, barre, menu, launcher | Aperçus en direct (DWM) de toutes les fenêtres, recherche, regroupement par app, navigation clavier, fermeture polie |
| **Utilitaires** | Launcher, `Ctrl+Alt+V` | Centre audio (par périphérique et app), Stockage (gros fichiers, doublons SHA-256, Corbeille), Presse-papiers (texte/images, épingles chiffrées), Réseau (passerelle, DNS, latence) |
| **Capture d'écran** | `Ctrl+Alt+S`, menu, launcher | Zone, fenêtre ou écran entier ; enregistrée et copiée |
| **Theme Studio** | Préférences | Préréglages (Minimal, Professionnel, Gaming, Créatif, inspiration macOS), aperçu en direct, arrondis, clair/sombre horaire, fond d'écran, import/export |
| **Fenêtres** | `Ctrl+Alt+flèches`, menu, launcher | Moitiés, quarts, tiers, agrandir, centrer ; dispositions enregistrées et restaurées (lance les apps manquantes) |
| **Profils** | Barre, menu, launcher, automatisations | Gaming, Développement, Streaming, Productivité : thème, barre des tâches, widgets, concentration, alertes, apps et disposition restaurés à la désactivation |
| **Extensions** | Launcher | Manifestes JSON déclaratifs (pages web, dossiers, texte) ; aucun code tiers exécuté ; permissions affichées ; deux extensions fournies |
| **Automatisations** | Préférences | Déclencheurs (heure, app, démarrage, raccourci, batterie, écran, profil), conditions, actions multiples, historique, import/export |
| **Assistant IA** | Launcher : `?` + question | Facultatif et désactivé par défaut : Claude (Anthropic), OpenAI ou Ollama local ; clé chiffrée ; consentement explicite |
| **Préférences** | Dock, zone de notification | Tous les réglages, thèmes, raccourcis, export et import de profil |

<br/>

## Raccourcis clavier

- **Fenêtres** : `Ctrl+Alt+←/→/↑/↓` (moitiés) · `Ctrl+Alt+U/I/J/K` (quarts) · `Ctrl+Alt+D/F/G` (tiers) · `Ctrl+Alt+Entrée` (agrandir) · `Ctrl+Alt+Home` (centrer) · `Ctrl+Alt+O` (Mission Control).
- **Touche Windows** *(option, Préférences › Général)* : un appui seul ouvre le menu Orelle ou le launcher ; `Win+lettre` reste inchangé.
- **Launcher** : `↑ ↓` naviguer · `Entrée` ouvrir · `Ctrl+Entrée` action secondaire · `Ctrl+1…9` · `Ctrl+D` favori · `Ctrl+P` épingler au Dock · `Échap` fermer.
- **Fichiers** : `F3` double panneau · `Tab` changer de panneau · `Maj+F5` / `Maj+F6` copier / déplacer · `Ctrl+molette` ou `Ctrl+ +/−` taille des icônes · `F2` sur sélection multiple (renommage par lot) · `Ctrl+T/W/N` onglets et fenêtres · `Ctrl+Maj+N` dossier · `Suppr` / `Maj+Suppr` Corbeille / suppression définitive · `Ctrl+C/X/V` · `Espace` aperçu · `Ctrl+1/2/3` vues · `Ctrl+H` fichiers masqués · `Ctrl+F` filtrer (`Entrée` récursif, `Alt+Entrée` contenu) · `Ctrl+L` chemin · `Alt+←/→/↑` navigation · `F5` actualiser.

<br/>

## Performances

Orelle sélectionne automatiquement le profil **Léger** sur les machines modestes (8 Go de RAM ou moins, ou 4 threads ou moins), modifiable dans Préférences › Général (`npm run measure`) :

| Profil | Mémoire privée | RAM réelle après 50 s en arrière-plan | Réouverture du launcher |
| :--- | :--- | :--- | :--- |
| Standard | 258 Mo | Vidée après 2 min | 19 ms |
| Léger | 181 Mo | 17 Mo | 22 ms |

Les fenêtres fermées restent préchargées tout en rendant leur mémoire à Windows pour une réouverture instantanée.

<br/>

## Sécurité et confidentialité

- **Aucun droit administrateur par défaut** (activation uniquement sur votre clic UAC pour la session en cours).
- **Aucune télémétrie** : seuls la météo (Open-Meteo), les recherches web validées et l'assistant IA optionnel communiquent avec l'extérieur.
- **Clés chiffrées (DPAPI)** via `safeStorage` et jamais exportées *(avec Claude, le repli serveur Anthropic `fallbacks: "default"` est actif)*.
- **Touche Windows / Menu bureau** : crochets installés uniquement si l'option est activée, sans lecture des autres frappes.
- **Modifications Windows 100 % réversibles** : démarrage via clé Run utilisateur, barre des tâches gérée via AppBar et visibilité (restaurée à la fermeture, après plantage ou via le désinstalleur), démarrage des apps journalisé.
- **Presse-papiers** : historique en mémoire désactivé par défaut, exclusion des gestionnaires de mots de passe et apps exclues, épingles chiffrées par DPAPI.
- **Protection des données &amp; actions sensibles** : Corbeille par défaut, confirmation obligatoire avant suppression définitive ou arrêt de processus (processus Windows essentiels protégés), scripts vérifiés par empreinte SHA-256, extensions déclaratives sans exécution de code, automatisations sans shell arbitraire.
- **Mises à jour** : vérification quotidienne désactivable sur GitHub Releases, téléchargement manuel, vérification SHA-512.
- **Capteurs** : GPU NVIDIA, zones thermiques ACPI et batterie lus sans élévation.
- **Mode sans échec** : déclenché après deux arrêts anormaux consécutifs ou via `--orelle-safe-mode`.

<br/>

## Publication, installation et identité visuelle

1. Incrémenter `version` dans `package.json`, puis lancer `npm run dist`.
2. Publier une release GitHub `vX.Y.Z` avec `Orelle-Setup-X.Y.Z.exe`, son `.blockmap` et `latest.yml` (ou `npm run release` avec `GH_TOKEN`).

`npm run dist` génère un installateur NSIS **par utilisateur** dans `%LOCALAPPDATA%\Programs\Orelle` (sans droits administrateur). Le désinstalleur ferme Orelle (`--orelle-quit`), rétablit la barre des tâches (`--orelle-restore-taskbar`) et retire le démarrage automatique. Les réglages restent dans `%APPDATA%\Orelle`.

> L'installateur n'est pas signé numériquement : Windows SmartScreen peut afficher un avertissement au premier lancement.

Les sources graphiques se trouvent dans `resources/brand` ; `npm run brand` génère les PNG et l'ICO dans `resources/icons` et `resources/brand/png`.

<!-- ░░ FOOTER ░░ -->
<div align="center">
  <br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:38BDF8,100:0d1117&height=80&section=footer" width="100%" />
</div>
