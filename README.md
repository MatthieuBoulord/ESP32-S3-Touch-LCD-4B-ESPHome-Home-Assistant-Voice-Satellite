# ESP32-S3-Touch-LCD-4B — ESPHome Home Assistant Voice Satellite

> Réalisé avec [Claude Sonnet 4.6](https://www.anthropic.com) (Anthropic)

<img src="270px-ESP32-S3-Touch-LCD-4B-inter001.jpg" width="270" alt="Waveshare ESP32-S3-Touch-LCD-4B"/>

Carte constructeur : [Waveshare ESP32-S3-Touch-LCD-4B Wiki](https://www.waveshare.com/wiki/ESP32-S3-Touch-LCD-4B)

---

## Description

Configuration ESPHome complète transformant la carte **Waveshare ESP32-S3-Touch-LCD-4B** en satellite vocal Home Assistant avec interface tactile LVGL. Le device écoute en permanence un wake word, transmet la voix au pipeline HA (STT + LLM + TTS) et affiche l'état en temps réel sur l'écran 480×480.

---

## Matériel

| Composant | Détail |
|---|---|
| SoC | ESP32-S3, 240 MHz, 16 MB flash, PSRAM octal 80 MHz |
| Écran | ST7701S 480×480, interface RGB 16-bit |
| Tactile | GT911 (I2C) |
| Codec speaker | ES8311 DAC (I2C 0x18) |
| Codec micro | ES7210 ADC (I2C 0x40) |
| IO expander | TCA9554 (PCA9554, I2C 0x20) |
| Bus I2S partagé | BCLK=GPIO16, WS=GPIO7, MCLK=GPIO5 |
| Speaker data | DOUT=GPIO6 |
| Micro data | DIN=GPIO15 |
| Rétroéclairage | GPIO4 (LEDC, active-low) |
| Bouton Vol Down | GPIO0 (pull-up interne) |
| Bouton Vol Up | TCA9554 EXIO4 |
| Ampli speaker | TCA9554 EXIO3 |
| SPI init écran | TCA9554 EXIO0 (CS), EXIO1 (MOSI), EXIO2 (CLK) |

---

## Fonctionnalités

### Interface tactile LVGL
- **Page principale** : heure (NTP via HA), indicateur WiFi, état du satellite, arc de volume, bouton Paramètres
- **Page paramètres** : luminosité (slider), sensibilité wake word, délai de veille écran (Jamais / 1 min / 5 min / 30 min), sélecteur de langue, informations réseau (SSID + IP)
- **Barre d'écoute animée** : barre bleue pulsée en bas d'écran pendant la détection et l'écoute vocale
- **Mise en veille** : extinction automatique de l'écran après timeout configurable ; réveil sur toucher ou détection de wake word

### Satellite vocal
- **Wake words** : Hey Jarvis / Okay Nabu (micro_wake_word embarqué)
- **STT** : faster-whisper (local, via HA)
- **Agent de conversation** : configurable — Home Assistant intégré ou LLM local (Ollama, etc.)
- **TTS** : Piper (local, via HA)
- **Réveil automatique de l'écran** à la détection du wake word

### Contrôle du volume
- Bouton physique Vol Down (GPIO0) et Vol Up (TCA9554 EXIO4)
- Synchronisation bidirectionnelle avec Home Assistant

### Contrôle Home Assistant
| Entité | Type | Description |
|---|---|---|
| Volume | Number (slider) | Réglage du volume speaker (10–100 %) |
| Langue | Select | Basculement Français / English |
| Ecran tactile | Switch | Active/désactive les événements tactiles |
| Microphone | Switch | Active/désactive le wake word et l'écoute |
| Display Backlight | Light | Contrôle la luminosité depuis HA |

### Internationalisation
- Interface bilingue **Français / Anglais** (basculement en temps réel)
- Choix persistant entre les redémarrages
- Tous les états vocaux traduits : En veille / Standby, En écoute / Listening, Répond / Answering, etc.

---

## Installation

### Prérequis
- [ESPHome](https://esphome.io) ≥ 2026.4.x
- Home Assistant avec add-on ESPHome
- Pipeline vocal configuré dans HA (faster-whisper + Piper)

### Flasher le firmware

```bash
esphome run smart86.yaml
```

Ou via l'interface web ESPHome de Home Assistant : ajouter le fichier `smart86.yaml` et lancer la compilation/flash OTA.

### Configuration WiFi

Éditer `smart86.yaml` :

```yaml
wifi:
  ssid: "votre_ssid"
  password: "votre_mot_de_passe"
```

### Configuration du pipeline vocal dans HA

1. **Paramètres → Voice assistants → + Ajouter**
2. STT : `faster-whisper` (langue : français)
3. TTS : `piper` (voix : fr_FR, tom medium)
4. Agent de conversation : `Home Assistant` pour commandes domotiques, ou `Ollama` pour conversation libre
5. Dans la fiche ESPHome du device → section **Configuration** → sélectionner le pipeline créé

---

## Fonctionnement

### Cycle vocal
```
Veille
  └─► Wake word détecté (Hey Jarvis / Okay Nabu)
        └─► Écran allumé + barre animée
              └─► STT : écoute et transcription
                    └─► Agent HA / LLM : traitement de l'intention
                          └─► TTS : synthèse vocale + lecture
                                └─► on_idle : retour en veille + wake word redémarré
```

### Gestion du bus I2S partagé
Le micro (ES7210) et le speaker (ES8311) partagent le même bus I2S. ESPHome gère la commutation :
- Wake word actif → mic utilise le bus
- TTS en lecture → micro_wake_word stoppé, speaker prend le bus
- Speaker terminé (`on_idle`) → bus libéré, micro redémarre

### Veille écran
La veille s'active après le timeout configuré (défaut : 1 min). L'écran se réveille sur :
- Toucher de l'écran
- Détection d'un wake word (réveil silencieux, sans interaction tactile nécessaire)

### Bugs ESPHome contournés
Deux bugs ESPHome affectent les boards avec SPI sur IO expander PCA9554/TCA9554 :

1. **Bug SPI + expander** : `validate_hw_pins()` retourne vrai pour les pins PCA9554 → Hardware SPI sélectionné alors qu'il ne peut pas piloter un IO expander.
   - Fix : `interface: software` sur le bloc SPI

2. **PCA9554 `setup()` remet tous les pins en INPUT** : écrase la config OUTPUT posée par le composant SPI (priorité 600 > 250).
   - Fix : appel explicite de `->setup()` sur chaque pin SPI PCA9554 en début de `on_boot`

---

## Structure du projet

```
ESP32-S3-Touch-LCD-4B/
├── smart86.yaml                          # Configuration ESPHome complète
├── README.md                             # Ce fichier
└── 270px-ESP32-S3-Touch-LCD-4B-inter001.jpg
```

---

## Fichier de configuration

Le fichier [`smart86.yaml`](smart86.yaml) contient l'intégralité de la configuration : affichage LVGL, audio I2S, wake word, voice assistant, IO expander, rétroéclairage, capteurs WiFi, entités Home Assistant.

---

## Licence

[MIT License](LICENSE) — Copyright (c) 2026 Matthieu Boulord

---

*Projet développé en collaboration avec Claude Sonnet 4.6 — Anthropic*
