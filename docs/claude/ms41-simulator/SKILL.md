---
name: ms41-simulator
description: Piloter et analyser le simulateur du calculateur moteur BMW MS41 (MS41 Simulator) par son serveur MCP intégré : état du firmware et du moteur virtuel, adresses en cours, mémoire, tables de calibration, courbes, pannes simulées, banc de puissance, modification et enregistrement du binaire. À utiliser dès qu'on parle du simulateur MS41, de son moteur virtuel M52/S52 ou de ses outils MCP (sim_status, engine_state, set_control...).
---

# MS41 Simulator : piloter le simulateur par MCP

MS41 Simulator est une **émulation matérielle** du calculateur moteur BMW MS41 (M52 / S52) : processeur Siemens C166
à 12 MHz, flash, RAM, décodeur d'adresse PLCC, EEPROM, CAN, satellite, et un moteur virtuel branché sur les broches.
Il exécute le **vrai binaire** chargé par l'utilisateur (full read de son calculateur). Aucun code ni document BMW
n'est fourni : les labels et la définition RomRaider, s'il y en a, viennent aussi de l'utilisateur.

Le serveur MCP est **expérimental**. Il tourne dans le simulateur (Settings > Serveur MCP), sur `127.0.0.1` seulement.

## Avant de commencer

1. Appeler `sim_status`. Vérifier :
   - `firmware_loaded` : un full read est chargé (sinon, demander à l'utilisateur de l'ouvrir dans le simulateur) ;
   - `control_allowed` : si `false`, seuls les outils de lecture marchent (l'utilisateur coche « Autoriser le
     pilotage » dans Settings > Serveur MCP) ;
   - `running` : l'exécution du firmware tourne-t-elle ? (`sim_control` action `run` sinon) ;
   - `ui_mode` : en mode `SIMPLE` ou `EXTRA_SIMPLE`, la vitesse reste en temps réel.
2. Le nom du fichier (`file_name`) contient souvent un numéro de châssis (VIN) : ne pas le recopier dans un document
   public ou partagé sans l'accord de l'utilisateur.
3. Chaque action de pilotage est notée au Journal du simulateur : l'utilisateur voit ce qui a été fait.

## Les outils

**Lecture** (sans effet sur la simulation) :
- `sim_status` : fichier (nom, format, référence, indice logiciel, empreinte du programme, flash modifiée),
  définition et labels chargés, exécution, temps simulé, vitesse, moteur, mode d'interface ; `sound` : son en direct (`dropouts` = coupures, doit
  rester à 0 moteur tournant ; `card_buffer_min_ms` = plus petite réserve de la carte son ; `cycles_repeated` : l'ordinateur ne tient pas le temps réel).
- `engine_state` : physique du moteur virtuel (régime, papillon, air par course, lambda, températures, batterie,
  couple, VANOS, mode) et régime lu par le firmware (`firmware_rpm_word`).
- `engine_panel` : toutes les valeurs du panneau Moteur virtuel, dont **Défauts actifs (FD30)** et **Diagnostic**.
- `cpu_state` : PC, fonction en cours (si labels), instruction, registres, SP, CP, DPP.
- `bus_activity` : adresses de données lues / écrites pendant un moment (exécution en cours), avec l'instruction et
  la fonction qui accèdent. Filtres : `region` (FLASH, XRAM, IRAM, SFR, CAN), `rw`, `from` / `to`.
- `read_memory` : octets à une adresse CPU (hexa, ex. `FAE4`, ou label).
- `list_tables`, `read_table` : tables de calibration ; `read_table` donne les valeurs, les cellules lues
  récemment et `firmware_position` : la **position exacte** du firmware sur les axes (valeur que le CPU compare aux
  points de l'axe) et la valeur interpolée. Il faut que l'onglet Tables soit affiché pour le suivi des lectures
  (`sim_control` action `show_tab`, tab `Tables`).
- `list_curve_channels`, `read_curves` : historique des courbes (toutes les 10 ms, 10 minutes, enregistré même
  onglet caché).
- `pseudocode` : pseudocode C structuré d'une fonction (comme l'onglet Pseudocode) à partir d'une adresse ou d'un label ; chaque ligne a son adresse et un niveau de confiance (H, M, B) ; `with_asm` ajoute l'assembleur, `exact_start` prend l'adresse comme début de fonction (sinon début = label le plus proche ou deviné, voir `start_note`). Les sauts indirects et octets non décodés sont signalés, jamais devinés. À croiser avec `disassemble` pour les lignes de confiance B.
- `disassemble`, `list_controls`, `dyno_status`, `read_gal` (équations du PLCC), `read_sensors`, `list_breakpoints`.
- `ecutool_state` : état de la fenêtre MS41 ECU Tool (ouverte, port connecté, occupée, onglet, progression, identification lue, données live, codes défaut, dernières lignes du journal) et **boutons dessinés** sur l'onglet actif avec leur état actif/grisé.
- `flash_state` : puce flash 28F200 telle que le CPU la voit par ses broches : mode, registre d'état décodé (SR7-SR3), opération en cours avec temps restant, broche WE# connectée ou relevée, VPP (P2.6), registres de largeur du bus (SYSCON, BUSCON1, ADDRSEL1), signaux du dernier cycle externe (adresse, RD#/WR#, BHE#, sorties du GAL), compteurs.
- `chip_state` : RAM 6264 (CE1#, CE2, OE#, WE#, cycles, écritures perdues), contrôleur CAN (adresse, CS#, RD#, WR#, RESET#, MOD, registres du débit, accès ignorés) et EEPROM 24C04 (automate I²C, occupée pendant tWR de 5 ms, tampon de page inscrit au STOP, WP, A1/A2, compteurs). `chip` = ram, can ou eeprom (vide = tous).
- `satellite_state` : satellite ST9030CC6 (U3) : entrées (bits de 0x103 octet 1 : bit 0 pressostat au repos 1, bit 1 demande de clim, bit 2 EWS2), octets analogiques de 0x108 (b0 NTC = 51 × V, b1 FF, b2 cliquetis brut AIN4, b3 pression de clim, b4 statut), `exhaust_flap_open` (volet du silencieux de la 328i : bit 6 de l'octet d'état de 0x104, 1 = étage au repos = volet ouvert), identité « 6577205203 », 24 octets de diagnostic d'étage (bits 0-4 étage, bits 5-7 type de défaut), chacun avec son boîtier HIP0082 (`driver`), sa broche du connecteur (`x1_pin`) et la puce qui le commande (`command`), d'après le schéma de la carte.
- `engine_parts` : pièces montées sur le moteur virtuel et pièces possibles, emplacement par emplacement (`slot` vide = tous), avec l'effet et l'origine de la valeur (documentée ou hypothèse).
- `can_state` : bus CAN moteur : dernière trame de chaque identifiant (octets, nombre, texte décodé, origine : calculateur, main ou script, prise ou ignorée par le calculateur), options du bus, état du script de réponse (marche, erreur et ligne, trames lues et envoyées, identifiants filtrés, dernières lignes de console).
- `kline_log` : trames vues sur la ligne K (outil → ECU et ECU → outil), temps simulé en ms, hexa, octet de statut des réponses ; `since_id` pour ne lire que les nouvelles, `clear`.

**Pilotage** (si autorisé) :
- `set_control` : n'importe quel curseur, case ou bouton du panneau Moteur virtuel (voir `list_controls`) :
  papillon, températures, batterie, vitesse, charge, **pannes simulées** (débitmètre débranché, sonde coupée,
  vilebrequin coupé...), cliquetis provoqué, Démarrer, Couper le contact, démarreur maintenu (`hold_ms`).
  Curseur : `value` nombre ; case : `value` true/false ; bouton : sans `value`. L'interface suit.
- `engine_setting` : mode du moteur (STOP, CRANK, FIXED, FREE), octane, cylindre du cliquetis, moteur simulé
  (B20, B25, B28, S52B32), `auto_start`.
- `sim_control` : `run`, `pause`, `reset`, `step` (count), `run_to` (address), `speed` (REAL, MAX...), `ui_mode`,
  `show_tab`.
- `write_memory` : RAM et SFR comme une écriture du CPU ; flash : contenu de la puce (persistant pour la session).
- `write_table` : une cellule de table (valeur convertie ou brute) ; la valeur brute la plus proche est écrite.
- `program_gal` : équations du décodeur d'adresse (4 sorties) ou `measured: true` pour celles d'origine.
- `set_sensor` : courbes ECT / IAT / MAF, loi et tensions du papillon, couronne, impulsions de vitesse, RESET.
- `dyno` : banc de puissance : `hold` (rpm), `sweep` (paliers : start, end, step), `pull` (tir), `stop` ;
  résultats avec `dyno_status`. La vitesse du véhicule suit le régime comme sur des rouleaux (en `hold`, seulement si elle était à zéro).
- `breakpoint` : points d'arrêt de code ou mémoire.
- `set_engine_part` : monte une pièce (`slot`, `part` donnés par `engine_parts`), moteur en marche ; `part` = `ORIGINE` (ou `SP95` pour le carburant) ou `all_original: true` pour revenir à l'origine.
- `can_send` : envoie une trame sur le bus CAN (`id` et `hex` en hexadécimal, `delay_ms`). Le calculateur ne prend que les identifiants pour lesquels son contrôleur a un objet de réception (voir `can_state`).
- `can_script` : script de réponse de l'onglet CAN, en C simplifié façon Arduino : `action` = `check` (compile seulement, par défaut), `run` ou `stop`, `source` = texte. Fonctions appelées : `setup()`, `onReceive()` à chaque trame (`id`, `len`, `data[0]` à `data[7]`, `readLE(i)`, `readBE(i)`), `loop()` toutes les 5 ms ; `filter`, `send`, `sendLater`, `every`, `println`, fonctions de bits d'Arduino. Sans accès aux fichiers, au réseau ni à la mémoire ; une boucle sans fin est arrêtée.
- `flash_setting` : `we_connected` (broche WE# de la flash reliée au WR# du CPU, vrai par défaut ; faux = patte relevée : plus aucune commande ni donnée n'atteint la flash, le calculateur ne peut ni la programmer ni l'effacer, MS41 ECU Tool voit l'échec après le délai du calculateur) et `real_timing` (durées réelles : mot 8 µs, blocs 0,3 s ou 0,6 s ; faux = instantané). Attention : avec les durées réelles, une écriture complète par la K-line se compte en minutes de temps simulé ; l'exécution doit tourner. `boot_pin_12v` : 12 V de programmation sur la broche 60 du connecteur X1 (vrai par défaut ; faux = P2.6 ne peut plus alimenter VPP, programmation et effacement échouent avec SR3).
- `satellite_setting` : `ac_request`, `ac_pressure_switch_tripped`, `ews2`, `ac_sensor_connected` (faux = valeurs du banc : octet de pression 0x26, statut 0), `ac_pressure_bar`, `enabled` ; `stage` (0-23) avec `fault` (0-7) injecte un défaut sur un étage.
- `chip_setting` : interrupteurs de câblage. ram : `we_connected`, `oe_connected`, `ce2_high` ; can : `rd_connected`, `wr_connected`, `reset_held` ; eeprom : `wp`, `a1`, `a2`, `real_timing`. Une EEPROM écrite ne répond plus pendant 5 ms (sans acquittement) et la page n'est inscrite qu'au STOP ; le débit CAN vient de BL1/BRP (500 kbit/s attendu, sinon plus d'acquittement).
- `ecutool_open` : ouvre MS41 ECU Tool branché sur la ligne K virtuelle (comme le menu Outils). L'exécution doit tourner
  (`sim_control` `run`) pour que le calculateur réponde.
- `ecutool_click` : appuie comme à la souris sur un bouton (`button` : libellé donné par `ecutool_state`, ex.
  `Identification`, `Read DTCs`, `Clear DTCs`, `Play`, `Stop`, `OK`) ou change d'onglet (`tab`). Bouton grisé ou fenêtre
  modale : refus. Le sélecteur de fichier n'est jamais affiché : `file` donne le fichier à un bouton qui en demande un
  (écriture flash, conversion) ou, pour un bouton qui enregistre (lecture partielle ou complète, dump), le fichier cible
  ou un **dossier** (existant, finissant par `/` ou sans extension ; le nom proposé par l'outil est utilisé). À donner
  dès le clic : sans `file`, un bouton d'enregistrement fait son travail (ex. 46 s de lecture) puis annule
  l'enregistrement (`needs_file`). La réponse liste `dialogs` (type, texte, nom proposé, fichier, statut, et pour un
  enregistrement `exists` et `bytes`). `wait_ms` attend la fin de l'opération (sinon scruter `ecutool_state`). Pendant une lecture ou écriture
  flash, les onglets sont verrouillés.
- `kline_send` : envoie une trame par le port de l'outil et rend la réponse (`tx`, `rx`, `status`, `status_name`, `data`,
  `checksum_ok`). `mode` auto (défaut) : `hex` = octet de commande + données, l'outil ajoute `12`, la longueur et le XOR
  (identification = `00`) ; `mode` full : trame complète envoyée telle quelle. Un seul essai (`attempts` 1 à 3). Refusé si
  les données live tournent ou si l'outil est occupé : cliquer `Stop` d'abord. Ouvre l'outil au besoin.
- `export_curves` : tout l'historique des courbes en CSV (dossier `logs` du simulateur).
- `save_firmware` : enregistre le binaire modifié à côté de l'original (`_modifie`), au format du fichier chargé ;
  jamais d'écrasement ; refuse si rien n'est modifié (sauf `force`).

## Recettes

**Interroger le calculateur par MS41 ECU Tool**
1. `sim_control` `run`, puis `ecutool_open`.
2. Soit `ecutool_click` `Identification` (`wait_ms` 20000) puis `ecutool_state` pour lire l'identification ; soit
   `kline_send` `00` pour une trame brute. `kline_log` montre tout l'échange, y compris celui de l'outil.
3. Pour enregistrer une lecture : `ecutool_click` onglet `Dump`, puis bouton `Partial read` avec `file` = dossier,
   `wait_ms` 120000 ; `dialogs[0].file` donne le fichier écrit.
4. Pour une trame inconnue, rester en `mode` auto et regarder `status_name` (OKAY, BUSY, REJECTED, PARAMETER...).

**Démarrer le moteur et le laisser chauffer**
1. `sim_control` `run` (si `running` est faux).
2. `engine_setting` `auto_start: true`, attendre 5 à 8 s, puis `engine_state` : régime au ralenti (~800 tr/min).
3. Températures : `set_control` sur le curseur de température moteur, ou la case de montée en température automatique.

**Provoquer une panne et lire la réaction du calculateur**
1. `list_controls` avec `group: "Pannes simulées"` pour les libellés exacts.
2. `set_control` la case voulue à `true`.
3. Attendre quelques secondes (le firmware confirme un défaut après un délai), puis `engine_panel` : regarder
   « Défauts actifs (FD30) », « Diagnostic », « Voyant moteur ». Courbes utiles avec `read_curves`.
4. Remettre la case à `false` à la fin.
À savoir : débitmètre débranché, le moteur trébuche puis se stabilise (code 8 immédiat) ; un seul fil coupé (signal), il cale puis
redémarre. Sans signal de vitesse, environ 5 s à forte charge suffisent pour que l'ID41 limite le régime à 5248 tr/min.

**Comparer deux pièces**
1. Mesurer l'origine : `dyno` `pull`, puis `dyno_status`.
2. `set_engine_part` (ex. `slot` `COLLECTEUR`, `part` `M50B25`), refaire la mesure, comparer couple et puissance par régime.
3. Dire si la valeur de la pièce est documentée ou une hypothèse (champ de `engine_parts`), puis `all_original: true`.

**Répondre à un firmware qui envoie des commandes sur le CAN**
1. `can_state` : identifiants vus et octets.
2. `can_script` `check` avec le texte ; corriger la ligne signalée ; `run`.
3. Sans firmware modifié, `can_send` tient lieu de commande : la trame passe dans `onReceive()`.
4. `can_state` : trames envoyées par le script et console.

**Passer au banc**
1. Moteur démarré (voir plus haut), `sim_control` `speed` `MAX` pour aller plus vite (mode normal ou avancé).
2. `dyno` `sweep` (ex. start 1000, end 6000, step 250) ou `pull`.
3. Interroger `dyno_status` jusqu'à `state: DONE` ; présenter couple et puissance par régime.

**Modifier une table et garder le binaire**
1. `read_table` pour voir les valeurs et la position du firmware.
2. `write_table` (name, x, y, value) ; relire avec `read_table`, observer l'effet (`engine_state`, `read_curves`).
3. `save_firmware` pour enregistrer le binaire modifié ; donner le chemin à l'utilisateur.

**Savoir où en est le firmware**
`cpu_state` (fonction en cours), puis `bus_activity` sur 300 ms (adresses les plus utilisées, qui y accède) ;
`disassemble` autour du PC ; `read_memory` sur les variables.

## Précautions

- Le simulateur suit le matériel ; ne pas présenter une valeur lue comme une donnée constructeur. Distinguer les
  valeurs « firmware » (mémoire simulée) des valeurs « moteur » (physique du moteur virtuel).
- Les écritures en flash et les tables modifiées changent le comportement jusqu'au rechargement du full read :
  le dire à l'utilisateur et proposer `save_firmware` s'il veut garder le résultat.
- Reprogrammer le PLCC avec de mauvaises équations peut empêcher le CPU de lire sa flash : remettre `measured: true`.
- Ne jamais écraser ni supprimer les fichiers de l'utilisateur.
