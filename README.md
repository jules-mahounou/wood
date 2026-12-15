# wood

Collecteur **passif** de réseaux Wi-Fi pour **Termux** (Android), avec un
**dashboard temps réel** dans le terminal.

`wood` écoute les *beacons* — les signaux que chaque borne Wi-Fi diffuse en
permanence dans l'air — et enregistre, avec ta position GPS et l'heure :

- le nom du réseau (SSID),
- l'identifiant matériel de la borne (BSSID),
- le canal et la fréquence,
- le type de sécurité (ouvert / WEP / WPA2 / WPA3),
- la puissance du signal (RSSI),
- la **qualité de la position** (précision, âge, source réseau/GPS, vitesse),
- et, depuis la v0.4, les **antennes mobiles** captées (opérateur MCC-MNC, 2G/3G/4G/5G,
  identifiant de cellule, puissance du signal) ainsi que la **trace du parcours**.

Tout est rangé dans une base SQLite locale (`~/.wood/wood.db`). Les bases des versions
précédentes sont mises à niveau automatiquement, sans perte.

> **Cadre légal.** `wood` est 100 % passif : il ne fait que *recevoir* des
> ondes diffusées publiquement, exactement comme ton téléphone quand il liste
> les réseaux disponibles. Il ne se connecte à aucun réseau, ne scanne aucun
> port, n'envoie rien. Seule exception, jamais active par défaut : `--debit`, qui
> télécharge un fichier de test avec **ta** connexion mobile. Il n'inclut volontairement aucune capacité d'intrusion.

## Installation (Termux)

Termux **et** Termux:API doivent venir de **F-Droid** (même source, sinon les
signatures ne correspondent pas et le pont matériel refuse de fonctionner).

```bash
pkg install git -y
git clone https://github.com/jules-mahounou/wood
cd wood
bash install.sh
```

Puis, une seule fois :

1. Installe l'appli compagnon **Termux:API** depuis F-Droid.
2. Autorise la **localisation** pour Termux:API, et **active le GPS**.

## Temps réel (important)

Par défaut Android **bride les scans Wi-Fi** à ~4 toutes les 2 min : le
dashboard semblerait figé. Pour un vrai temps réel, **sans root** :

1. Réglages → À propos → tape 7× sur « Numéro de build » (active le mode dev).
2. Réglages → Système → **Options pour les développeurs**.
3. Désactive **« Limitation de la recherche Wi-Fi »** (*Wi-Fi scan throttling*).

Après ça, `wood` rafraîchit en continu. (Certaines surcouches constructeur
cachent ce réglage ; sans lui, le plafond des 4 scans / 2 min s'applique, et
le vrai sniffing continu demanderait le root + une puce compatible.)

## Utilisation

| Commande            | Rôle                                                         |
|---------------------|--------------------------------------------------------------|
| `wood`              | **dashboard temps réel** (bornes triées par signal, live)    |
| `wood --open`       | dashboard, seulement les réseaux ouverts                     |
| `wood --ch 6`       | dashboard, seulement le canal 6                              |
| `wood --gps`        | dashboard, position GPS si disponible (repli réseau), garde le téléphone éveillé |
| `wood --route`      | dashboard + **état de la route** (vibrations), téléphone calé, en roulant |
| `wood --debit 100`  | dashboard + **débit mobile**, un test tous les 250 m, 100 Mo par jour au plus |
| `wood --gps --route --debit` | **tout en une commande**                            |
| `wood signal`       | **signalement** photo + position (choix du type à l'écran)    |
| `wood signal dechet --note "…"` | signalement direct : dechet, inondation, route, eclairage, caniveau, autre |
| `wood signalements` | liste des signalements enregistrés                           |
| `wood --wake`       | dashboard, garde le téléphone éveillé (écran éteint)          |
| `wood --sans-cell`  | dashboard, sans relever les antennes mobiles                 |
| `wood scan`         | un scan unique immédiat, l'affiche et l'enregistre           |
| `wood stats`        | bilan : bornes uniques, répartition par sécurité, top bornes |
| `wood channels`     | histogramme d'occupation des canaux                          |
| `wood twins`        | détecte les SSID portés par plusieurs bornes (evil twin)     |
| `wood track <BSSID>`| suit le signal d'une borne précise (plus fort = plus proche) |
| `wood map`          | génère une carte HTML des bornes géolocalisées               |
| `wood export csv`   | exporte la base (`csv`, `json` ou `gpx`)                      |
| `wood export gidat` | export **pseudonymisé et incrémental** pour GIDAT-BJ          |
| `wood push`         | exporte et **envoie** les nouveaux relevés à GIDAT (via SSH)  |
| `wood auto on`      | envoi **automatique** quotidien (en Wi-Fi et en charge)        |
| `wood auto status`  | état de l'envoi automatique + journal (`off` pour l'arrêter)  |
| `wood upgrade`      | met à jour wood depuis GitHub (git pull + réinstallation)    |

Après la première installation, plus besoin de refaire `git pull` à la main :
un simple `wood upgrade` (ou `wood update`) récupère la dernière version.

### Constructeurs (OUI)

La colonne **Borne** affiche le constructeur quand le préfixe de la MAC (OUI)
est connu, sinon la MAC brute. Pour enrichir la reconnaissance, dépose un
fichier `~/.wood/oui.csv` au format `AABBCC,Constructeur` (une ligne par OUI).

### Position : réseau ou GPS

Par défaut, `wood` utilise le positionnement **réseau** (rapide, ne bloque jamais le scan,
précision souvent de 20 à plusieurs centaines de mètres). Avec `wood --gps`, il lit la
**dernière position GPS connue** : c'est immédiat et bien plus précis, **à condition que le
GPS du téléphone travaille** (par exemple une appli de navigation ouverte pendant le trajet).
Sinon il se replie sur le réseau. Chaque relevé garde sa précision, sa source et l'âge de la
position : `wood stats` affiche la qualité obtenue.

### Export GIDAT

`wood export gidat` écrit dans `~/.wood/gidat/` uniquement les **nouveaux** relevés
géolocalisés depuis le dernier export, minimisés **sur le téléphone** :

- le BSSID est remplacé par un pseudonyme HMAC-SHA256 (clé secrète locale
  `~/.wood/gidat.key`, à ne jamais partager) : on peut compter les bornes et suivre leur
  évolution sans pouvoir les identifier ;
- le SSID n'est jamais exporté (seulement « masqué : oui / non ») ;
- les antennes mobiles et la trace du parcours sont incluses.

`wood export gidat --tout` réexporte tout depuis le début.

`wood push` fait l'export **et** l'envoie au serveur GIDAT par SSH (hôte `gidat` de
`~/.ssh/config`, modifiable avec la variable `WOOD_GIDAT_HOTE`). Les exports envoyés sont
rangés dans `~/.wood/gidat/envoyes/` ; un envoi raté reste en attente et sera retenté au
prochain `wood push`. Le serveur ignore les relevés déjà reçus.

### Signalements

`wood signal` ouvre un choix à l'écran (déchets, inondation, route dégradée, éclairage,
caniveau, autre), demande une note facultative, prend la position puis une photo avec la
caméra arrière. La photo est réduite à 1600 px et ses métadonnées sont retirées (si Pillow
est installé). **Cadre l'objet signalé, pas les personnes ni les plaques d'immatriculation.**
Le signalement part vers GIDAT au prochain `wood push`.

Il faut autoriser la **caméra** pour Termux:API (Réglages Android → Applications →
Termux:API → Autorisations).

Astuce : un raccourci sur l'écran d'accueil avec **Termux:Widget** (`~/.shortcuts/signaler`
contenant `wood signal`) permet de signaler en un geste.

### État des routes

`wood --route` mesure les vibrations toutes les 3 s (accéléromètre) : l'écart-type de
l'accélération, en m/s², insensible à l'orientation du téléphone. Les mesures n'ont de sens
**qu'en roulant, téléphone calé** (support de guidon, poche fermée). GIDAT ne garde que les
mesures prises entre 10 et 90 km/h et compare les tronçons entre eux.

### Débit mobile

`wood --debit [Mo]` teste le débit descendant de ta connexion mobile. **C'est la seule option de
wood qui consomme ton forfait** :

- un test par tranche de **250 m** parcourus : 5 Mo ou 4 s au maximum ;
- un **plafond par jour** (100 Mo par défaut, soit au moins 20 tests ; `--debit 300` pour 300 Mo) ;
- **jamais à travers un Wi-Fi** : si le téléphone est connecté à une borne, wood attend. Laisse le
  Wi-Fi **allumé mais non connecté**, pour que le scan des bornes continue ;
- un test **sans débit est gardé seulement s'il est encadré par deux tests réussis** dans la même
  session : c'est ce qui révèle les zones blanches, sans les confondre avec un forfait épuisé.
  Commence et termine donc ton parcours là où Internet fonctionne.

En double SIM, seul l'opérateur qui porte les **données mobiles** est testé. Pour comparer,
change de SIM de données dans les réglages Android, relance wood et refais le parcours.

Le fichier de test vient de Cloudflare (`speed.cloudflare.com`, modifiable avec
`WOOD_DEBIT_HOTE`). L'opérateur est déduit de ton adresse publique via RIPEstat. Ces deux
services voient donc ton adresse IP ; wood ne l'enregistre pas et ne l'exporte pas.

### Envoi automatique

`wood auto on` crée une clé SSH dédiée (`~/.ssh/wood_push`, sans passphrase) et programme un
envoi quotidien **uniquement en Wi-Fi et en charge**. La commande affiche la ligne à ajouter sur
le serveur : elle limite cette clé à la seule commande `ingest-wood` (pas de shell, pas de
redirection). Si le téléphone est perdu, il suffit de supprimer cette ligne sur le serveur.

Pour collecter écran éteint (automatique avec `--gps` ou `--wake`) :

```bash
termux-wake-lock
wood
```

## Note technique

Capter le **trafic réel** (mode *monitor*, façon Wireshark) demanderait le
**root** + une puce compatible ou un adaptateur Wi-Fi USB externe — hors
périmètre de ce projet, qui reste volontairement passif et légal.
