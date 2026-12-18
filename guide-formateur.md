# Polaris IDE — guide du formateur

Ce guide suit l'ordre dans lequel vous allez rencontrer les choses : ouvrir un cours,
l'écrire, vérifier, publier. Vous n'avez pas besoin de le lire en entier avant de commencer —
**« Avant de commencer »** est indispensable, puis les deux premières sections suffisent pour
travailler.

> **Vous n'avez pas besoin de connaître Git.** Polaris parle de « ton travail », de
> « télécharger un cours » et de « publier ». Les mots de Git sont là, dans les infobulles,
> pour la personne qui viendra vous dépanner.

**Sommaire**

0. [Avant de commencer : GitHub et Git sur votre poste](#0-avant-de-commencer--github-et-git-sur-votre-poste)
1. [Ouvrir un cours](#1-ouvrir-un-cours)
2. [Écrire son cours](#2-écrire-son-cours)
3. [Voir ce que verront les apprenants](#3-voir-ce-que-verront-les-apprenants)
4. [Ce que Polaris vérifie pour vous](#4-ce-que-polaris-vérifie-pour-vous)
5. [Publier son travail](#5-publier-son-travail)
6. [Régler son confort de lecture](#6-régler-son-confort-de-lecture)
7. [Se faire aider par l'IA](#7-se-faire-aider-par-lia)
8. [Tout se fait au clavier](#8-tout-se-fait-au-clavier)
9. [Quand ça coince](#9-quand-ça-coince)
10. [Ce que Polaris ne sait pas encore faire](#10-ce-que-polaris-ne-sait-pas-encore-faire)

---

## 0. Avant de commencer : GitHub et Git sur votre poste

Les cours de l'école sont rangés sur **GitHub**. Polaris va les y chercher, et y publie votre
travail. Pour cela, il lui faut **deux choses** sur votre poste. Elles ne se font qu'une fois,
mais **sans elles, Polaris ne peut ni lister les cours de l'école, ni en télécharger un, ni
publier** : vous pourriez seulement écrire dans un cours déjà présent sur votre disque.

### 1. Un compte GitHub qui a accès aux cours

- Si vous n'avez pas de compte, créez-le sur [github.com](https://github.com/signup).
- **Demandez à l'ingénierie pédagogique de vous donner accès aux cours** que vous allez
  rédiger, en lui indiquant le **nom exact** de votre compte. Tant que ce n'est pas fait, la
  liste « Cours de l'école » reste vide ou incomplète, et un cours vous est annoncé comme
  « inexistant » alors qu'il existe bien : GitHub ne montre pas un dépôt privé à qui n'y a pas
  accès.
- Vous avez déjà un compte personnel ? Vous pouvez vous en servir, ou en avoir un second : voir
  « Si vous avez plusieurs comptes GitHub sur ce poste », section 1.

### 2. Git, avec son gestionnaire d'identifiants

Polaris **ne vous demande jamais votre mot de passe GitHub** et n'en garde aucun. Il demande à
votre poste de prouver qui vous êtes, grâce au **gestionnaire d'identifiants** livré avec Git.
C'est lui qui retient votre connexion à GitHub, une fois pour toutes.

**Sous Windows : installez Git pour Windows.**

1. Téléchargez-le sur [git-scm.com](https://git-scm.com/download/win) et lancez l'installation.
   Si votre poste est géré par le service informatique, demandez-lui de l'installer.
2. **Gardez les choix proposés par défaut**, en particulier **Git Credential Manager** sur
   l'écran qui demande quel gestionnaire d'identifiants utiliser. C'est lui que Polaris utilise :
   si vous le décochez, Polaris ne pourra pas se connecter à GitHub.
3. Redémarrez Polaris s'il était ouvert pendant l'installation.

**Sous macOS** : Git est fourni par Apple, avec un gestionnaire d'identifiants qui range votre
connexion dans le trousseau. Ouvrez le Terminal et tapez `git --version` : si macOS propose
d'installer les « outils de ligne de commande », acceptez.

**Sous Linux** : installez Git avec le gestionnaire de paquets de votre distribution. ⚠️ **Git
n'y retient pas vos identifiants par défaut** : il faut lui ajouter un gestionnaire
d'identifiants. Sans lui, Polaris ne pourra pas se connecter à GitHub. Deux façons de faire :

- **Git Credential Manager** (recommandé) : installez-le depuis
  [sa page de téléchargement](https://github.com/git-ecosystem/git-credential-manager/releases)
  (paquet `.deb` ou archive), puis tapez dans un terminal :
  ```
  git-credential-manager configure
  git config --global credential.credentialStore secretservice
  ```
  La connexion se fait ensuite dans votre navigateur, comme sous Windows.
- **Le trousseau du système (libsecret)**, sous Fedora par exemple :
  ```
  sudo dnf install git-credential-libsecret
  git config --global credential.helper libsecret
  ```
  À la première connexion, Git demande votre identifiant GitHub puis, **à la place du mot de
  passe, un jeton d'accès personnel** (GitHub n'accepte plus les mots de passe). Créez-le dans
  GitHub, **Settings → Developer settings → Personal access tokens**, avec un accès en lecture
  et écriture au contenu des dépôts. Un jeton « fine-grained » doit en plus viser
  l'organisation des cours, qui peut demander à l'approuver : en cas de refus (erreur 403),
  voyez avec votre référent.

Demandez à votre référent si vous ne savez pas le faire.

### 3. Se connecter à GitHub, une première fois

Il reste à enregistrer votre connexion sur le poste. Le plus sûr est de le faire une fois en
téléchargeant un cours en ligne de commande :

1. Ouvrez un terminal : sous Windows, tapez **PowerShell** dans le menu Démarrer.
2. Tapez `git clone`, une espace, puis collez l'adresse de la page GitHub d'un cours auquel vous
   avez accès, et appuyez sur **Entrée**.
3. **Une fenêtre de connexion à GitHub s'ouvre** : choisissez de vous connecter **avec votre
   navigateur**, connectez-vous avec le compte qui a accès aux cours, et autorisez la demande.
4. Le cours se télécharge. **C'est terminé** : votre connexion est retenue, et Polaris la
   réutilisera pour tout le reste. Vous pouvez ouvrir ce cours dans Polaris par l'onglet **Sur
   mon poste**, ou le supprimer et le reprendre depuis **Cours de l'école**.

> **Vous travaillez avec une clé SSH ?** Elle ne suffit pas à Polaris : il ne passe que par
> `https://` et n'utilise pas les clés SSH. Un cours que vous avez téléchargé en SSH (adresse
> `git@github.com:…`) s'ouvre et se publie quand même, par l'adresse `https://` équivalente,
> sans rien changer à sa configuration — mais il faut que votre poste ait aussi une connexion
> `https://` enregistrée. Si ce n'est pas le cas, tapez une fois dans un terminal
> `git credential-manager github login` et connectez-vous dans la fenêtre qui s'ouvre. Votre clé
> SSH continue de servir à vos autres outils.

> **Pour vérifier que tout est en place** : dans Polaris, **Réglages ⚙ → Compte GitHub**,
> **Choisir…** (ou **Changer…**), tapez le nom de votre compte, puis **Vérifier**. Polaris
> affiche le compte qui répond réellement pour votre poste. Si c'est le bon, vous êtes prêt :
> cliquez sur **Utiliser ce compte**.

---

## 1. Ouvrir un cours

Tout part d'un seul bouton, dans le bandeau du haut : **Ouvrir un cours…**. Quand aucun cours
n'est ouvert, la même chose vous attend directement au milieu de l'écran.

Trois onglets, trois façons d'arriver sur un cours.

### Reprendre un cours

Polaris retient les cours que vous ouvrez, du plus récent au plus ancien, avec leur code et la
date de la dernière ouverture. Un clic suffit pour y revenir.

Si vous avez déplacé ou supprimé le dossier d'un cours, il reste affiché en grisé, avec une
croix pour le retirer de la liste. **Le retirer ne supprime rien sur votre disque** : cela ne
fait que nettoyer la liste. Pour retrouver un cours retiré, cliquez-le dans **Cours de
l'école** : Polaris rouvre la copie déjà présente sur votre poste au lieu de la télécharger
de nouveau.

### Prendre un cours de l'école

L'onglet **Cours de l'école** affiche les cours auxquels votre compte GitHub a accès. Cliquez
sur **Afficher les cours de l'école** la première fois.

- Les boutons **DEV**, **RES** et **TRA** filtrent par filière, et annoncent le nombre de cours
  de chacune.
- Le champ de recherche trouve un cours par son code, son titre ou sa description. Les accents
  n'ont pas d'importance : « methodes » trouve « Méthodes ».
- **Chaque cours porte à droite ce que le clic va faire** : **Télécharger** si vous ne l'avez
  pas encore sur ce poste, **Ouvrir** si vous l'avez déjà. Un seul clic, sur la ligne, et c'est
  fait — Polaris ouvre le cours à la fin.

Un téléchargement prend une dizaine de secondes : un cours transporte ses images. L'avancement
s'affiche **sur la ligne** que vous venez de cliquer.

**Où les cours sont rangés** est écrit au-dessus de la liste, avec un bouton **Changer…**. La
première fois, Polaris vous demande l'emplacement au moment du téléchargement ; ensuite il s'en
souvient, et vous n'avez plus rien à indiquer.

Le **compte utilisé** est affiché au-dessus de la liste. Si celle-ci vous paraît courte, c'est
la première chose à regarder — surtout si vous avez plusieurs comptes GitHub sur ce poste, et
dans ce cas voyez juste en dessous.

#### Si vous avez plusieurs comptes GitHub sur ce poste

Cela arrive : un compte personnel et un compte ENI, par exemple. Polaris présente à GitHub
**celui que votre poste lui donne**, et sans indication ce n'est pas forcément celui qui a accès
aux cours — d'où une liste courte, ou un cours qui « n'existe pas » alors qu'il existe bien.

Vous pouvez désormais choisir. **Réglages ⚙ → Compte GitHub** ouvre le panneau **Mon travail**,
dont la première ligne indique le compte utilisé et propose **Changer…** :

1. Tapez le nom du compte, ou choisissez-le s'il y figure déjà.
2. **Vérifier** demande à GitHub qui répond pour ce compte, et vous affiche le nom réel. C'est la
   seule façon d'en être sûr — si votre poste répond avec un autre compte, vous le voyez ici.
3. **Utiliser ce compte** : Polaris s'en souvient et l'applique à tous les cours que vous
   ouvrirez ensuite.

> **Ce réglage ne touche que Polaris.** Vos autres usages de Git sur ce poste ne changent pas.
> Et « Vérifier » peut faire apparaître la fenêtre de connexion de votre poste, si celui-ci n'a
> encore rien d'enregistré pour ce compte : c'est normal, et Polaris n'enregistre aucun mot de
> passe — seul le **nom** du compte est retenu.

> **La liste est gardée sur votre poste.** Elle réapparaît aussitôt la fois suivante, avec sa
> date. Le bouton **Actualiser** la remet à jour quand vous le voulez.

#### Ce que Polaris utilise pour afficher cette liste

Pour savoir à quels cours vous avez accès, Polaris a besoin de s'identifier auprès de GitHub. Il
utilise pour cela les **identifiants déjà enregistrés sur votre poste** — exactement les mêmes
que ceux qui servent à récupérer un cours et à publier votre travail. Une fois la section 0 faite,
vous n'avez rien de plus à saisir, ni à configurer.

- **Polaris ne conserve aucun mot de passe ni aucun jeton d'accès.** Il les demande à Windows au
  moment de la demande, s'en sert, et les oublie. Ce qui est gardé sur votre poste, c'est
  uniquement la **liste des cours** : leurs noms et leurs dates.
- **Rien n'est envoyé ailleurs qu'à GitHub**, et rien n'est demandé tant que vous n'avez pas
  cliqué. Ouvrir l'onglet ne déclenche rien.
- **Polaris ne lit que la liste des dépôts** auxquels votre compte a accès. Il ne parcourt pas
  leur contenu, et ne voit rien des dépôts auxquels vous n'avez pas accès.

### Ouvrir un dossier de votre poste

Si le cours est déjà chez vous — parce que vous l'avez récupéré avant, ou qu'on vous l'a
copié — l'onglet **Sur mon poste** ouvre son dossier directement.

> **Quelle que soit la façon dont vous arrivez, Polaris ouvre le cours tout seul.** Un cours
> ENI tient dans un seul fichier, `cours.adoc`, et c'est celui-là que vous éditez : vous n'avez
> plus à le désigner. Le nom du cours s'affiche dans le bandeau du haut, et le panneau de
> gauche montre son plan.
>
> Si Polaris vous répond que le dossier **ne contient pas de `cours.adoc`**, c'est presque
> toujours qu'un dossier au-dessus a été désigné : reprenez en choisissant le dossier **du
> cours lui-même**, celui qui porte son code (par exemple `DEV24_0350B-devops`).

### Coller un lien, si le cours n'est pas dans la liste

Sous la liste, dépliez **Un cours qui n'est pas dans la liste ?**. Un champ y attend un lien : il
sert pour un cours tout neuf, qui n'apparaît pas encore, pour un dépôt qui ne suit pas encore la
convention de nommage, ou pour un lien qu'on vous a transmis.

Collez l'adresse de la page GitHub du cours, puis **Télécharger le cours**. Comptez une dizaine
de secondes : un cours transporte ses images. Polaris affiche l'avancement, puis **ouvre le cours
tout seul** à la fin. Si le cours ne contient qu'un seul fichier `.adoc`, il est ouvert aussi :
vous pouvez écrire immédiatement.

L'emplacement est le même que pour la liste, et il est retenu d'un cours à l'autre.

> **N'importe quel lien de la page du cours fait l'affaire.** Si vous copiez la barre d'adresse
> de votre navigateur en regardant un fichier ou une branche — une adresse du genre
> `.../mon-cours/blob/main/cours.adoc` — Polaris la ramène tout seul au cours lui-même. Un lien
> collé au milieu d'une phrase, depuis un message ou un mail, fonctionne aussi.

> **Si le lien ne désigne pas un cours**, Polaris vous le dit avant d'essayer, et vous indique à
> quoi ressemble le bon lien. Le lien d'une organisation, celui d'un fichier brut ou celui du
> site publié ne sont pas des liens de cours.

### Si la récupération échoue

Le message vous dit laquelle des situations vous concerne.

**« Ton poste n'a pas encore d'identifiants GitHub enregistrés. »** Votre poste n'est pas encore
connecté à GitHub, ou Git n'y est pas installé avec son gestionnaire d'identifiants. Reprenez la
section 0, « Avant de commencer » : installer Git, puis une première récupération en ligne de
commande (`git clone`) suffit à enregistrer votre connexion ; Polaris la réutilisera ensuite.

**« Pour ce compte-là, ce cours n'existe pas. »** GitHub répond la même chose qu'un cours soit
absent ou simplement invisible pour le compte utilisé : il ne révèle pas l'existence d'un dépôt
privé. Le message **nomme le compte** qui vient d'être utilisé, et il y a trois causes, de la
plus fréquente à la plus rare :

1. **Ce n'est pas le bon compte.** Si vous avez plusieurs comptes GitHub sur ce poste, vérifiez
   que celui qui a été utilisé est bien celui qui a accès aux cours — et changez-en si besoin,
   par **Réglages ⚙ → Compte GitHub** (voir « Si vous avez plusieurs comptes GitHub sur ce
   poste », plus haut). Le message vous rappelle où le faire.
2. **Votre compte n'a pas encore accès à ce cours.** Demandez à l'ingénierie pédagogique de vous
   ajouter au dépôt, en lui donnant le nom du compte affiché dans le message.
3. **Le lien ne désigne pas ce cours.** Vérifiez-le avec la personne qui vous l'a transmis.

### Les informations du cours

Un cours porte des informations que l'école attend : son code, son titre, sa durée, son public,
son niveau, son cursus. Elles servent à la page de garde de votre support, aux thèmes graphiques
et aux traitements automatiques de l'école.

Elles sont écrites en haut de votre fichier, mais **vous n'avez pas à les y taper**. Dans le
bandeau, le bouton **ⓘ Infos du cours…** — celui qui est bleu, à côté du nom de votre cours —
ouvre un formulaire :

- le **code du cours** est déjà rempli, repris du nom du dépôt ;
- le **niveau** et le **cursus** se choisissent dans une liste — impossible de se tromper de
  valeur ;
- les champs **obligatoires** portent la mention « obligatoire » et un liseré orange tant
  qu'ils sont vides.

Une pastille sur le bouton indique combien il en reste à compléter.

> **Sur un cours tout neuf, tout est vide, et c'est normal.** Les cours sont créés à partir
> d'un modèle qui laisse ces informations à remplir. C'est la première chose à faire en
> recevant un cours.

**Tant qu'une information obligatoire manque, vous ne pouvez pas publier.** Le bouton de
publication est alors remplacé par **Compléter les infos du cours**, qui vous y emmène.
Enregistrer votre travail sur votre poste (`Ctrl+S`) reste toujours possible : c'est seulement
l'envoi vers l'école qui attend.

> **Où sont passées ces lignes dans l'éditeur ?** Elles sont **repliées** : le haut de votre
> fichier contient une trentaine de lignes de réglages et d'explications, qui n'ont pas à vous
> encombrer. Votre cours commence donc à son premier module. Cliquez sur le **▸** de la
> première ligne pour les revoir — rien n'est caché, seulement plié.

> **La slide « Public visé » est repliée elle aussi**, pour la même raison : elle ne contient
> pas de texte, mais un **renvoi** vers le public que vous avez saisi ici. Si vous l'ouvriez
> pour y écrire, votre cours cesserait de suivre ce formulaire. Corrigez le public dans les
> infos du cours : la slide se met à jour toute seule.

---

## 2. Écrire son cours

Un cours ENI, c'est **un seul fichier** `.adoc`. Tout le cours est dedans : modules, slides,
travaux pratiques, démonstrations, notes orateur.

### Vous travaillez aussi dans VS Code ?

Quand vous revenez dans Polaris, il relit le cours et ses fichiers (images, fichiers inclus) :
ce que vous avez changé ailleurs apparaît tout seul, et un seul `Ctrl+Z` annule ce
rechargement. Si vous aviez aussi modifié le cours dans Polaris sans enregistrer, Polaris
réunit les deux versions quand elles ne touchent pas les mêmes lignes. Si elles touchent les
mêmes lignes, un bandeau vous demande laquelle garder ; tant que vous n'avez pas choisi,
**Enregistrer** n'écrit rien, pour ne pas effacer le travail fait dans l'autre logiciel.

### Si le code AsciiDoc vous gêne : l'affichage confortable

Un cours en AsciiDoc contient des signes qui servent à la mise en forme : `===` devant un
titre, `*mot*` pour du gras, `[.tp-slide]` avant un TP. Rien de compliqué, mais quand on
n'y est pas habitué, ça encombre la lecture.

À **droite** de la barre d'outils, sous le titre **Affichage**, deux icônes proposent
deux vues :

| | |
|---|---|
| **¶** | *AsciiDoc* — le cours tel qu'il est écrit, avec les signes de mise en forme |
| **≡** | *Texte* — les signes masqués, le texte mis en forme |

Le **¶** est le même signe que le bouton « Afficher les marques de mise en forme » de Word :
il montre ce qui est habituellement caché. Passez la souris dessus, ou atteignez-les au
clavier, pour voir leur nom.

En choisissant **Texte**, Polaris **masque ces signes et met votre texte en forme directement
dans l'éditeur** : les titres s'affichent en grand, le gras en gras, les puces en puces, et les
lignes techniques deviennent de petites étiquettes qui disent ce qu'elles font — « Slide de
travaux pratiques », « Code bash », « Support formateur — non projeté ». La police devient
celle d'un document, plus celle d'un fichier de code.

Trois choses à savoir :

- **Votre fichier n'est pas modifié.** C'est seulement un affichage. Vous pouvez cocher et
  décocher autant que vous voulez, le cours reste identique.
- **La ligne où se trouve votre curseur remontre son code.** C'est voulu : c'est comme ça
  qu'on corrige un signe précis — et c'est aussi la façon la plus simple de découvrir la
  syntaxe, en se posant sur une ligne pour voir ce qu'il y a dessous.
- **Les blocs de code et les sorties d'écran ne changent pas.** Leur alignement en colonnes
  fait partie de leur sens.

Si un `**` ou un `*` reste affiché alors que la vue **Texte** est active, ce n'est pas un
bug : c'est que le balisage est mal fermé à cet endroit, et le support publié l'affichera
pareil.

Le même choix existe dans **Réglages → Confort de lecture…**, sous le nom « Affichage
confortable » : c'est le même réglage, celui de la barre d'outils étant plus rapide à
atteindre en cours de rédaction. Votre choix est retenu d'une session à l'autre.

### La barre d'outils

Sous le bandeau, les boutons sont rangés par groupes, chacun surmonté de son titre —
comme un ruban Word :

| Groupe | Ce qu'on y trouve |
|---|---|
| **Texte** | gras, italique, code |
| **Titres** | module, slide standard, sous-section |
| **Listes** | à puces, numérotée |
| **Insérer** | bloc de code, texte littéral, colonne, lien, image, tableau, diagramme, animation |
| **Encadrés** | note, astuce, important, avertissement |
| **Copilot** | proposer la suite, découper une slide, rédiger les notes orateur |

**Survolez un bouton** : l'infobulle dit ce qu'il fait *et* la syntaxe exacte qu'il produit.
La barre est donc aussi un aide-mémoire.

### Les templates ENI

Le bouton **Templates ENI**, à droite de la barre, insère des blocs complets déjà au
formalisme de l'école :

| Template | Ce qu'il insère |
|---|---|
| `eni-module` | un module entier |
| `eni-slide` | une slide standard |
| `eni-tp` | un travail pratique, avec énoncé et corrigé |
| `eni-demo` | une démonstration, avec son déroulé |
| `eni-colonnes` | une slide standard en deux colonnes |
| `eni-code` | un bloc de code coloré — voir [Langages](langages/README.md) |
| `eni-literal` | du texte affiché tel quel (sortie de console, arborescence) |
| `eni-mermaid` | un diagramme dessiné à partir de texte — voir [Mermaid](langages/mermaid.md) |
| `eni-img` | une image |
| `eni-notes` | des notes orateur |
| `eni-step` | une liste à révélation progressive |

Après insertion, appuyez sur **Tab** pour passer d'un emplacement à remplir au suivant.

> **Au centre de la barre**, deux groupes nommés **Recherche** et **Palette** : le premier
> ouvre la recherche par périmètre (section 4), le second la palette de commandes. À droite,
> le groupe **Affichage** réunit le choix de vue, le repli de l'aperçu et son ouverture dans une fenêtre à part.

### Des raccourcis qui font gagner du temps

- **`Ctrl+K`** ouvre une barre de recherche unique : tapez trois lettres et vous trouvez une
  syntaxe, un template, ou **une slide de votre cours** pour y aller directement. C'est le
  raccourci le plus utile de Polaris.
- **`Ctrl+Espace`** propose des complétions à l'endroit du curseur : les rôles de slide
  (`[.standard-slide]`, `[.tp-slide]`…), les langages de coloration, les métadonnées du cours.
  Elles apparaissent aussi toutes seules en tapant. **Entrée** accepte.
- **`Ctrl+B`**, **`Ctrl+I`** et **`Ctrl+Alt+C`** mettent la sélection en **gras**, en
  *italique* ou en `code` (`Cmd` à la place de `Ctrl` sur Mac). Refaites le même geste pour
  **retirer** la mise en forme : sélectionnez `mot` dans `*mot*`, ou `*mot*` en entier, puis
  `Ctrl+B`. Les boutons du groupe *Texte* font la même chose.
- **Taper un symbole sur une sélection l'entoure au lieu de la remplacer** : `*`, `_` et
  `` ` `` la mettent en forme comme ci-dessus, `(`, `[` et `{` l'encadrent. Sans sélection, la
  frappe est normale.

> Au milieu d'un mot (`Java` dans `JavaScript`), Polaris écrit `**Java**Script` et non
> `*Java*Script` : AsciiDoc n'applique la forme simple qu'à un mot entier, et l'afficherait
> telle quelle, astérisques compris.

### Ce que Polaris écrit pour vous

- **Le séparateur de slide.** Tapez `== ` ou `=== ` en début de ligne : Polaris insère
  au-dessus la ligne de séparation ENI. Un seul `Ctrl+Z` annule les deux.
- **Le type de la slide.** Le bouton **Titre de slide standard** (groupe *Titres*) ne pose pas
  que le titre : il ajoute aussi le séparateur et la ligne `[.standard-slide]`, sans laquelle
  la slide n'aurait pas de gabarit. Si la ligne du dessus annonce déjà un type — un TP, une
  démo — Polaris le laisse tel quel. Pour les deux autres types, passez par les templates
  `eni-tp` et `eni-demo`, qui apportent en plus l'énoncé ou le déroulé.
- **Votre sélection, à l'intérieur du bloc.** Sélectionnez des lignes de code puis cliquez
  sur **Bloc de code** : elles se retrouvent **dans** le bloc, et le nom du langage (`bash`)
  est sélectionné pour que vous le remplaciez. Même chose pour le bloc littéral, les notes
  orateur et les encadrés (`NOTE: votre texte`). Un bouton qui n'a pas de place pour du
  contenu, comme une image, s'insère **après** la sélection, sans l'effacer.
- **Le numéro d'image.** Le bouton d'ajout d'image copie votre fichier dans
  `assets/images/` et lui donne le numéro suivant, de dix en dix (10, 20, 30…). Les valeurs
  intermédiaires restent libres pour insérer une image plus tard sans tout renuméroter.

### Citer un ouvrage des Éditions ENI

La slide « Ressources complémentaires » du préambule cite souvent un livre du catalogue des
**Éditions ENI**. Polaris fait le travail mécanique à votre place, depuis la fenêtre
**Infos du cours…** — c'est le moment où vous décrivez votre cours, donc celui où la question
se pose.

1. Sur `editions-eni.fr`, ouvrez la page du livre et **copiez son adresse**.
2. Dans le bandeau du haut, cliquez sur **Infos du cours…** et descendez jusqu'à
   **Ouvrage des Éditions ENI**.
3. Collez l'adresse et cliquez sur **Lire la fiche**. La couverture, le titre, les auteurs et
   l'ISBN s'affichent : vérifiez que c'est bien le bon livre.
4. **Insérer l'ouvrage dans la slide** : la couverture est enregistrée dans les images du
   cours, à la numérotation ENI, et la référence est écrite dans votre slide
   « Ressources complémentaires ».

Trois choses à savoir :

- **Peu importe où est votre curseur.** Polaris retrouve la slide
  « Ressources complémentaires » tout seul et écrit à la fin de celle-ci. Si votre cours n'en
  a pas, la fenêtre vous le dit au lieu d'écrire n'importe où : ajoutez la slide dans le
  préambule, puis revenez.
- **Vous choisissez le livre, pas Polaris.** Il n'y a pas de recherche depuis l'application :
  le site ne permet pas aux outils automatiques de l'interroger, et de toute façon choisir
  l'ouvrage qui va avec votre cours est un jugement qui vous appartient.
- **Un cours publié sur GitHub redistribue la couverture.** L'usage des visuels des Éditions
  dans un support relève d'un accord interne : en cas de doute, demandez-le avant de publier.
  La fenêtre vous le rappelle.

### Coller une capture d'écran

Vous venez de faire une capture — **Impr. écran**, ou **Windows + Maj + S** — et elle est dans
votre presse-papiers. Cliquez à l'endroit voulu dans votre cours et collez : la fenêtre d'ajout
d'image s'ouvre directement avec votre capture. Vous n'avez pas à l'enregistrer d'abord.

Elle reçoit le prochain numéro ENI, comme n'importe quelle image, et le fichier est copié dans
`assets/images/`.

> **Le texte alternatif est obligatoire** *(depuis la version 0.21.0)*. Une capture n'a pas de
> nom de fichier dont Polaris pourrait le déduire : le champ est donc vide, et c'est à vous de
> dire ce que montre l'image. C'est ce texte que liront les apprenants qui ne voient pas
> l'écran, et celui qui s'affiche si l'image se perd. Si l'image n'apporte aucune information
> — un motif, une illustration d'ambiance —, cochez **Image décorative** : les lecteurs d'écran
> la passeront sous silence, et le diagnostic du cours ne vous la reprochera pas.

Si vous collez à l'intérieur d'un bloc de code, Polaris refuse et vous le dit : une image n'a
pas sa place dans un bloc de code, elle s'y afficherait en toutes lettres.

### Du code, du pseudo-code, des diagrammes

Chaque langage a sa page dans le dossier **[Langages](langages/README.md)** : comment
l'écrire, ce qui est reconnu, ce que deviendra votre bloc dans les slides et les PDF. Ce guide
n'en garde que l'essentiel.

#### Intégrer du code

Tous les langages s'écrivent de la même façon : `[source,<alias>]` sur la ligne du dessus, puis
le code entre deux lignes `----`. Le template **`eni-code`** (menu **Templates ENI**) pose le
bloc pour vous, et `Ctrl+Espace` après `[source,` propose la liste des alias.

```
[source,python]
----
def moyenne(notes):
    return sum(notes) / len(notes)
----
```

Pour un autre langage, seul l'alias change : `[source,java]`, `[source,sql]`… Le code est
affiché **tel quel**, rien n'y est interprété comme de l'AsciiDoc.

> **Refermez toujours le bloc.** Un `----` oublié fait disparaître tout ce qui suit du support
> publié. Polaris le signale en rouge.

#### Les langages prévus et leur alias

| Langage | Alias à écrire |
|---|---|
| Apache (configuration) | `apache` |
| AsciiDoc | `asciidoc` |
| Bash, shell | `bash` |
| C | `c` |
| C# | `csharp` |
| C++ | `cpp` |
| CoffeeScript | `coffeescript` |
| CSS | `css` |
| Dart | `dart` |
| Diff, patch | `diff` |
| Django (gabarits) | `django` |
| Dockerfile | `dockerfile` |
| Excel (formules) | `excel` |
| Gherkin (Cucumber) | `gherkin` |
| Go | `go` |
| Gradle | `gradle` |
| GraphQL | `graphql` |
| HCL | `hcl` |
| HTML | `html` |
| HTTP (requêtes et réponses) | `http` |
| INI, TOML | `ini` |
| Java | `java` |
| JavaScript | `javascript` |
| JSON | `json` |
| Kotlin | `kotlin` |
| LaTeX | `latex` |
| Lua | `lua` |
| Makefile | `makefile` |
| Markdown | `markdown` |
| MATLAB | `matlab` |
| Nginx (configuration) | `nginx` |
| Objective-C | `objectivec` |
| Perl | `perl` |
| PHP | `php` |
| PowerShell | `powershell` |
| Properties (Java) | `properties` |
| Pseudo-code ENI | `pseudo` → [Pseudo-code ENI](langages/pseudo-code.md) |
| Python | `python` |
| R | `r` |
| Robot Framework | `robot` |
| Ruby | `ruby` |
| Rust | `rust` |
| SCSS | `scss` |
| Session de terminal (invite et sortie) | `shell` |
| SQL | `sql` |
| Swift | `swift` |
| T-SQL (SQL Server) | `tsql` |
| Terraform | `terraform` |
| Texte sans coloration | `plaintext` |
| Twig | `twig` |
| TypeScript | `typescript` |
| Vim script | `vim` |
| XML | `xml` |
| YAML | `yaml` |

**Préférez l'alias du tableau.** Les abréviations courantes (`js`, `py`, `sh`, `yml`,
`c#`…) fonctionnent aussi, dans les slides comme dans les PDF. Quelques-unes ne sont colorées que
dans les slides (`ps1`, `kt`…) : Polaris les souligne **en jaune** et vous donne l'alias qui
marche partout. Un langage absent du tableau est signalé de la même façon ; s'il vous manque,
demandez-le à l'ingénierie pédagogique.

> **Cinq langages ne sont pas encore colorés dans les slides** : `graphql`, `hcl`, `robot`,
> `terraform` et `tsql`. Le bloc est publié correctement, mais en texte d'une seule couleur.

Pour une sortie de console, une arborescence ou un journal, préférez le **texte littéral**
(template `eni-literal`) : le texte entre deux lignes `....`, sans coloration.

Le détail par langage (familles, cas particuliers) est dans la page
[Langages](langages/README.md).

### Dessiner un diagramme

*(depuis la version 0.22.0)*

Un schéma — étapes d'un processus, échanges entre un navigateur et un serveur, branches
Git, répartition en camembert… — peut s'écrire en texte, avec la syntaxe **Mermaid**, au lieu
d'être dessiné dans un autre logiciel puis collé.

Le plus simple est le bouton **Diagramme…** du groupe **Insérer** (aussi dans `Ctrl+K`). La
fenêtre montre à droite un **aperçu** du diagramme tel qu'il sera publié, redessiné à chaque
changement. À gauche, elle vous guide en **étapes numérotées**, à suivre dans l'ordre :

- **0. Faire proposer le diagramme par l'assistant** — facultatif, si un assistant IA est activé
  dans Réglages :
  écrivez ce que vous voulez en une phrase (« le cycle d'une requête HTTP, du navigateur à la
  base de données, en mettant le cache en valeur »), choisissez au besoin le type, puis
  **Proposer un diagramme**. La proposition arrive à part, avec son aperçu, son titre et son
  **texte alternatif** : l'assistant est obligé d'en fournir un, sinon sa proposition est
  refusée. Vous pouvez la **retoucher** en une phrase (« ajoute une étape de validation »),
  l'**utiliser** ou l'**écarter**. L'utiliser **remplace le code de l'étape 1** (et remplit le
  titre s'il est vide) ; le texte alternatif proposé vous attend à l'étape 3, où il se reprend par
  son propre bouton, **Reprendre ce texte** — c'est à vous de vérifier qu'il dit juste.
- **1. Le code du diagramme** : le **type** (organigramme, séquence, classes, états,
  entité-association, Gantt, carte mentale, camembert, frise, branches Git) et le **code**,
  prérempli d'un exemple du type choisi. Une ligne dit d'où vient le code — exemple à compléter,
  proposition de l'assistant à vérifier, ou votre code ;
- **2. Les couleurs** : **Thème ENI** (par défaut), **Couleur du cursus** (celle du `:cursus:` du
  cours, indisponible pour `transversal`) ou **Niveaux de gris** (pour un support imprimé en
  noir et blanc). Il n'y a pas de nuancier libre : ces trois palettes ont un contraste vérifié,
  des couleurs choisies une à une ne l'auraient pas ;
- **3. Le texte alternatif**, obligatoire : le bouton reste inactif tant qu'il est vide ;
- **4. Le titre**, facultatif, **et le nom** du diagramme, proposé à partir du titre et
  différent de ceux déjà pris dans le cours.

**Pour modifier un diagramme**, placez le curseur dedans (titre, ligne `[mermaid, …]` ou
code) et cliquez sur **Diagramme…** : la même fenêtre s'ouvre, remplie, pour changer le titre,
les couleurs, le texte alternatif, le titre ou le nom (étapes 1 à 3). Le code du diagramme, lui,
se modifie dans l'éditeur. L'assistant n'est proposé qu'à la création.

**Mettre un élément en valeur.** Demandez-le à l'assistant (« en mettant le cache en
valeur ») : l'élément est dessiné sur fond ambre, avec une bordure plus épaisse — il se
distingue aussi par sa forme, pas seulement par sa couleur. À la main, ajoutez
`:::miseEnValeur` à l'élément d'un organigramme et la ligne
`classDef miseEnValeur fill:#fde68a,stroke:#b45309,stroke-width:3px,color:#111827`.

Si vous préférez écrire au clavier, le template **Diagramme Mermaid** (menu **Templates ENI**,
ou tapez `eni-mermaid`) pose la même forme :

```
.Chaîne de valeur des Jardins de Garance
[mermaid, target=chaine-de-valeur, alt="Chaîne de valeur en trois étapes : production, préparation des paniers, vente."]
----
flowchart LR
  P[Production] --> C[Préparation des paniers] --> V[Vente]
----
```

| Élément | Rôle |
|---|---|
| `.Chaîne de valeur…` | le titre, affiché sous le diagramme — facultatif |
| `mermaid` | demande le **dessin** du diagramme |
| `target=…` | un **nom propre à ce diagramme** dans le cours : lettres, chiffres et tirets |
| `alt="…"` | le **texte alternatif**, obligatoire — voir ci-dessous |
| entre les `----` | le diagramme, dans la syntaxe Mermaid |

L'aperçu dessine le diagramme comme il apparaîtra dans les slides et les PDF, aux couleurs de
l'école ou de la palette choisie dans la fenêtre : n'écrivez ni thème ni couleurs dans le
diagramme. Polaris souligne en **jaune** des couleurs posées à la main (il ne peut plus en
garantir le contraste), et en **rouge** un réglage `htmlLabels: true`, qui ferait échouer la
publication. La syntaxe de chaque type de
diagramme (organigramme, séquence, classes, Gantt…) est décrite dans la
[documentation officielle de Mermaid](https://mermaid.js.org/intro/syntax-reference.html)
(en anglais) : copiez-y la partie entre les `----`, Polaris s'occupe du reste.

> **Deux obligations, sans quoi le cours n'est pas publié du tout** — ni les slides, ni les
> PDF : la dernière version reste en ligne.
> - **`alt="…"`, un texte alternatif non vide.**
> - **`target=…`, un nom différent pour chaque diagramme** du cours.
>
> Polaris souligne en **rouge** un diagramme auquel il manque l'un ou l'autre. Un diagramme mal
> écrit, lui, est remplacé dans l'aperçu par un **encadré rouge** qui cite l'erreur.

#### Le texte alternatif : ce que le diagramme apprend

Un apprenant qui ne voit pas l'écran entend le texte alternatif à la place du diagramme : c'est
**le seul accès qu'il a à son contenu** dans les slides. Il doit donc dire ce que le schéma
*apprend*, pas ce qu'il *est*.

| À éviter | À écrire |
|---|---|
| `alt="Diagramme"` | `alt="Le navigateur envoie la requête au serveur, qui interroge la base puis renvoie la page."` |
| `alt="Schéma de l'architecture"` | `alt="Trois couches : présentation, métier, données ; chacune n'appelle que la suivante."` |

- **Une ou deux phrases suffisent.** Le titre (`.Titre…`) n'est pas repris : ne comptez pas
  sur lui pour décrire le schéma.
- **Les PDF n'ont pas de texte alternatif**, pour aucune image. Si le diagramme porte beaucoup
  d'information (un processus en dix étapes, un modèle de données), **décrivez-le aussi dans un
  paragraphe ou une liste juste à côté** : c'est la seule description qui atteint les PDF.
- **Pas de case « image décorative »** pour un diagramme : un schéma de cours porte toujours
  une information.

> **Mettez en forme un libellé entier, ou pas du tout.** Un seul mot en gras dans une étiquette
> (`` "`**Gras** et normal`" ``) superposerait les mots dans les PDF : la publication le refuse.

Pour **montrer le code** d'un diagramme — dans un TP où les apprenants doivent le saisir —,
écrivez `[source,mermaid]` : le code est alors affiché tel quel, sans être dessiné.

Les types de diagrammes disponibles, ceux qui passent mal sur papier, et quelques conseils
d'écriture sont dans la page [Mermaid](langages/mermaid.md).

### Animer une explication : le Studio d'animation

*(depuis la version 0.23.0)*

Certains mécanismes se comprennent mieux en mouvement : un paquet qui traverse les couches
réseau, une fenêtre glissante qui avance sur un flux, un composant qui s'insère sur une carte
mère. Le bouton **Animation…** (groupe **Insérer** du ruban, ou `Ctrl+K`) ouvre le **Studio
d'animation**, dans une fenêtre à part.

1. **Nouvelle animation** : donnez-lui un nom — minuscules, chiffres et tirets, il devient le
   nom de ses fichiers — et choisissez sa nature : **2D**, un schéma animé volontairement sobre,
   ou **3D**, des objets réalistes que l'on peut faire tourner à la souris.
2. **Décrivez ce que vous voulez montrer** dans « Ta demande », puis **Proposer une
   animation**. L'assistant IA l'écrit (Copilot, ou celui choisi dans **Réglages → Assistant
   IA…**), le moteur la vérifie, et elle se joue dans le Studio, étape par étape. Une animation
   3D détaillée peut demander plusieurs minutes.
3. **Retouchez-la** en une phrase (« ralentis l'étape 2, ajoute une flèche de retour »). Cliquez
   sur **Faire vérifier le rendu** pour que l'assistant regarde le résultat et corrige ce qui ne va pas.
4. **Garder la proposition**, puis **Insérer dans le cours** : les fichiers sont écrits dans
   `assets/animations/`, et une ligne `anim::nom[]` est posée au curseur.

Pour modifier une animation existante, placez le curseur sur sa ligne `anim::` et cliquez de
nouveau sur **Animation…**.

**Partir d'une animation existante** *(depuis la version 0.26.0)* — pour comparer deux
situations qui ne diffèrent que sur un point (réplication synchrone, puis asynchrone) : ouvrez
l'animation d'origine, puis **Créer une variante…**. Le Studio en fait une nouvelle animation,
au nom proposé (`…-variante`, modifiable), que vous retouchez à la main ou par l'assistant
(« garde tout, mais le client reçoit l'acquittement avant la copie »). Choisissez ensuite où la
poser :

- **À la suite** : sous l'animation d'origine, sur la même slide. Deux animations empilées
  dépassent souvent la hauteur d'une slide : vérifiez l'aperçu.
- **En colonnes** : côte à côte avec l'animation d'origine, la slide passant en deux colonnes.
  Chaque animation est deux fois plus petite ; pendant le cours, la flèche ↓ joue toutes les
  étapes de l'originale, puis celles de la variante. Réservé à une slide standard qui n'est pas
  déjà en colonnes, et à une animation posée directement dans la slide (hors d'un bloc).
- **Sur une copie de la slide** : la slide entière est recopiée juste après l'originale, avec
  la variante à la place de l'animation d'origine ; le curseur se place sur son titre, pour le
  renommer. Réservé aux slides standards — une démo ou un TP recopié dupliquerait son déroulé
  ou sa solution dans les PDF.

Si l'animation figure plusieurs fois dans le cours, placez d'abord le curseur de Polaris sur la
ligne voulue. Les deux animations restent indépendantes : modifier l'une ne change pas l'autre.
`Ctrl+Z` dans Polaris retire la ligne ou la slide insérée, mais pas les fichiers de la variante.

Dans les slides, chaque étape est un **fragment** : vous avancez à votre rythme, comme dans une
liste progressive. Dans les PDF, chaque étape devient une **image fixe** de son état final. Le
texte alternatif de l'animation est écrit avec elle, dans sa chronologie.

> **Sans assistant IA prêt, le Studio s'ouvre mais ne génère rien** : activez Copilot dans
> **Réglages → Autocomplétion Copilot…**, ou configurez un autre fournisseur dans **Réglages →
> Assistant IA…**, depuis la fenêtre principale. Le Studio affiche le nom de l'assistant qui
> répond.

### Se repérer dans un long cours

- **Le plan du cours**, dans le panneau de gauche, liste vos modules et vos slides. Cliquez
  sur une entrée : le curseur y va, et l'aperçu suit. Dans l'autre sens, le plan suit votre
  curseur : la section où vous écrivez est surlignée, avec un trait à gauche.
- **« Ici », en tête du plan**, rappelle toujours où vous êtes (« Module 3 › Pipeline CI »),
  même si vous avez fait défiler le plan ailleurs. Cliquez dessus pour y revenir : le plan se
  replace, votre curseur ne bouge pas. Si la section est dans un module ou un TP que vous avez
  replié, c'est la ligne du module ou du TP qui porte le trait.
- **Replier une section** : les petits `▾` dans la marge de gauche de l'éditeur. Replier un
  titre de module masque tout le module.

---

## 3. Voir ce que verront les apprenants

> **Vous pouvez replier l'aperçu.** À droite de la barre d'outils, sous le titre
> **Affichage**, la troisième icône montre une fenêtre coupée en deux. Cliquez : l'aperçu
> disparaît et toute la largeur revient à l'écriture — pratique pour un long bloc de code ou
> un tableau. Recliquez pour le revoir. Votre choix est retenu d'une session à l'autre, et le
> cours n'est pas modifié.

### Régler la place de l'aperçu

- **Élargir ou rétrécir l'aperçu** : faites glisser le trait vertical qui sépare la zone
  d'écriture de l'aperçu. Un **double-clic** sur ce trait revient au partage à parts égales.
  Au clavier : placez-vous sur le trait avec `Tab`, puis les **flèches gauche et droite**
  (`Maj` pour aller plus vite) ; `Entrée` revient aux parts égales. La largeur choisie est
  retenue d'une session à l'autre.
- **Ouvrir l'aperçu dans sa propre fenêtre** : sous **Affichage**, la quatrième icône (une
  flèche qui sort d'un cadre). L'aperçu part dans une fenêtre à part, que vous pouvez agrandir
  ou poser sur un second écran ; la zone d'écriture récupère toute la largeur. Cette fenêtre
  suit votre curseur, le clic y ramène à la ligne et le plan du cours la fait défiler, comme
  l'aperçu habituel. Pour le ramener, recliquez sur la même icône ou fermez simplement la
  fenêtre de l'aperçu. Elle se ferme d'elle-même avec Polaris.

La colonne de droite affiche votre cours **mis en page comme le support publié**, avec la
charte de votre cursus. Elle se met à jour pendant que vous écrivez, et **suit votre
curseur** : vous voyez toujours la slide sur laquelle vous travaillez.

Ce que l'aperçu vous montre en plus du texte :

- **les slides telles qu'elles seront projetées** : un écran au format 16/9, celui des
  tableaux interactifs de l'école, de **hauteur fixe**. Le texte y revient à la ligne au même
  endroit qu'à la projection, et ce qui ne tient pas sur la slide est **coupé**, comme devant
  les apprenants — la slide est alors encadrée de rouge, avec la mention « Déborde de la slide :
  la fin est coupée ». Plus la fenêtre est grande, plus les slides sont grandes, sans que leur
  contenu ne change de place ;
- **les notes orateur** sorties de la carte, puisqu'elles ne seront pas projetées ;
- **le contenu de support** (énoncés et corrigés de TP, déroulés de démo) regroupé en annexe,
  sur fond papier : ce qui ne partira **pas** au diaporama se distingue d'un coup d'œil.

### Cliquez dans l'aperçu pour aller corriger

*(depuis la version 0.15.0)*

C'est le geste de la **relecture**. Vous lisez votre cours mis en page, vous repérez une faute
de frappe, une phrase à reprendre — **cliquez dessus** : le curseur va se placer à cet endroit
précis dans la zone d'écriture, prêt pour la correction.

Passez la souris sur l'aperçu : un liseré bleu clair entoure **exactement ce que le clic va
atteindre** — un paragraphe, une liste, un bloc de code, une image, un encadré de notes. Ce
que vous voyez encadré est ce que vous obtiendrez.

Deux précisions :

- **L'aperçu ne bouge pas** quand vous cliquez : vous gardez sous les yeux ce que vous venez
  de repérer.
- **Sélectionner du texte reste possible** — un cliqué-glissé pour copier une phrase ne vous
  envoie nulle part.

> **L'aperçu s'affiche sans les couleurs ENI ?** C'est que le poste n'a pas de réseau : la
> charte graphique est chargée en ligne. Vous pouvez continuer à écrire, le cours n'est pas
> affecté.

---

## 4. Ce que Polaris vérifie pour vous

Le formalisme ENI est plein de pièges silencieux : rien n'échoue, mais le support publié est
faux. Polaris les cherche pendant que vous écrivez et les compte **en bas à droite**.

| Compteur | Ce que ça veut dire |
|---|---|
| **rouge** — « 2 non publiés » | du contenu **va disparaître** du support publié, ou la structure est cassée |
| **jaune** — « 12 mal rendus » | tout est là, mais le rendu sera fautif |
| **bleu** — « 3 slides trop chargées » | la slide déborde de la zone projetée |

**Cliquez sur un compteur** : le curseur va au premier problème. Dans l'éditeur, le passage
concerné est souligné, avec un marqueur dans la marge ; survolez-le pour lire ce qui est en
cause. **F8** ouvre la liste et permet de passer d'un signalement au suivant.

> **Certains signalements se corrigent d'un clic.** Quand Polaris sait quoi faire sans risque
> de se tromper, l'infobulle propose des **boutons de correction** sous le message. Par
> exemple, sur une slide à laquelle il manque son type, on vous propose les trois : slide de
> contenu classique, de démonstration, de travaux pratiques. Vous cliquez sur celui qui
> convient, la ligne est écrite au bon endroit et le signalement disparaît. Un `Ctrl+Z` annule
> la correction comme n'importe quelle frappe.

> **Le cas le plus fréquent** : un bloc de code jamais refermé. Il fait disparaître tout ce
> qui suit — parfois des modules entiers. Polaris le signale en tête du plan du cours, parce
> que sinon on croit à un bug de l'outil.

> **Sur un cours tout neuf, le compteur rouge annonce les informations du cours** qui restent
> à remplir. Ce n'est pas que votre cours est cassé : c'est ce par quoi commencer. Voir
> [Les informations du cours](#les-informations-du-cours).

Les mots absents du dictionnaire sont soulignés **en bleu pointillé**, jamais en rouge.
Survolez-les pour voir les corrections proposées, ou pour ajouter le mot à votre dictionnaire.

### Prendre du recul : le diagnostic du cours

Les compteurs regardent le détail, ligne par ligne. Le bouton **Diagnostic**, en bas à droite,
regarde **le cours entier** : combien de modules, combien de slides, combien de TP et de
démonstrations, quelles slides n'ont pas de notes orateur, quelles images n'ont pas de texte
alternatif, et où se trouvent les longues séries de slides sans activité.

**Il n'y a pas de note, pas de score sur 100**, et c'est délibéré : un chiffre unique donnerait
l'illusion d'une mesure là où il n'y a qu'une somme de conventions, et il ne se discuterait
pas. Chaque ligne du panneau est une **observation**, suivie de **la règle qui l'a produite** :
vous pouvez juger qu'une règle ne s'applique pas à votre cours. Cliquez sur une observation
pour aller voir de quoi elle parle ; recliquez pour passer à la suivante.

Les boutons **Diagnostic** et **MCO** sont réunis en bas, avec les compteurs, dans la zone
« qualité du cours ». Ils **s'allument quand leur panneau est ouvert** — un second clic le
referme. Les images du cours, elles, s'ouvrent depuis le bandeau, par **Images du cours…**, à
côté d'**Infos du cours…** : elles décrivent le contenu du cours, pas sa qualité.

### Le rythme du cours, d'un coup d'œil

*(depuis la version 0.15.0)*

Tout en bas du diagnostic, une frise montre **un module par ligne, une slide par point**, dans
l'ordre de votre cours :

- un **petit rond gris** pour une slide ordinaire,
- un **rond violet** pour une démonstration,
- un **carré vert** pour un TP.

En une seconde, vous voyez comment votre cours respire : un module qui enchaîne trente slides
sans jamais rien faire faire, un autre qui alterne. **Rien n'y est signalé** — l'espacement des
activités est un choix pédagogique, pas une faute. C'est une vue, pas un contrôle.

Le nom de chaque module est cliquable : il vous y emmène.

---

## 5. Publier son travail

Un cours se modifie sur **votre version de travail**, pas directement sur la version commune :
votre travail part ensuite en relecture. Polaris s'occupe de tout ça.

### Enregistrer, ce n'est pas publier

**💾 Enregistrer** (ou `Ctrl+S`) écrit le fichier sur votre poste. C'est tout. Publier, c'est
l'étape suivante, et elle est volontaire.

Le bouton **change de couleur selon ce qu'il propose**, et c'est une escalade :

| | |
|---|---|
| **vert** | Enregistrer — c'est sur votre poste, c'est sans risque |
| **ambre** | Compléter les infos du cours — il manque quelque chose |
| **orange** | Publier mon travail — cette fois, le travail quitte votre poste |

> **Si vous fermez Polaris sans avoir enregistré**, une fenêtre vous prévient et nomme le
> fichier concerné. Vous choisissez : **Enregistrer et fermer**, **Annuler**, ou **Fermer sans
> enregistrer**. Et si l'enregistrement échoue — disque plein, fichier en lecture seule —
> Polaris **ne ferme pas** : votre travail reste là, et le message dit pourquoi.

### Si Polaris s'arrête sans prévenir

La fenêtre ci-dessus vous protège d'un clic sur la croix. Elle ne peut rien contre une coupure
de courant, un plantage, ou un redémarrage imposé par Windows — et une session de formation
dure la semaine, l'app restant ouverte tout du long.

**Toutes les trois secondes, Polaris range donc une copie de votre travail en cours sur votre
poste.** À la réouverture du cours, s'il retrouve du travail plus récent que le fichier, un
bandeau ambre s'affiche au-dessus de l'éditeur :

> Du travail non enregistré a été retrouvé sur ce poste (il y a 12 minutes). Polaris s'est
> peut-être arrêté sans prévenir.

Deux boutons : **Récupérer ce travail**, qui remet le texte retrouvé dans l'éditeur, et
**Ignorer**, qui ferme simplement le bandeau.

Trois choses à savoir :

- **Polaris ne remet jamais rien tout seul.** Il propose, vous décidez. Votre fichier n'est
  écrit que quand vous enregistrez, comme avant.
- **Après récupération, le travail n'est pas enregistré** : le document redevient « modifié »,
  à vous de faire `Ctrl+S` une fois que vous avez vérifié que c'est bien ce que vous vouliez.
- **La copie ne quitte pas votre poste.** Elle n'est ni envoyée, ni publiée, ni partagée, et
  elle est effacée dès que vous enregistrez.

### Publier

> **Avant tout : les infos du cours doivent être complètes.** Si le bouton du bandeau affiche
> **Compléter les infos du cours**, c'est qu'il manque une information obligatoire — cliquez
> dessus, remplissez, revenez. Vous ne perdez rien en attendant : votre travail est enregistré
> sur votre poste, seule la publication patiente.

1. En bas à gauche, cliquez sur **🗂 Mon travail**. Le panneau s'ouvre et liste ce que vous
   avez changé — cliquez sur un fichier pour voir précisément quoi.
2. La première fois, Polaris vous demande **comment vous vous appelez**. C'est ce nom qui
   signera vos enregistrements ; il n'est demandé qu'une fois, pour tous vos cours.
3. Écrivez une phrase qui dit ce que vous avez changé — elle est destinée à la personne qui
   relira.

   > **Si Copilot est activé**, un bouton **Proposer un message** apparaît au-dessus du
   > champ. Copilot lit ce que vous avez modifié et propose une phrase. Elle s'affiche **à
   > côté** du champ, pas dedans : rien n'est retenu tant que vous n'avez pas cliqué sur
   > **Utiliser ce message**, et vous pouvez ensuite la corriger. Ce que Copilot reçoit dans
   > ce cas est décrit à la section 7.
4. Cliquez sur **Publier mon travail**.

Polaris crée votre version de travail si nécessaire, enregistre, puis envoie. Il vous dit
ensuite ce qui s'est passé.

### « Enregistré sur ce poste, mais pas envoyé »

Si le réseau tombe, **votre travail n'est pas perdu** : il est enregistré localement, et
Polaris le dit clairement. Le bouton **↑ Envoyer** apparaît en bas pour réessayer plus tard.

Si l'envoi est refusé, le message **nomme le compte GitHub** avec lequel Polaris s'est présenté.
C'est utile quand vous avez plusieurs comptes sur ce poste : si ce n'est pas le bon, changez-en
par **Réglages ⚙ → Compte GitHub** (section 1), puis réessayez avec **↑ Envoyer**.

### Les retours sur votre cours : le panneau MCO

*(depuis la version 0.21.0, signalements et tâches depuis la version 0.23.0)*

Le bouton **MCO**, dans la barre du bas, ouvre en bas de l'écran les retours sur votre cours.
Le plan, l'éditeur et l'aperçu restent visibles.

- **Le contrôle qualité mensuel**, découpé en actions et rangé par priorité.
- **Les signalements et les tâches**, écrits par les formateurs et l'équipe avec les
  formulaires de GitHub, rangés par urgence. Un signalement donne une action ; une tâche, une
  action par case à cocher.
- **Les autres retours** (les propositions d'amélioration, par exemple), affichés tels quels :
  ce sont des décisions à prendre, pas des corrections.

Pour chaque action, **Aller au passage** vous emmène à la ligne citée, et **Proposer une
correction** demande à Copilot une correction de la slide, que vous relisez avant de
l'insérer. Vous indiquez ensuite **Traitée** ou **Non retenue**, avec votre raison : c'est
retenu sur votre poste, rien ne part sur GitHub depuis ce panneau.

Ce qui se passe ensuite :

- **À votre prochaine publication**, les actions traitées sont cochées dans le contrôle qualité
  et dans les tâches, une fois votre travail envoyé.
- **En demandant la relecture**, vous pouvez clore le contrôle, ainsi que les signalements et
  les tâches dont chaque action a une décision. Un compte rendu de ce que vous avez corrigé, et
  de ce que vous n'avez pas retenu, est publié sur chacun. Ils sont clos quand la relecture est
  acceptée.

### Et ensuite ? La relecture

*(changé en version 0.21.0)*

Publier et demander la relecture sont **deux gestes différents**, et ils n'ont pas lieu au même
moment.

- **Publier**, vous le faites souvent : chaque publication met votre travail à l'abri sur
  GitHub, dans **votre version de travail**. La version commune du cours, celle que tout le
  monde utilise, ne change pas.
- **Demander la relecture**, vous le faites **une seule fois**, quand vous avez fini la
  rédaction ou la correction : vous proposez que votre version de travail rejoigne la version
  commune. Une personne de l'ingénierie pédagogique la lit, peut vous poser des questions ou
  vous demander des ajustements, puis l'accepte.

Le bouton **Demander la relecture…**, une pastille à contour bleu clair, est dans le bandeau,
entre **Enregistrer** et les réglages. Son contour reste **en pointillé tant que rien n'est
publié** — survolez-le, il vous dit pourquoi. Une fois la demande faite, il affiche
**« Relecture demandée · n° 12 »** : un clic rappelle son adresse, et permet de refaire une
demande si la précédente a été acceptée ou fermée entre-temps.

Il ouvre une fenêtre qui explique tout cela, puis vous montre **ce qui va partir** : un titre,
déjà rempli du nom de votre cours, et un espace pour dire en une phrase ce que vous avez fait.
Pour envoyer, cochez **« J'ai fini la rédaction ou la correction et je demande la relecture de
ce contenu »**. Si des modifications ne sont pas encore publiées, la fenêtre vous prévient : le
relecteur ne les verrait pas. Polaris vous rend ensuite le **numéro** de votre demande et son
adresse.

Trois choses à savoir :

- **En validant, la demande part vraiment**, et elle devient visible par l'organisation. Il n'y
  a pas d'annulation depuis Polaris. La fenêtre vous le dit avant que vous n'écriviez quoi que
  ce soit.
- **Vos publications suivantes s'ajoutent toutes seules** à la demande en cours. Vous n'avez
  pas à en refaire une — et si vous cliquez quand même, Polaris vous répond que la demande
  existe déjà, sans en créer une seconde.
- **Vous ne choisissez pas le relecteur.** L'ingénierie pédagogique suit les demandes.

Si vous savez déjà ce qu'est une demande sur GitHub, l'**adresse de la page de demande** est
dans la fenêtre, sous **Pour les habitués de GitHub**, avec un bouton **Copier**.
*(Si la copie échoue sur votre poste, Polaris vous le dit : cliquez alors sur l'adresse
elle-même, elle se sélectionne en entier, puis `Ctrl+C`.)*

Et si GitHub refuse — cela peut arriver si le compte enregistré sur votre poste n'a pas les
droits nécessaires — Polaris affiche **quel compte** a été utilisé et **à qui** vous adresser.
Ce n'est pas une perte : votre travail est publié de toute façon.

### Quand une version plus récente vous attend

*(nouveau en version 0.17.0)*

Vous n'avez **rien à surveiller et aucun bouton à chercher**. Quand vous ouvrez un cours, puis
régulièrement tant qu'il reste ouvert, Polaris va voir si une version plus récente a été
déposée. S'il en trouve une, un bandeau apparaît **au-dessus de votre texte** :

> Une version plus récente de ce cours a été déposée par Julien Trillard, il y a 2 heures.
> Mets-toi à jour avant de commencer à écrire : la mise à jour ne t'enlèvera rien maintenant,
> mais dès que tu auras modifié le cours, Polaris ne pourra plus le faire pour toi.

Vous savez donc **qui** a déposé quelque chose et **quand** — le plus souvent, c'est vous-même
depuis un autre poste.

**Faites-le tout de suite si vous le pouvez.** Ce n'est pas une formule : tant que vous n'avez
pas touché au cours, la mise à jour est gratuite et ne vous enlève rien. Dès que vous modifiez
une ligne, Polaris ne peut plus la faire à votre place — il refuserait d'écraser votre travail.

**« Plus tard »** ferme le bandeau. Un bouton **Mise à jour du cours** apparaît alors en bas à
droite pour y revenir quand vous voulez, et le bandeau se represente tout seul si une nouvelle
version arrive entre-temps.

#### Si Polaris ne peut pas le faire à votre place

Le bandeau le dit, et il n'affiche alors **aucun bouton** — il ne vous propose jamais une action
qui échouerait :

- **Vous avez des modifications en cours.** Les récupérer les écraserait. Mettez votre travail à
  l'abri — copiez votre texte de côté — puis revenez. ⚠️ **Publier ne débloque rien** : votre
  travail partirait en local, l'envoi serait refusé, et il faudrait ensuite réunir les deux
  versions à la main.
- **Les deux versions ont avancé chacune de leur côté.** Publiez votre travail pour le mettre à
  l'abri, puis signalez-le à l'ingénierie pédagogique : ce genre d'arbitrage se fait à deux, pas
  tout seul dans un éditeur.

> **Une fenêtre de connexion peut s'ouvrir.** Cette vérification interroge GitHub, donc le
> gestionnaire d'identifiants de votre poste. S'il ne trouve rien d'enregistré, il peut afficher
> une fenêtre de connexion — même si vous n'avez rien demandé. Répondez-y, ou fermez-la :
> Polaris **cesse alors de vérifier** jusqu'au prochain démarrage, il ne vous la reproposera pas
> toutes les cinq minutes. L'infobulle du bouton **Mise à jour du cours** indique l'heure de la
> dernière vérification et vous dit si elle est en pause.

---

## 6. Régler son confort de lecture

**Réglages → Confort de lecture…** Ces réglages ne changent que **votre affichage** : le cours
et ce que verront les apprenants ne bougent pas.

- **Taille du texte**, **interligne**, **espacement des lettres**, **espacement des mots** :
  quatre réglettes pour le texte que vous écrivez. Les seuils recommandés par le référentiel
  d'accessibilité sont indiqués sous chacune, et le bouton **Confort maximal** les applique
  d'un clic.
- **Taille de l'interface** : le bandeau, le plan du cours, la barre du bas et les fenêtres
  suivent. Grossir son texte sans pouvoir lire le nom de son fichier n'avait pas de sens.
- **Affichage confortable** : le même réglage que le bouton **Vue** de la barre d'outils.
  Décrit en détail au chapitre 2.
- **Correcteur orthographique** : à décocher si vous préférez écrire sans.
- **Mots que tu as ajoutés** (c'est le libellé exact à l'écran) : replié par défaut, avec le
  nombre. Dépliez-le pour retirer un mot que vous auriez admis par erreur.

Tout est réglé sur votre poste et retenu d'une session à l'autre. Rien ne part sur le réseau :
les dictionnaires sont embarqués dans Polaris.

---

## 7. Se faire aider par l'IA

L'IA de Polaris est **Copilot** par défaut : tous les formateurs y ont accès, au moins en
version gratuite. Vous pouvez la remplacer par **Claude, Mistral ou OpenAI** avec votre propre
clé (voir « Utiliser une autre IA que Copilot », plus bas) : tout ce qui suit fonctionne alors
de la même façon, avec l'IA choisie.

Elle sait faire **trois choses** pour vous, toutes dans le groupe **Copilot** de la barre
d'outils. Il travaille à partir de votre cours : ses propositions lui ressemblent — séparateur,
rôle de slide, titre, liste à puces.

| Bouton | Ce qu'il fait |
|---|---|
| **✨ Proposer la suite** | écrit la slide suivante, à partir de ce qui précède |
| **▭ Découper cette slide** | répartit en deux la slide où est votre curseur |
| **💬 Rédiger les notes orateur** | écrit le bloc de notes de cette slide |

**Aucun des trois n'écrit dans votre cours sans votre accord.** La proposition s'affiche
d'abord, vous la lisez, vous décidez. Une fois insérée, un seul `Ctrl+Z` l'annule.

### L'activer, une fois

1. **Réglages → Autocomplétion Copilot…**
2. **Activer Copilot.** La première fois, comptez une centaine de mégaoctets à télécharger —
   **une seule fois**. Mieux vaut ne pas le faire pendant une séance, le réseau d'une salle
   étant partagé.
3. **Se connecter à GitHub.** Polaris affiche un code à recopier et ouvre la page GitHub dans
   votre navigateur. Recopiez le code, autorisez l'accès : l'écran de Polaris bascule tout
   seul sur « Connecté ».

Aux lancements suivants, Copilot se remet en route sans rien demander. Vous pouvez le
désactiver depuis le même écran.

> Polaris ne conserve **aucun mot de passe**. Votre jeton d'accès est rangé par Windows, au
> même endroit que celui qui vous authentifie déjà auprès de GitHub.

### Proposer la suite du cours

Placez le curseur là où vous en êtes, puis cliquez sur le bouton **✨** de la barre d'outils
(ou `Ctrl+K` puis « proposer »).

Un panneau s'ouvre en bas de la fenêtre. Comptez une à deux secondes avec Copilot, quelques
secondes avec une autre IA (la réponse s'écrit alors sous vos yeux), puis la proposition
s'affiche **telle qu'elle entrera dans votre fichier**, avec une ligne qui vous dit si elle
respecte le formalisme ENI.

- **Insérer** l'ajoute à votre cours. Un seul `Ctrl+Z` l'annule.
- **Suivante** fait défiler les autres propositions, quand il y en a plusieurs.
- **Autre proposition** en redemande.
- **Ignorer** ferme sans rien changer.

> **Rien à proposer ?** Ça arrive, et Polaris vous dit **à partir de quelle ligne** il a posé
> la question : Copilot continue ce qui précède, il ne devine pas à partir d'une ligne vide.
> Si votre curseur est dans un bloc de code, il vous le dit aussi — il n'y a rien à continuer
> là. Placez-le dans le texte de la slide, puis redemandez.

### Découper une slide trop chargée

Quand Polaris signale une slide **trop chargée** (le compteur bleu, en bas à droite), il vous
disait jusqu'ici le problème sans proposer de solution. Placez le curseur **dans la slide**
concernée, puis cliquez sur **▭ Découper cette slide**.

Copilot répartit le contenu en deux slides — mêmes puces, même rôle de slide, séparateurs et
titres compris. Comptez sept à huit secondes : la réponse s'écrit sous vos yeux pendant
qu'elle arrive.

La proposition **remplace la slide entière**, préambule compris. Le panneau vous le dit avant
que vous n'insériez quoi que ce soit.

⚠️ **Vérifiez la répartition.** Copilot ne doit rien inventer ni rien supprimer, seulement
répartir — mais c'est à vous de le constater. Et Polaris ne sait pas encore vous dire si les
deux nouvelles slides tiennent, elles, dans la zone projetée : le compteur se recalcule après
l'insertion.

### Faire rédiger les notes orateur

Placez le curseur dans une slide, cliquez sur **💬 Rédiger les notes orateur**. Copilot écrit
ce que vous direz à l'oral — pas ce qui est déjà écrit sur la slide — dans un bloc `[.notes]`
ajouté **à la fin** de la slide. Rien n'est remplacé.

### Ce qui est envoyé, et ce qui ne l'est pas

Copilot travaille chez GitHub, pas sur votre poste : pour vous répondre, il faut lui envoyer
du texte. Ce qui part **dépend du bouton**, et il vaut mieux le savoir avant d'activer.

**Tant que Copilot n'est pas activé, rien ne part.** Aucun bouton Copilot n'existe, et
l'éditeur ne parle à personne. C'est l'état par défaut d'un poste neuf.

**Une fois Copilot activé, le cours ouvert est envoyé en entier**, dès son ouverture, puis au
fil de vos modifications — sans que vous ayez à cliquer sur quoi que ce soit. C'est ce qui
permet à **✨ Proposer la suite** de connaître ce que vous avez écrit plus haut. C'est aussi
exactement ce que fait Copilot dans VS Code, où beaucoup d'entre vous l'utilisent déjà sur ces
mêmes fichiers. ⚠️ **Un cours entier, cela comprend les énoncés et les corrigés de TP** : ils
sont dans le même fichier.

**Les deux demandes dirigées, elles, n'envoient que la slide de votre curseur.**
**▭ Découper cette slide** et **💬 Rédiger les notes orateur** joignent le texte de cette
seule slide à leur consigne — une quinzaine de lignes, pas votre cours. Là, c'est une règle
de construction : ces deux demandes ne savent pas envoyer autre chose.

**« Proposer un message » envoie ce que vous venez de changer.** Ce bouton, dans le panneau
**Mon travail**, joint à sa consigne la liste des fichiers touchés et le **détail de vos
modifications** — c'est-à-dire du contenu de cours, celui des passages que vous avez
retouchés. Deux limites de construction : les images et les autres fichiers non textuels ne
sont **jamais** envoyés, seulement cités par leur nom ; et le détail est plafonné, une grosse
réorganisation n'expédie donc pas tout le cours.

**« Proposer une correction » envoie la slide du passage cité, et l'action du contrôle.** Ce
bouton, dans le panneau **MCO**, joint à sa consigne la slide où se trouve le passage relevé
par le contrôle qualité — comme les demandes dirigées, une seule slide — et le texte de
l'action à corriger. La correction s'affiche ligne à ligne (`+` ajouté, `−` retiré) et ne
s'insère que si vous cliquez sur **Insérer** ; un seul **Ctrl+Z** la retire.

**« Faire rédiger par Copilot » envoie vos décisions et ce que vous avez changé.** Ce bouton,
dans la fenêtre **Demander la relecture**, rédige le compte rendu publié sur le contrôle
qualité. Il joint à sa consigne les actions du contrôle avec ce que vous en avez décidé —
**y compris les raisons que vous avez écrites** pour celles que vous ne retenez pas —, vos
messages de publication et le **détail des modifications** depuis la version commune du
cours, avec les mêmes limites que « Proposer un message ». Copilot reformule vos raisons, il
ne les invente pas : tant qu'une action non retenue n'a pas de raison, le bouton reste grisé.
La proposition arrive à côté du champ, et rien ne part avant que vous ayez cliqué sur
**Utiliser ce texte**, puis envoyé la demande.

**Le Studio d'animation envoie votre demande et l'animation en cours, jamais le cours.** Il
joint à sa consigne ce que vous décrivez, le code de l'animation que vous modifiez et, si vous
cochez **Vérifie le rendu**, une image de l'état final de chaque étape. Ces demandes sont plus
longues que les autres, et consomment davantage : comptez quelques interactions premium par
animation.

**La fenêtre « Diagramme… » n'envoie que votre demande, jamais le cours.** Pour une
retouche, elle y ajoute la proposition précédente de l'assistant — du texte qu'il a lui-même
écrit. Le code d'un diagramme déjà présent dans le cours n'est jamais envoyé : c'est pourquoi
l'assistant n'est proposé qu'à la création.

**Avec une autre IA que Copilot, les mêmes règles valent, chez ce fournisseur** — avec deux
différences, toutes deux à la baisse. Le cours n'est **plus du tout envoyé à Copilot**. Et
**Proposer la suite** n'envoie plus le cours entier : seulement **le plan** (les titres) et
**le module** où se trouve votre curseur.

**La discussion n'envoie que votre question et ce que vous y joignez.** Joindre « Cours entier »
envoie tout le fichier, corrigés de TP compris : le bouton le dit par sa taille.

> **Vous préférez ne rien envoyer du tout ?** Laissez Copilot désactivé, ou désactivez-le
> depuis **Réglages → Autocomplétion Copilot…**. Tout le reste de Polaris — l'aperçu, le
> correcteur, le contrôle du formalisme, Git — fonctionne à l'identique et reste sur votre
> poste.

Ces demandes utilisent votre abonnement GitHub Copilot : il n'y a rien de plus à installer, ni
à configurer, ni à payer. Une demande consomme environ une « interaction premium » sur les
1 500 dont vous disposez chaque mois — soit largement plus d'un millier de demandes.

> **Vous fermez le panneau pendant qu'il travaille ?** La demande est réellement interrompue.
> Rien ne continue à tourner dans votre dos.

### Choisir le modèle de Copilot

Dans **Réglages → Autocomplétion Copilot…**, une liste propose les modèles ouverts à votre
compte. Laissez « Laisser Polaris choisir » si vous n'avez pas de préférence. Ce choix vaut
pour les demandes dirigées, le message de publication, le panneau MCO et le Studio ; la suite
au curseur, elle, reste choisie par GitHub.

### Utiliser une autre IA que Copilot

**Réglages → Assistant IA…** permet de remplacer Copilot par **Anthropic (Claude)**,
**Mistral** ou **OpenAI** — ou, plus tard, par le serveur de l'école, à l'adresse que
l'ingénierie pédagogique vous donnera. L'IA choisie sert alors **à tout** : suite au
curseur, découpe, notes orateur, message de publication, MCO, compte rendu, Studio, discussion.

1. Choisissez le fournisseur.
2. Collez votre **clé d'API** et cliquez sur **Enregistrer la clé**. Elle est rangée dans le
   gestionnaire d'identifiants de votre système, comme vos mots de passe — jamais dans le
   cours, jamais dans un fichier de Polaris — et ne s'affiche plus.
3. Cliquez sur **Vérifier** : Polaris teste la clé et liste les modèles. Choisissez-en un.

⚠️ **Ces demandes sont facturées sur votre compte chez ce fournisseur**, et non plus comprises
dans un abonnement Copilot. La discussion affiche sous chaque réponse ce qu'elle a consommé.

### Discuter avec l'IA

L'onglet **Discussion**, en haut de la colonne de l'aperçu, permet de parler d'un sujet, d'une
progression pédagogique, d'un exercice. **Rien de votre cours ne part tant que vous ne le
joignez pas** : les boutons **Slide**, **Sélection**, **Module** et **Cours entier** ajoutent le
passage au-dessus du champ, avec sa taille, et vous pouvez le retirer avant d'envoyer
(`Ctrl+Entrée`).

Sous un bloc de code proposé, **Insérer dans le cours…** ouvre le même panneau de vérification
que les autres propositions : rien ne s'écrit sans votre accord, un `Ctrl+Z` l'annule.

La discussion est **gardée sur votre poste, une par cours**, et n'est jamais publiée avec le
cours. **Nouvelle discussion** fait repartir l'IA de zéro ; **Effacer** supprime l'historique de
ce cours.

---

## 8. Tout se fait au clavier

Si vous n'utilisez pas la souris, ou peu :

- **`Tab` en arrivant** fait apparaître un bouton **Aller à l'éditeur** : il vous place
  directement dans le texte, sans traverser la barre d'outils.
- **La barre d'outils ne coûte qu'un `Tab`.** Une fois dedans, les flèches gauche et droite
  passent d'un bouton à l'autre, `Début` et `Fin` vont aux extrémités.
- **Le plan du cours ne coûte qu'un `Tab`** lui aussi. Les flèches haut et bas parcourent les
  titres, gauche et droite replient et déplient un module ou un TP, `Entrée` va à la slide.
- **Les fenêtres gardent le clavier.** `Tab` y tourne en rond au lieu de partir derrière, et
  `Échap` referme en vous ramenant au bouton d'où vous veniez.
- **La barre d'outils affiche la syntaxe du bouton où vous êtes**, juste en dessous — au
  clavier comme à la souris. C'est l'aide-mémoire AsciiDoc, sans avoir à survoler.

- **« Aperçu » et « Discussion » sont des onglets** : un `Tab` vous y amène, les flèches
  gauche et droite passent de l'un à l'autre.

Les raccourcis restent : `Ctrl+S` enregistrer, `Ctrl+F` chercher, `Ctrl+H` remplacer,
`Ctrl+B` / `Ctrl+I` / `Ctrl+Alt+C` gras, italique, code,
`Ctrl+K` la palette, `Ctrl+Espace` l'autocomplétion, `F8` la liste des signalements,
`Ctrl+Entrée` envoyer un message dans la discussion.

---

## 9. Quand ça coince

**L'aperçu est en noir et blanc, sans mise en page ENI.**
Pas de réseau. La charte graphique est chargée en ligne. Vous pouvez écrire, le cours n'est
pas affecté.

**Des modules entiers ont disparu de l'aperçu.**
Un bloc de code n'est pas refermé. Polaris l'annonce en tête du plan du cours, avec le numéro
de ligne : cliquez dessus.

**Toutes les images sont cassées.**
Le fichier de configuration du cours n'est pas trouvé. Vérifiez que vous avez ouvert le
**dossier du cours**, et non un fichier isolé. Le texte de remplacement d'une image affiche le
chemin complet cherché, ce qui distingue « fichier absent » de « mauvais dossier ».

**Un bloc de texte affiche ses quatre points dans l'aperçu.**
Le bloc est décalé d'une espace : en AsciiDoc, une ligne qui commence par une espace n'est plus
un délimiteur, c'est du texte. Le contrôle du document le signale en jaune — collez le
délimiteur contre la marge, sans espace devant.

**Publier, télécharger un cours ou afficher les cours de l'école échoue en parlant
d'identifiants.**
Votre poste n'est pas connecté à GitHub : Git n'est pas installé, son gestionnaire
d'identifiants a été décoché à l'installation, ou la première connexion n'a pas été faite.
Reprenez la section 0, « Avant de commencer ».

**La liste « Cours de l'école » est vide, ou un cours « n'existe pas ».**
Votre compte GitHub n'a pas encore accès aux cours, ou ce n'est pas le bon compte qui se
présente. **Réglages ⚙ → Compte GitHub → Vérifier** vous dit lequel est utilisé ; donnez son
nom à l'ingénierie pédagogique pour qu'elle vous ouvre l'accès.

**L'alignement des colonnes d'un tableau n'a aucun effet.**
Le symbole d'alignement s'écrit **avant** la largeur : `[cols="^1,<2,>3"]` (centré, gauche,
droite), et non `[cols="1^,2<,3>"]`, qu'AsciiDoc ignore sans rien dire. Polaris souligne
cette écriture en jaune et propose de la corriger d'un clic. L'alignement vertical se place
juste après : `^.^2` centre la colonne dans les deux sens.

**Le cours a été téléchargé avec une clé SSH, et la publication échoue.**
Polaris publie par l'adresse `https://` équivalente, mais votre poste n'a pas de connexion
`https://` enregistrée. Voir « Vous travaillez avec une clé SSH ? », section 0.

**Polaris refuse de publier sur la version commune.**
C'est voulu. Le panneau vous propose de créer votre version de travail : acceptez, votre
travail en cours la suit.

**Aucun mot n'est souligné, alors que le correcteur est coché.**
Ouvrez **Réglages → Confort de lecture** : si le correcteur n'a pas pu démarrer sur ce poste,
c'est écrit là.

**Un bandeau dit que le cours a été modifié en dehors de Polaris.**
Vous l'avez modifié dans un autre logiciel (VS Code…) **et** dans Polaris, sur les mêmes
lignes. Choisissez la version à garder : **Reprendre la version du disque** (ce que vous aviez
tapé dans Polaris est remplacé ; `Ctrl+Z` le rend) ou **Garder ma version** (le prochain
enregistrement remplacera celle de l'autre logiciel). Tant que vous n'avez pas choisi,
**Enregistrer** n'écrit rien : c'est voulu, pour ne rien effacer.

**Un bandeau dit que le cours n'existe plus sur le disque.**
Le fichier a été supprimé ou renommé en dehors de Polaris. Votre texte est toujours dans
l'éditeur : **Enregistrer** recrée le fichier.

**L'assistant IA refuse la clé, ou ne répond pas.**
Ouvrez **Réglages → Assistant IA…** et cliquez sur **Vérifier** : Polaris dit si la clé est
refusée, si le compte n'a plus de crédit, ou si le service est injoignable. Une clé se
remplace en en collant une nouvelle ; **Retirer la clé** l'efface du poste.

**Copilot dit que le serveur s'est arrêté.**
Rouvrez **Réglages → Autocomplétion Copilot** et cliquez sur **Vérifier à nouveau** : le
serveur se relance.

**Le bandeau de mise à jour ne s'affiche pas alors qu'une version est sortie.**
La vérification a lieu quelques secondes après le démarrage, puis une fois par jour. Fermez
Polaris, rouvrez-le, et attendez cinq secondes.

### Rien de tout cela ? Signalez-le

**Réglages → Signaler un problème…** Une fenêtre vous explique ce qui va se passer, puis ouvre
une page GitHub dans votre navigateur, avec le formulaire déjà rempli de ce que vous ne sauriez
pas donner : la version de Polaris, votre système, et la façon dont il a été installé. Vous
n'avez qu'à raconter ce que vous faisiez et ce qui s'est passé.

Deux choses à savoir :

- **Rien n'est envoyé quand vous cliquez.** La page s'ouvre, et c'est vous qui envoyez, depuis
  GitHub. Tant que vous ne l'avez pas fait, personne ne voit rien.
- **Le signalement est public.** N'y recopiez pas de contenu de cours — ni énoncé, ni corrigé
  de TP. Décrire le problème suffit ; si une slide précise est en cause, dites son titre.

Si votre navigateur ne s'ouvre pas, Polaris affiche l'adresse et un bouton pour la copier.

**Le journal des erreurs.** Polaris note sur votre poste, dans un fichier, les erreurs qu'il
rencontre — y compris celles qu'il vous a affichées puis que vous avez refermées. Ce fichier
**ne quitte jamais votre poste tout seul**. La fenêtre « Signaler un problème » vous montre les
dernières erreurs en clair, et vous propose deux choses :

- **les joindre au signalement**, en cochant une case (décochée au départ). Relisez-les avant :
  elles peuvent citer votre compte GitHub ou le nom d'un cours, et le signalement est public.
  Votre dossier personnel, lui, est masqué ;
- **copier le journal complet**, pour l'envoyer en privé à votre référent plutôt que dans un
  signalement public.

---

## 10. Ce que Polaris ne sait pas encore faire

Autant le dire :

- **Polaris ne surveille pas le disque en continu.** Ce que vous modifiez dans un autre
  logiciel apparaît quand vous **revenez** dans la fenêtre de Polaris, pas pendant que vous
  y êtes.
- **La discussion ne lit pas votre cours d'elle-même.** C'est voulu : joignez la slide, le
  module ou le cours dont vous voulez parler.
- **Pas d'export PDF.** Il est conçu — un polycopié tiré du même fichier, pas une capture du
  diaporama — mais pas encore écrit.
- **Après une découpe, Polaris ne sait pas dire si les deux slides tiennent.** Le contrôle
  « slide trop chargée » ne s'applique qu'à votre cours enregistré, pas à une proposition
  affichée : il se recalcule une fois la proposition insérée.
- **Polaris ne vous dit pas où en est votre demande de relecture.** Il la crée (section 5),
  mais pour savoir si elle a été lue, acceptée ou commentée, il faut ouvrir son adresse.
- **Pas de recherche multi-fichiers**, ni de plusieurs onglets ouverts en même temps.
- **En fenêtre très étroite, l'aperçu peut être rogné.** Repliez-le (icône « Affichage », à
  droite de la barre d'outils) : la zone d'écriture reprend toute la place.
- **Les fichiers du panneau « Mon travail » ne s'atteignent pas encore au clavier.** Le reste
  de l'app, si.
- **Pas d'explorateur de fichiers.** Polaris ouvre le `cours.adoc` de votre dossier et n'édite
  que celui-là. Les autres fichiers d'un cours — la configuration, les automatisations — sont
  techniques et ne se modifient pas ici.
- **macOS** : la publication vers GitHub n'a pas encore été vérifiée sur Mac.
- **Linux** : une installation par `.deb` ou `.rpm` ne peut pas se mettre à jour toute seule.
