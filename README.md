# Hackintosh : X570 AORUS ELITE, Ryzen 9 5950X, RX 6600 XT

L'EFI OpenCore de mon PC, que j'ai utilisée sous macOS 26 (Tahoe) avec le SMBIOS `MacPro7,1`. J'ai retiré mes numéros de série : **il faut générer les tiens avant de te connecter à un compte Apple**.

> **English:** this is the OpenCore EFI from my PC (Gigabyte X570 AORUS ELITE, Ryzen 9 5950X, RX 6600 XT), used with macOS 26 (Tahoe). The SMBIOS identifiers are placeholders, so **generate your own before signing in to any Apple service** ([steps here](#avant-de-démarrer), in French). If your CPU doesn't have 16 cores, you also need to change the core count patches.

## Ma config

| Composant | Modèle |
|---|---|
| Carte mère | Gigabyte X570 AORUS ELITE (BIOS F40 actuellement) |
| Processeur | AMD Ryzen 9 5950X, 16 cœurs / 32 threads |
| Carte graphique | AMD Radeon RX 6600 XT 8 Go (`1002:73FF`) |
| Mémoire | 64 Go DDR4-3600, 4 x 16 Go Corsair `CMW16GX4M1Z3600C18` |
| Réseau 10 GbE | Marvell AQtion (`1D6A:07B1`), carte PCIe |
| Réseau intégré | Intel I211 (`8086:1539`) |
| Audio intégré | Realtek ALC1200 (`10EC:0B00`) |
| SSD | Crucial P5 Plus 1 To, WD SN5000S 1 To |

## Ce qui est configuré

| Élément | Comment |
|---|---|
| Processeur | Patches AMD Vanilla, réglés sur 16 cœurs |
| Carte graphique | Pilote natif de macOS, WhateverGreen et `agdpmod=pikera` |
| Réseau 10 GbE | `ForceAquantiaEthernet` et les patches AQtion de CaseySJ |
| SATA | `CtlnaAHCIPort.kext` |
| NVMe | `NVMeFix.kext` |
| Capteurs CPU et GPU | `SMCAMDProcessor`, `SMCRadeonSensors` |
| USB | `UTBDefault`, une carte générique qui n'est pas faite pour cette carte mère |

Le son de la carte mère et la prise réseau Intel I211 ne sont pas configurés. Pour le son, j'utilisais un casque USB (Logitech PRO X 2 LIGHTSPEED), qui n'a pas besoin de kext. Pour le réseau, il y a la carte 10 GbE.

Les patches du noyau couvrent aussi des versions de macOS plus anciennes que la 26.

## Avant de démarrer

### 1. Générer ton SMBIOS

Les identifiants du `config.plist` sont des valeurs d'exemple, les mêmes pour tous ceux qui téléchargent ce dépôt. Ne te connecte pas à iCloud, iMessage ou l'App Store avec.

Lance [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) avec le modèle `MacPro7,1`, puis ouvre `EFI/OC/config.plist` et remplace ces valeurs dans `PlatformInfo > Generic` :

| Clé | Valeur du dépôt | À mettre |
|---|---|---|
| `SystemSerialNumber` | `W00000000001` | Serial |
| `MLB` | `M0000000000000001` | Board Serial |
| `SystemUUID` | `00000000-0000-0000-0000-000000000000` | SmUUID |
| `ROM` | `11 22 33 44 55 66` | L'adresse MAC de ta carte réseau, sans les `:` |

### 2. Adapter le nombre de cœurs

Si ton processeur n'a pas 16 cœurs, modifie les quatre patches `Force cpuid_cores_per_package` dans `Kernel > Patch`. Le deuxième octet de `Replace` est le nombre de cœurs physiques en hexadécimal :

| Cœurs | Octet |
|---|---|
| 6 | `06` |
| 8 | `08` |
| 12 | `0C` |
| 16 | `10` (valeur actuelle) |

Pour tout autre processeur que le 5950X, change aussi `revcpuname` dans `NVRAM` : c'est le nom affiché dans « À propos de ce Mac ».

### 3. Régler le BIOS

Ce sont les réglages habituels pour OpenCore sur AMD, à vérifier sur ta machine. Désactive CSM, Secure Boot, Fast Boot et Resizable BAR. Active Above 4G Decoding et passe le SATA en AHCI.

### 4. Installer

Teste d'abord sur une clé USB, en copiant le dossier `EFI` à la racine de sa partition EFI. Avant de le mettre sur ton disque interne, sauvegarde l'EFI qui s'y trouve.

## Contenu

SSDT : `SSDT-EC`, `SSDT-USBX`, `SSDT-USB-Reset`, `SSDT-PLUG`

Arguments de démarrage : `debug=0x100 keepsyms=1 agdpmod=pikera`

| Kext | Version |
|---|---|
| Lilu | 1.7.3 |
| VirtualSMC | 1.3.8 |
| WhateverGreen | 1.7.0 |
| RestrictEvents | 1.1.7 |
| NVMeFix | 1.1.4 |
| AMDRyzenCPUPowerManagement | 0.7.2 |
| SMCAMDProcessor | 1.0.1 |
| SMCRadeonSensors | 2.4.0 |
| CtlnaAHCIPort | 341.0.2 |
| USBToolBox | 1.2.0 |
| UTBDefault | 1.0 |
| AppleMCEReporterDisabler | 1.2 |

## Ce qui reste à améliorer

Il manque un vrai mappage USB. Il se fait avec [USBToolBox](https://github.com/USBToolBox/tool), et on peut ensuite retirer `UTBDefault.kext`. Si tu as des soucis de veille, commence par là.

Pour avoir le son de la carte mère, il faut ajouter [AppleALC](https://github.com/acidanthera/AppleALC) et essayer les `layout-id` de l'ALC1200. Le config contient encore une entrée `VoodooHDA`, mais elle est désactivée et le kext n'est pas dans le dépôt.

SIP est partiellement désactivé (`csr-active-config` = `03000000`) et `SecureBootModel` est sur `Disabled`. Tu peux les réactiver si rien n'en dépend chez toi.

## Crédits

- [Acidanthera](https://github.com/acidanthera) pour OpenCore, Lilu et ses plugins
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) pour les patches AMD
- CaseySJ pour les patches AQtion
- [trulyspinach](https://github.com/trulyspinach/SMCAMDProcessor) pour SMCAMDProcessor
- [USBToolBox](https://github.com/USBToolBox)
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) pour les guides
- Moi (Quand même)

Chaque fichier binaire reste sous la licence de son auteur. Ce projet est personnel et n'a aucun lien avec Apple. Utilise-le à tes risques.
