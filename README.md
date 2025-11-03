# 🔐 Seguridad en Capa 2 - Cisco Packet Tracer

## 📘 Descripción General
Este proyecto implementa medidas de seguridad en switches Cisco utilizando **Cisco Packet Tracer**.  
El objetivo es proteger la red frente a ataques comunes en la capa 2 mediante configuraciones seguras de VLANs, troncales, y puertos.

---

## ⚙️ Configuraciones principales

### 🧩 Parte 1: Crear un troncal seguro
- Configuración de enlaces troncales entre SW1 y SW2.  
- VLAN nativa: 100  
- Desactivación de DTP con `switchport nonegotiate`.

### 🔒 Parte 2: Puertos no utilizados
- Asignación de los puertos inactivos a la **VLAN 999 (BlackHole)**.  
- Puertos apagados (`shutdown`).

### 🔐 Parte 3: Seguridad en los puertos
- Activación de **Port Security**.
- Máximo de 4 direcciones MAC por puerto.
- Direcciones MAC sticky.
- Violación configurada en modo `restrict`.
- Dirección MAC estática en F0/1.

### 📡 Parte 4: Inspección DHCP
- Activación de **DHCP Snooping**.  
- VLANs monitoreadas: 10, 20, 99.  
- Puertos troncales configurados como **trust**.  
- Límite de paquetes DHCP: 5 por segundo.

### 🌐 Parte 5: Rapid PVST, PortFast y BPDU Guard
- Activación de **spanning-tree mode rapid-pvst**.  
- `spanning-tree portfast` habilitado por defecto.  
- `bpduguard enable` en puertos de acceso.

---

## 💡 Objetivo
Reforzar la seguridad de la red mediante buenas prácticas de configuración en switches, evitando ataques como:
- **DHCP Spoofing**
- **MAC Flooding**
- **BPDU Attacks**

