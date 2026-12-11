# Plan de test — Arazzo for VS Code 2.0.0 (avant publication Marketplace)

Branche : `claude/arazzo-1-1-0-refonte-iv866m` (repo `connEthics/arazzo-vscode`). La version 1.0.2 est publiée ; la 2.0.0 n'est **pas** publiée.
Contexte : `CLAUDE.md`, `CHANGELOG.md` (entrée 2.0.0) et `specs/002-arazzo-1-1-refonte/plan.md` (décisions utilisateur).

## 0. Mise en place

Deux options :

**A. VSIX (le plus proche d'un utilisateur)**
```bash
git clone -b claude/arazzo-1-1-0-refonte-iv866m https://github.com/connEthics/arazzo-vscode
cd arazzo-vscode && npm ci && (cd webview-ui && npm ci) && npx @vscode/vsce package
code --install-extension arazzo-vscode-2.0.0.vsix --force
```
Désinstaller d'abord la 1.0.2 si elle est installée (même identifiant `connethics.arazzo-vscode`).

**B. Mode développement** : ouvrir le repo dans VS Code, `npm run compile`, `cd webview-ui && npm run build`, puis F5 (Extension Development Host).

Fichiers de test : les exemples de `connEthics/arazzo-demo`, dossier `app/public/workflows/` (chaque dossier contient le `.arazzo.yaml` et ses sources OpenAPI/AsyncAPI). Ouvrir le **dossier** de l'exemple comme workspace pour que les sources locales soient trouvées.

Contrôles automatiques à relancer (Linux sans écran : préfixer par `xvfb-run -a`) :
```bash
npm run lint && npm run vendor:check && npm test        # 105 tests mocha attendus
cd webview-ui && npx vitest run                         # 42 tests attendus
node scripts/record-demo.mjs --shots                    # rejoue 18 vérifications dans un vrai VS Code
```

## 1. Validation (Problems)

| # | Action | Attendu |
|---|---|---|
| 1.1 | Ouvrir `e2e-order-to-cash.arazzo.yaml` | 0 erreur, 0 warning ; quelques infos `arazzo-step-depends-on-sync` (voir point ouvert §8) |
| 1.2 | Remplacer un `dependsOn` par un id mal orthographié | Erreur `arazzo-step-depends-on-resolved`, soulignée ; ampoule « Change to "…" » qui corrige |
| 1.3 | Supprimer `stepId` d'une étape | Erreur de schéma lisible, une seule (pas de doublon) |
| 1.4 | Mettre `operationId` **et** `channelPath` sur une même étape | Erreur d'exclusivité des cibles |
| 1.5 | `correlationId` sur une étape `action: send` | Erreur/avertissement dédié |
| 1.6 | `goto` vers un `stepId` inexistant | Erreur + quick fix « did you mean » |
| 1.7 | Cliquer le code du diagnostic | Ouvre la section correspondante de la spec 1.1.0 |
| 1.8 | Fichier 1.0.1 utilisant un Selector | Warning « fonctionnalité 1.1 dans un document 1.0.x » |
| 1.9 | Fichier YAML non-Arazzo (ex. docker-compose) | Aucun diagnostic Arazzo |

## 2. Complétion et snippets

| # | Action | Attendu |
|---|---|---|
| 2.1 | Dans une étape, taper `action: ` | `send`, `receive` |
| 2.2 | Taper `$steps.` dans une étape | Seulement les étapes précédentes et celles du `dependsOn` |
| 2.3 | Taper `$message.` dans une étape receive | `payload`, `header`… |
| 2.4 | Sous `dependsOn:` / `goto` `stepId:` | Ids des étapes du workflow |
| 2.5 | `in: ` dans un paramètre | inclut `querystring` |
| 2.6 | Nouveau fichier `.yaml` vide, taper `arazzo` | Snippet document 1.1.0 complet, valide sans erreur une fois rempli |
| 2.7 | Snippets `arazzo-step-send`, `arazzo-selector`, `arazzo-retry-workflow`, `arazzo-mcp-tool` | Insèrent du YAML valide |

## 3. Quick fixes et migration

| # | Action | Attendu |
|---|---|---|
| 3.1 | Fichier `arazzo: 1.0.1` → ampoule « Migrate to Arazzo 1.1.0 » | Version changée + `$self` ajouté et sélectionné pour édition |
| 3.2 | Expression `$response.body.a.b` | Quick fix → `$response.body#/a/b` |
| 3.3 | Commande palette « Migrate to Arazzo 1.1.0 » | Même résultat que 3.1 |

## 4. Graphe (Open Arazzo Flowchart)

| # | Action | Attendu |
|---|---|---|
| 4.1 | Ouvrir le graphe sur order-to-cash | `createInvoice` et `createShipment` **en parallèle** avant la jonction ; badges `POST /path` issus de l'OpenAPI ; étape RECEIVE avec timeout 6 s |
| 4.2 | Clic sur un nœud | Le curseur de l'éditeur va à l'étape, le focus reste au graphe |
| 4.3 | Double-clic / Entrée | L'éditeur prend le focus |
| 4.4 | Déplacer le curseur dans l'éditeur | Le nœud correspondant est sélectionné |
| 4.5 | Modifier le YAML | Le graphe se met à jour (~250 ms), diagnostics affichés sur les nœuds |
| 4.6 | session-renewal | Boucle retry `↻ ×2 · 1 s`, sous-workflow `renewSession` dans un groupe, arête qui ne traverse pas son titre |
| 4.7 | Changer de thème : Dark Modern, Light Modern, High Contrast | Couleurs du thème VS Code, contraste lisible |
| 4.8 | Panneau étroit (< 600 px) | Barre d'outils qui passe à la ligne, zoom accessible |
| 4.9 | Boutons TB/LR, couloirs, minimap, recherche `/` | Fonctionnent |
| 4.10 | Export SVG / PNG / « Copy as Mermaid » | Fichier enregistré via la boîte de dialogue ; Mermaid dans le presse-papiers |
| 4.11 | Workflow avec plusieurs workflows (mcp-travel-booking) | Sélecteur de workflow fonctionnel |
| 4.12 | Outils de dev du webview (« Developer: Open Webview Developer Tools ») | Aucune erreur CSP ; worker ELK actif |

## 5. Documentation (Open Arazzo Preview)

| # | Action | Attendu |
|---|---|---|
| 5.1 | Ouvrir l'aperçu | Descriptions Markdown rendues (pas de `**` bruts) |
| 5.2 | Étape AsyncAPI receive | Carte message : canal, `correlationId`, timeout |
| 5.3 | Outputs Selector, `dependsOn`, `$self`, `querystring` | Affichés |
| 5.4 | Clic sur un nœud du graphe | L'aperçu défile jusqu'à l'étape |

## 6. Robustesse et sécurité

| # | Action | Attendu |
|---|---|---|
| 6.1 | Source `url: file:///dev/zero` ou chemin inexistant | Pas de blocage ; badges simplement absents |
| 6.2 | Source distante `https://…` | Jamais téléchargée |
| 6.3 | Description contenant `<script>` ou `<img onerror>` | Rendu inoffensif |
| 6.4 | Fichier de ~2 000 lignes | Saisie fluide, pas de gel |
| 6.5 | Désactiver/réactiver l'extension, recharger la fenêtre | Pas d'erreur dans « Output > Log (Extension Host) » |

## 7. Packaging et page Marketplace

- `npx @vscode/vsce ls` : ~19 fichiers, < 1 Mo, pas de `src/`, `specs/`, `images/v2/`, `node_modules`.
- `README.md` : le GIF `images/v2/demo.gif` et les captures s'affichent sur GitHub (branche) ; ils devront être sur `main` au moment du `vsce publish`.
- `package.json` : version 2.0.0, nom affiché, bannière, icône.

## 8. Points ouverts à trancher pendant la session

1. Règle `arazzo-step-depends-on-sync` : passer de `info` à `hint` (recommandé) — se change dans `arazzo-demo/packages/arazzo-core`, puis `npm run vendor:sync`, puis regénérer le GIF (`node scripts/record-demo.mjs`).
2. Nom affiché « Arazzo for VS Code — by ConnEthics » (34 caractères) ou « Arazzo for VS Code ».
3. Icône : actuelle réduite, ou dérivée de `brand/arazzo-mark.svg`.
4. Dater l'entrée 2.0.0 du `CHANGELOG.md`.

## 9. Publication (après validation)

1. Merger la branche sur `main` (fast-forward possible) pour que les images du README existent.
2. `npx @vscode/vsce publish` avec un Personal Access Token Azure DevOps de l'éditeur `connethics` (scope Marketplace › Manage).
3. Vérifier la page Marketplace, puis lancer le kit LinkedIn (`website/marketing/linkedin-post-arazzo.md`).
