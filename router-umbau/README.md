# Router-Umbau: von der FRITZ!Box auf OPNsense

Anleitung zum Video „Router-Umbau auf OPNsense, technisch erklärt“ (Homelab für Normalos).
Stand Dezember 2026, OPNsense 26.7. Alle Adressen sind Beispiele.

> **Vorher überlegen:** Danach hängt das ganze Haus an deinem Server. Ist er aus, gibt es kein Internet. Für die meisten reicht die FRITZ!Box als Router.

## Checkliste

- [ ] Brücken in Proxmox, eine eigene für die Internet-Leitung, dort ohne IPv6 für den Server
- [ ] OPNsense parallel hinter dem alten Router, mit einem eigenen Testnetz
- [ ] IPv6 im Testnetz mit testen
- [ ] Feste Adressen und Firewall-Regeln vorher eintragen
- [ ] Rückweg bauen: Konfiguration sichern, Snapshot, Zettel
- [ ] Umschalten: Kabel, Einwahl, FRITZ!Box auf IP-Client, Heimnetz übernehmen
- [ ] Mit einem Videoanruf testen, nicht nur mit einer Webseite
- [ ] Eine Woche beobachten: Telefon, Mesh, Automationen

## Das Fundament: Brücken in Proxmox

Auszug aus `/etc/network/interfaces`. `eno1` und `eno2` sind die beiden Netzwerkbuchsen, bei dir heißen sie vielleicht anders.

```
auto vmbr0
iface vmbr0 inet static
        address 192.168.178.10/24
        gateway 192.168.178.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0
# Heimnetz

auto vmbr2
iface vmbr2 inet manual
        bridge-ports eno2
        bridge-stp off
        bridge-fd 0
        post-up echo 1 > /proc/sys/net/ipv6/conf/vmbr2/disable_ipv6
# Internet-Leitung, nur für OPNsense, der Server bekommt hier keine Adresse
```

Vor jeder Änderung an dieser Datei eine Kopie machen und einen Weg zum Server haben, der ohne Netzwerk geht (Bildschirm und Tastatur oder Fernwartung).

## Phase 1: beide Router parallel

1. Die FRITZ!Box bleibt der Router. OPNsense hängt mit WAN im Heimnetz und bekommt seine Adresse per DHCP.
2. Hinter OPNsense kommt ein eigenes Testnetz. Dort in Ruhe ausprobieren. Doppeltes NAT ist dafür egal.
3. Feste DHCP-Einträge und Firewall-Regeln jetzt schon eintragen.

### IPv6 gleich mit testen

Daran bin ich beim ersten Umbau gescheitert.

| Wo | Einstellung |
|---|---|
| FRITZ!Box | Heimnetz › Netzwerk › Netzwerkeinstellungen › Erweiterte Netzwerkeinstellungen › IPv6: „Router Advertisement im LAN aktiv“, „Auch IPv6-Präfixe zulassen, die andere IPv6-Router im Heimnetz bekanntgeben“, DHCPv6-Server mit Präfix (IA_PD) zuweisen |
| Anbieter | Du brauchst ein Präfix von /62 oder kürzer, zum Beispiel /56. Mit /64 geht es nicht. |
| OPNsense, WAN | IPv6 per DHCPv6, Haken bei „Nur Präfix anfordern“ und „Präfix-Hinweis senden“, Präfixdelegationsgröße kleiner als das Präfix der FRITZ!Box (Beispiel aus der Anleitung: 60) |
| OPNsense, Testnetz | IPv6 „Track Interface“, übergeordnete Schnittstelle WAN |

Diesen Abschnitt habe ich nach den Anleitungen von FRITZ! und OPNsense beschrieben und nicht selbst an einer FRITZ!Box getestet.

## Phase 2 und 3: umstecken und Heimnetz übernehmen

Beides passiert im selben Moment. In diesen Minuten hat das ganze Haus kein Internet, also vorher alles aufschreiben oder ausdrucken.

1. Kabel vom Medienkonverter auf die zweite Buchse des Servers stecken.
2. OPNsense: Schnittstellen › Geräte › Punkt-zu-Punkt, Verbindungstyp PPPoE, Zugangsdaten eintragen, dann die Schnittstelle zuweisen. MTU 1492. Manche Anbieter wollen zusätzlich ein VLAN.
3. OPNsense bekommt die alte Adresse des Routers (zum Beispiel `.1`), die FRITZ!Box eine andere (zum Beispiel `.2`).
4. FRITZ!Box: Internet › Zugangsdaten › Anschluss an externes Modem oder Router › „Vorhandene Internetverbindung mitbenutzen (WLAN Mesh / IP-Client-Modus)“.
5. DHCP, DNS und IPv6-Router-Ankündigungen kommen jetzt von OPNsense. Bei mir: Priorität hoch, MTU 1492.
6. Alle Geräte einmal neu verbinden. Sie merken sich ihren alten IPv6-Router sonst bis zu 1800 Sekunden.

## Der Rückweg

1. Kopie der OPNsense-Konfiguration von vor dem Umbau
2. Snapshot der virtuellen Maschine
3. Ein Zettel: Kabel zurück in die FRITZ!Box, dort wieder auf eigene Einwahl stellen

Als IP-Client erreichst du die FRITZ!Box nur noch über ihre Adresse, nicht mehr unter `fritz.box`. Im Notfall über `169.254.1.1`.

## Was die FRITZ!Box als IP-Client nicht mehr kann

Kindersicherung, Online-Zähler, Gastzugang, VPN und alles, was eine öffentliche Adresse braucht, zum Beispiel Portfreigaben.

## Andere Ausgangslagen

| Du hast | Dann |
|---|---|
| keinen Server | Mini-PC mit zwei Netzwerkanschlüssen, gleiche Phasen |
| Glasfaser-Box vom Anbieter | wie im Video |
| DSL | FRITZ!Box als Modem oder PPPoE-Passthrough, falls dein Anbieter mehrere Einwahlen erlaubt. Oder sie bleibt Router, dann mit doppeltem NAT. |
| Kabel | je nach Modell, in der Wissensdatenbank von FRITZ! nachsehen |

## Quellen

- [FRITZ!Box als IP-Client einrichten](https://fritz.com/apps/knowledge-base/FRITZ-Box-7590/3244_FRITZ-Box-als-IP-Client-einrichten)
- [IPv6-Subnetz in FRITZ!Box einrichten](https://fritz.com/apps/knowledge-base/FRITZ-Box-7590/1239_IPv6-Subnetz-in-FRITZ-Box-einrichten)
- [FRITZ!Box als Modem](https://fritz.com/apps/knowledge-base/FRITZ-Box-7590/3233_fritz-box-als-modem-einrichten)
- [OPNsense: IPv6 hinter einer FRITZ!Box](https://docs.opnsense.org/manual/how-tos/ipv6_fb.html)
- [Proxmox: Netzwerk](https://pve.proxmox.com/wiki/Network_Configuration)
- [RFC 4861, Router-Lebensdauer](https://www.rfc-editor.org/rfc/rfc4861)
- [FRITZ!Box für Betrieb mit anderem Router einrichten](https://fritz.com/apps/knowledge-base/FRITZ-Box-7590/106_FRITZ-Box-fur-Betrieb-mit-anderem-Router-einrichten)
