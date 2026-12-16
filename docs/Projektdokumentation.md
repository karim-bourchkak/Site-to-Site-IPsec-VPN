# Projektdokumentation — Site-to-Site IPsec VPN

| | |
|---|---|
| **Projekt** | Site-to-Site IPsec VPN zwischen zwei Standorten |
| **Autor** | Abdelkarim Bourchkak |
| **Ausbildungsberuf** | Fachinformatiker für Systemintegration |
| **Umgebung** | Cisco Packet Tracer |
| **Datum** | November 2026 |

---

## 1. Einleitung

In Unternehmen müssen Filialen sicher miteinander kommunizieren. Erfolgt dies
über das Internet, sind die Daten ohne zusätzliche Maßnahmen unverschlüsselt
und können mitgelesen oder verändert werden. Ein Site-to-Site-VPN löst dieses
Problem auf Netzwerkebene: Die Router beider Standorte bauen automatisch einen
verschlüsselten Tunnel auf, ohne dass Endgeräte angepasst werden müssen.

## 2. Ist-Zustand

- Zwei Standorte mit getrennten LANs (`192.168.1.0/24`, `192.168.10.0/24`)
- Verbindung über ein gemeinsames WAN (`200.100.50.0/24`)
- Verkehr zwischen den Standorten wäre unverschlüsselt
- Keine Authentifizierung der Gegenstelle
- Keine Möglichkeit, den Datenverkehr zu prüfen oder zu protokollieren

**Risiken:** Mithören von Zugangsdaten, Man-in-the-Middle-Angriffe,
unbemerkte Datenmanipulation.

## 3. Soll-Zustand

| Anforderung | Umsetzung |
|---|---|
| Vertraulichkeit | Verschlüsselung mit AES über ESP |
| Integrität | HMAC-SHA |
| Authentifizierung | Pre-Shared Key (IKEv1) |
| Automatisierung | Automatischer Tunnelaufbau durch IKE |
| Selektivität | Nur Verkehr zwischen den LANs wird verschlüsselt (ACL 100) |
| Nachweisbarkeit | Verifikation über CLI und Ping-Tests |

## 4. Projektumfang und Abgrenzung

**Im Umfang enthalten:** Planung, Adressierung, Routing, IKE/ESP-Konfiguration,
Crypto Map, Verifikation, Fehlersuche.

**Nicht enthalten:** NAT, Zertifikatsinfrastruktur, IKEv2, Redundanz,
produktiver Betrieb, Monitoring.

## 5. Netzplan

| Gerät | Schnittstelle | Adresse | Rolle |
|---|---|---|---|
| PC0 | NIC | 192.168.1.10/24 (GW 192.168.1.1) | Standort A |
| Router0 | Fa0/0 | 192.168.1.1/24 | LAN Standort A |
| Router0 | Fa0/1 | 200.100.50.1/24 | WAN |
| Router2 | Fa0/0 | 200.100.50.2/24 | WAN |
| Router2 | Fa0/1 | 192.168.10.1/24 | LAN Standort B |
| PC1 | NIC | 192.168.10.10/24 (GW 192.168.10.1) | Standort B |

Die Topologie ist in `../images/Network_Topology_Overview.png` dokumentiert.

## 6. Zeitplanung

| Phase | Tätigkeit | Geplante Zeit |
|---|---|---|
| 1 | Planung, Adressierung, Topologie | 30 min |
| 2 | Basis-Konfiguration und Routing | 20 min |
| 3 | IKE Phase 1 und PSK | 20 min |
| 4 | Transform-Set, ACL, Crypto Map | 30 min |
| 5 | Fehlersuche (Crypto Map auf falscher Schnittstelle) | 45 min |
| 6 | Verifikation und Dokumentation | 60 min |
| | **Gesamt** | **ca. 3,5 h** |

## 7. Umsetzung

Die vollständige Konfiguration ist in den folgenden Dateien dokumentiert:

- `../configs/Router0-running-config.txt`
- `../configs/Router2-running-config.txt`

Kurzbeschreibung der Schritte:

1. IP-Adressierung beider Router und PCs
2. Statische Routen zwischen den LANs
3. ISAKMP-Policy (AES, PSK, DH-Gruppe 2, Lifetime 86400 s)
4. Pre-Shared Key pro Gegenstelle
5. Transform-Set `MY_TRANSFORM` (`esp-aes esp-sha-hmac`)
6. ACL 100 als „interessanter Verkehr“ (beidseitig gespiegelt)
7. Crypto Map `MY_MAP`, angewendet auf die **WAN**-Schnittstelle

## 8. Testprotokoll

| # | Testfall | Erwartetes Ergebnis | Ergebnis | Status |
|---|---|---|---|---|
| T1 | Ping vor Tunnelaufbau | Zeitüberschreitung | 100 % Verlust | bestanden |
| T2 | `show crypto isakmp sa` | SA im Zustand `QM_IDLE` | `QM_IDLE` | bestanden |
| T3 | `show crypto ipsec sa` | Pakete ver- und entschlüsselt | encaps 15 / decaps 13 | bestanden |
| T4 | `show crypto map` | Bindung an WAN-Schnittstelle | Fa0/1 (R0), Fa0/0 (R2) | bestanden |
| T5 | Ping durch den Tunnel | 10/10 Antworten | 10/10, Ø 12 ms, TTL 126 | bestanden |
| T6 | Ping PC1 → PC0, 1. Lauf (Tunnelaufbau) | Paketverlust während IKE | 1/4, 10 ms, TTL 126 | bestanden |
| T7 | Ping PC1 → PC0, 2. Lauf (SA aktiv) | 4/4 Antworten | 4/4, 10–13 ms, TTL 126 | bestanden |
| T8 | Nachlauf: Ping PC0 → PC1 während IKE | erster Ping noch mit Verlust | 1/4, TTL 126 | bestanden |
| T9 | Nachlauf: Ping PC0 → PC1, SA aktiv | 4/4 Antworten | 4/4, 0 % Loss, TTL 126 | bestanden |
| T10 | Nachlauf: Ping PC1 → PC0, SA aktiv | 4/4 Antworten | 4/4, 0 % Loss, TTL 126 | bestanden |
| T11 | Nachlauf: `show crypto isakmp sa` | `QM_IDLE` / `ACTIVE` | Peer 200.100.50.1 ↔ 200.100.50.2 | bestanden |
| T12 | Nachlauf: `show crypto ipsec sa` | Zähler > 0 | encaps 10 / decaps 9, esp-aes esp-sha-hmac | bestanden |
| T13 | Nachlauf: `show crypto map` | Map am WAN-Port | `MY_MAP` an Fa0/1, ACL 100, `MY_TRANSFORM` | bestanden |

**Nachlauf 16.12.2026:** Das Original-`.pkt` wurde ohne Konfigurationsänderung
erneut gestartet. Die sechs Screenshots `verify-2026-12-16-*.png` im Ordner
`images/` dokumentieren den Tunnelaufbau, beide Ping-Richtungen, ISAKMP-SA,
IPsec-SA und die Crypto-Map-Bindung.

**Bewertung:** Die Kernfunktion ist in **beide Richtungen** nachgewiesen.
Der Paketverlust im ersten Lauf (T6) ist auf den IKE-Tunnelaufbau
zurückzuführen und im zweiten Lauf (T7) nicht mehr vorhanden.

## 9. Fehlersuche

**Symptom:** Kein Ping möglich, keine IPsec-SA aufgebaut.

**Analyse:** Adressierung, Routing und ACL waren korrekt. `show crypto map`
zeigte jedoch, dass die Crypto Map auf Router0 an `FastEthernet0/0` (LAN)
gebunden war. Der zu verschlüsselnde Verkehr wurde damit nie erfasst.

**Maßnahme:** Crypto Map von `Fa0/0` entfernt und auf `Fa0/1` (WAN) angewendet.

**Ergebnis:** Tunnel baute sich sofort auf, Pings erfolgreich.

**Erkenntnis:** Die Bindung der Crypto Map an die richtige Schnittstelle ist
eine der häufigsten Fehlerquellen und wird von der Konfiguration nicht als
Fehler gemeldet.

## 10. Wirtschaftlichkeit

| Position | Bewertung |
|---|---|
| Kosten | Keine zusätzliche Hardware; VPN-Funktion ist in den Routern enthalten |
| Nutzen | Schutz vertraulicher Daten, Erfüllung von Compliance-Anforderungen |
| Aufwand | Einmalige Konfiguration, geringer Betriebsaufwand |
| Alternativen | MPLS (teuer), SD-WAN (komplex), reine TLS-Lösungen (nur Anwendungsebene) |

## 11. Sicherheitsbewertung

| Parameter | Verwendet | Empfehlung |
|---|---|---|
| Verschlüsselung | AES-128 | AES-256 |
| Integrität | SHA-1 (HMAC) | SHA-256 |
| DH-Gruppe | 2 (1024 Bit) | 14 oder 19 |
| Authentifizierung | PSK | Zertifikate |
| IKE-Version | IKEv1 | IKEv2 |

Die gewählten Parameter sind für Packet Tracer und das Lernziel angemessen,
entsprechen aber nicht dem heutigen Produktivstandard.

## 12. Fazit und Reflexion

Das Projektziel wurde erreicht: Beide Standorte kommunizieren verschlüsselt über
einen automatisch aufgebauten IPsec-Tunnel.

**Fachlich gelernt:**

- Trennung von IKE Phase 1 (ISAKMP SA) und Phase 2 (IPsec SA)
- Bedeutung der ACL als Definition des „interessanten Verkehrs“
- Abhängigkeit des Tunnels von der korrekten Schnittstellenbindung
- Bewertung von Verschlüsselungsalgorithmen

**Methodisch gelernt:**

- Systematische Fehlersuche von Layer 1 bis zur Crypto Map
- Dokumentation von Testergebnissen statt reiner Behauptungen
- Ehrliche Benennung von Grenzen erhöht die Glaubwürdigkeit

**Verbesserungspotenzial:** IKEv2, Zertifikate, DPD, mehrere Standorte
(Hub-and-Spoke).

## 13. Quellen

- Cisco Systems: *IPsec Configuration Guide* (IOS)
- Cisco Networking Academy: *CCNA Security — Site-to-Site VPN*
- RFC 4301, RFC 4303
