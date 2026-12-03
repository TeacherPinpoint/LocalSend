<a id="top"></a>

<div align="center">

# LocalSend

**Share files with the devices around you — no internet, no accounts.**

An open-source alternative to AirDrop. Encrypted transfers over the local network: no server, no
upload, no size limit.

[![Version](https://img.shields.io/badge/version-2.1.0-2ea043?style=for-the-badge&labelColor=0d1117)](#download)
[![License](https://img.shields.io/badge/license-Apache--2.0-2ea043?style=for-the-badge&labelColor=0d1117)](#license)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-1f6feb?style=for-the-badge&labelColor=0d1117)](#download)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-2ea043?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)

[English](#top) · [Deutsch](#deutsch) · [Français](#francais)

</div>

---

## How it works

Every device running LocalSend announces itself on the local network. When you pick a receiver, the two
apps open an encrypted HTTPS connection directly between them and stream the files. There is no relay
and no cloud — the router handles discovery, the devices do the rest.

That means it also works on a plane, in a hotel without internet, in a workshop, or in an office where
cloud uploads are blocked.

## Features

- 🔒 **End-to-end encryption** — HTTPS with a per-device certificate, files go device-to-device
- 🌐 **No internet required** — only a shared Wi-Fi network or hotspot
- 📦 **Any file, any size** — folders, photos, videos, archives, text and clipboard content
- ⚡ **Fast** — hundreds of MB/s on a decent 5 GHz network; no compression, no re-encoding
- ⭐ **Favorites** — pin the devices you send to most often
- 🔗 **Share via link** — the receiver opens a local URL in any browser, no app required
- 🧩 **Cross-platform protocol** — Windows, macOS, Linux, Android and iOS clients exist
- 🌍 **50+ languages**, dark mode, no ads or trackers

## Download

| Format | File | Best for |
| --- | --- | --- |
| **Installer** | `LocalSend-2.1.0-windows-x64.exe` | Normal install, Start menu shortcut, firewall rules set up automatically |
| **Portable** | `LocalSend-2.1.0-portable.zip` | USB stick, no installation, no admin rights |

Get the latest build: **[Releases →](../../releases/latest)**

## Install

**Installer**

1. Download `LocalSend-2.1.0-windows-x64.exe` and run it.
2. Windows asks for network access on first launch — allow it on **private networks**.
3. LocalSend starts in the tray and listens for nearby devices.

**Portable**

1. Download `LocalSend-2.1.0-portable.zip`.
2. Unpack anywhere and run `LocalSend.exe`.

> Windows may warn about an unsigned installer: **More info → Run anyway**.

## First transfer

1. Install LocalSend on both devices and connect them to the same Wi-Fi.
2. Open the app — devices appear automatically within a second or two.
3. Select a device, choose files or paste text, confirm on the other side.

If a device does not appear, allow LocalSend through the firewall (private networks) and make sure the
router does not isolate clients (common in guest networks).

## Settings worth knowing

| Option | What it does |
| --- | --- |
| **Quick save** | Skips the confirmation dialog and stores files in the default folder |
| **Auto-accept** | Accepts transfers from favorites without prompting |
| **Encryption** | On by default; disable only for very old devices on a trusted LAN |
| **Device name** | Shown to other devices; useful in offices with many machines |
| **Port** | Default `53317`; change it if another service uses the port |

## FAQ

<details>
<summary><b>Do both devices need the app?</b></summary>
For sending, yes — or use <b>Share via link</b>, which opens a local web page on the receiver side and
needs no installation.
</details>

<details>
<summary><b>Does it work without a router?</b></summary>
Yes. Turn on a mobile hotspot on one device and connect the other to it. Discovery works the same way.
</details>

<details>
<summary><b>Is anything uploaded to the internet?</b></summary>
No. There is no server component. The only network traffic is discovery (multicast) and the direct
HTTPS connection between the two devices.
</details>

<details>
<summary><b>Why is the transfer slower than expected?</b></summary>
Most often it is the Wi-Fi link, not the app: 2.4 GHz tops out around 8–12 MB/s, 5 GHz around
40–80 MB/s. Wired Ethernet reaches gigabit speeds.
</details>

<details>
<summary><b>Windows blocks the installation.</b></summary>
Dismiss SmartScreen with <b>More info → Run anyway</b>. If the firewall silently drops discovery,
check that the network profile is set to <i>Private</i>.
</details>

<details>
<summary><b>Can I send to a device on another network?</b></summary>
Not directly — LocalSend is LAN-only by design. Use <b>Share via link</b> through a VPN, or fall back
to a cloud service for remote transfers.
</details>

## Feedback

Bugs and suggestions go to [Issues](../../issues); general questions and setup help to
[Discussions](../../discussions).

## License

Apache-2.0. Based on the original [LocalSend](https://github.com/localsend/localsend) project.

---

<a id="deutsch"></a>
## 🇩🇪 Deutsch

**LocalSend — Dateien zwischen Geräten teilen, ganz ohne Internet.**

Eine quelloffene Alternative zu AirDrop. Die Übertragung läuft verschlüsselt direkt zwischen den
Geräten im lokalen Netzwerk — kein Server, kein Konto, keine Größenbeschränkung.

**Funktionen**

- 🔒 HTTPS-Verschlüsselung von Gerät zu Gerät
- 🌐 Funktioniert im Flugzeug, im Hotel-WLAN oder im Hotspot
- 📦 Ordner, Fotos, Videos, Archive und Text
- ⭐ Favoriten, Schnellspeichern, Auto-Annehmen
- 🌍 Über 50 Sprachen, Dark Mode, keine Werbung

**Installation**

1. Installer oder portables ZIP von den **[Releases](../../releases/latest)** laden.
2. Installieren bzw. entpacken und starten.
3. Beim ersten Start den Netzwerkzugriff für **private Netze** erlauben.

> Unter Windows ggf. **Weitere Informationen → Trotzdem ausführen** wählen.

[⬆️ English](#top) · [Français](#francais)

---

<a id="francais"></a>
## 🇫🇷 Français

**LocalSend — partagez des fichiers entre vos appareils, sans Internet.**

Une alternative open source à AirDrop. Le transfert est chiffré et se fait directement entre les
appareils du réseau local — sans serveur, sans compte, sans limite de taille.

**Fonctionnalités**

- 🔒 Chiffrement HTTPS de bout en bout
- 🌐 Fonctionne en avion, dans un Wi-Fi d'hôtel ou via un partage de connexion
- 📦 Dossiers, photos, vidéos, archives et texte
- ⭐ Favoris, enregistrement rapide, acceptation automatique
- 🌍 Plus de 50 langues, mode sombre, sans publicité

**Installation**

1. Téléchargez l'installateur ou le ZIP portable depuis les **[Releases](../../releases/latest)**.
2. Installez, ou décompressez et lancez l'application.
3. Au premier lancement, autorisez l'accès réseau pour les **réseaux privés**.

> Sous Windows, choisissez **Informations complémentaires → Exécuter quand même** si nécessaire.

[⬆️ English](#top) · [Deutsch](#deutsch)
 
 
 
 
 
 
 
 
 
 
 
 
 
