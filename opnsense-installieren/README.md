# OPNsense installieren: Werte, Befehle und die sieben Fallen

Anleitung zum Video „OPNsense in Proxmox installieren“ (Homelab für Normalos).
Durchgespielt im Dezember 2026 mit Proxmox VE 9.3 und OPNsense 26.7, danach Update auf 26.7.11. Die Namen der Dateien ändern sich mit jeder Version.

> **Vorher überlegen:** Wird OPNsense dein Haupt-Router und der Server ist aus, hat das ganze Haus kein Internet. Für viele reicht die FRITZ!Box als Router.

## Die sieben Fallen

| Nr. | Wo | Was passiert | Lösung |
|---|---|---|---|
| 1 | Installer, Tastatur | Vorausgewählt ist US, Y und Z sind vertauscht. Dein Passwort wird ein anderes. | „German“ auswählen |
| 2 | Installer, Platte | „Not enough disks selected“ | Platte mit der **Leertaste** ankreuzen |
| 3 | Installer, „Last Chance“ | „No“ ist vorausgewählt, es passiert nichts | mit der Pfeiltaste auf „Yes“ |
| 4 | Nach der Installation | Der Installer startet wieder | „Halt“ wählen, dann Hardware › CD/DVD Laufwerk › Bearbeiten › „Kein Medium verwenden“, erst dann starten |
| 5 | Konsole | WAN und LAN sind vertauscht | MAC-Adressen in Proxmox (Hardware) mit der Konsole vergleichen |
| 6 | Assistent, „Private Netze blockieren“ | Hinter einer FRITZ!Box werden Zugriffe aus deinem Heimnetz auf der WAN-Seite blockiert, auch wenn du sie selbst erlaubst | Haken nur bei einer öffentlichen WAN-Adresse setzen |
| 7 | Assistent, DHCP-Server | Zwei DHCP-Server im selben Netz | Läuft schon einer, Haken raus |

## 1. Abbild holen und prüfen

**Am einfachsten in Proxmox:** Speicher › ISO-Images › „Von URL herunterladen“. Dort den Link zum DVD-Abbild (`…dvd-amd64.iso.bz2`) eintragen, Prüfsumme SHA-256 aus der `.sha256`-Datei, Dekomprimierung `bz2`. Proxmox prüft die Summe dann selbst.

**Unterschrift selbst prüfen** (Linux, zum Beispiel auf dem Proxmox-Host):

```sh
V=26.7
wget https://pkg.opnsense.org/releases/$V/OPNsense-$V-dvd-amd64.iso.bz2
wget https://pkg.opnsense.org/releases/$V/OPNsense-$V-checksums-amd64.sha256
wget https://pkg.opnsense.org/releases/$V/OPNsense-$V-dvd-amd64.iso.sig
wget https://pkg.opnsense.org/releases/$V/OPNsense-$V.pub

# 1. Prüfsumme der gepackten Datei: Beide Werte müssen gleich sein
sha256sum OPNsense-$V-dvd-amd64.iso.bz2
grep dvd OPNsense-$V-checksums-amd64.sha256

# 2. Entpacken, denn die Unterschrift gilt für die entpackte Datei
bunzip2 -k OPNsense-$V-dvd-amd64.iso.bz2

# 3. Unterschrift prüfen: Am Ende muss „Verified OK“ stehen
openssl base64 -d -in OPNsense-$V-dvd-amd64.iso.sig -out /tmp/image.sig
openssl dgst -sha256 -verify OPNsense-$V.pub -signature /tmp/image.sig OPNsense-$V-dvd-amd64.iso
```

Den Schlüssel (`.pub`) vergleichst du mit einer [zweiten Quelle](https://pkg.opnsense.org/releases/mirror/README).

## 2. Virtuelle Maschine anlegen

| Einstellung | Wert |
|---|---|
| Gast-Betriebssystem | Andere(r) |
| Platte | 16 GB, SCSI, Haken bei Discard und IO-Thread (belegt bei mir gut 5 GB) |
| Prozessor | 2 Kerne, Typ `host` |
| Arbeitsspeicher | 4096 MB, der Installer braucht mindestens 3 GB |
| Netzwerk | VirtIO, **ohne** Haken bei Firewall |
| Zweite Netzwerkkarte | Hardware › Hinzufügen › Netzwerkkarte |

Ab Werk ist die erste Karte LAN und die zweite WAN.

## 3. Installieren

1. Starten und als `installer` mit dem Passwort `opnsense` anmelden.
2. Tastatur „German“ (Falle 1), dann „Install (ZFS)“ und „Stripe“.
3. Platte mit der Leertaste ankreuzen (Falle 2), „Yes“ (Falle 3), warten.
4. Eigenes Passwort setzen, „Halt“, Abbild herausnehmen (Falle 4), starten.
5. Konsole: `1) Assign interfaces` (Falle 5), danach `2) Set interface IP address` für das LAN. Ab Werk ist es `192.168.1.1`. Gibt es dieses Netz bei dir schon, nimm ein anderes.

## 4. Einrichten und aktualisieren

1. Die Adresse aus der Konsole im Browser öffnen. Die Warnung kommt, weil das Zertifikat selbst ausgestellt ist.
2. Assistent: Sprache Deutsch, Zeitzone Europe/Berlin, Haken bei DNSSEC.
3. WAN: DHCP, wenn ein Router davor hängt. PPPoE, wenn OPNsense direkt am Modem hängt. Auf Falle 6 achten.
4. LAN: auf Falle 7 achten.
5. System › Firmware › „Auf Aktualisierungen prüfen“. Bei mir hat das erste Update samt Neustart rund fünf Minuten gedauert.

## Ohne Proxmox: Mini-PC mit zwei Netzwerkanschlüssen

1. Statt `dvd` das Abbild `vga` laden, prüfen und entpacken.
2. Auf einen USB-Stick ab 1 GB schreiben, zum Beispiel mit Rufus oder Etcher.
3. Ab dem Installer ist alles gleich.
4. WAN und LAN zuordnen: alle Netzwerkkabel ziehen, bei der Frage `a` für „auto-detection“ eingeben, nur das passende Kabel einstecken, Enter.

Den Mini-PC-Weg habe ich nach der Anleitung von OPNsense beschrieben und nicht selbst auf so einem Gerät ausprobiert.

## Quellen

- [OPNsense-Handbuch: Installation](https://docs.opnsense.org/manual/install.html)
- [OPNsense-Handbuch: Hardware](https://docs.opnsense.org/manual/hardware.html)
- [OPNsense-Quelltext: Auto-Erkennung der Anschlüsse](https://github.com/opnsense/core/blob/master/src/etc/inc/console.inc)
