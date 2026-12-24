# Werbefilter mit Unbound: im Router (OPNsense) oder neben der FRITZ!Box

Anleitung zum Video „Werbefilter direkt im Router“ (Homelab für Normalos).
Getestet im Dezember 2026 mit OPNsense 26.7.11, Debian 13 und Ubuntu 24.04. Alle Adressen sind Beispiele, nimm die aus deinem Netz.

**Was passt zu dir?**

| Dein Router | Weg |
|---|---|
| OPNsense | [Teil A](#teil-a-opnsense): Der Filter läuft direkt im Router. |
| FRITZ!Box oder ein anderer | [Teil B](#teil-b-fritzbox-und-andere-router): Du brauchst ein kleines Gerät, das immer an ist. |

## Teil A: OPNsense

Menünamen wie in der deutschen Oberfläche von OPNsense 26.7.

### 1. Blockliste einschalten

1. Dienste › Unbound-DNS › Allgemein: Unbound ist ab Werk an. Setz zusätzlich den Haken bei „DNSSEC-Unterstützung aktivieren“.
2. Dienste › Unbound-DNS › Blocklists: unten rechts auf das Plus.
3. Bei „Typ der DNSBL“ eine Liste wählen, zum Beispiel Hagezi „NORMAL“. Beschreibung eintragen, **Speichern** und dann **Anwenden**.
4. Ein paar Minuten warten. Beim ersten Mal hat es bei mir knapp drei Minuten gedauert.

### 2. Prüfen, ob es wirkt

Auf einem PC im Heimnetz (192.168.1.1 ist hier die OPNsense):

```sh
nslookup pagead2.googlesyndication.com 192.168.1.1
nslookup heise.de 192.168.1.1
```

Die erste Zeile muss `0.0.0.0` liefern, die zweite eine normale Adresse.

### 3. Listen aktuell halten

OPNsense lädt die Listen **nicht von selbst** neu.

1. System › Einstellungen › Geplante Aufgaben (Cron) › Plus
2. Minute `15`, Stunde `4`, Befehl „Update Unbound DNSBLs“
3. Speichern und Anwenden

### 4. Eigene Sperren und Ausnahmen

Im selben Fenster wie die Blockliste:

| Du möchtest | Feld | Eintrag |
|---|---|---|
| etwas zusätzlich sperren | Domains auf der Blockliste | `doubleclick.net` |
| etwas freigeben, samt allem davor | Allowlist Domains | `.*taboola.com` |

**Die Falle:** „Allowlist Domains“ ist ein Suchmuster und wird von vorne verglichen. `taboola.com` gibt nur genau diese Adresse frei, nicht `cdn.taboola.com`. Erst Punkt und Stern davor nehmen alles mit.

### 5. Andere Regeln für ein einzelnes Gerät

Eine zweite Blockliste anlegen, zum Beispiel „NORMAL“ und „Social Networks“, und bei „Quellnetz(e)“ nur das Gerät eintragen, zum Beispiel `192.168.1.20/32`. Das Gerät braucht dafür eine feste Adresse.

### 6. Statistik einschalten

Berichterstattung › Unbound-DNS › Einstellungen › „Aktiviert“ › Anwenden.

### 7. Die Hintertür schließen

Manche Geräte fragen einen eigenen DNS-Server und umgehen den Filter. Firewall › NAT › Destination NAT › Plus:

| Feld | Wert |
|---|---|
| Schnittstelle | LAN |
| Protokoll | TCP/UDP |
| Ziel | „Ziel invertieren“ an, Zieladresse „LAN Adresse“ |
| Zielport | DOMAIN (53) |
| Redirect Target IP | `127.0.0.1` |
| Redirect Target Port | 53 |

Verschlüsseltes DNS über HTTPS geht daran vorbei. Dafür gibt es die Hagezi-Liste „DoH/VPN/TOR/Proxy Bypass“.

## Teil B: FRITZ!Box und andere Router

Die FRITZ!Box selbst lädt keine fertigen Werbe-Listen. Du brauchst ein kleines Gerät, das immer an ist: Raspberry Pi, alter Laptop, Mini-PC oder ein Container.

**Möglichkeit 1, am einfachsten:** Pi-hole mit Unbound. Dazu gibt es zwei eigene Videos:
[Pi-hole mit FRITZ!Box](https://www.youtube.com/watch?v=5PqptyXztiY) und [Unbound zum Pi-hole](https://www.youtube.com/watch?v=twfzGaIME2Y).

**Möglichkeit 2, nur Unbound:**

### 1. Installieren

Im Proxmox-Container jeweils ohne `sudo`.

```sh
sudo apt update
sudo apt install unbound wget
sudo wget -O /etc/unbound/unbound.conf.d/werbefilter.conf https://raw.githubusercontent.com/homelab-fuer-normalos/anleitungen/main/unbound-werbefilter/werbefilter.conf
```

### 2. Anpassen

```sh
sudo nano /etc/unbound/unbound.conf.d/werbefilter.conf
```

- `access-control`: dein Heimnetz. Bei einer FRITZ!Box meistens `192.168.178.0/24`, dann passt es schon.
- `forward-addr`: die Adresse deiner FRITZ!Box, meistens `192.168.178.1`. Damit funktioniert `fritz.box` weiter.
- **Nur bei Ubuntu und Linux Mint:** Dort ist Port 53 schon belegt, und Unbound startet nicht („Address already in use“). Ersetze die Zeile `interface: 0.0.0.0` durch diese zwei Zeilen, mit der Adresse von **deinem** Gerät:

```
    interface: 192.168.178.50
    ip-freebind: yes
```

### 3. Starten und prüfen

```sh
sudo unbound-checkconf
sudo systemctl restart unbound
```

Danach auf einem anderen Gerät im Heimnetz (192.168.178.50 ist hier das Gerät mit Unbound):

```sh
nslookup pagead2.googlesyndication.com 192.168.178.50
nslookup heise.de 192.168.178.50
```

Die erste Adresse darf nicht gefunden werden, die zweite ganz normal. Die Liste lädt Unbound alle acht Stunden selbst neu.

### 4. In der FRITZ!Box eintragen

1. Gib dem Gerät zuerst eine feste Adresse.
2. Heimnetz › Netzwerk › Netzwerkeinstellungen › IP-Adressen › IPv4-Konfiguration › „Lokaler DNS-Server“: die Adresse deines Geräts. Dafür brauchst du die Ansicht „Erweitert“. Je nach FRITZ!OS heißen die Menüs leicht anders.
3. Für IPv6 gibt es dort ein eigenes Feld. Was hinein muss, steht in der [Pi-hole-Anleitung für die FRITZ!Box](https://docs.pi-hole.net/routers/fritzbox-de/).
4. Geräte einmal neu mit dem WLAN verbinden.

### Der Rückweg

Ist das Gerät aus, öffnet im ganzen Haus keine Webseite mehr. Dann das Feld „Lokaler DNS-Server“ wieder leeren und die Geräte neu verbinden.

## Quellen

- [OPNsense-Handbuch: Unbound DNS](https://docs.opnsense.org/manual/unbound.html)
- [Hagezi DNS-Blocklisten](https://github.com/hagezi/dns-blocklists)
- [Unbound-Handbuch](https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html)
- [OPNsense-Quelltext: So wird die Allowlist verglichen](https://github.com/opnsense/core/blob/stable/26.7/src/opnsense/scripts/unbound-dnsbl/lib/dnsbl.py)
