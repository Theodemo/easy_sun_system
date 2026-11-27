# EasySunSystem

*[English version](README.md)*

Monitoring d'une centrale solaire EasySunSystem via une interface web sur Raspberry Pi.

Le système lit les données de l'onduleur en Modbus (RS485), les stocke en SQLite, et sert une interface web accessible depuis n'importe quel navigateur.

![Production](assets/img/production.png)
![Consommation](assets/img/consumtion.png)
![Interface](assets/img/main.png)

---

## Démarrage rapide (sans matériel)

Le mode simulation permet de tester l'application sans être connecté à une centrale :

```bash
# Installer les dépendances
pip install -r requirements.txt

# Lancer en mode simulation
python app.py --simulate -p 5000
```

Ouvrir http://localhost:5000 dans le navigateur. Trois jours de données simulées sont pré-générés au démarrage (courbe solaire réaliste, consommation variable, charge et décharge de la batterie).

Options :
```bash
python app.py --simulate -p 5000     # Mode simulation, port 5000 (développement local)
python app.py --simulate             # Mode simulation, port 80 (nécessite sudo)
python app.py                        # Mode réel (Raspberry Pi, connexion Modbus)
```

---

## Installation sur Raspberry Pi

### Matériel nécessaire

- Raspberry Pi 3B+ ou plus récent (Wi-Fi intégré)
- Adaptateur USB vers RS485
- Câble RS485 vers l'onduleur
- Alimentation Raspberry Pi
- Carte microSD (8 Go minimum)

### Étape 1 : préparer la carte SD

1. Télécharger [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
2. Flasher **Raspberry Pi OS Lite (64-bit)** sur la carte SD
3. Dans les paramètres avancés de l'imager, activer SSH et définir un mot de passe

### Étape 2 : installer le projet

Connecter le Raspberry Pi en Ethernet (ou en SSH via le réseau local), puis :

```bash
# Cloner le projet
git clone https://github.com/Theodemo/easy_sun_system.git
cd easy_sun_system

# Lancer l'installation automatique
sudo bash setup_rpi.sh
```

Le script `setup_rpi.sh` fait tout automatiquement :
- Met à jour le système
- Installe hostapd, dnsmasq et les dépendances Python
- Configure le point d'accès Wi-Fi (SSID : **EasySunSystem**)
- Configure le portail captif (redirection automatique)
- Active les services systemd pour le démarrage automatique
- Redémarre le Raspberry Pi

### Étape 3 : branchements

1. Brancher l'adaptateur USB-RS485 sur le Raspberry Pi
2. Connecter le câble RS485 entre l'adaptateur et le port Modbus de l'onduleur
3. Alimenter le Raspberry Pi

Le système démarre automatiquement.

---

## Première connexion

### 1. Se connecter au Wi-Fi de la centrale

Depuis un téléphone ou un ordinateur :

| | |
|---|---|
| **Réseau Wi-Fi** | `EasySunSystem` |
| **Mot de passe** | `easysunsystem` |

### 2. Accéder à l'interface

Une fenêtre **« Se connecter au réseau »** apparaît automatiquement sur le téléphone. Elle ouvre directement l'interface de monitoring.

Si elle n'apparaît pas, ouvrir n'importe quel site dans le navigateur (par exemple google.com) : la redirection est automatique.

En dernier recours, aller à : `http://192.168.0.254`

### 3. Configurer le Wi-Fi de la box (optionnel)

Pour accéder à l'interface depuis votre réseau domestique :

1. Aller dans l'onglet **Paramètres**
2. Entrer le nom et le mot de passe du Wi-Fi de votre box
3. Cliquer sur **Configurer**
4. Le Raspberry Pi se connectera à votre box au prochain redémarrage
5. Son adresse IP sur votre réseau s'affichera dans la page Paramètres

---

## Interface web

### Temps réel

Affiche les données en direct de la centrale :
- Tension des panneaux solaires (V)
- Puissance solaire (W)
- Tension et charge de la batterie (V / %)
- Puissance consommée (W)

Les données se rafraîchissent toutes les 30 secondes.

### Historique

Graphiques de production et de consommation sur une période choisie :
- Sélecteur de dates (début / fin)
- Zoom et navigation dans les graphiques
- Total produit et consommé en kWh

Les données sont enregistrées toutes les 3 minutes et conservées pendant 1 an.

### Paramètres

- Configuration du Wi-Fi de la box
- Mise à jour de la date et de l'heure du système
- Effacement des données historiques

---

## Architecture du projet

```
easy_sun_system/
  app.py                    # Point d'entrée (--simulate pour le mode simulation)
  config.py                 # Configuration centralisée
  setup_rpi.sh              # Script d'installation Raspberry Pi
  requirements.txt          # Dépendances Python
  easysun/
    __init__.py             # App factory Flask
    routes/
      pages.py              # Pages HTML (tableau de bord, historique, paramètres)
      api.py                # API JSON (données temps réel, graphiques)
      system.py             # API système (Wi-Fi, heure, données)
    services/
      reader.py             # Interface abstraite (réel / simulation)
      modbus_service.py     # Communication Modbus RS485
      simulator.py          # Simulation solaire réaliste
    database/
      db.py                 # Gestion des connexions SQLite
      repository.py         # Sauvegarde, requêtes, calcul de l'énergie
    models/
      registers.py          # Table des registres Modbus
    utils/
      validation.py         # Validation des entrées utilisateur
      network.py            # Configuration Wi-Fi, détection de l'IP
    tasks/
      scheduler.py          # Tâches de fond (sauvegarde, nettoyage)
  templates/                # Templates HTML Jinja2
  static/
    css/main.css            # Styles (thème sombre, responsive)
    js/                     # JavaScript (vanilla, sans jQuery)
    vendor/                 # Chart.js
  config/                   # Fichiers de configuration du Raspberry Pi
  tests/                    # Tests unitaires (pytest)
```

La base SQLite (`data.db`) est créée automatiquement au premier démarrage.

---

## Développement

### Lancer les tests

```bash
python -m pytest tests/ -v
```

### Variables d'environnement

| Variable | Description | Défaut |
|----------|-------------|--------|
| `EASYSUN_SIMULATION` | Mode simulation (`true`/`false`) | `false` |
| `EASYSUN_MODBUS_PORT` | Port série Modbus | `/dev/ttyUSB0` |
| `EASYSUN_SLAVE_ADDR` | Adresse esclave Modbus | `4` |
| `EASYSUN_BAUDRATE` | Vitesse Modbus | `19200` |
| `EASYSUN_PORT` | Port du serveur web | `80` |
| `EASYSUN_SAVE_INTERVAL` | Intervalle de sauvegarde (secondes) | `180` |
| `EASYSUN_RETENTION_DAYS` | Durée de conservation des données (jours) | `365` |

### Commandes systemd utiles

```bash
sudo systemctl status easy_sun.service      # Statut de l'application
sudo systemctl restart easy_sun.service     # Redémarrer l'application
sudo systemctl stop easy_sun.service        # Arrêter l'application
journalctl -u easy_sun.service -f           # Voir les logs en direct
```

---

## Contact

Auteur : **Théo de Morais**
Création : août 2023
