# MS41 Simulator 1.1

Simulateur du calculateur moteur **BMW MS41** (moteurs M52 et S52, processeur Siemens SAB 80C166W à 12 MHz).
Il exécute le **vrai firmware** lu dans un calculateur, instruction par instruction, avec les puces de la carte
(flash, RAM, décodeur d'adresse, EEPROM, contrôleur CAN, microcontrôleur satellite), un moteur virtuel branché sur
ses broches et une ligne K pour le diagnostic. Rien n'est « imité » à partir d'une analyse du programme : c'est le
firmware lui-même qui tourne et pilote le moteur virtuel, comme dans la voiture.

![Fenêtre principale](docs/Guide_utilisateur/images/fenetre_principale.png)

> **Aucun logiciel, document ni code BMW n'est inclus.** Le simulateur est une **émulation matérielle** de la carte
> (processeur, mémoires, décodeur d'adresse, périphériques, moteur virtuel branché sur les broches). Pour s'en servir,
> **chacun fournit ses propres fichiers** : le full read de son calculateur (binaire), et s'il le souhaite ses labels
> et sa définition RomRaider.

## Ce que l'on peut faire

- **Suivre le firmware pas à pas** : désassemblage, registres, mémoire telle que le CPU la voit, points d'arrêt,
  interruptions, accès bus, pseudocode et graphe de flot des fonctions.
- **Voir les tables de calibration vivre** : avec une définition RomRaider, les cellules lues par le calculateur
  s'allument en direct.
- **Faire tourner un moteur virtuel** : M52B20, B25, B28 ou S52B32 (M3 E36 US), injecteurs au choix, démarrage à
  froid ou à chaud, ralenti, accélérations, VANOS, cliquetis, pannes de capteurs, air secondaire des versions US.
- **Changer des pièces** moteur en marche : carburant (dont E85), pompe, filtre, collecteur, arbres à cames, volant,
  échappement, débitmètre, sondes… d'origine, modifiées ou usées, et voir ce qu'en fait le calculateur.
- **L'entendre** (son calculé en direct à partir de la réponse mesurée de chaque ligne d'échappement, quatre lignes dont
  la 328i à clapet pilotée par le calculateur) et le **passer au banc de puissance**.
- **Observer les signaux** : chronogrammes des broches, courbes des capteurs et des valeurs du firmware.
- **Regarder chaque puce travailler** : flash, RAM, contrôleur CAN, EEPROM et satellite sont émulés au niveau de
  leurs broches, avec des interrupteurs pour débrancher une broche et voir ce que fait le firmware.
- **Répondre sur le bus CAN** : un petit script en C simplifié, façon Arduino, lit les trames, filtre par identifiant,
  calcule sur les bits, les octets et les valeurs, et répond. Utile pour mettre au point un firmware qui envoie ses
  propres commandes.
- **Dialoguer en K-line** avec **MS41 ECU Tool v1.1.5**, intégré : identification, codes défaut, lecture et écriture
  de la flash.
- **Brancher Claude** (serveur MCP intégré, *Settings > Serveur MCP*, **expérimental**) : un assistant lit tout l'état du simulateur
  (fichier, CPU et adresses en cours, mémoire, tables, courbes, banc) et le pilote : curseurs, pannes simulées,
  exécution, mémoire et flash, équations du PLCC, capteurs, passage au banc, export des courbes. Sur l'ordinateur
  seulement ; pilotage désactivable.

## Nouveautés de la version 1.1

- **Pièces interchangeables** : vingt emplacements (carburant, pompe, filtre, collecteur, arbres à cames, volant,
  débitmètre, sondes…), pièces d'origine, modifiées ou usées, changées moteur en marche.
- **Script de réponse CAN** : lire les trames, filtrer, calculer et répondre avec un petit programme en C simplifié ;
  envoi de trames à la main.
- **Capteurs et actionneurs débranchés** comme sur la carte : chaque entrée prend la tension que lui donne le schéma, et un
  débitmètre débranché fait trébucher le moteur sans le faire caler. Ohmmètre virtuel dans les fiches.
- **Son refait** : quatre lignes d'échappement d'après des enregistrements de 328i, démarreur et premières combustions, trou
  net pour un cylindre éteint.
- **Couple et puissance** plus proches des valeurs constructeur, courbes sans creux.
- **Matériel** repris du schéma complet de la carte : étages de sortie avec leur broche et leur commande, tension de
  programmation de la flash.
- **Stabilité** : calcul plus rapide, journal des erreurs, nombreuses corrections, interface anglaise complétée.

La liste complète est dans le logiciel : *Aide > Changelog*.

## Aperçu

### Moteur virtuel

Le moteur est simulé cycle par cycle : remplissage calculé degré par degré à partir des soupapes et du calage,
combustion, film d'essence sur les parois, sondes lambda, cliquetis, température d'échappement. Le calculateur ne
voit que ses broches : vilebrequin, came, débitmètre, papillon, sondes, et il commande injecteurs, bobines, vanne de
ralenti et VANOS.

![Onglet Moteur virtuel](docs/Guide_utilisateur/images/moteur_virtuel.png)

Fiche constructeur de chaque moteur (géométrie, embiellage, arbres à cames, injecteurs), avec la source de chaque
valeur, et moteur personnalisé (cylindrée, collecteur, injecteurs, compression) :

![Fiche moteur](docs/Guide_utilisateur/images/moteur_fiche.png)

Vingt emplacements de pièces interchangeables : chaque pièce ne change que des grandeurs physiques, avec l'origine de la
valeur (documentation, essai publié ou hypothèse).

![Pièces interchangeables](docs/Guide_utilisateur/images/moteur_pieces.png)

### Banc de puissance

Frein virtuel à courants de Foucault : paliers de régime ou tir pleine charge, couple et puissance comparés aux
valeurs constructeur.

![Banc de puissance](docs/Guide_utilisateur/images/banc_puissance.png)

### Tables de calibration

Avec une définition RomRaider, chaque table de la calibration s'affiche ; les cellules lues par le calculateur sont
surlignées en direct.

![Tables](docs/Guide_utilisateur/images/tables.png)

Un point bleu montre la position exacte du calculateur dans la table (valeur d'entrée lue dans le registre que le
firmware compare aux points de l'axe). Vue 3D facultative (tables 3D) : la surface en relief, à faire tourner à la
souris, avec une flèche qui descend sur ce point.

![Vue 3D d'une table](docs/Guide_utilisateur/images/tables_3d.png)

### Désassemblage, pseudocode et graphe

Désassembleur du C166 vérifié instruction par instruction contre un listing de référence. Pseudocode structuré
(`if` / `else`, boucles `while` et `do … while`, conditions reconstruites) et graphe de flot : flèches vertes
pour un saut pris, rouges pour un saut non pris, boucles contournées par la droite.

![Désassemblage](docs/Guide_utilisateur/images/desassemblage.png)

![Pseudocode](docs/Guide_utilisateur/images/pseudocode.png)

![Graphe](docs/Guide_utilisateur/images/graphe.png)

### Chronogrammes et courbes

Signaux logiques des broches (vilebrequin 60-2, came, bobines, injecteurs…) et évolution des capteurs et des
valeurs du firmware.

![Chronogrammes](docs/Guide_utilisateur/images/chronogrammes.png)

![Courbes](docs/Guide_utilisateur/images/courbes.png)

### Matériel de la carte

Une vue par boîtier : CPU, flash, RAM, contrôleur CAN, décodeur d'adresse PLCC, EEPROM et microcontrôleur satellite,
avec l'activité en direct. Le câblage suit le schéma de la carte. Les puces répondent par leurs broches : protocole d'écriture et
d'effacement de la flash avec ses durées, tampon de page et temps d'écriture de l'EEPROM, débit CAN lu dans les
registres, liaisons série (ligne K, satellite) transmises bit par bit.

![Matériel : CPU](docs/Guide_utilisateur/images/materiel_cpu.png)

Le satellite (second microcontrôleur de la carte) : ses entrées, ses 24 étages de sortie avec injection de défaut,
et l'ordre du calculateur pour le volet d'échappement.

![Matériel : satellite](docs/Guide_utilisateur/images/materiel_satellite.png)

### Capteurs

Une fiche par capteur et actionneur : principe, circuit d'entrée du calculateur, effet du débranchement, références BMW,
ohmmètre virtuel, caractéristiques modifiables (couronne du vilebrequin, loi du papillon, courbes des sondes). Débrancher un
capteur donne à l'entrée la tension que lui donne la carte : un débitmètre débranché fait trébucher le moteur, qui se
stabilise en mode de secours, comme sur la voiture.

![Capteurs](docs/Guide_utilisateur/images/capteurs.png)

### Bus CAN et script de réponse

Trames du calculateur décodées, envoi de trames à la main, filtre d'affichage, et un script qui joue le rôle d'un autre
calculateur. Le script n'a accès qu'au bus simulé et à sa console : ni fichiers, ni réseau, ni mémoire.

![Script CAN](docs/Guide_utilisateur/images/can_script.png)

### Diagnostic K-line et MS41 ECU Tool

La ligne K virtuelle est reliée à MS41 ECU Tool, intégré au simulateur : identification, lecture des défauts,
lecture et écriture de la flash, comme sur un vrai calculateur.

![MS41 ECU Tool](docs/Guide_utilisateur/images/ecu_tool.png)

### Son du moteur

Aucun enregistrement n'est joué : le son est calculé en direct. Chaque cylindre du moteur virtuel déclenche, à l'ouverture de sa
soupape, la réponse de la ligne d'échappement à une seule bouffée, mesurée sur des enregistrements de 328i E36. Le ralenti, la
pleine charge, le lever de pied, un raté ou une bobine débranchée s'entendent donc tels que le moteur virtuel les vit. Quatre lignes :
origine, origine 328i à clapet (volet commandé par le calculateur), X-pipe avec silencieux race, silencieux race. Le son se coupe
quand la simulation est en pause.

![Empreinte de chaque ligne et comparaison avec les enregistrements](docs/Guide_utilisateur/images/son_echappement.png)

### Connexion MCP pour Claude (expérimental)

Un serveur MCP intégré permet à un client MCP comme Claude (Claude Code, Claude Desktop) de lire l'état du simulateur
et de le piloter : fichier chargé, CPU et adresses en cours, mémoire, tables avec la position exacte du firmware,
courbes, curseurs et pannes simulées, exécution, écriture de la mémoire et de la flash, équations du PLCC, capteurs,
pièces du moteur, passage au banc, export des courbes, enregistrement du binaire modifié, boutons de MS41 ECU Tool,
trames sur la ligne K et sur le bus CAN, état et réglages des puces et du satellite. Désactivé par défaut, sur l'ordinateur
seulement (`127.0.0.1`), pilotage désactivable, chaque action notée au Journal. **Fonction expérimentale** : à
utiliser en connaissance de cause. Réglages à copier dans *Settings > Serveur MCP*. Une compétence Claude prête à
l'emploi est fournie dans `docs/claude/ms41-simulator/SKILL.md`.

## Prérequis

- **Java 8 ou plus récent** (par exemple [Eclipse Temurin](https://adoptium.net)).
- macOS, Windows ou Linux.
- Un **full read** de calculateur MS41 (fichier de 256 Ko), **fourni par l'utilisateur**. Aucun n'est inclus.
- Facultatif, **fournis par l'utilisateur** : une **définition RomRaider** (fichier XML) de la calibration pour
  l'onglet Tables, et un fichier de **labels** (noms des fonctions et des variables) pour le désassemblage, le
  pseudocode et le graphe. Aucun n'est inclus.
- Facultatif : une manette (Xbox, PlayStation…) pour piloter l'accélérateur.

## Installation et lancement

1. Télécharger ce dépôt : bouton vert **Code** en haut de la page, puis **Download ZIP**.
2. Décompresser le ZIP où l'on veut (il contient un dossier `MS41-Simulator-M52-main`).
3. Dans ce dossier, double-clic sur `MS41Simulator.jar`
   (ou dans un terminal, depuis le dossier : `java -jar MS41Simulator.jar`).

Garder les fichiers ensemble : le simulateur cherche `lib/` et `docs/` à côté de `MS41Simulator.jar`.

## Premiers pas

1. *Fichier > Charger full read…* : choisir son full read (lecture brute de la puce ou vue CPU, détectée seule).
2. Facultatif : créer le dossier `docs/definitions/` à côté du jar et y placer sa définition RomRaider (chargée
   automatiquement au chargement du full read), ou *Fichier > Charger une définition RomRaider*.
3. Onglet *Moteur virtuel* : choisir le moteur et les injecteurs, puis **Démarrer**.
4. *Aide > Guide utilisateur* (F1) : le guide illustré complet s'ouvre dans le navigateur
   (aussi lisible ici : [docs/Guide_utilisateur/index.html](docs/Guide_utilisateur/index.html), à ouvrir après
   téléchargement).

## Contenu du dépôt

| Élément | Rôle |
|---|---|
| `MS41Simulator.jar` | le simulateur (avec MS41 ECU Tool v1.1.5) |
| `docs/Guide_utilisateur/` | guide utilisateur (Aide > Guide) et ses captures, utilisées aussi par ce README |
| `lib/` | bibliothèques pour les manettes (JNA, SDL2) et leurs licences |
| `docs/claude/` | compétence Claude pour piloter le simulateur par MCP (expérimental) |
| `LICENSE` | licence CC BY-NC-ND 4.0 (texte officiel) |

Créés à l'usage à côté du jar : `docs/definitions/` (à créer soi-même, pour sa définition RomRaider),
`data/eeprom/` (EEPROM simulées enregistrées, créé automatiquement), `logs/` (courbes exportées, journal des erreurs) et `ms41_ecu_tool.log` (journal de MS41 ECU Tool).

## Comment il a été fait

Ce projet est du **vibe codage** : le code a été écrit avec une IA (Claude), à partir d'un **gros travail de
documentation et de rétro-ingénierie fait en amont, pendant et après** : relevés sur la carte (schéma reconstruit,
équations du décodeur d'adresse mesurées, datasheets des composants), analyse du fonctionnement du calculateur,
essais comparés au vrai matériel et à la vraie voiture, guide utilisateur et suivi de chaque étape. Le simulateur
s'appuie sur la description du **matériel** ; il ne contient ni ne reproduit de code BMW, il exécute le binaire que
l'utilisateur charge.

## Remarques

- Le code source n'est pas publié : seul l'exécutable est distribué.
- *Fichier > Enregistrer le binaire modifié…* : enregistre la flash simulée (modifiée par la K-line, les tables ou le
  serveur MCP) au format du fichier chargé, sans jamais écraser l'original.
- Menu **Mode Interface** : *extra simple* (moteur virtuel, courbes, chronogrammes, K-line seulement : pour jouer avec
  le moteur), *simple* (sans désassemblage, pseudocode ni graphe), *normal* (sans pseudocode ni graphe) ou *avancé*
  (logiciel complet).
- **Langue** : *Settings > Langue* propose **Français** ou **English** (toute l'interface) ; le choix est pris en compte au prochain lancement.
- Les réglages (fenêtres, thème sombre ou clair, son, manette, capteurs, langue) sont gardés d'un lancement à l'autre.
- Les cartographies européennes (MS41.0) et américaines (MS41.1 / MS41.2, avec air secondaire) sont acceptées.
- Limites connues : voir le chapitre *Limites actuelles* du guide.

## Suivi, bugs et améliorations

Le projet est suivi : je corrige les bugs et apporte des améliorations au fil du temps. Le suivi se fait par les
**issues GitHub** (onglet **Issues**, en haut du dépôt).

Vous êtes invités à **signaler un souci** (comportement inattendu, plantage, valeur qui paraît fausse) ou à
**proposer une amélioration** : bouton **New issue**. Pour un bug, indiquer ce qui était attendu, ce qui s'est passé
et de quoi le reproduire (moteur simulé, calibration, étapes) aide beaucoup, ainsi que le contenu de *Aide > Journal des
erreurs* s'il n'est pas vide. Ne jamais joindre de full read, de labels ni de définition contenant des données BMW ou un
numéro de châssis.

## Soutenir le projet

Le simulateur est gratuit. S'il vous est utile et que vous voulez soutenir le travail de rétro-ingénierie, de
documentation et de développement qu'il représente, un don est possible par PayPal :

**[Faire un don avec PayPal](https://paypal.me/diolum)**

Merci !

## Licence

**[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.fr)** (texte officiel : `LICENSE`) :
utilisation, copie et partage **tels quels** autorisés en citant l'auteur ; **pas d'utilisation commerciale** ;
**pas de modification** (aucune version modifiée ou dérivée ne peut être diffusée). Les bibliothèques tierces du
dossier `lib/` gardent leurs propres licences (`lib/LICENCES_TIERS.txt`). Les fichiers fournis par l'utilisateur
(full read, labels, définition) restent les siens.

© Diolum.fr, [diolum.fr](https://diolum.fr)
