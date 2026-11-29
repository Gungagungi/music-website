# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Aperçu

**Fretline** — boutique fictive de guitares et basses, doublée d'un framework d'automatisation QA complet. Le site n'est pas la finalité : il existe pour donner à la suite de tests une application réaliste à éprouver (facettes, tri, pagination, panier, coupons, commande, authentification). Tout choix d'architecture côté application est donc arbitré par la testabilité et le déterminisme.

## Commandes

Les scripts sont dans `package.json` (racine et workspaces). Ce que leurs noms ne disent pas :

- `npm run build` est requis avant les tests.
- `npm run test:api` ne lance aucun navigateur (~10 s).
- `npm run test:unit` (Vitest, ~5 s) ne lance ni navigateur ni base : c'est le seul endroit du
  dépôt où un test parle directement à une fonction. Le périmètre est celui des modules **purs ou
  purement environnementaux** de `src/lib` — `money.ts`, les fonctions pures de `cart.ts`,
  `availability.ts`, `compare.ts`, `recently-viewed.ts`, `rate-limit.ts`, `search-params.ts`,
  `theme.ts`, `deployment.ts`, `api.ts`, `password.ts`, `site-origin.ts`. Le critère d'admission est qu'un test n'ait
  besoin d'aucun service, d'aucun réseau et d'aucune horloge réelle : tout ce qui touche la base
  reste couvert par la suite d'API, contre un vrai PostgreSQL plutôt que contre une doublure.
- `npm run test:mutation` (Stryker, ~45 s) éprouve les tests de l'arithmétique monétaire, et eux
  seuls : `mutate` reste `money.ts` + les plages pures de `cart.ts`, malgré l'élargissement de la
  suite unitaire. Seuil à 100 % sur ce périmètre, le job CI échoue dès qu'un mutant survit. Étendre
  `mutate` aux autres modules imposerait la même exhaustivité là où elle n'a pas la même valeur —
  un mutant survivant dans un parseur d'URL ne coûte pas un centime faux sur une facture.
- `npm run test:visual` échoue hors container CI (voir plus bas).
- `npm run db:reset` emprunte le même chemin que `POST /api/test/reset` ; `db:generate` après toute modification du schéma.
- `npm run perf:*` exige k6 installé ; `npm run prod:*` exige un `.env` de développement présent.
- `npm run preprod:deploy -- <branche>` déploie `origin/<branche>` sur la pré-prod du VPS (un
  seul slot, base remise à zéro, `E2E_TEST_MODE=1`) — voir ADR-007 et `docs/deployment.md`.
  Deux pièges : l'image est `fretline-app:preprod`, **jamais** `:latest` (le prochain `up` de
  la production reprendrait la branche) ; et les défauts `PREPROD_*` vivent dans
  `docker-compose.yml` en `${VAR:-…}`, pas seulement dans le Caddyfile — Caddy n'applique son
  défaut qu'à une variable absente, Compose transmet une variable vide, et un domaine ou un hash
  vide fait tomber tout le proxy, boutique comprise.
  Ce déploiement manuel est désormais l'exception : le timer `verifier-preprod` (toutes les
  5 min, sur le VPS) déploie chaque PR ouverte et pose le statut **requis** `Pré-production`
  (santé + projet `api` contre la pré-prod). Le slot est verrouillé pendant une vérification,
  `preprod:deploy` refuse alors de partir. Une spec qui suppose `http://localhost` casse ce
  check — la pré-prod est en HTTPS, voir `TC-447`.
- Les seuils k6 sont dérivés de `perf/baseline.json`, mesuré sur le runner CI par le workflow
  dédié — ne jamais éditer ce fichier à la main, et ne jamais relever un seuil pour faire passer
  un run : c'est la mesure qu'on refait, pas la borne qu'on déplace.
- `npm run perf:rupture` est la seule exception à la règle précédente, et il est manuel. Il ne
  se compare pas à `perf/baseline.json` : ses seuils sont des **détecteurs de rupture**, portés
  par `abortOnFail`, et un run qui les franchit a réussi. Le brancher sur un workflow qui garde
  un merge le rendrait rouge par construction. Il vise une cible déployée (`BASE_URL`), et
  `PART_ECRITURE=0` limite le parcours aux lectures — contre une production réelle, la valeur
  par défaut y crée des milliers de paniers invités.
- Depuis `e2e/` : `npm run test:bugs` = `SEED_BUGS=1`, `--grep @known-bug`.
- `npm run securite:*` enveloppe `scripts/audit-securite.py` (`securite:depot`, `securite:eol`,
  `securite:cible <url>`) et `scripts/notifier-audit.py` (`securite:notifier`) — voir la section
  *Audit de sécurité*.

Le `webServer` de Playwright lance `npm run start -w app` (build de production, **pas** le serveur de dev, dont les délais de compilation rendent la première navigation imprévisible) et réutilise un serveur déjà présent hors CI. Il faut donc avoir buildé au préalable, et avoir une base joignable via `DATABASE_URL`. Il injecte `E2E_TEST_MODE=1` et `TEST_API_TOKEN`.

Un serveur `next-server` oublié sur le port 3000 est réutilisé avec l'ancien `TEST_API_TOKEN` et produit des 403 qui ne désignent rien. `pkill -f "next start"` ne les attrape pas : viser `next-server`.

Régénérer le catalogue après modification de la table source : `node app/scripts/generate-catalog.mjs`.

## Architecture de l'application

**PostgreSQL partout** (`app/src/db/`, `app/src/lib/repositories/`). Schéma Drizzle, driver `pg`, la même base en développement, en CI, dans la suite et en production — voir ADR-005, qui remplace ADR-001. Un seul chemin de code : la suite éprouve ce qui est déployé. `POST /api/test/reset` fait `TRUNCATE … RESTART IDENTITY CASCADE` puis rejoue les graines, en une transaction (~90 ms après le premier appel, les hashs scrypt étant mémoïsés par processus).

Trois pièges à connaître avant de toucher à cette couche :

- **Le pool est paresseux et épinglé sur `globalThis`** (`app/src/db/client.ts`), exposé par un `Proxy`. Importer `db` ne doit ni ouvrir de connexion ni lire `DATABASE_URL` : `next build` traverse ce module par chaque route handler, et ni le build ni le job CI `qualite` n'ont de base en face. L'épinglage a la même raison que l'ancien `__fretlineDb` : Next recharge les modules en dev, un pool par graphe épuiserait `max_connections`.
- **`TRUNCATE … RESTART IDENTITY` ne remet pas à zéro `user_id_seq` ni `order_ref_seq`** : ces séquences n'appartiennent à aucune colonne identity. Le reset les repositionne explicitement (`setval`), et c'est ce qui garantit `USR-0004` et `FRT-000001` aux specs.
- **`app/drizzle/prelude.sql` vit hors du journal drizzle-kit.** Il installe `unaccent`, `pg_trgm` et l'enveloppe `IMMUTABLE` dont dépend la colonne générée `search_text`. Le mettre en tête d'une migration ne survivrait pas à la prochaine régénération, silencieusement, jusqu'à ce qu'une base neuve refuse de se construire.

**Commandes de base et image de production.** Les entrées en ligne de commande sont dans `app/src/db/cli/` et **ne font rien à l'import** ; les modules qui travaillent (`migrate.ts`, `seed.ts`, `bootstrap.ts`) n'ont aucun effet de bord. Ce n'est pas de la propreté : `scripts/build-db-cli.mjs` les bundle avec esbuild pour l'image, et un garde `import.meta.url === process.argv[1]` devient vrai partout à la fois dans un bundle — `bootstrap` lançait les migrations trois fois en parallèle sur le même pool. Voir `app/src/db/cli/run.ts`.

**Montants en centimes entiers, partout** (`app/src/lib/money.ts`). Les prix affichés sont TTC (convention française) : la TVA est *extraite* du total, jamais ajoutée par-dessus. Arrondi au demi supérieur en valeur absolue. Ne jamais introduire de flottant dans un calcul monétaire, ni côté app ni côté test. Cette arithmétique est tenue par des tests de mutation à 100 % : toute modification doit être accompagnée du test qui tuerait le mutant correspondant, sinon `npm run test:mutation` rougit. Deux mutants sont marqués `// Stryker disable next-line` avec la démonstration de leur équivalence — ne pas en ajouter sans la même démonstration, et ne jamais abaisser le seuil pour absorber un survivant.

**Enveloppe d'erreur unique** (`app/src/lib/api.ts`). Toute erreur renvoie `{ error: { code, message, details? } }`, le code HTTP étant dérivé du `ApiErrorCode` via `STATUS_BY_CODE`. C'est ce qui permet aux specs d'asserter `body.error.code === 'OUT_OF_STOCK'` au lieu de matcher une chaîne. Les helpers `parseBody`/`parseQuery` (Zod) distinguent délibérément JSON malformé (`INVALID_JSON`, 400) et violation de schéma (`VALIDATION_ERROR`, 422).

**Endpoints de test** (`app/src/app/api/test/{reset,seed,state,purge}`). Doublement gardés : invisibles si `E2E_TEST_MODE !== '1'` (répondent 404), puis refusés sans en-tête `x-test-token` valide. `seed` arrange des préconditions (comptes, niveaux de stock, âge d'un panier), `state` donne accès à l'état serveur qu'aucune UI n'expose, `purge` déclenche la politique de rétention — la vraie, celle que le service `purge` exécute en production.

**Garde de déploiement** (`app/src/lib/deployment.ts`, `app/src/instrumentation.ts`, `app/src/instrumentation-node.ts`). Ne **jamais** ajouter `NODE_ENV !== 'production'` à `testEndpointsEnabled()` : le `webServer` de Playwright lance `npm run start -w app`, donc en mode production, et cette garde casserait la suite entière. Le discriminant est `E2E_TEST_MODE`, et il est *fail-closed* — un environnement non reconnu est traité comme une production. `AUTH_SECRET` est obligatoire hors dev et hors suite, et la valeur de démonstration, publiée dans ce dépôt, est refusée explicitement.

Le hook de démarrage est scindé en deux fichiers, et ce n'est pas cosmétique : Next compile `instrumentation.ts` pour les deux runtimes et l'analyse **statiquement**. Un `process.exit` écrit là est signalé comme incompatible avec le runtime edge même sous un garde `NEXT_RUNTIME !== 'nodejs'` — un contrôle statique ne lit pas un test d'exécution. Le corps Node.js vit donc dans `instrumentation-node.ts`, atteint par un `import()` conditionnel. **Ne pas réintroduire d'API Node.js dans `instrumentation.ts`.**

**Rétention des paniers** (`app/src/lib/retention.ts`). La règle est que la rétention suit l'atteignabilité : un panier invité n'est adressé que par le cookie `fretline_cart`, donc sa fenêtre est celle du cookie et non un nombre choisi séparément. Vide 24 h, invité garni 30 jours, rattaché à un compte **exempté** de ces deux règles et balayé après un an de dormance. Le panier n'est matérialisé qu'au premier ajout : `resolveCart()` ne crée jamais, seul `POST /api/cart/items` passe par `resolveCartForWrite()`.

**Authentification** (`app/src/lib/auth.ts`). JWT `jose`, secret de démo en dur en développement et dans la suite. Le porteur est résolu depuis le cookie `fretline_token` **ou** un en-tête `Authorization: Bearer` — c'est ce qui évite à la suite API de simuler un cookie jar. Même dualité pour le panier : cookie `fretline_cart` ou en-tête `x-cart-id`.

**Catalogue déterministe.** `app/scripts/generate-catalog.mjs` dérive chaque attribut « pseudo-aléatoire » (note, stock, date) d'un hash du SKU via un PRNG graine (xmur3 + mulberry32) : régénérer ne produit aucun diff sans changement de la table source. Les visuels produit sont des SVG générés à la volée (`app/src/app/images/product/[slug]/route.ts`), sans texte — pas d'hôte d'images tiers, suite exécutable hors ligne, baselines stables.

**Tri avant pagination** (`app/src/lib/repositories/products.ts`). Le tri s'applique à l'ensemble du résultat *puis* découpe la page, avec départage sur `id` pour rendre l'ordre total. L'inverse produit des pages ordonnées entre elles mais globalement fausses — c'est précisément l'un des défauts semés. Le total de pagination vient d'un `count(*) OVER ()` dans la même requête ; il faut un `COUNT` de repli quand la page ne ramène aucune ligne, sinon une page hors bornes renvoie `total: 0`.

**Disponibilité et délai** (`app/src/lib/availability.ts`). La fiche et la carte énoncent deux choses distinctes : si le produit peut être obtenu, et quand. Tout est fonction pure du stock, et **aucune date n'est calculée** — une date de livraison estimée changerait chaque nuit, ferait battre les baselines visuelles et transformerait une page stable en source de fausses régressions. Un délai relatif dit la même chose au client et reste vrai demain. Le seuil de stock faible vit à un seul endroit : les deux emplacements qui l'affichent ne peuvent pas diverger.

**Suggestions de la fiche** (`app/src/lib/repositories/suggestions.ts`). Deux blocs qui répondent à deux questions différentes, et qui ne sont donc pas construits pareil. « Accessoires compatibles » est une **règle** — ce qui va avec ce type d'instrument — donc dérivée de la catégorie par une table écrite en clair : le catalogue n'a pas de champ de compatibilité, et « cordes » en bloc mettrait du tirant guitare sous une basse 5 cordes. « Souvent acheté avec » est une **observation**, lue depuis `order_items` ; sans co-occurrence, la section n'est pas rendue. Fabriquer la seconde à partir de la première serait le chemin facile et en ferait une décoration qu'aucune donnée ne peut contredire.

Les deux ordres ferment sur `id`. Best-seller, note et compteurs de co-achat sont des égalités constantes à cette échelle de catalogue : sans ordre total, la même fiche suggérerait autre chose d'une requête à l'autre.

Les onglets de détail sont des **liens portant `onglet=`**, pas des boutons : un onglet est une vue de la page, donc partageable et rechargeable, et le panneau est rendu côté serveur. Ils portent `aria-current` et non `aria-selected` — le motif ARIA `tab` promettrait une navigation au clavier que de simples liens n'ont pas, et revendiquer un motif qu'on n'implémente pas est pire que ne rien revendiquer. Pas d'onglet « Téléchargements » : le catalogue est généré, inventer des notices que personne n'a écrites ferait un onglet qui ment.

**Vus récemment et guides** (`app/src/lib/recently-viewed.ts`, `app/src/data/guides.ts`). L'historique est un **cookie, jamais rattaché à un compte** — c'est la différence avec les favoris : le visiteur n'a pas demandé à le conserver, et l'attacher à une identité transformerait une commodité incidente en un enregistrement dont on lui devrait ensuite l'effacement. Il **évince** la visite la plus ancienne, là où le comparateur refuse un quatrième produit : une sélection délibérée se remarque quand on la perd, un historique non. Le produit consulté est retiré de sa propre section — « vus récemment » qui liste la page où l'on est ne dit rien — et le cookie est écrit après la peinture, sans `router.refresh()`, pour que la visite apparaisse sur la page *suivante*.

Les guides sont du contenu statique **tenu en code**, pas en base : rien ne les édite à l'exécution, ils n'ont aucun état par visiteur, et leur donner une table imposerait de les semer, de les migrer et de les sauvegarder sans rien gagner. Chaque guide nomme sa catégorie, ce qui permet à un rayon de pointer le sien sans seconde table de correspondance.

**Favoris** (`app/src/lib/repositories/wishlist.ts`). Table distincte de `stock_alerts` malgré la forme identique : les deux répondent à des questions différentes — « rappelle-moi que ça existe » contre « préviens-moi quand ça revient » — un produit peut légitimement être dans l'une et pas dans l'autre, et les fusionner ferait qu'annuler un favori annulerait silencieusement une notification.

La liste **joint `products` à la lecture** au lieu de figer un instantané à l'enregistrement, à l'inverse d'une ligne de commande. Une commande est le relevé de ce qui a été acheté à un prix ; un favori pointe ce qui est en vente *aujourd'hui*, donc une baisse de prix ou un retour en stock doit transparaître — c'est l'essentiel de sa valeur. Le compte est requis pour la même raison : une liste stockée en cookie serait perdue par le visiteur qui efface ses cookies, précisément au moment où il la voudrait.

**Alertes de retour en stock** (`app/src/lib/repositories/stock-alerts.ts`). L'alerte est attachée à un **compte**, pas à une adresse e-mail : une adresse seule est un abonnement que n'importe qui peut créer pour quelqu'un d'autre, et le désabonner demande un jeton, un lien et tout un parcours. Le compte fait du demandeur le propriétaire, ce qui rend aussi la liste consultable et annulable.

`notified_at` **est** la machine à états : NULL en attente, un horodatage une fois l'avis parti. La ligne est conservée après coup plutôt que supprimée — la supprimer laisserait une seconde remise en stock re-prévenir quelqu'un qui n'a demandé qu'une fois. Le balayage est une seule instruction, donc deux remises concurrentes ne peuvent pas doubler l'envoi. L'envoi du courriel lui-même est hors périmètre : une dépendance SMTP réelle imposerait un serveur de mail à la suite. Ce qui est modélisé, c'est ce qui porte des règles.

Le balayage est accroché à la commande planifiée existante (`db:purge`) plutôt qu'à un second planificateur, qui serait un second endroit où oublier de le lancer.

**Comparateur** (`app/src/lib/compare.ts`, `app/src/components/compare/`). La sélection vit dans un cookie **non HttpOnly**, et c'est un choix, pas un oubli : la barre qui l'affiche est rendue par le layout, donc le serveur doit pouvoir la lire. `localStorage` ferait apparaître la barre après hydratation — un saut visible sur chaque page, et un état que la suite ne pourrait observer qu'en scrutant. Le cookie ne porte aucune autorité : une liste de slugs que le visiteur a lui-même choisi de regarder, vers une page publique.

Deux modes coexistent sur la page, et la différence est réelle. Une URL `refs` est la comparaison de quelqu'un d'autre : elle l'emporte sur la sélection du visiteur et retirer une colonne rétrécit *ce lien-là*. Sans `refs`, la page montre ce que le visiteur a collecté et le retrait écrit le cookie. Un quatrième produit est **refusé**, jamais substitué au plus ancien : évincer silencieusement ce que quelqu'un a délibérément choisi est pire que refuser en le disant.

**Avis clients** (`app/src/lib/repositories/reviews.ts`, `app/src/components/reviews/`). Tri, filtre par note et pagination vivent dans l'URL (`avis-tri`, `avis-note`, `avis-page`) et sont rendus côté serveur : une page filtrée est partageable, et la suite assertionne du HTML servi plutôt qu'une transition client. Trois invariants tiennent ce bloc.

L'histogramme et `storedCount` sont calculés **hors du filtre par note** : ce sont les contrôles depuis lesquels on filtre, et les recalculer sous le filtre laisserait une seule barre et aucun retour possible. Les tris ferment tous sur `id` — dix avis pour cinq notes possibles, sans départage une même ligne apparaît sur deux pages, exactement le défaut du tri catalogue. Et `verified_purchase` est un **instantané posé à la publication**, pas une jointure de lecture : le badge affirme quelque chose sur le moment où l'avis a été écrit, une commande passée plus tard ne doit pas le réécrire.

L'écart entre `rating`/`review_count` (tout l'historique) et les avis réellement stockés est assumé et **affiché** : le résumé énonce les deux, sinon les deux nombres se lisent comme une contradiction. Les agrégats restent incrémentaux, jamais recalculés.

**Ne pas « améliorer » en traduisant.** La recherche reste une correspondance de sous-chaîne sur index `pg_trgm`, pas un `tsvector` : la racinisation et les frontières de mots casseraient `strat mn` et `basse 5`. Les agrégats d'avis restent incrémentaux, pas recalculés : les `rating`/`review_count` des graines décrivent un historique que les avis semés ne contiennent pas.

**Mesure d'audience** (`app/src/components/analytics/`, `app/src/lib/analytics.ts`). Matomo auto-hébergé, sans cookie, avec suivi e-commerce — voir ADR-006. Deux règles tiennent l'intégration. Le tracker est **absent dès que `E2E_TEST_MODE=1`**, et la garde est dans le layout, côté serveur : la balise n'existe alors pas dans le HTML servi, donc aucune requête tierce ne vient s'intercaler dans une spec ni décaler une capture comparée au pixel. La suite double la mise en abortant `matomo.js`/`matomo.php` au niveau du contexte, et `TC-425` surveille la garde elle-même. Et `NEXT_PUBLIC_MATOMO_URL` / `NEXT_PUBLIC_MATOMO_SITE_ID` sont **figées au build**, exactement comme `NEXT_PUBLIC_SEED_BUGS` : elles entrent par des arguments du Dockerfile, et les changer impose `up -d --build`, pas un redémarrage. Les montants passent par `enUnitesMonetaires()` — seule frontière du dépôt où un montant quitte les centimes entiers.

**Thème d'affichage** (`app/src/app/globals.css`, `app/src/lib/theme.ts`, `app/src/components/ThemeToggle.tsx`). Les couleurs qui changent avec le thème passent toutes par des tokens sémantiques (`bg-surface`, `text-fg-muted`, `border-line`, `bg-contrast`…) définis en `light-dark()` dans `@theme` : une seule définition par token porte les deux thèmes, et il n'y a aucune variante `dark:` dans les composants. Ce qui reste écrit en palette brute (`ink-*`) l'est parce que le fond est sombre dans les deux thèmes — en-tête, pied de page, texte sur aplat ambre. Le seul aiguillage qui ne porte pas sur une couleur, l'affichage des libellés du bouton, repasse par des sélecteurs ordinaires : `light-dark()` n'accepte que des `<color>`.

L'interrupteur est la propriété `color-scheme` de `<html>`, et rien d'autre. Sans attribut `data-theme`, `light dark` laisse le navigateur suivre l'appareil — **la détection automatique ne coûte pas une ligne de JavaScript**, donc elle est juste dès la première peinture, y compris script bloqué. Le choix explicite, lui, est reposé par un `<script>` inline **dans `<head>`** (`THEME_BOOTSTRAP_SCRIPT`) : c'est ce qui évite le sursaut de thème, et c'est aussi pourquoi il n'est pas passé à `next/script` — `afterInteractive` s'exécute après la peinture, `beforeInteractive` jamais (voir `Matomo.tsx`). Le bouton de bascule est sans état React : le thème effectif dépend du stockage local et de l'appareil, deux choses que le serveur ignore, et en faire un état rendu redonnerait soit une divergence d'hydratation, soit le scintillement qu'on vient d'éliminer.

Le bouton **cycle sur trois états**, Système → Clair → Sombre → Système, et non sur deux. « Système » n'est pas une troisième valeur d'attribut : c'est l'**absence** de `data-theme` et de clé stockée, ce qui rend les trois états directement distinguables au sélecteur et dispense d'une media query pour l'affichage des libellés. Ne pas le ramener à deux états : une bascule binaire enferme le visiteur dans un choix explicite dès le premier clic, sans aucun retour possible vers le suivi de l'appareil depuis l'interface — le défaut a réellement été rencontré, il ne se voit pas d'une relecture, et `REQ-THEME-05` / `TC-432` le gardent.

Le contraste du thème sombre est tenu par le scan axe en `colorScheme: 'dark'` (`REQ-A11Y-07`), pas par la relecture : c'est là qu'ont été attrapés l'ambre de marque à 3,37:1 sur l'aplat sombre — d'où un ambre propre au thème sombre — et un encart passé sous le seuil AA. Toute retouche de la palette se revalide par ce scan.

**Marqueur d'hydratation** (`app/src/components/HydrationMarker.tsx`). Pose `data-hydrated="true"` sur `<html>` après le premier effet. Inerte en production, c'est le signal d'attente explicite dont dépend `BasePage.waitForHydration()`.

## Défauts semés — `SEED_BUGS=1`

Trois défauts délibérés, chacun documenté en commentaire à son emplacement, activés seulement par la variable :

| Défaut | Emplacement | Effet |
| --- | --- | --- |
| BUG-001 | `app/src/lib/cart.ts` | Remise en pourcentage tronquée à l'euro entier |
| BUG-002 | `app/src/lib/repositories/products.ts` | Tri appliqué **après** la pagination |
| BUG-003 | `app/src/components/Footer.tsx` + `CheckoutForm.tsx` | Libellé de champ manquant (a11y) |

Le défaut du composant client passe par `NEXT_PUBLIC_SEED_BUGS` : il est figé **au build**, donc tester ces défauts impose de rebuilder avec la variable, pas seulement de relancer le serveur. Le job CI `demo-defauts` fait exactement cela et n'est vert **que si la suite échoue** sur le build bogué — la détection est ainsi une vraie garde sur la couverture.

## Régression visuelle — règle à ne pas contourner

Les baselines (`e2e/tests/visual/__screenshots__/`) sont capturées dans **le container CI** (`mcr.microsoft.com/playwright:<version>-noble`) et sur un seul moteur. Les métriques de police diffèrent assez d'une distribution à l'autre pour décaler chaque mot de quelques pixels, soit ~6 % de diff sans aucune régression réelle. Donc :

- `npm run test:visual` **échouera** sur un poste de développement. C'est attendu.
- Ne jamais relever `maxDiffPixelRatio` (0,01) pour absorber l'écart : cela rendrait la suite aveugle aux vraies régressions.
- Après un changement d'interface assumé : Actions → *Régénérer les baselines visuelles* → choisir la branche. Le workflow régénère dans le container et recommite. Relire le diff des PNG.
- `snapshotPathTemplate` épingle le nom de plateforme : une capture macOS ne matchera jamais une capture Linux.

## Intégration continue

Six workflows, deux cadences. `ci.yml` garde les merges et doit rester rapide : régression
complète sur un seul moteur, smoke sur les deux autres. L'exhaustif est renvoyé à la nuit.

**`ci.yml`** — push sur `main`, toute PR, `workflow_dispatch`. Les jobs, et l'équivalent local :

| Job (nom du check) | Ce qu'il garde | Reproduction locale |
| --- | --- | --- |
| `qualite` — *Qualité & build* | lint, typecheck, `test:unit`, `trace:check`, `openapi:check`, `check:catalog`, build. Publie `app/.next` comme artifact partagé par tous les autres jobs. | `npm run lint && npm run typecheck && npm run test:unit && npm run build`, puis depuis `e2e/` : `npm run trace:check && npm run openapi:check`, et `npm run check:catalog` |
| `tests-api` — *Tests API* | Projet Playwright `api`, sans navigateur, < 1 min. | `npm run db:setup && npm run build && npm run test:api` |
| `mutation` — *Tests de mutation* | Stryker sur l'arithmétique monétaire, seuil 100 % : un mutant survivant = rouge. | `npm run test:mutation` |
| `tests-ui` — *UI chromium (n/3)*, *UI firefox*, *UI webkit*, *UI mobile-chrome* | Régression complète sur chromium (3 shards), smoke ailleurs. Conteneur Playwright. | `npx playwright test --project=<projet>` depuis `e2e/` |
| `tests-a11y` — *Accessibilité* | Projet `a11y` (axe-core). | `npm run test:a11y` |
| `tests-visual` — *Régression visuelle* | Comparaison de captures. **Non reproductible localement** — voir la section dédiée. | aucune |
| `perf-smoke` — *Performance (smoke)* | k6 contre les seuils de `perf/baseline.json`. | `npm run perf:smoke` (exige k6) |
| `demo-defauts` — *Démonstration* | `SEED_BUGS=1` : vérifie que la suite **détecte** les défauts semés. Rouge si elle reste verte. | depuis `e2e/` : `npm run test:bugs` |
| `deploiement` — *Image et pile de production* | Build de l'image Docker et validation de la pile Compose. | `npm run prod:config` |
| `rapport` — *Rapport consolidé* | Fusionne les blob reports de tous les jobs. Échoue si un blob manque ou s'écrase. | `npm run report` |

**`nightly.yml`** (02:00 UTC) — régression complète sur les trois moteurs (2 shards chacun) plus
un vrai test de charge k6 (50 VU). C'est là que les flakies WebKit se manifestent, la CI ne
lançant que le smoke sur ce moteur.

**`pages.yml`** (02:30 UTC) — relance sa propre suite et publie le rapport sur GitHub Pages.
Indépendant du nightly *par choix* : publier un rapport rouge est précisément l'objectif.

**`baselines-visuelles.yml`** et **`baseline-perf.yml`** — `workflow_dispatch` uniquement. Ils
régénèrent et recommitent des références (PNG, `perf/baseline.json`) dans l'environnement qui
les compare. Jamais automatiques : une référence acceptée sans être regardée entérine la
régression qu'elle devait détecter.

**`securite.yml`** (lundi 05:00 UTC, `workflow_dispatch`, et sur PR touchant
`package-lock.json`/`Dockerfile`/`docker-compose.yml`/`Caddyfile`/le script lui-même) — versant
dépôt de l'audit de sécurité, voir la section dédiée ci-dessous. Cadence hebdomadaire assumée :
les CVE bougent sans que le dépôt bouge, donc l'échéance utile est le calendrier, pas le commit.

### Protection de `main`

`main` exige les checks de `ci.yml` et interdit force-push et suppression. `enforce_admins` est
**désactivé** : le propriétaire du dépôt peut encore pousser directement, ce qui est nécessaire
aux workflows de baselines. La règle bloque les PR, pas un administrateur déterminé.

## Audit de sécurité

`scripts/audit-securite.py` (voir `docs/security.md`) couvre cinq familles indépendantes,
activables séparément (`--familles hote,depot,images,eol,web`) :

- **`hote`** et **`depot`** — état du VPS (sshd, nftables, mises à jour en attente) et du dépôt
  (secrets committés, permissions). `hote` ne peut tourner que sur la machine elle-même.
- **`images`** — CVE publiées sur l'image applicative (buildée puis scannée par Trivy) et sur
  les images tierces de la pile (`postgres`, `mariadb`, `matomo`, `caddy`), ces dernières en
  `continue-on-error` : leur correctif est un redéploiement, pas un changement de code.
- **`eol`** — ferme l'angle mort de `images` : une version dont le support de sécurité est
  terminé n'accumule plus de CVE, donc le scan devient silencieux juste quand le risque monte.
  Compare à endoflife.date les versions lues dans les fichiers qui déploient (tags du compose,
  `ARG NODE_VERSION`, `next` de `app/package.json`, `/etc/os-release`), jamais dans une liste
  tenue à la main. Un tag Docker n'est pas un cycle endoflife.date (`mariadb:11` suit la
  dernière 11.x, seuls 11.0 à 11.8 existent en amont) : un repli par préfixe est nécessaire.
- **`web`** — en-têtes, TLS, endpoints de test contre `vars.FRETLINE_URL` (CI) ou
  `FRETLINE_DOMAIN` (VPS). Ignorée sans cible.

**Le versant machine ne peut pas vivre en CI** : un runner GitHub n'a aucun accès au VPS.
`scripts/systemd/audit-securite.timer` l'exécute quotidiennement à 04:00 UTC sur le serveur —
après l'agent d'autoréparation CI (03:00) et après la fenêtre d'`unattended-upgrades`, pour
juger un système déjà rafraîchi. Le service tourne sous `debian`, pas root : `sudo -n` limité à
`sshd -T` et `nft list ruleset`, seules les deux lectures privilégiées dont il a besoin.

**`scripts/notifier-audit.py`** publie sur ntfy le *diff* entre les deux derniers rapports
(corrigé / nouveau / aggravé), jamais l'état complet à chaque exécution : le même rapport
resterait identique tant qu'aucune image n'est repoussée, et une alerte quotidienne qui répète
la veille s'apprend à ignorer. Enchaîné dans le même `ExecStart` que l'audit plutôt qu'en
`ExecStartPost` — systemd n'exécute pas ce dernier quand `ExecStart` sort en erreur, or l'audit
sort en 1 exactement quand un constat dépasse le seuil, le seul cas qui mérite d'alerter.

## Autoréparation CI — branches `ci-autofix/<date>`

Un timer systemd du VPS (`ci-autofix.timer`, ~03:01 UTC) lance `claude -p` depuis un worktree
dédié : il inspecte les runs échoués, reproduit, classe et propose un correctif en PR. Script,
prompt et journal quotidien vivent hors dépôt, dans `~/.local/share/ci-autofix/`.
Les règles qu'il suit, et que doit suivre quiconque reprend ce travail à la main :

- **Périmètre** : échecs de `CI` sur `main`, de `Nightly` et de `Pages`. Les PR ouvertes sont
  hors périmètre — leurs branches appartiennent à leur auteur.
- **Jamais de merge, jamais de push sur `main`.** Une branche `ci-autofix/<AAAA-MM-JJ>` et une PR.
- **Classification obligatoire** avant tout patch : *flaky* / *régression réelle* / *infra-config*.
  La PR porte l'analyse de cause racine, pas seulement le diff.
- **Flaky** : attente déterministe (`expect.poll`, `toPass`, attente sur un état observable). À
  défaut seulement, un `retries` ciblé sur le projet concerné. **Jamais** supprimer ou affaiblir
  une assertion, jamais `test.skip`, jamais `waitForTimeout`.
- **Régression réelle** : correctif minimal, dans le code fautif, avec le test qui la démontre.
  Si la cause n'est pas établie, une PR de diagnostic sans patch vaut mieux qu'un patch spéculatif.
- **Infra-config** : scope de token manquant, binaire absent (`jq`, k6), tag du conteneur
  Playwright désaccordé de `e2e/package.json`, service Postgres joint par `localhost` depuis un
  job conteneurisé. Ces quatre-là couvrent l'essentiel de l'historique.
- **Régression visuelle** : jamais corrigée automatiquement. `npm run test:visual` échoue par
  construction hors conteneur CI, et relever `maxDiffPixelRatio` est interdit. L'agent rapporte
  et renvoie vers *Actions → Régénérer les baselines visuelles*.
- **Ressources** : le VPS héberge la production Fretline. L'agent travaille dans un worktree git
  dédié (`~/.local/share/ci-autofix/worktree`), jamais dans ce checkout, et ne lance jamais la
  matrice complète — seulement le projet Playwright qui a échoué, après
  `npm run db:setup && npm run build`.
- **Runtime** : Node 22 partout — CI, image de production (`node:22-alpine`) et poste local, ce
  dernier via fnm (`~/.local/share/fnm`), le paquet Debian restant en 20 sur `/usr/bin/node`.
  L'activation fnm est explicite dans le runner : `~/.bashrc` sort avant le bloc fnm pour les
  shells non interactifs, et un job systemd en est un.

## Proxy partagé du VPS

Le Caddy de ce dépôt occupe 80/443 et sert aussi les autres projets du VPS, joints sur le réseau
externe `fretline-edge` : Carnet 190D (`CARNET_DOMAIN`), Chez Mag & Flo (`CHEZMAGETFLO_DOMAIN`)
et le portfolio (`PORTFOLIO_DOMAIN`, `PORTFOLIO_WWW_DOMAIN`). Tous les sites sont sur des
sous-domaines de `lambertdeharosanchez.com` ; les anciennes adresses `sslip.io` sont listées dans
`LEGACY_DOMAINS` et redirigées en 308, la cible étant choisie d'après le premier label. Arrêter
ou casser cette pile coupe donc quatre sites, pas un : toute modification du `Caddyfile` ou du
réseau se vérifie contre chacun d'eux.

Il relaie aussi trois jeux Godot (`mecha-survivant-2`, `mecha-survivant-2-3d`, `hells-survivant-2`) sur l'**adresse IP
nue** du serveur, `https://<ip>/<jeu>/`, quand `GAMES_IP_ADDRESS` est renseignée (vide : bloc
servi en HTTP sur `:8089`, dans le conteneur seulement). Les jeux restent hébergés sur GitHub
Pages (`~/dev/perso/games`) : le VPS ne fait que `reverse_proxy`, la racine liste les trois jeux et
tout le reste répond 404. Le certificat d'IP Let's Encrypt n'existe qu'en profil `shortlived`
(~6 jours, renouvelé par Caddy). Deux pièges, tous deux résolus dans `docker-compose.yml` :
`GAMES_IP_SNI_OPTION` (`default_sni`, indispensable car un navigateur n'envoie pas de SNI pour une
IP) et `GAMES_IP_TLS` (import du snippet `games-ip-tls`) sont **dérivées** de `GAMES_IP_ADDRESS` et
restent vides sans elle. Ne jamais les écrire en dur dans le Caddyfile : un `tls` inline ferait du
bloc par défaut une politique fourre-tout (tous les sites en certificats de six jours), et un
`default_sni` fixe fait refuser la configuration entière en CI, boutique comprise.

## Conventions

- Français pour l'interface, les messages d'erreur API, les noms de tests et les messages de commit (`feat|fix|test|ci(scope): …`).
- Anglais pour les identifiants de code et pour les commentaires — code, infrastructure, CI (depuis la PR #46). Ne pas écrire un nouveau commentaire en français à côté des autres.
- Les commentaires du dépôt expliquent *pourquoi* une décision a été prise, souvent en citant le défaut concret qui l'a motivée. Conserver ce registre plutôt que de paraphraser le code.
- Documentation QA en anglais (`docs/`, `README.md`). C'est un arbitrage assumé : le dépôt sert de portfolio, le code et la doc doivent être lisibles par un recruteur anglophone.
- `docs/api/openapi.json` est **généré** par `npm run openapi -w e2e` depuis `e2e/api/schemas.ts` et la table d'opérations `e2e/api/openapi.ts`. Le sens de dérivation est délibérément l'inverse de l'habitude : les schémas sont la source, la spec en découle. Écrire la spec à la main donnerait deux descriptions de la même API dont une seule est exécutée, et c'est la seconde qui dérive. Le job `qualite` lance `openapi:check`, qui valide le document et échoue si le committé diverge.
- `docs/traceability-matrix.md` et `docs/test-cases/test-cases.csv` sont **générés** par `npm run trace -w e2e` depuis les annotations `testCase()` / `covers()`. Ne jamais les éditer à la main : le job `qualite` lance `trace:check` et échoue si le committé diverge du code. Toute nouvelle spec doit donc porter ses annotations, et la régénération doit être committée dans le même changement.
- Un identifiant `TC-xxx` couvre **une** vérification. Un cas paramétré donne un identifiant par scénario, sinon la matrice ment (une ligne prétendrait couvrir trois vérifications, et en supprimer une passerait inaperçu).
