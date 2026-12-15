# audit-seo : un skill Claude Code pour auditer le SEO d'un site

`audit-seo` fait mener à Claude un audit SEO complet, dans l'ordre où le ferait un consultant SEO senior : comprendre le business, vérifier que Google lit bien les pages qui vendent, juger la confiance (E-E-A-T), puis prioriser. Il contient aussi un mode « page + mot-clé » pour faire ranker une page précise.

Le skill est écrit en français et produit ses livrables en français.

## Ce que fait le skill

- Il audite un site entier en 10 étapes (0 à 9) et termine par un tableau de problèmes classés par impact business, puis par les 10 actions qui rapportent le plus.
- Il travaille sur une page et un mot-clé précis en 5 étapes, de la lecture de la page 1 de Google jusqu'à la revue finale de la page en ligne.
- Il ne remonte que ce que les pages lues ou les exports prouvent. Chaque problème vient avec le nombre de pages touchées, une vraie URL en exemple et la correction exacte dans le CMS du site.
- Il parle en probabilités et ne promet jamais de position.

Ce qu'il laisse volontairement de côté, parce que ça ne fait pas bouger les résultats : densité de mot-clé, score sémantique, nettoyage de « liens toxiques » et disavow, fichier `llms.txt`. La cannibalisation n'est signalée que si deux pages ont la même intention et le même angle.

## Quand il se déclenche

Claude charge le skill tout seul quand la demande ressemble à :

- « fais un audit SEO de mon site », « audite le SEO de example.com », « check SEO »
- « pourquoi je ne ranke pas ? », « vérifie l'indexation »
- « fais ranker cette page sur X », « écris ou améliore une page SEO pour le mot-clé X »
- « ce mot-clé vaut-il une page ? »

On peut aussi l'appeler directement avec `/audit-seo`.

Avant de commencer, le skill demande en une seule question ce qui lui manque : l'URL, ce que vend le site et à qui, le CMS, les pays et langues visés. Il ne démarre pas sans l'URL et l'offre.

## Les étapes de l'audit du site

| Étape | Ce qui est vérifié |
|---|---|
| 0. Les données | Un crawl complet (fait par Claude s'il peut exécuter du code, sinon un export de crawler), le rapport « Pages » de la Search Console, un test PageSpeed Insights par modèle de page. |
| 1. Le business | Les modèles de page (accueil, catégorie, fiche produit ou service, article) et les pages stratégiques, celles qui doivent ranker et vendre. Tout l'audit se juge d'abord sur elles. |
| 2. Crawl et indexation | Part de pages indexables et cause de chaque page stratégique exclue. **robots.txt** (Googlebot, Bingbot et robots des IA autorisés, ligne Sitemap). **Sitemap** (pages stratégiques présentes, aucune page redirigée ou en erreur, lastmod exacts). **Redirections** (http vers https et www en une seule 301, pas de 302). Vraie page 404, sous-domaines ou préprod ouverts, **rendu JavaScript** (HTML brut comparé à la page rendue), statuts « Explorée / Détectée, actuellement non indexée », hreflang. |
| 3. Maillage interne | Liens vers des redirections, des erreurs, du http ou des paramètres ; nofollow internes ; pages orphelines ; pages à plus de 3 clics ; pages stratégiques avec moins de 3 liens entrants. Chaque lien proposé est livré prêt à poser : page source, page cible, ancre, phrase exacte, emplacement, objectif SEO et business. |
| 4. On-page, modèle par modèle | Title (présence, doublons, largeur en pixels, mot-clé en tête), meta description, H1 et structure des titres, pages dupliquées ou trop pauvres, meta keywords, images (poids, format, alt). |
| 5. Vitesse et mobile | Une ligne par opportunité PageSpeed (JS inutilisé, ressources bloquantes, images, lazy loading, compression, temps serveur, LCP, CLS) avec les fichiers en cause, puis l'affichage mobile de chaque modèle. |
| 6. Données structurées | Le JSON-LD prêt à coller pour chaque type de page : type d'activité le plus précis sur l'accueil, `Product` ou `Service`, `BlogPosting` avec un vrai auteur, `BreadcrumbList`. |
| 7. E-E-A-T | Page À propos avec une vraie personne ou entreprise, pages légales accessibles, auteurs réels avec bio, dates visibles, chiffres cohérents, encadré « comment nous avons comparé » sur les comparatifs, avis clients, vécu. Ce que seul le propriétaire du site peut fournir (bio, photo, diplôme), Claude le demande au lieu de l'inventer. |
| 8. Le livrable | Un seul tableau : priorité, problème, pourquoi ça compte, recommandation exacte, exemple d'URL, nombre de pages. Trié par impact business, puis réduit aux **10 actions qui rapportent le plus**. |
| 9. Ce que l'audit ne voit pas | Les données qui manquent pour savoir quelles pages peuvent ranker : résultats actuels et quick wins, mots-clés business, vrais concurrents, backlinks, requêtes où les IA doivent citer le site, et les questions que les clients posent vraiment. |

## Le mode « page + mot-clé »

Pour faire ranker, écrire ou améliorer une page précise. Il faut le mot-clé, le pays Google et le domaine. Les quatre premières étapes sont en lecture seule : rien n'est modifié et l'article n'est pas écrit avant que le brief soit validé. Un seul mot-clé est traité par passage, et tout chiffre sans source est marqué `[CHECK]` : la page ne part pas en ligne tant qu'il en reste un.

1. **Décortiquer la page 1.** Les 10 résultats organiques : type de page, ce que chacun apporte, le schéma dominant, les « Autres questions posées » mot pour mot. Puis **le manque** : ce qu'aucun des 3 premiers ne fait. Sans lui, il n'y a pas encore de page à écrire.
2. **Verrouiller l'intention.** Chaque mot-clé candidat est classé *dead* (vidéos, forums ou marque au-dessus, simple définition), *low value* (la personne veut la page officielle) ou *open* (une page du site peut répondre). Priorité aux recherches d'évaluation : « meilleur X », « X vs Y », « alternative à X », « avis X », « prix X ». Si le top 3 est hors de portée en domaines référents, Claude s'arrête sur ce mot-clé avant le brief et propose une variante plus précise.
3. **Le brief, dirigé par l'utilisateur.** Mettre à jour une page existante plutôt qu'en créer une jumelle, viser la longueur des 3 premiers, title et H2, puis les « questions que toi seul peux répondre » : ce que l'utilisateur a vraiment payé, mesuré, utilisé, et son verdict.
4. **Les vraies données.** Sur 90 jours : clics, impressions et position page par page, position en direct, domaines référents vers l'URL exacte comparés au top 3, présence dans le sitemap, et un verdict sur ce qui bloque (contenu, title, liens internes ou liens externes).
5. **Brouillon, revue humaine, puis 90 jours.** Le premier jet n'est jamais publié tel quel. Revue de l'utilisateur, puis revue finale de la page en ligne (title, liens internes, 3 à 5 nouveaux liens, meta description) et un verdict : ce qu'on change maintenant, ce qu'on laisse reposer 90 jours.

## Installation

Le skill tient dans un seul fichier, `audit-seo/SKILL.md`. Copiez le dossier `audit-seo` dans le dossier des skills de Claude Code.

macOS ou Linux :

```bash
git clone https://github.com/ludwigmrs/audit-seo-skill.git
cp -r audit-seo-skill/audit-seo ~/.claude/skills/
```

Windows (PowerShell) :

```powershell
git clone https://github.com/ludwigmrs/audit-seo-skill.git
Copy-Item -Recurse audit-seo-skill\audit-seo "$env:USERPROFILE\.claude\skills\"
```

Pour un seul projet, copiez-le plutôt dans `.claude/skills/` à la racine du projet. Relancez Claude Code : `audit-seo` apparaît dans la liste des skills.

## Exemple d'utilisation

Audit d'un site entier :

```
/audit-seo https://example.com : boutique en ligne de matériel de jardin, Shopify, France
```

Claude lance le crawl s'il peut exécuter du code, demande le rapport « Pages » de la Search Console et les tests PageSpeed, déroule les étapes 1 à 9 et rend le tableau priorisé avec les 10 actions à faire en premier.

Une page sur un mot-clé :

```
Fais ranker https://example.com/guide-tondeuse sur « quelle tondeuse pour 500 m² », Google France
```

Claude lit la page 1, classe l'intention, puis s'arrête sur un brief et une liste de questions auxquelles vous seul pouvez répondre. Il n'écrit la page qu'après votre validation.

## Ce qu'il faut savoir

- La partie technique dit si Google peut lire les pages. Elle ne dit pas lesquelles peuvent ranker : il faut pour ça des données de mots-clés, de concurrents et de backlinks (étape 9).
- Aucune méthode ne garantit une position ni une citation par une IA. Le skill raisonne en probabilités.
- Après un vrai changement, une page met environ 90 jours à se stabiliser. Le skill recommande de ne pas la retoucher pendant ce temps.

## Licence

MIT, voir [LICENSE](LICENSE).
