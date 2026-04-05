# 🌐 Internet of Things (IoT) — Architectures & Sécurité

> Projet · Aminata Diallo & Elhadji Abdou Boye · Master 1 Cybersécurité & Science des Données · Université Paris 8 · 2025–2026

---

## 🎯 Objectif

Présentation approfondie des **architectures IoT**, protocoles de communication, enjeux de sécurité et cas d'usage dans les systèmes embarqués et connectés.

---

## 📋 Contenu

### 1. Architecture IoT

```
┌─────────────────────────────────────────┐
│           Applications & Services       │  ← Couche applicative
├─────────────────────────────────────────┤
│        Plateforme Cloud / Middleware    │  ← Couche traitement
├─────────────────────────────────────────┤
│         Réseau & Communication          │  ← Couche réseau
├─────────────────────────────────────────┤
│         Capteurs & Actionneurs          │  ← Couche perception
└─────────────────────────────────────────┘
```

### 2. Protocoles de communication

| Protocole | Cas d'usage | Portée |
|---|---|---|
| **MQTT** | Domotique, monitoring | LAN / Internet |
| **CoAP** | Objets contraints | LAN |
| **Zigbee** | Domotique, industrie | ~100m |
| **LoRaWAN** | Smart city, agriculture | ~15km |
| **BLE** | Wearables, médical | ~10m |
| **NB-IoT** | Compteurs, trackers | National |

### 3. Enjeux de sécurité IoT

#### Surfaces d'attaque
- **Firmware** : code non chiffré, backdoors constructeur
- **Communication** : protocoles non sécurisés, absence de TLS
- **Authentification** : mots de passe par défaut, absence de certificats
- **Mise à jour** : OTA non signées, absence de vérification d'intégrité

#### Attaques courantes
- Botnet Mirai (DDoS massif via caméras IP compromises)
- Attaques man-in-the-middle sur MQTT non sécurisé
- Replay attacks sur protocoles sans nonce
- Attaques physiques sur composants embarqués

#### Contre-mesures
```
✅ Chiffrement TLS/DTLS pour les communications
✅ Authentification mutuelle par certificats
✅ Mise à jour sécurisée (OTA signées)
✅ Segmentation réseau (VLAN IoT isolé)
✅ Principle of least privilege
✅ Monitoring et détection d'anomalies
```

### 4. Cas d'usage

| Domaine | Application |
|---|---|
| **Smart City** | Éclairage intelligent, gestion des déchets, parking |
| **Industrie 4.0** | Maintenance prédictive, jumeaux numériques |
| **Santé** | Monitoring patient, dispositifs connectés |
| **Agriculture** | Irrigation intelligente, capteurs sols |
| **Énergie** | Compteurs intelligents, gestion réseau électrique |

---

## 🛠️ Technologies abordées

```
Raspberry Pi / Arduino   — prototypage embarqué
MQTT Broker (Mosquitto)  — messaging IoT
Node-RED                 — orchestration flux IoT
AWS IoT / Azure IoT Hub  — plateformes cloud
Wireshark                — analyse protocoles réseau
```

---

## 👩‍💻 Auteures

**Aminata Diallo** & **Elhadji Abdou Boye**  
Master 1 Cybersécurité & Science des Données — Université Paris 8  
📧 aminatadiallopro10@gmail.com
