# Réduire le backlog avec Claude Cloud en parallèle

Retour d'expérience IX, campagne des 11–12 novembre 2026. Cette page décrit la méthode réellement utilisée, ses incidents et les conditions pour la reproduire. Elle ne remplace ni les règles du dépôt ni les autorisations de fusion.

## Le succès à reproduire

Un coordinateur inventorie les PR, confie des corrections bornées à `@claude` dans GitHub, puis vérifie les résultats avant d'intégrer. Plusieurs branches indépendantes avancent en parallèle. Les fichiers communs et les dépendances sont intégrés dans un ordre explicite.

Le bénéfice ne dépend pas d'un nouveau bus de messages, d'un pont WMUX, d'un tunnel ni d'un orchestrateur supplémentaire. Le commentaire GitHub, le workflow existant, les commits et les contrôles fournissent déjà un circuit de travail traçable.

**Agent terminé ≠ tests réussis ≠ PR fusionnable ≠ fonctionnalité déployée.** Le coordinateur doit établir chaque transition.

## Ce qui a réellement fonctionné

| Exemple | Résultat établi | Leçon |
|---|---|---|
| [396](https://github.com/GuitarAlchemist/ix/pull/396) | Le travail cloud a ajouté et corrigé des validations ; la tête finale `ce02081b` a été fusionnée le 12 novembre. | Une tâche cloud peut produire le correctif puis le faire vérifier par la CI, sans pilotage d'une session graphique. |
| [507](https://github.com/GuitarAlchemist/ix/pull/507) | Fusionnée à la tête `461059d9`. Les remarques Codex visaient une version antérieure déjà corrigée. | Reproduire le défaut sur l'ancien SHA puis vérifier la tête évite un correctif inutile. |
| [476](https://github.com/GuitarAlchemist/ix/pull/476) | Fermée sans fusion. | Réduire le backlog signifie aussi retirer une proposition obsolète, pas fusionner à tout prix. |
| [518](https://github.com/GuitarAlchemist/ix/pull/518), [524](https://github.com/GuitarAlchemist/ix/pull/524) | Les corrections du workflow cloud ont été fusionnées. | Donner les commandes nécessaires au travail demandé, puis prouver leur fonctionnement sur un vrai essai. |
| [525](https://github.com/GuitarAlchemist/ix/pull/525), [526](https://github.com/GuitarAlchemist/ix/pull/526) | Corrections du calcul de diff et ajout du contrôle final `ci-ok`, fusionnés. | La qualité du contrôle compte autant que sa couleur. Un contrôle ajouté n'est pas automatiquement exigé par la protection de branche. |

Les comptes de PR ouvertes ont changé pendant la campagne, avec des créations, fusions et fermetures simultanées. Cette page ne présente donc pas leur différence comme un nombre de fonctionnalités livrées ni comme une mesure causale de productivité.

## Recette opératoire

### 1. Inventorier avant de lancer

Lire toutes les PR ouvertes et noter pour chacune : numéro, objectif, branche, SHA de tête, base, brouillon ou prête, fichiers modifiés, contrôles, derniers commentaires de revue, propriétaire et tâche active éventuelle. Utiliser l'API GitHub ou l'outil existant `prmap` ([522](https://github.com/GuitarAlchemist/ix/pull/522)), sans confondre « propriétaire inconnu » et « aucun rédacteur ».

Classer les PR :

- prêtes pour vérification finale ;
- correction bornée confiable à un agent ;
- dépendantes ou concurrentes sur les mêmes fichiers ;
- obsolètes à fermer après décision ;
- décisions de produit, de sécurité ou de politique à réserver au propriétaire.

Une PR de coordination volontairement non fusionnable, comme [388](https://github.com/GuitarAlchemist/ix/pull/388), n'est pas une fonctionnalité à pousser dans `main` pour améliorer le compteur.

### 2. Définir les lignes de travail indépendantes

Un seul rédacteur par branche. Pour les PR qui modifient le même contrat, module ou workflow, attribuer un ordre d'intégration et un responsable. Des noms de branches différents ne garantissent pas l'indépendance.

Dans IX, plusieurs PR touchaient `ci.yml`; d'autres partageaient les fichiers d'ixctl. La 510 dépendait de la 509. Ce sont des chaînes à traiter, pas des tâches indépendantes à multiplier.

Le registre doit rester simple : `PR | SHA | responsable | mandat | run | état | blocage | prochaine action`. Conserver les URL des commentaires et des runs. En cas d'envoi incertain, relire GitHub avant de republier.

### 3. Poster un mandat borné dans la PR

Vérifier que le workflow Claude est installé et actif dans ce dépôt. Une installation GitHub App, seule, ne prouve pas que le déclenchement fonctionne. Faire un petit essai réel avant un lot.

```text
@claude
From: Gaïa
To: Claude Cloud
Mandat: <REPO>-PR-<NUMERO>-<OBJECTIF>
Cible: <owner/repo>#<numero>, branche <branche>, tête observée <SHA>

Objectif: <un défaut précis ou une validation manquante>.
Avant d'écrire, vérifier la tête actuelle et l'absence d'un autre rédacteur.
Si la cible a changé ou si un agent travaille déjà dessus, le signaler et ne pas doubler le travail.

Lire les instructions du dépôt et les commentaires de revue fournis.
Reproduire le défaut, appliquer la correction minimale, puis exécuter <commandes adaptées>.
Ne modifier que <périmètre>. Ne pas affaiblir tests, permissions ou garanties pour obtenir du vert.
Préserver les travaux existants. Ne pas force-push, fusionner ou fermer cette PR.

Rapporter: SHA final, fichiers modifiés, reproduction avant/après,
commandes réellement exécutées et résultats, commandes refusées,
limites non testées, blocages et lien du run.
Si rien n'est à corriger, fournir les preuves sans créer de commit artificiel.
```

Ce gabarit concerne le travail de correction. La fusion est une étape distincte, selon l'autorisation et les règles du dépôt.

### 4. Collecter les preuves, pas seulement les réponses

Après le retour de l'agent, relire la tête distante, le diff, les commentaires et les contrôles associés à cette tête. Un ancien commentaire « tests bloqués » reste historique ; publier un bilan daté qui le remplace clairement, plutôt que supposer que l'historique s'est réécrit.

Si l'agent ne peut pas lire les commentaires de revue, le coordinateur doit les lire et fournir les éléments utiles. Dans la campagne IX, des agents n'avaient pas accès à `gh api` : leur silence ne constituait donc pas une revue Codex sans défaut.

Distinguer : testé localement, testé par l'agent, testé par la CI, simplement affirmé, non testé. Conserver la commande et le SHA pour chaque preuve.

### 5. Intégrer, puis vérifier `main`

Avant la fusion :

1. Relire les défauts bloquants sur la bonne version. Reproduire si nécessaire.
2. Vérifier la compatibilité avec le `main` actuel, surtout après une PR voisine.
3. Attendre les contrôles et revues applicables, y compris ceux relancés au passage de brouillon à prête.
4. Lire le verdict des rapports de risque, pas seulement le succès de leur publication.
5. Obtenir les décisions ou revues humaines requises, notamment pour les workflows et les permissions.
6. Fusionner seulement dans le périmètre autorisé, puis relever le commit de fusion et les contrôles de `main`.

Une revue arrivée après la fusion ne prouve pas une revue préalable. Une fusion acceptée par GitHub ne prouve pas que toutes les protections étaient configurées. Une fusion de code ne prouve pas son installation, son déploiement ou sa consommation par un autre système.

## Incidents rencontrés et réponses

| Incident | Réponse réelle | Ce qu'il ne faut pas en déduire |
|---|---|---|
| Cargo refusé sur la 396 ; tests écrits mais non exécutés | [518](https://github.com/GuitarAlchemist/ix/pull/518) autorise les sous-commandes de build/test/lint nécessaires et prépare Rust. | Des tests présents ne sont pas des tests verts. Une liste de commandes autorisées ne rend pas les scripts de build inoffensifs. |
| Checkout incomplet, « no merge base » | 518 passe à un checkout complet avec les sous-modules. | Un diff indisponible n'autorise pas à deviner le périmètre. |
| `git fetch` et `git merge` refusés | [524](https://github.com/GuitarAlchemist/ix/pull/524) ajoute ces deux commandes. | Ce n'est pas une autorisation générale de shell ni de fusion dans `main`. |
| Workflow corrigé mais effet non encore observable | Ces tâches sur commentaire utilisent le workflow de la branche par défaut ; validation réelle après sa fusion. | La CI de la PR du workflow ne prouve pas à elle seule que le scénario d'agent fonctionne. |
| Test de la 396 dépendant de LF alors que Windows extrait du CRLF | Correction limitée au test, tête finale `ce02081b`. | Ne pas réécrire l'analyseur ou désactiver Windows sans preuve. |
| Remarques P1/P2 de la 507 déjà corrigées | Reproduction sur l'ancien commit, validation sur la tête et essai avec `main`. | L'ancien commentaire n'est pas l'état actuel du code. |
| Blackbox attribuait à une PR des changements reçus par `main` | [525](https://github.com/GuitarAlchemist/ix/pull/525) compare le merge de test à son premier parent et vérifie les SHAs. | Tous les verdicts rouges ne sont pas des faux positifs ; les workflows réellement modifiés restent sensibles. |
| Une CI verte ne couvrait pas les sondes modifiées | [519](https://github.com/GuitarAlchemist/ix/pull/519) ajoute la couverture des prototypes. | « Vert » sans tests du domaine modifié ne démontre pas le changement. |
| Les jobs ignorés pouvaient laisser un contrôle exigé absent | [526](https://github.com/GuitarAlchemist/ix/pull/526) ajoute `changes` et le bilan toujours rendu `ci-ok`. | `ci-ok` ne couvre que `ci.yml`, pas tous les workflows, et n'active ni auto-merge ni protection de branche. |

## Accélérer sans affaiblir

La campagne a montré que les agents pouvaient terminer bien avant la CI complète. Le principal levier n'est donc pas toujours un modèle plus rapide ou davantage d'agents.

À améliorer et mesurer dépôt par dépôt :

- séparer les tests rapides pertinents des suites longues, sans supprimer les validations requises ;
- sélectionner les domaines affectés en incluant contrats, dépendances et fichiers partagés ; en cas d'incertitude, exécuter la couverture large ;
- mettre en cache les dépendances et artefacts avec les bonnes clés, pas un verdict « vert » déconnecté du SHA, de la base, des outils et de la configuration ;
- annuler les runs supersédés seulement après identification du remplacement, sans annuler le seul contrôle utile ;
- corriger les tests instables par une reproduction et une preuve de la garantie conservée, pas par une hausse générale des délais ;
- garder un seul bilan courant par PR avec les liens vers les preuves historiques.

Le filtre complet par domaine et une accélération chiffrée ne doivent pas être déclarés acquis à partir du seul ajout de `ci-ok`. Mesurer le temps de prise en charge, de correction, de CI et de fusion séparément, ainsi que les réouvertures et régressions.

## Reproduire dans un autre dépôt

1. Lire ses instructions, langages, commandes, politiques et propriétaires ; ne pas recopier aveuglément ceux d'IX.
2. Vérifier le déclencheur Claude, les permissions effectives et l'accès aux revues. Ne jamais copier de secrets dans les mandats.
3. Faire un essai court sur une PR indépendante : déclenchement, correction, tests, retour, revue, fusion autorisée et vérification après fusion.
4. Lancer un petit lot de branches indépendantes. Augmenter le parallélisme seulement si les preuves restent lisibles et les ressources suivent.
5. Sérialiser les dépendances et chevauchements ; arrêter les doublons dès qu'ils sont détectés.
6. Noter ce qui a bloqué et corriger une cause réutilisable à la fois.

Le contrôle de l'auteur qui déclenche une tâche ne suffit pas : le code, les tests et le contenu des PR restent des entrées non fiables. Les builds peuvent exécuter du code. Garder les secrets et permissions au minimum ; les exceptions de sécurité exigent leur propre décision.

## Définition de terminé

Chaque PR doit aboutir à un état explicite : fusionnée et vérifiée après fusion ; fermée avec motif ; ou bloquée avec responsable, preuve et prochaine action. Ni « Claude finished », ni un brouillon vert, ni la réduction du compteur ne suffisent.

Cette méthode a prouvé un circuit utile de travail parallèle dans GitHub. Elle n'a pas prouvé un système de fusion autonome sans supervision, une absence de tests instables, ni une chaîne de déploiement complète.
