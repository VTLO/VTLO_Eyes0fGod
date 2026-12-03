<p align="right">
  <a href="README.md"><img src="assets/readme/lang-en-off.png" alt="English" height="34"></a>&nbsp;
  <img src="assets/readme/lang-fr-on.png" alt="Français" height="34">
</p>

<p align="center">
  <a href="media/EyesOfGod_overview_fr.mp4"><img src="assets/readme/hero-fr.png" alt="EyesOfGod, boîte à outils de détection radio : localiser des personnes sous les décombres, à travers les murs et la fumée, grâce à la radio plutôt qu’aux caméras" width="100%"></a>
</p>

# EyesOfGod · Boîte à outils de détection radio

EyesOfGod est une boîte à outils open source qui transforme les signaux radio Wi-Fi ordinaires en mesure de **présence, de respiration, de battements cardiaques et de mouvement**, à travers les murs, la fumée et les décombres, sans caméra.

Sa vocation première est de **sauver des vies : localiser des survivants piégés sous des décombres** après un séisme, un effondrement ou une autre catastrophe, là où les capteurs optiques et thermiques ne voient rien. Les mêmes mesures servent au **suivi médical, à la détection et à la sécurité**, et une **variante embarquée est conçue pour les sondes spatiales**.

<p align="center">
  <a href="media/EyesOfGod_overview_fr.mp4"><img src="assets/readme/btn-overview-fr.png" alt="Voir la présentation" height="44"></a>&nbsp;
  <a href="releases/VTLO_EyesOfGod-android-arm64.apk"><img src="assets/readme/btn-apk-fr.png" alt="Application Android" height="44"></a>&nbsp;
  <a href="https://vtlo.github.io/VTLO_Eyes0fGod/"><img src="assets/readme/btn-web-fr.png" alt="Ouvrir l’application web" height="44"></a>
</p>

<table align="center">
  <tr>
    <td align="center" width="25%"><b>72 h</b><br><sub>fenêtre critique pour<br>les secours après un séisme</sub></td>
    <td align="center" width="25%"><b>environ 9 $</b><br><sub>par nœud de détection<br>ESP32-S3</sub></td>
    <td align="center" width="25%"><b>0 caméra</b><br><sub>aucune image n’est captée<br>ni conservée</sub></td>
    <td align="center" width="25%"><b>MIT</b><br><sub>open source,<br>libre d’audit et d’adaptation</sub></td>
  </tr>
</table>

---

## Applications

### Recherche et sauvetage

<a href="media/EyesOfGod_overview_fr.mp4"><img src="assets/readme/rescue-fr.png" alt="Recherche et sauvetage" width="100%"></a>

Après un séisme ou l’effondrement d’un bâtiment, les soixante-douze premières heures décident de qui survit. Les personnes prises sous des dalles ne se voient pas, et souvent ne s’entendent pas. Un thorax qui se soulève de quelques millimètres perturbe pourtant encore le champ radio qui l’entoure.

Des capteurs à bas coût placés autour de la structure effondrée écoutent de façon passive. La chaîne de traitement isole la signature lente et périodique de la respiration du bruit, estime son origine et place les survivants sur une carte, afin que les secouristes sachent **où creuser, et où ne pas creuser**. Le module de réponse aux catastrophes suit une logique de tri de type START.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/rubble.png" width="84"><br><b>Écoute à travers les décombres</b><br><sub>Détecte la respiration sous des dalles, derrière des murs et dans des vides</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/depth.png" width="84"><br><b>Position et profondeur estimées</b><br><sub>Marqueurs de survivants sur une carte vue du dessus, avec niveaux de confiance</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/mesh.png" width="84"><br><b>Maillage de capteurs déployable</b><br><sub>Des dizaines de nœuds à bas coût peuvent être posés rapidement autour d’un site</sub></td>
  </tr>
</table>

**Autres catastrophes.** Le même principe s’applique aux champs de débris d’une tornade, aux ensevelissements sous avalanche, aux tunnels et galeries de mine effondrés, aux bâtiments endommagés par une inondation, et aux structures remplies de fumée ou de poussière, là où les caméras thermiques ne signalent aucune cible.

**Limites à prévoir.** Le béton armé atténue le signal à 2,4 GHz d’environ dix à vingt décibels pour vingt centimètres. Le système compense avec des fréquences plus basses, davantage de nœuds et une intégration plus longue (chaque doublement du temps d’écoute gagne environ 3 dB de contraste), mais la profondeur et la précision dépendent du site. EyesOfGod complète les chiens de recherche, les outils acoustiques et thermiques ; il ne remplace pas les procédures professionnelles de secours.

### Suivi médical

<img src="assets/readme/medical-fr.png" alt="Suivi médical" width="100%">

Sans aucun contact, le système estime la **fréquence respiratoire et la fréquence cardiaque** à partir du mouvement du thorax, et signale les chutes et les sorties de lit en milieu de soins.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/lungs.png" width="84"><br><b>Respiration sans contact</b><br><sub>6 à 30 cycles par minute</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/heart.png" width="84"><br><b>Pouls et rythme</b><br><sub>48 à 120 battements par minute, comparés à un ÉCG de référence</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/fall.png" width="84"><br><b>Chutes et sorties de lit</b><br><sub>Alertes d’événement pour les lieux de soins</sub></td>
  </tr>
</table>

La détection radio restitue le **mouvement mécanique** du cœur, pas son signal électrique : le rythme est conservé, la forme fine de l’ÉCG ne l’est pas. La précision dépend de la distance, des mouvements et de l’environnement. Il s’agit d’un outil de recherche, **pas d’un dispositif médical certifié**.

### Détection

<img src="assets/readme/detection-fr.png" alt="Détection" width="100%">

Les ondes radio traversent murs, meubles et de nombreux obstacles qui bloquent la lumière. La boîte à outils détecte la présence et le mouvement derrière les murs, compte les personnes par pièce, estime la posture du corps en 17 points clés et met en évidence les événements radio inhabituels.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/wall.png" width="84"><br><b>Présence à travers les murs</b><br><sub>Pénétration par fréquences plus basses pour murs et décombres</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/people.png" width="84"><br><b>Comptage de personnes</b><br><sub>Suivi multi-personnes, environ 3 à 5 par point d’accès</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/pose.png" width="84"><br><b>Posture du corps</b><br><sub>17 points clés à partir des signaux radio</sub></td>
  </tr>
</table>

### Sécurité

<img src="assets/readme/security-fr.png" alt="Sécurité" width="100%">

Un maillage de nœuds couvre un bâtiment comme un périmètre, détecte les mouvements dans les zones interdites, compte les occupants et déclenche des alertes en temps réel. **Aucune image n’est captée et rien d’identifiable n’est enregistré**, et le traitement peut rester entièrement local.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/alert.png" width="84"><br><b>Alertes d’intrusion</b><br><sub>Événements par zone, avec horodatage</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/nocam.png" width="84"><br><b>Ni caméra, ni image</b><br><sub>Respect de la vie privée dès la conception</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/shield.png" width="84"><br><b>Local et auditable</b><br><sub>Open source, fonctionne sur votre propre réseau</sub></td>
  </tr>
</table>

### Version embarquée pour sondes spatiales

<img src="assets/readme/space-fr.png" alt="Version embarquée pour sondes spatiales" width="100%">

Vers Mars, une commande met de trois à vingt-deux minutes à arriver ; vers Voyager 1, plus de vingt-deux heures. En bande X (8,4 GHz), un signal perd plus de 270 dB sur une unité astronomique : une équipe au sol ne peut pas piloter une écoute en temps réel. L’analyse doit se faire **à bord**.

La variante embarquée est un concept de conception visant environ **2 Mo de code et moins de 1 W**. Les mêmes mathématiques de phase et d’amplitude qui lisent un souffle sur Terre peuvent lire une atmosphère ou une croûte de glace par **occultation radio**, et seules les anomalies sont renvoyées vers la Terre.

<table align="center">
  <tr>
    <td align="center" width="33%"><img src="assets/readme/icons/chip.png" width="84"><br><b>Analyse embarquée</b><br><sub>Détection des signaux lents sans contrôle au sol</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/orbit.png" width="84"><br><b>Occultation radio</b><br><sub>Phase du signal à travers atmosphères et glaces</sub></td>
    <td align="center" width="33%"><img src="assets/readme/icons/signal.png" width="84"><br><b>Liaison descendante limitée aux anomalies</b><br><sub>Volume de télémétrie minimal</sub></td>
  </tr>
</table>

---

## Fonctionnement

<p align="center"><img src="assets/vtlo-rf-lab-band.gif" alt="Spectre CSI en direct, cascade, carte des sous-porteuses, tracés des signes vitaux et bilan de liaison (signal illustratif)" width="100%"></p>

1. **Environnement radio.** Chaque paquet Wi-Fi transporte l’information d’état du canal (CSI) : l’amplitude et la phase de chaque sous-porteuse.
2. **Capture.** Un nœud ESP32-S3 transmet le CSI à un serveur de détection.
3. **Nettoyage du signal.** Correction de phase, rejet des valeurs aberrantes, sélection des sous-porteuses, modélisation des zones de Fresnel.
4. **Extraction de caractéristiques.** Un thorax qui bouge de 5 mm à 2,4 GHz décale la phase d’environ 0,5 rad (Δφ = 4π·Δd / λ, avec λ ≈ 12,3 cm), assez pour extraire la respiration et le pouls.
5. **Inférence et sorties.** Présence, signes vitaux, posture et occupation, transmis par REST et WebSocket au client Android et web.

## Spécifications techniques

| Domaine | Spécification |
|---|---|
| **Nœuds de détection** | ESP32-S3 (8 Mo, environ 9 $) · ESP32-S3 SuperMini (4 Mo, environ 6 $) · ESP32-C6 avec module radar FMCW 60 GHz (environ 15 $) · HLK-LD2410, FMCW 24 GHz (environ 3 $). L’ESP32 d’origine et l’ESP32-C3 ne sont pas pris en charge. |
| **Couche radio** | IEEE 802.11n, HT20 · 56 sous-porteuses (52 de données + 4 pilotes) · 2,4 GHz, canaux 1, 6 et 11 · flux CSI à 20 Hz par défaut |
| **Traitement du signal** | Correction de phase SpotFi · rejet des valeurs aberrantes (Hampel) · modélisation des zones de Fresnel · spectrogrammes STFT · sélection des sous-porteuses |
| **Maillage multistatique** | 4 à 6 nœuds, N×(N−1) liaisons · le saut de canal élargit la bande effective de 20 à 60 MHz · environ 3 à 5 personnes par point d’accès |
| **Logiciel** | Espace de travail Rust avec Python v1 · serveur Axum (REST et WebSocket) · inférence ONNX, PyTorch et Candle · client Android et web |
| **Sorties** | Présence et niveau de mouvement · respiration de 6 à 30 par minute · fréquence cardiaque de 48 à 120 bpm · posture en 17 points clés · nombre de personnes |
| **Module de secours** | Détection de survivants, tri de type START, localisation à travers les décombres |
| **Licence** | MIT |

## Ce qu’il peut détecter

| Capacité | Sortie | Usage typique |
|---|---|---|
| Présence | État binaire avec confiance | Sécurité, secours |
| Respiration | 6 à 30 cycles par minute | Secours, médical |
| Fréquence cardiaque | 48 à 120 battements par minute | Médical |
| Mouvement et activité | Niveaux d’activité | Détection, sécurité |
| Chutes | Alertes d’événement | Médical, soins |
| Posture du corps | 17 points clés | Détection |
| Occupation | Personnes par pièce | Sécurité, détection |
| Détection à travers les murs | Présence derrière les murs et les décombres | Secours, détection |
| Recherche de survivants | Marqueurs sur la carte avec profondeur et confiance | Secours |
| Suivi multi-pièces | Localisation sur tout le maillage | Sécurité |

## Ce dépôt

Ce dépôt contient le **client EyesOfGod** et ses visualisations. Le firmware de détection, le serveur et la pile de traitement du signal proviennent du projet open source RuView / WiFi-DensePose (MIT ; voir `NOTICE`).

| Chemin | Contenu |
|---|---|
| `app/` | Client universel Expo / React Native pour Android et le web : vue Live, Observatory, Vault, Convergence, Vitals, Zones, MAT |
| `chambers/` | Visualisations Observatory, Vault et Convergence et leur outil d’assemblage en fichier unique |
| `releases/` | APK Android et version web, avec sommes de contrôle SHA-256 |
| `docs/` | Version web statique servie par GitHub Pages |
| `media/` | Vidéos de présentation (EN et FR) ; `media/Classified/` contient l’archive des films de fiction antérieurs |

### Téléchargements

| Fichier | Taille | Remarques |
|---|---|---|
| [`VTLO_EyesOfGod-android-arm64.apk`](releases/VTLO_EyesOfGod-android-arm64.apk) | 49 Mo | Android 8 ou supérieur, installation manuelle |
| [`VTLO_EyesOfGod-web.zip`](releases/VTLO_EyesOfGod-web.zip) | 3,6 Mo | À décompresser et servir depuis n’importe quel hébergement statique |
| [Application web](https://vtlo.github.io/VTLO_Eyes0fGod/) | n/a | S’exécute dans le navigateur, sans installation |
| [`SHA256SUMS`](releases/SHA256SUMS) | n/a | Sommes de contrôle des fichiers ci-dessus |

### Compiler depuis les sources

```bash
cd chambers && npm install && npm run build      # assemble les visualisations en fichiers uniques hors ligne
cd ../app && npm install
npm run build:web                                  # sortie : app/dist/web
npx expo prebuild --platform android && cd android && ./gradlew assembleRelease
```

Pour utiliser des données en direct, associez votre propre nœud ESP32-S3 dans **Settings** (ou utilisez *Bind a Sensor* dans le Vault).

## Usage responsable

EyesOfGod analyse des signaux radio, y compris ceux de routeurs et d’appareils proches. Il exploite des signaux déjà présents dans l’air, sans déchiffrer ni modifier aucun trafic, mais il peut révéler la présence et l’activité de personnes à travers les murs.

**À n’utiliser que sur des réseaux et des appareils qui vous appartiennent, ou que vous êtes expressément autorisé à surveiller, dans le respect du droit local et de la réglementation sur la vie privée.** Ne l’utilisez pas pour surveiller des personnes à leur insu et sans leur consentement. Les résultats sont probabilistes, et la boîte à outils est un outil de recherche : ce n’est ni un dispositif médical certifié, ni un équipement de secours certifié.

## Médias

- [Vidéo de présentation (français)](media/EyesOfGod_overview_fr.mp4) · [English version](media/EyesOfGod_overview.mp4) : spécifications techniques, capacités de détection, et applications de recherche et sauvetage, médicales, de détection, de sécurité et de sondes spatiales.
- [Archives classifiées](media/Classified/) : films de fiction antérieurs, dont le documentaire et INCIDENT 7-ECHO.

## Licence

MIT. Voir [`LICENSE`](LICENSE) et [`NOTICE`](NOTICE).

<p align="center"><sub>EyesOfGod · par VTLO · <a href="https://github.com/VTLO/VTLO_Eyes0fGod">github.com/VTLO/VTLO_Eyes0fGod</a></sub></p>
