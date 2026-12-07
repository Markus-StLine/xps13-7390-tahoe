# Hackintosh: Dell XPS 13 7390 con macOS Tahoe

macOS Tahoe 26.7.3 con OpenCore 1.0.8, aggiornato da Sonoma 14.8.7, in dual boot con Windows.

> Provato su un solo computer. Fai un backup e prova sempre la EFI da chiavetta prima di toccare il disco interno.

## Hardware

| Componente | Modello |
|---|---|
| Computer | Dell XPS 13 7390 |
| CPU | Intel Core i7-10510U (Comet Lake) |
| Grafica | Intel UHD Graphics 630 |
| RAM | 16 GB |
| SSD | Crucial P3 1 TB (CT1000P3SSD8) |
| Wi-Fi / Bluetooth | Intel AX200 |
| Audio | Realtek ALC299 |
| SMBIOS | MacBookPro16,4 |

## Cosa funziona

| Funzione | Stato |
|---|---|
| Grafica accelerata (Metal 3) | ✅ |
| Wi-Fi | ✅ con `itlwm` + HeliPort |
| Bluetooth | ✅ si accende; abbinamento dei dispositivi non verificato |
| Audio (altoparlanti) | ✅ con VoodooHDA |
| Sospensione, da menu e da coperchio | ✅ |
| Microfono, jack cuffie, webcam, porte USB una per una, Thunderbolt | ❔ non verificati |
| AirDrop | ❌ non supportato da `itlwm` |
| Lettore di impronte, lettore di schede | ❌ non configurati |

## Contenuto del repository

Ci sono solo la configurazione e le tabelle ACPI. Kext, driver e binari di OpenCore vanno scaricati dai progetti originali.

`config.plist` è quello in uso, con tre modifiche: seriali rimossi, voci dei kext non usati su Tahoe eliminate, elenco `Misc > Tools` svuotato.

### File da aggiungere

| File | Versione | Dove |
|---|---|---|
| `BOOTx64.efi`, `OpenCore.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`, `ToggleSipEntry.efi` | 1.0.8 | [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases) |
| `HfsPlus.efi` | | [OcBinaryData](https://github.com/acidanthera/OcBinaryData) |
| `Lilu.kext` | 1.7.2 | [Lilu](https://github.com/acidanthera/Lilu/releases) |
| `WhateverGreen.kext` | 1.7.1 | [WhateverGreen](https://github.com/acidanthera/WhateverGreen/releases) |
| `VirtualSMC.kext`, `SMCProcessor.kext`, `SMCBatteryManager.kext`, `SMCDellSensors.kext` | 1.3.8 | [VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) |
| `VoodooPS2Controller.kext` | 2.3.7 | [VoodooPS2](https://github.com/acidanthera/VoodooPS2/releases) |
| `VoodooI2C.kext`, `VoodooI2CHID.kext` | 2.9.1 | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) |
| `BrightnessKeys.kext` | 1.0.3 | [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys/releases) |
| `CPUFriend.kext` | 1.3.0 | [CPUFriend](https://github.com/acidanthera/CPUFriend/releases) (`CPUFriendDataProvider.kext` è già qui) |
| `NVMeFix.kext` | 1.1.1 | [NVMeFix](https://github.com/acidanthera/NVMeFix/releases) |
| `itlwm.kext` | 2.3.0 | [itlwm](https://github.com/OpenIntelWireless/itlwm/releases) |
| `IntelBluetoothFirmware.kext` | 2.4.0 | [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases) |
| `BlueToolFixup.kext` | 2.7.2 | [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/releases) |

### Seriali

Genera i tuoi con [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) per `MacBookPro16,4` e sostituisci in `PlatformInfo > Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`.

## Wi-Fi

Installa [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases) **prima** di aggiornare. Su Tahoe aprilo, collegati alla rete e aggiungilo agli elementi di login. Il PC non ha Ethernet e `itlwm` non funziona nell'installer né in Recovery.

## Bluetooth e i kernel panic di IntelBTPatcher

**Non attivare `IntelBTPatcher.kext` 2.4.0.** Su questa macchina ha causato 7 kernel panic identici:

```
panic: IOGMD: not wired for the IODMACommand @IOMemoryDescriptor.cpp:3537
com.zxystd.IntelBTPatcher : CIntelBTPatcher::newHostDeviceRequest
Process: UVCAssistant
```

Il patcher intercetta anche le richieste USB della webcam. Bastano `IntelBluetoothFirmware` e `BlueToolFixup`, più il boot-arg `-ibtcompatbeta` e queste variabili NVRAM (già nel `config.plist`), senza le quali `bluetoothd` va in errore:

| Variabile | Valore |
|---|---|
| `bluetoothInternalControllerInfo` | 14 byte a zero |
| `bluetoothExternalDongleFailed` | 1 byte a zero |

## Audio

Tahoe non include più `AppleHDA`, quindi `AppleALC` non serve. Si usa [VoodooHDA 3.6.5](https://github.com/CloverHackyColor/VoodooHDA/releases/tag/Release365) installato nel sistema, seguendo [questa guida](https://github.com/vladII19/latitude-7390-tahoe-audio).

> **Sicurezza:** serve `csr-active-config = 03040000`, che permette di caricare estensioni del kernel non approvate. Anche `SecureBootModel` è `Disabled`.

1. Riavvia con il `config.plist` di questo repository.
2. Estrai `VoodooHDA.kext`. In `Contents/Info.plist` imposta `VoodooHDAEnableVolumeChangeFix` a `true`, poi, dalla cartella che contiene il kext:

```bash
codesign --force --sign - VoodooHDA.kext
```

3. Installa e carica:

```bash
sudo cp -RX VoodooHDA.kext /Library/Extensions/ && sudo chown -R root:wheel /Library/Extensions/VoodooHDA.kext && sudo chmod -R 755 /Library/Extensions/VoodooHDA.kext && sudo kmutil load -p /Library/Extensions/VoodooHDA.kext
```

4. Consenti l'estensione in Privacy e sicurezza e riavvia.

Va reinstallato dopo ogni aggiornamento di macOS.

## USB

Nessuna mappa USB: il controller principale ha 15 porte, entro il limite di macOS.

## Debug

Se l'avvio si blocca, aggiungi ai boot-args `-v debug=0x100 keepsyms=1`.

## Crediti

[Acidanthera](https://github.com/acidanthera), [OpenIntelWireless](https://github.com/OpenIntelWireless), [VoodooI2C](https://github.com/VoodooI2C), [CloverHackyColor](https://github.com/CloverHackyColor/VoodooHDA), [vladII19](https://github.com/vladII19/latitude-7390-tahoe-audio) e la [guida Dortania](https://dortania.github.io/OpenCore-Install-Guide/). Le tabelle ACPI provengono dalla EFI Sonoma già presente su questo PC.

Lavoro svolto con l'aiuto di Claude (Anthropic).
