# Reprendre ProjectDoc

[Retour à l'accueil](../README.md) · [English](maintenance.en.md)

Le plugin associe un skill, qui explique à Codex comment rédiger, et des hooks,
de petits programmes lancés pour rappeler les consignes et contrôler les oublis.

## Où intervenir

| Fichier | Rôle |
| --- | --- |
| `.codex-plugin/plugin.json` | Manifeste Codex : nom, version et composants du plugin. |
| `.antigravity-plugin/plugin.json` | Manifeste Antigravity : nom, version et invites suggérées. |
| `.agents/plugins/marketplace.json` | Catalogue fourni par le dépôt GitHub. |
| `AGENTS.md` | Consignes de code, de documentation et de version. |
| `CHANGELOG.md` | Changements de chaque version. |
| `skills/maintain-project-docs/SKILL.md` | Règles de rédaction et de rangement. |
| `hooks.json` | Moments où Antigravity lance les hooks (`SessionStart`, `PreInvocation`, `Stop`). |
| `hooks/hooks.json` | Moments où Codex lance le contrôle. |
| `hooks/documentation.py` | Comparaison des fichiers et demande de vérification. |
| `hooks/check_update.py` | Vérification de mise à jour Antigravity (`SessionStart`, TTL 2 h). |
| `tests/test_documentation.py` | Vérifications du comportement des hooks documentaires. |
| `tests/test_check_update.py` | Vérifications du hook de mise à jour Antigravity. |

## Variante Claude Code

Le catalogue `.claude-plugin/marketplace.json` installe le sous-dossier
`plugins/projectdoc-claude/`. Ce sous-dossier contient le manifeste et les hooks
Claude Code, ainsi qu'une copie du script et du skill partagés. Modifier ces deux
fichiers à la racine, puis lancer `python scripts/sync_claude_plugin.py`. Les
tests vérifient que les copies sont à jour.

Claude Code remplace l'état de référence à chaque demande, puis le consomme au
contrôle de fin. L'état est isolé par projet et session dans
`CLAUDE_PLUGIN_DATA/turns/`, ou dans le dossier temporaire `claude-projectdoc/turns/`.

Depuis la racine, valider le catalogue avec `claude plugin validate .` et tester
le chargement local avec `claude --plugin-dir ./plugins/projectdoc-claude`.
Dans un projet jetable, vérifier les deux événements dans `/hooks`, demander une
modification de code puis vérifier que la demande de revue intervient au plus
une fois. Voir la [référence des hooks Claude Code](https://code.claude.com/docs/en/hooks).

## Variante Antigravity

Antigravity charge nativement le dépôt via `.antigravity-plugin/plugin.json` et
`hooks.json` à la racine, en partageant `skills/maintain-project-docs/SKILL.md`
et `hooks/documentation.py` avec l'option `--antigravity`.

Au démarrage d'une session (`SessionStart`), `hooks/check_update.py` compare la
version du manifeste installé avec celle publiée sur `main` dans le dépôt Git
du plugin (`GIT_TERMINAL_PROMPT=0`, lecture seule, sans envoyer de données
utilisateur ou projet). Le résultat est mis en cache pendant 2 heures (7 200 s)
dans `PLUGIN_DATA/update-check.json` (ou dans le dossier temporaire
`antigravity-projectdoc/update-check.json`). Si le cache expire mais que le SHA
distant n'a pas changé, la version en cache est réutilisée sans télécharger le
manifeste. Si une version plus récente existe, le hook injecte un avis Markdown
discret (`metadata.user_markdown`, avec `systemMessage: ""`) qui n'est pas lu
par le modèle. En cas d'erreur réseau ou hors ligne, il renvoie `{}` sans
bloquer la session. Définir `PROJECTDOC_NO_UPDATE_CHECK=1` pour désactiver ce
contrôle.

Comme `PreInvocation` s'exécute avant chaque appel au modèle au sein d'un même
tour, le script n'enregistre l'état initial et n'injecte les consignes
(`injectSteps`) que si aucun état n'existe encore pour le couple projet /
`conversationId` (stocké dans `PLUGIN_DATA/turns/`, ou dans le dossier
temporaire `antigravity-projectdoc/turns/`). Sur `Stop`, il nettoie l'état si
l'arrêt est anormal (`terminationReason` différent de `NO_TOOL_CALL`), si
`continuationActive` vaut `true`, si le tour a déjà été relancé ou si aucune
revue n'est nécessaire. Sinon, il marque l'état comme bloqué et renvoie
`{"decision": "continue", "reason": "..."}` une seule fois par tour.

Depuis la racine, valider le plugin avec `agy plugin validate .` (0 erreur ; les
avertissements sur `AGENTS.md` et `hooks/hooks.json` sont attendus car ces
fichiers servent à Codex).

## Fonctionnement dans Codex

Au début d'une demande (`UserPromptSubmit`), le programme garde une empreinte des
fichiers : une valeur calculée qui change si le contenu change. Il donne aussi à
Codex le chemin du skill à appliquer.

Avant la fin de la réponse (`Stop`), il compare ces empreintes. Un ajout, une
modification ou une suppression hors documentation entraîne une demande de
vérification si les documents sont inchangés ou absents. Un document vide ou un
dessin seul ne suffit pas. Si les documents ont changé et qu'un document lisible
existe, le contrôle laisse terminer.

Il ne demande qu'une reprise par tour, grâce au signal `stop_hook_active` de
Codex et à une trace enregistrée de sa demande. La comparaison ne prouve pas
la justesse des explications : leur relecture reste nécessaire.

Le hook transmet la même règle de langue au début de la tâche et s'il demande
une reprise. Codex s'appuie sur la conversation et les documents existants ;
le script ne détecte pas la langue, ne conserve pas la demande et n'a pas besoin
d'une préférence de langue dans les réglages.

## Revue documentaire autonome

Si le projet n'a aucune documentation destinée aux lecteurs et que
l'utilisateur ne fixe pas de périmètre, le skill examine le projet entier
et crée un README, même si Git contient des changements en cours.

Si le projet est documenté, le skill examine les changements déjà présents dans
Git : modifications indexées, modifications non indexées et fichiers non
suivis que Git n'ignore pas. Codex identifie les comportements concernés et
explique pour chacun ce qui a été mis à jour ou pourquoi il n'y avait rien à
changer. Si l'utilisateur nomme un chantier, la revue s'y limite.

Avec un arbre Git propre et sans périmètre explicite, le skill suit le parcours
de reprise depuis le README. Il vérifie la prise en main, les composants et
parcours importants et les moyens de les valider. S'il existe des pages
techniques, il en lit un échantillon et vérifie lesquelles décrivent encore le
projet actuel. Le bilan indique les pages lues, leur couverture, les limites et
les raisons de modifier, relier ou conserver les pages.

Le hook `Stop` reste un rappel pour les changements intervenus pendant le
tour. Il ne vérifie pas que les pages modifiées couvrent tous les comportements
concernés.

## Périmètre et limites

- Dans Git, le contrôle couvre les fichiers suivis et les nouveaux fichiers non
  ignorés, depuis la racine du dépôt. Les modifications antérieures à la demande
  ne sont pas attribuées à cette tâche. Un sous-module se traite séparément.
- Sans Git, il couvre le dossier de travail et ses sous-dossiers, en écartant
  certains dossiers de dépendances et de cache. Utiliser la racine du projet.
  Les liens de fichiers et de dossiers ne sont pas suivis.
- Il reconnaît les documents `.md`, `.mdx`, `.rst`, `.adoc` et les fichiers sous
  `docs/`, `doc/`, `documentation/`, `guide/`, `guides/` ou `handbook/`.
  Les fichiers `AGENTS.md`, `AGENTS.override.md`, `CLAUDE.md`, `CLAUDE.local.md`,
  `GEMINI.md`, `SKILL.md` et les ressources sous les dossiers cachés ou `skills/`
  ne comptent pas comme documentation.
- Un autre emplacement reste utilisable par le skill. Le contrôle peut alors
  demander une vérification supplémentaire sans nécessité de modifier les pages.
- Chaque comparaison est limitée à 15 000 fichiers et 128 Mio. Les appels Git
  ont un délai maximal de 8 secondes et chaque hook de 20 secondes. Une erreur,
  un état initial absent ou un projet trop grand produit un avertissement :
  Codex doit alors vérifier les documents lui-même.
- Les changements simultanés d'un autre outil peuvent apparaître dans la
  comparaison. Les changements hors tâche Codex ne déclenchent rien à eux seuls.

Le programme ne modifie pas les sources, ne lit pas les conversations, ne contacte
aucun service et n'appelle aucun modèle. Codex rédige à partir du projet réel.

L'état est isolé par projet, session et tâche dans `PLUGIN_DATA/turns/`, ou dans
le dossier temporaire `codex-projectdoc/turns/` si `PLUGIN_DATA` manque. Il contient
les noms de fichiers, leurs empreintes et l'heure de création, sans leur contenu.
Codex peut reprendre une tâche avec un nouvel identifiant sans relancer
`UserPromptSubmit`. Si le tour n'a pas son propre état, `Stop` utilise le dernier
point de reprise du même projet et de la même session. Chaque demande le crée
avant les modifications. Chaque contrôle réussi l'actualise pour le tour suivant.
Les modifications faites entre deux tours peuvent donc aussi être détectées.
Conserver le fichier `resume-*.json` jusqu'à la fin de la session.

## Diagnostiquer les hooks

Vérifier dans **Réglages > Hooks** que les deux hooks ProjectDoc sont présents et
approuvés. Pour afficher leurs décisions, démarrer Codex avec la variable
d'environnement `PROJECTDOC_DEBUG=1` dans le processus qui le lance.
Les traces s'affichent comme avertissements Codex, sans identifiant, chemin ni
contenu de fichier. Retirer la variable et redémarrer pour les désactiver.

Dans un dépôt jetable, préparer un fichier `.txt` suivi par Git, puis demander à
Codex d'ajouter un espace en fin de ligne sans autre modification. Attendre
`baseline saved` au début et `documentation review requested` à la fin, avec
une seule reprise. Si seul `Stop` signale `no baseline`, vérifier la trace de
début de la dernière demande et la présence du point de reprise dans `turns/`.
Un champ manquant est nommé dans l'avertissement ; l'absence
de toute trace invite à vérifier l'approbation et le lancement de Python.

## Vérification d'une évolution

Lancer `python -m unittest discover -s tests -v`. Les tests utilisent des projets
temporaires pour vérifier la création nécessaire, la mise à jour, les suppressions,
les tâches sans changement, la reprise bornée et la comparaison dans Git.

Avec la version 0.2.1, une installation isolée a confirmé que Codex détecte les
deux hooks. Leur déroulement complet dans l'application reste à vérifier après
leur approbation.

Pour vérifier dans l'application, suivre l’[installation dans Codex](../README.md#installation-dans-codex)
et approuver les hooks.
Dans un projet jetable, demander une fonction : Codex doit créer le README.
Changer ensuite son utilisation : le document doit être actualisé. Une simple
demande d'explication ne doit créer aucun fichier. Les tests Python ne remplacent
pas cette validation après installation dans Codex.

Pour vérifier le périmètre du skill, préparer trois changements indépendants
avant d'ouvrir un nouveau chat : un changement indexé pour les PDF, un
changement non indexé pour les mails et un fichier non suivi pour le classement.
Prévoir une documentation exacte pour les mails et le classement, mais périmée
pour les PDF. Invoquer le skill seul : il doit corriger la doc PDF et rendre
compte des trois chantiers. Répéter sur une copie en demandant une revue limitée
aux PDF : seuls les PDF doivent entrer dans le bilan.

Pour rejouer le cas CodeSlice AI, préparer une copie de test propre au commit
`5f15453` (version 1.6.0) et invoquer le skill seul, sans nommer de fichier.
Le scénario réussit si le bilan cite des pages techniques effectivement lues,
situe l'audit du harnais 1.5.0 par rapport au flux d'édition 1.6.0 et évalue
l'accès aux explications sur l'architecture, l'édition et la validation.
Vérifier qu'il distingue les tests Node, les vérifications dans VS Code, les
simulations hors ligne et les évaluations avec un fournisseur réel. Le bilan
doit justifier chaque emplacement modifié ou expliquer pourquoi les pages
existantes suffisent. La création d'un fichier est facultative. Ce scénario
manuel évalue le suivi des consignes du skill.

Pour vérifier les langues dans Codex, demander le même développement en anglais
et en français dans deux projets sans documentation. Vérifier la langue de
chaque réponse et de chaque README. Dans un projet documenté en français,
faire une demande en anglais : la réponse doit être en anglais et la mise à
jour documentaire en français.

Avant chaque livraison, incrémenter la version dans les trois manifestes
(`.codex-plugin/plugin.json`, `plugins/projectdoc-claude/.claude-plugin/plugin.json`
et `.antigravity-plugin/plugin.json`).
Décrire l’évolution dans le [journal des changements](../CHANGELOG.md) selon
les règles d’[AGENTS.md](../AGENTS.md).

Une fois les validations terminées et le commit de version publié sur `main`,
créer un tag Git annoté `vX.Y.Z` sur ce commit, avec la version commune aux
trois manifestes. Par exemple, pour publier la version `0.6.2`, remplacer
`COMMIT_DE_VERSION` par l’identifiant du commit publié.

```powershell
git tag -a v0.6.2 COMMIT_DE_VERSION -m "ProjectDoc 0.6.2"
git push origin v0.6.2
```

Si une release GitHub est créée, sélectionner ce tag et reprendre les notes
de la version dans le journal des changements.

Les contrats utilisés viennent des [hooks Codex](https://developers.openai.com/codex/hooks),
du [format des plugins](https://developers.openai.com/plugins/build/plugins) et
des [instructions AGENTS.md](https://developers.openai.com/codex/guides/agents-md),
consultés le 5 novembre 2026.
