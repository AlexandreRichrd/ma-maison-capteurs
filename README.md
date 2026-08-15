# Firmware des capteurs température et humidité

Firmware ESPHome pour des capteurs domestiques à base d'ESP32-C3 et de SHT41.
Chaque capteur mesure température et humidité, puis publie ses valeurs en MQTT
sur le réseau local.

Ce dépôt ne contient que le code embarqué. La collecte et la consultation des
mesures relèvent d'un autre projet ; le seul contrat entre les deux est la
convention de nommage des sujets MQTT décrite plus bas.

## Matériel

| Élément | Rôle |
|---|---|
| ESP32-C3 SuperMini | Microcontrôleur WiFi 2,4 GHz, 3,3 V |
| SHT41 (module Qwiic) | Température ±0,2 °C, humidité ±1,8 % |

Câblage I2C :

| ESP32-C3 | SHT41 |
|---|---|
| 3V3 | VIN |
| GND | GND |
| GPIO8 | SDA |
| GPIO9 | SCL |

Les résistances de pull-up sont intégrées au module SHT41, rien à ajouter.
GPIO8 et GPIO9 sont des broches de démarrage : elles doivent être au niveau
haut au reset, ce que les pull-ups garantissent.

## Structure

```
.
├── README.md
├── requirements.txt
├── secrets.yaml.example
├── secrets.yaml          # non versionné
└── capteur-salon.yaml
```

## Installation

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Copier `secrets.yaml.example` vers `secrets.yaml` et renseigner les valeurs.
Générer le mot de passe OTA avec `openssl rand -base64 24`.

Le SSID doit être celui de la bande 2,4 GHz : l'ESP32-C3 ne gère pas le 5 GHz.

## Téléversement

Premier flash par USB, avec un câble data :

```bash
esphome run capteur-salon.yaml
```

Les mises à jour suivantes passent par le réseau (OTA), sans câble. Le mot de
passe OTA étant inscrit dans le firmware compilé, le modifier impose un
reflash par USB.

Suivre les logs d'un capteur déjà en service :

```bash
esphome logs capteur-salon.yaml
```

## Sujets MQTT

Chaque capteur publie sous `capteurs/<device_name>/` :

| Sujet | Contenu |
|---|---|
| `temperature` | Degrés Celsius, 2 décimales |
| `humidite` | Pourcentage d'humidité relative |
| `rssi` | Puissance du signal WiFi (dBm) |
| `uptime` | Secondes depuis le démarrage |
| `statut` | `en_ligne` / `hors_ligne` (retenu) |

Le sujet `statut` s'appuie sur le *last will* MQTT : le broker publie
`hors_ligne` de lui-même si un capteur disparaît sans se déconnecter
proprement. C'est ce qui permet de distinguer un capteur muet d'une
température qui n'a pas bougé.

Vérification depuis un poste du réseau :

```bash
mosquitto_sub -h <ip_du_broker> -t 'capteurs/#' -v
```

## Cadence de mesure

Le SHT41 mesure toutes les 20 secondes. Un filtre médian sur trois valeurs
écarte les mesures aberrantes isolées et publie une valeur par minute.

## Ajouter un capteur

Copier un fichier existant et modifier les deux premières lignes :

```yaml
substitutions:
  device_name: capteur-bureau
  lieu: Bureau
```

Les sujets MQTT en découlent automatiquement, aucune autre modification n'est
nécessaire.

## Dépannage

**Aucun périphérique détecté au flash** — vérifier qu'il s'agit d'un câble
data et non d'un câble de charge (`ls /dev/tty.usb*`). Sinon, maintenir BOOT,
appuyer brièvement sur RESET, relâcher BOOT.

**Aucun périphérique I2C trouvé** — SDA et SCL inversés, ou capteur non
alimenté. Mesurer 3,3 V entre VIN et GND. Le SHT41 répond à l'adresse 0x44.

**WiFi jamais connecté** — SSID de la bande 5 GHz, ou différence de casse
entre le SSID renseigné et le réseau réel.

**WiFi connecté mais pas le broker** — pare-feu de la machine hébergeant
Mosquitto, ou broker configuré pour n'écouter que sur `localhost`.

## Sécurité

`secrets.yaml` contient les identifiants WiFi et OTA. Le placer dans
`.gitignore`, ainsi que `.esphome/` (cache de compilation, plusieurs centaines
de Mo) et `venv/`.