# Distributed embedded system — battery monitoring & motor control

![Embedded C](https://img.shields.io/badge/-Embedded_C-3b5bdb?style=flat) ![STM32 HAL](https://img.shields.io/badge/-STM32_HAL-3b5bdb?style=flat) ![I2C](https://img.shields.io/badge/-I2C-3b5bdb?style=flat) ![UART](https://img.shields.io/badge/-UART-3b5bdb?style=flat) ![PWM](https://img.shields.io/badge/-PWM-3b5bdb?style=flat) ![Timers](https://img.shields.io/badge/-Timers-3b5bdb?style=flat)

🇬🇧 English · [🇫🇷 Version française](#-version-française)

**Context** — ENISo semester project — team of 4, my part: STM32

Two STM32 boards measure the battery and drive a DC motor, adapting power to the battery state.

**Code in this repository:** `firmware/motor-node` — my motor firmware (developed and tested on an STM32F407 Discovery): direction control of the L298N, speed through TIM1 PWM with a potentiometer set-point (ADC), RPM measured with TIM2, status over UART. The battery node relies on the open-source *STM32_INA219_Library* by Brandon Thibeaux (GitHub); that library has no licence file, so it is credited here and not redistributed.

### Problem
Protect the battery: reduce motor power automatically when the charge gets low or critical.

### Architecture
![architecture](docs/architecture.svg?v=55fd72e6)

`INA219 (I2C)` → `STM32F407: V, I, P, SOC` → `OK / LOW / CRITICAL` → `STM32F446` → `L298N via TIM1 PWM` → `RPM: FC-33 + TIM2`

### My contribution
- STM32F407: INA219 over I2C — voltage, current, power, state of charge
- STM32F446: L298N motor driver via TIM1 PWM, speed (RPM) via FC-33 sensor and TIM2
- Battery-state logic OK / LOW / CRITICAL adapting motor power
- Reliability: I2C retries, range checks, timer-driven sampling
- Team system also includes a Raspberry Pi (object detection) and an ESP32 web gateway (teammates' parts)

### Tech stack
`Embedded C` · `STM32 HAL` · `I2C` · `UART` · `PWM` · `Timers` · `ADC`

### Repository content
- `firmware/motor-node/`

---

## 🇫🇷 Version française

### Système embarqué distribué — surveillance batterie & contrôle moteur

**Contexte** — Projet ENISo — équipe de 4, ma partie : STM32

Deux cartes STM32 mesurent la batterie et pilotent un moteur, en adaptant la puissance à l'état de la batterie.

**Code de ce dépôt :** `firmware/motor-node` — mon firmware moteur (développé et testé sur STM32F407 Discovery) : sens de rotation du L298N, vitesse par PWM (TIM1) avec consigne par potentiomètre (ADC), mesure des tr/min par TIM2, état envoyé en UART. Le nœud batterie s'appuie sur la bibliothèque open source *STM32_INA219_Library* de Brandon Thibeaux (GitHub) ; elle n'a pas de licence, elle est donc citée ici et non recopiée.

### Problème
Protéger la batterie : réduire automatiquement la puissance du moteur quand la charge devient basse ou critique.

### Architecture
![architecture](docs/architecture.svg?v=55fd72e6)

`INA219 (I2C)` → `STM32F407: V, I, P, SOC` → `OK / LOW / CRITICAL` → `STM32F446` → `L298N via TIM1 PWM` → `RPM: FC-33 + TIM2`

### Ma contribution
- STM32F407 : INA219 en I2C — tension, courant, puissance, état de charge
- STM32F446 : driver moteur L298N par PWM (TIM1), vitesse (tr/min) par capteur FC-33 et TIM2
- Logique d'état batterie OK / LOW / CRITICAL qui adapte la puissance du moteur
- Fiabilité : reprises I2C, contrôles de plage, échantillonnage piloté par timer
- Le système d'équipe comprend aussi un Raspberry Pi (détection d'objets) et une passerelle web ESP32 (parties de mes coéquipiers)

### Technologies
`Embedded C` · `STM32 HAL` · `I2C` · `UART` · `PWM` · `Timers` · `ADC`

### Contenu du dépôt
- `firmware/motor-node/`

---

**Manel BEN ABDALLAH** · [LinkedIn](https://www.linkedin.com/in/manel-ben-abdallah) · manelbenabdallah.pro@gmail.com
