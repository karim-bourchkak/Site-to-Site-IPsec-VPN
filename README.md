# Site-to-Site IPsec VPN — Cisco Packet Tracer

[![Doku-Check](https://github.com/karim-bourchkak/Site-to-Site-IPsec-VPN/actions/workflows/docs-check.yml/badge.svg)](https://github.com/karim-bourchkak/Site-to-Site-IPsec-VPN/actions/workflows/docs-check.yml)

Zwei Standorte werden über ein simuliertes WAN mit einem verschlüsselten
IPsec-Tunnel (IKEv1 / ESP) verbunden. Das Projekt zeigt Aufbau, Konfiguration,
Verifikation und Fehlersuche eines klassischen Site-to-Site-VPN.

| | |
|---|---|
| **Autor** | Abdelkarim Bourchkak |
| **Umgebung** | Cisco Packet Tracer |
| **Themen** | IPsec, IKE, ESP, Crypto Maps, Static Routing |
| **Bezug** | Fachinformatiker für Systemintegration |
| **CI** | GitHub Actions: lokale Markdown-Links und Bilder |

---

## Inhaltsverzeichnis

1. [Projektüberblick](#1-projektüberblick)
2. [Lernziele](#2-lernziele)
3. [Umgebung](#3-umgebung)
4. [Netzplan](#4-netzplan)
5. [Technischer Hintergrund](#5-technischer-hintergrund)
6. [Umsetzung](#6-umsetzung)
7. [Konfiguration](#7-konfiguration)
8. [Verifikation und Testprotokoll](#8-verifikation-und-testprotokoll)
9. [Fehlersuche](#9-fehlersuche)
10. [Sicherheitsbewertung und Grenzen](#10-sicherheitsbewertung-und-grenzen)
11. [Erweiterungsmöglichkeiten](#11-erweiterungsmöglichkeiten)
12. [Fazit und Reflexion](#12-fazit-und-reflexion)
13. [Dateien](#13-dateien)
14. [Quellen](#14-quellen)

---

## 1. Projektüberblick

Zwei Standorte sollen sicher über ein unsicheres WAN miteinander kommunizieren.
Ohne VPN wären alle Daten zwischen den Standorten im Klartext übertragbar.
Ziel ist ein **Site-to-Site-IPsec-Tunnel**, der den gesamten Verkehr zwischen
`192.168.1.0/24` und `192.168.10.0/24` verschlüsselt und authentifiziert.

**Anforderungen:**

- Verschlüsselter Transport zwischen beiden LANs
- Automatischer Tunnelaufbau (IKE)
- Nur der Verkehr zwischen den beiden LANs wird verschlüsselt
- Überprüfbarkeit durch CLI-Kommandos und Ping-Tests

---

## 2. Lernziele

- Aufbau eines IPsec-Tunnels mit **IKE Phase 1 und Phase 2** verstehen
- Konfiguration von **ISAKMP-Policy**, **Transform-Set** und **Crypto Map**
- Zusammenspiel von **ACL (interessanter Verkehr)** und Crypto Map erklären
- **Fehlersuche** bei fehlgeschlagenem Tunnelaufbau systematisch durchführen
- Verschlüsselungsstärken (**AES, SHA, Diffie-Hellman**) bewerten

---

## 3. Umgebung

| Komponente | Anzahl | Beschreibung |
|---|---|---|
| Router | 2 | Cisco 2911 (Router0 = Standort A, Router2 = Standort B) |
| Switch | 1 | Cisco 2960 (LAN Standort A) |
| PCs | 2 | PC0 (Standort A), PC1 (Standort B) |
| WAN | — | Direktverbindung zwischen beiden Routern (Simulation) |

---

## 4. Netzplan

| Gerät | Schnittstelle | Adresse | Rolle |
|---|---|---|---|
| PC0 | NIC | 192.168.1.10/24 (GW 192.168.1.1) | Standort A |
| Router0 | Fa0/0 | 192.168.1.1/24 | LAN Standort A |
| Router0 | Fa0/1 | 200.100.50.1/24 | WAN |
| Router2 | Fa0/0 | 200.100.50.2/24 | WAN |
| Router2 | Fa0/1 | 192.168.10.1/24 | LAN Standort B |
| PC1 | NIC | 192.168.10.10/24 (GW 192.168.10.1) | Standort B |

### Topologie

![Netzwerktopologie](images/Network_Topology_Overview.png)

*Abbildung 1: Topologie mit zwei Standorten und WAN-Verbindung*

---

## 5. Technischer Hintergrund

### IKE Phase 1 (ISAKMP SA)

Beide Router handeln eine sichere Management-Verbindung aus:

- **Verschlüsselung:** AES
- **Authentifizierung:** Pre-Shared Key (PSK)
- **Schlüsselaustausch:** Diffie-Hellman Gruppe 2
- **Lebensdauer:** 86400 Sekunden

Ergebnis ist die **ISAKMP SA**, sichtbar mit `show crypto isakmp sa` (Zustand
`QM_IDLE` = Main Mode abgeschlossen).

### IKE Phase 2 (IPsec SA)

Innerhalb der ISAKMP SA wird die eigentliche IPsec-Verbindung ausgehandelt:

- **Protokoll:** ESP (Encapsulating Security Payload)
- **Verschlüsselung:** AES
- **Integrität:** SHA-HMAC
- **Modus:** Tunnel Mode (Standard)

Ergebnis sind zwei **IPsec SAs** (eine pro Richtung), sichtbar mit
`show crypto ipsec sa`.

### ESP vs. AH

| | ESP | AH |
|---|---|---|
| Verschlüsselung | ✅ | ❌ |
| Integrität | ✅ | ✅ |
| Schutz der IP-Header | ❌ | ✅ |
| Praxis | Standard | selten |

### Tunnel Mode vs. Transport Mode

- **Tunnel Mode:** komplettes IP-Paket wird gekapselt — Standard für Site-to-Site.
- **Transport Mode:** nur die Nutzdaten werden geschützt — für Host-to-Host.

Dieses Projekt verwendet **Tunnel Mode**.

---

## 6. Umsetzung

### Schritt 1 — IP-Adressierung und Routing

Beide Router erhalten ihre LAN- und WAN-Adressen. Anschließend werden statische
Routen konfiguriert, damit jedes LAN das andere über das WAN erreicht:

```
! Router0
ip route 192.168.10.0 255.255.255.0 200.100.50.2

! Router2
ip route 192.168.1.0 255.255.255.0 200.100.50.1
```

### Schritt 2 — ISAKMP-Policy (Phase 1)

```
crypto isakmp policy 10
 encryption aes
 authentication pre-share
 group 2
 lifetime 86400
```

### Schritt 3 — Pre-Shared Key

Der Schlüssel wird pro Gegenstelle eingetragen und muss auf beiden Seiten
identisch sein:

```
crypto isakmp key <PRE_SHARED_KEY> address 200.100.50.2   ! Router0
crypto isakmp key <PRE_SHARED_KEY> address 200.100.50.1   ! Router2
```

> Der Schlüssel ist hier bewusst als Platzhalter angegeben. In der
> Packet-Tracer-Datei ist ein Labor-Schlüssel hinterlegt, der nicht
> wiederverwendet werden darf.

### Schritt 4 — Transform-Set (Phase 2)

```
crypto ipsec transform-set MY_TRANSFORM esp-aes esp-sha-hmac
```

### Schritt 5 — Interessanter Verkehr (ACL 100)

Die ACL definiert, welcher Verkehr verschlüsselt wird. Sie ist auf beiden
Routern **gespiegelt**:

```
! Router0
access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.10.0 0.0.0.255

! Router2
access-list 100 permit ip 192.168.10.0 0.0.0.255 192.168.1.0 0.0.0.255
```

### Schritt 6 — Crypto Map

```
crypto map MY_MAP 10 ipsec-isakmp
 set peer 200.100.50.2
 set transform-set MY_TRANSFORM
 match address 100
```

Die Crypto Map wird anschließend auf die **WAN-Schnittstelle** angewendet:

```
! Router0
interface FastEthernet0/1
 crypto map MY_MAP

! Router2
interface FastEthernet0/0
 crypto map MY_MAP
```

> ⚠️ Der häufigste Fehler: Die Crypto Map wird versehentlich auf die
> **LAN-Schnittstelle** angewendet. Dann bleibt der Tunnel dauerhaft down.
> Genau das ist bei der ersten Umsetzung passiert (siehe
> [Fehlersuche](#9-fehlersuche)).

---

## 7. Konfiguration

Die vollständigen, relevanten Konfigurationsauszüge liegen als Textdateien im
Repository:

- [`configs/Router0-running-config.txt`](configs/Router0-running-config.txt)
- [`configs/Router2-running-config.txt`](configs/Router2-running-config.txt)

### Router0

```
hostname Router0

interface FastEthernet0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown

interface FastEthernet0/1
 ip address 200.100.50.1 255.255.255.0
 crypto map MY_MAP
 no shutdown

ip route 192.168.10.0 255.255.255.0 200.100.50.2

crypto isakmp policy 10
 encryption aes
 authentication pre-share
 group 2
 lifetime 86400

crypto isakmp key <PRE_SHARED_KEY> address 200.100.50.2

crypto ipsec transform-set MY_TRANSFORM esp-aes esp-sha-hmac

access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.10.0 0.0.0.255

crypto map MY_MAP 10 ipsec-isakmp
 set peer 200.100.50.2
 set transform-set MY_TRANSFORM
 match address 100
```

### Router2

```
hostname Router2

interface FastEthernet0/0
 ip address 200.100.50.2 255.255.255.0
 crypto map MY_MAP
 no shutdown

interface FastEthernet0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown

ip route 192.168.1.0 255.255.255.0 200.100.50.1

crypto isakmp policy 10
 encryption aes
 authentication pre-share
 group 2
 lifetime 86400

crypto isakmp key <PRE_SHARED_KEY> address 200.100.50.1

crypto ipsec transform-set MY_TRANSFORM esp-aes esp-sha-hmac

access-list 100 permit ip 192.168.10.0 0.0.0.255 192.168.1.0 0.0.0.255

crypto map MY_MAP 10 ipsec-isakmp
 set peer 200.100.50.1
 set transform-set MY_TRANSFORM
 match address 100
```

---

## 8. Verifikation und Testprotokoll

### Phase 1 — ISAKMP SA

```
Router0# show crypto isakmp sa
```

![ISAKMP SA](images/isakmp-sa.png)

*Abbildung 2: Zustand `QM_IDLE` zwischen 200.100.50.1 und 200.100.50.2*

### Phase 2 — IPsec SA

```
Router0# show crypto ipsec sa
```

![IPsec SA](images/ipsec-sa.png)

*Abbildung 3: Verschlüsselte und entschlüsselte Pakete (`encaps 15`, `decaps 13`)*

> Die Zähler sind leicht asymmetrisch. Ursache: Ein Teil der ersten Pakete
> wurde gesendet, bevor die SA vollständig aufgebaut war, und einige
> ICMP-Antworten waren zum Zeitpunkt der Ausgabe noch unterwegs.

### Crypto Map

![Crypto Map Router0](images/Router0_Crypto_Map_Configuration.png)

*Abbildung 4: `show crypto map` auf Router0 — `MY_MAP` ist an `FastEthernet0/1` (WAN) gebunden*

![Crypto Map Router2](images/Router2_Crypto_Map_Configuration.png)

*Abbildung 5: Konfiguration und Prüfung auf Router2*

### Funktionstest

```
! von PC0
ping 192.168.10.10
```

![Ping durch den Tunnel](images/ping-success.png)

*Abbildung 6: 10 von 10 Antworten, durchschnittlich 12 ms, TTL = 126*

### Gegenrichtung (PC1 → PC0)

Die Bidirektionalität wurde zusätzlich von Standort B aus geprüft:

```
! von PC1
ping 192.168.1.10
```

![Ping Gegenrichtung, erster Lauf](images/ping-reverse-tunnelaufbau.png)

*Abbildung 7: Erster Lauf — 3 von 4 Paketen gehen während des Tunnelaufbaus verloren*

Beim ersten Paket startet der IKE-Aushandlungsprozess. Solange die IPsec-SA
nicht vollständig aufgebaut ist, werden die Pakete verworfen. Das ist
erwartetes Verhalten und kein Konfigurationsfehler.

![Ping Gegenrichtung, zweiter Lauf](images/ping-reverse-success.png)

*Abbildung 8: Zweiter Lauf bei aktiver SA — 4 von 4 Antworten, 10–13 ms, TTL = 126*

Damit ist nachgewiesen, dass der Tunnel in **beide Richtungen** funktioniert.

### Testprotokoll

| # | Testfall | Erwartetes Ergebnis | Ergebnis | Status |
|---|---|---|---|---|
| T1 | Ping PC0 → PC1 **vor** Tunnelaufbau | Zeitüberschreitung | 100 % Verlust | ✅ bestanden |
| T2 | `show crypto isakmp sa` | `QM_IDLE` / `ACTIVE` | `QM_IDLE` | ✅ bestanden |
| T3 | `show crypto ipsec sa` | `encaps > 0`, `decaps > 0` | 15 / 13 | ✅ bestanden |
| T4 | `show crypto map` | Map an WAN-Schnittstelle | Fa0/1 (R0), Fa0/0 (R2) | ✅ bestanden |
| T5 | Ping PC0 → PC1 **nach** Tunnelaufbau | 10/10 Antworten | 10/10, 12 ms | ✅ bestanden |
| T6 | Ping PC1 → PC0, 1. Lauf (Tunnelaufbau) | Paketverlust während IKE | 1/4 Antworten, 10 ms, TTL 126 | ✅ bestanden |
| T7 | Ping PC1 → PC0, 2. Lauf (SA aktiv) | 4/4 Antworten | 4/4, 10–13 ms, TTL 126 | ✅ bestanden |

### Realer Nachlauf am 16.12.2026

Das Original-`.pkt` wurde ohne Konfigurationsänderung erneut geöffnet. Der
erste Ping lief noch während des Tunnelaufbaus (1/4 Antworten); danach war der
Tunnel stabil:

| # | Testfall | Ergebnis | Nachweis |
|---|---|---|---|
| T8 | Ping PC0 → PC1 während Tunnelaufbau | 1/4 Antworten, TTL 126, 15 ms | [Screenshot](images/verify-2026-12-16-ping-pc0-tunnel-setup.png) |
| T9 | Ping PC0 → PC1, SA aktiv | 4/4 Antworten, 0 % Loss, TTL 126, 11–24 ms | [Screenshot](images/verify-2026-12-16-ping-pc0-to-pc1.png) |
| T10 | Ping PC1 → PC0, SA aktiv | 4/4 Antworten, 0 % Loss, TTL 126, 10–14 ms | [Screenshot](images/verify-2026-12-16-ping-pc1-to-pc0.png) |
| T11 | `show crypto isakmp sa` | `QM_IDLE`, `ACTIVE`, `200.100.50.1 ↔ 200.100.50.2` | [Screenshot](images/verify-2026-12-16-isakmp-sa.png) |
| T12 | `show crypto ipsec sa` | `encaps: 10`, `decaps: 9`, `esp-aes esp-sha-hmac`, `ACTIVE` | [Screenshot](images/verify-2026-12-16-ipsec-sa.png) |
| T13 | `show crypto map` | `MY_MAP` an `FastEthernet0/1`, Peer `200.100.50.2`, ACL 100, `MY_TRANSFORM` | [Screenshot](images/verify-2026-12-16-crypto-map.png) |

### Nützliche Prüfkommandos

```
show crypto isakmp sa
show crypto ipsec sa
show crypto map
show crypto engine connections active
show access-lists 100
show ip route
```

---

## 9. Fehlersuche

**Symptom:** Alle Pings von PC0 nach PC1 schlugen fehl, obwohl IP-Adressierung,
Routing und Crypto-Policy korrekt aussahen. `show crypto ipsec sa` zeigte keine
aktiven SAs.

**Ursache:** Auf Router0 war die Crypto Map an `FastEthernet0/0` (**LAN**)
statt an `FastEthernet0/1` (**WAN**) gebunden. Damit wurde der zu
verschlüsselnde Verkehr nie erfasst, und es kam nie zu einem Tunnelaufbau.

**Lösung:**

```
interface FastEthernet0/0
 no crypto map MY_MAP
interface FastEthernet0/1
 crypto map MY_MAP
```

**Systematisches Vorgehen bei Tunnel-Problemen:**

1. `ping` zum direkt angeschlossenen Gateway → Layer 1–3 in Ordnung?
2. `show ip route` → Ist die Route zum entfernten LAN vorhanden?
3. `show access-lists 100` → Erfasst die ACL den richtigen Verkehr?
4. `show crypto map` → Ist die Map auf der **WAN**-Schnittstelle aktiv?
5. `show crypto isakmp sa` → Kommt Phase 1 zustande?
6. `show crypto ipsec sa` → Kommt Phase 2 zustande?
7. Stimmen PSK, Peer-Adresse und Transform-Set auf **beiden** Seiten exakt überein?

---

## 10. Sicherheitsbewertung und Grenzen

### Bewertung der gewählten Algorithmen

| Parameter | Verwendet | Bewertung | Empfehlung heute |
|---|---|---|---|
| Verschlüsselung | AES-128 | sicher, aber kurz | AES-256 |
| Integrität | SHA-1 (HMAC) | schwach | SHA-256 |
| Schlüsselaustausch | DH Gruppe 2 (1024 Bit) | schwach | DH Gruppe 14/19 |
| Authentifizierung | Pre-Shared Key | einfach, aber verteilt | Zertifikate (PKI) |
| IKE-Version | IKEv1 | veraltet | IKEv2 |

Die schwachen Parameter sind **bewusst** gewählt, weil Packet Tracer sie
zuverlässig unterstützt und sie für das Lernziel ausreichen. In einem
Produktivnetz wären sie nicht akzeptabel.

### Grenzen des Projekts

- Es ist eine **Simulation** in Packet Tracer, kein produktives Netzwerk.
- Die WAN-Verbindung ist direkt, nicht über einen ISP abgebildet.
- Kein NAT-T, keine Zertifikate, kein Dead Peer Detection.
- Nur zwei Standorte, keine Redundanz.

---

## 11. Erweiterungsmöglichkeiten

| Erweiterung | Nutzen |
|---|---|
| **IKEv2** statt IKEv1 | moderner, stabiler, mobiler |
| **AES-256 / SHA-256 / DH-14** | aktueller Sicherheitsstandard |
| **Zertifikate statt PSK** | sichere Authentifizierung ohne geteiltes Geheimnis |
| **`crypto isakmp aggressive-mode disable`** | verhindert Angriffe auf den PSK |
| **`crypto isakmp keepalive 10 3`** (DPD) | erkennt Ausfall der Gegenstelle |
| **`ip tcp adjust-mss 1360`** | verhindert MTU-/Fragmentierungsprobleme |
| **Hub-and-Spoke mit 3 Standorten** | realistische Filialtopologie |
| **WAN-Cloud mit ISP-Routern** | realistischere Simulation |

### Empfohlene Härtung (noch nicht Teil des Tests)

```
crypto isakmp aggressive-mode disable
crypto isakmp keepalive 10 3
crypto ipsec security-association lifetime seconds 3600
```

---

## 12. Fazit und Reflexion

Der Tunnel wurde erfolgreich aufgebaut und durch Ping, ISAKMP-SA, IPsec-SA und
Crypto Map nachgewiesen.

**Was ich gelernt habe:**

- IPsec besteht aus **zwei Phasen**, die getrennt geprüft werden müssen.
- Die **Crypto Map gehört auf die WAN-Schnittstelle** — ein einzelner Fehler
  verhindert den gesamten Tunnel, ohne dass die Konfiguration „falsch“ aussieht.
- Systematische Fehlersuche (Layer 1–3 → Routing → ACL → Crypto Map → SA) ist
  schneller als raten.
- Die Wahl der Algorithmen ist eine **Sicherheitsentscheidung**, keine
  Nebensache.
- Während des Tunnelaufbaus gehen die ersten Pakete verloren — das ist
  erwartetes Verhalten und muss bei der Fehlersuche berücksichtigt werden.

**Nächste Schritte:** Härtung anwenden (aggressive-mode, DPD), IKEv2-Variante
aufbauen.

---

## 13. Dateien

| Datei | Inhalt |
|---|---|
| `Site-to-Site-IPsec-VPN-Project.pkt` | Packet-Tracer-Projektdatei |
| `configs/Router0-running-config.txt` | Konfigurationsauszug Router0 |
| `configs/Router2-running-config.txt` | Konfigurationsauszug Router2 |
| `docs/Projektdokumentation.md` | Ausführliche Projektdokumentation |
| `images/Network_Topology_Overview.png` | Topologie |
| `images/isakmp-sa.png` | Phase 1: `QM_IDLE` |
| `images/ipsec-sa.png` | Phase 2: verschlüsselte Pakete |
| `images/Router0_Crypto_Map_Configuration.png` | `show crypto map` Router0 |
| `images/Router2_Crypto_Map_Configuration.png` | Konfiguration Router2 |
| `images/ping-success.png` | Erfolgreicher Ping durch den Tunnel |
| `images/ping-reverse-tunnelaufbau.png` | Gegenrichtung: Paketverlust beim Tunnelaufbau |
| `images/ping-reverse-success.png` | Gegenrichtung: stabiler Ping bei aktiver SA |

---

## 14. Quellen

- Cisco Systems: *IPsec Configuration Guide* (IOS)
- Cisco Networking Academy: *CCNA Security — Site-to-Site VPN*
- RFC 4301 — Security Architecture for the Internet Protocol
- RFC 4303 — IP Encapsulating Security Payload (ESP)

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).
