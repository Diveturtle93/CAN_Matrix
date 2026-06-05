# CAN_Matrix

Sammlung von BUSMASTER-Datenbanken (DBF) zur Dokumentation und Analyse der
CAN-Kommunikation verschiedener Komponenten eines Elektrofahrzeugs.

## Überblick

Dieses Repository enthält CAN-Datenbanken für selbst entwickelte Steuergeräte
sowie für ausgewählte Fahrzeugkomponenten, deren CAN-Kommunikation bekannt
oder analysiert wurde.

Die enthaltenen Datenbanken beschreiben hauptsächlich die von den jeweiligen
Steuergeräten gesendeten Nachrichten (TX-Nachrichten). Eine vollständige
Fahrzeug-CAN-Matrix ist nicht Bestandteil dieses Repositories.

## Enthaltene Datenbanken

| Datei | Beschreibung |
|---------|-------------|
| BMS.dbf | Nachrichten des Batteriemanagementsystems |
| BMS-Zellen.dbf | Zellspannungen und Zellüberwachungsdaten |
| Bamocar.dbf | Nachrichten des Bamocar Motorcontrollers |
| DCDC.dbf | Kommunikation des DC/DC-Wandlers |
| EAuto.dbf | Nachrichten eines Serienfahrzeugs zur Ansteuerung und Simulation vorhandener Steuergeräte |
| IVT-Mod.dbf | IVT-Mod Messsystem |
| Motorsteuergeraet.dbf | Nachrichten des Motorsteuergeraets |
| Stromsensor.dbf | Stromsensor-Kommunikation |

## Besonderheit EAuto

Die Datenbank `EAuto.dbf` enthält Nachrichten, die aus einem bestehenden
Fahrzeugnetzwerk ermittelt wurden.

Diese Nachrichten können beispielsweise verwendet werden, um:

- originale Steuergeräte anzusprechen,
- fehlende Fahrzeugsteuergeräte zu simulieren,
- Fahrzeugfunktionen zu aktivieren,
- Testaufbauten außerhalb des Originalfahrzeugs zu realisieren.

Die enthaltenen Informationen basieren auf der Analyse der vorhandenen
Fahrzeugkommunikation und stellen keine vollständige Fahrzeugbeschreibung dar.

## Verwendungszweck

Die Datenbanken dienen zur:

- Dokumentation von CAN-Nachrichten
- Dekodierung von CAN-Telegrammen
- Analyse von CAN-Logs
- Entwicklung neuer Steuergeräte
- Integration bestehender Fahrzeugkomponenten
- Simulation von Fahrzeugnetzwerken
- Inbetriebnahme und Diagnose

## Dateiformat

Die Dateien liegen im DBF-Format für BUSMASTER vor.

Zur Verwendung:

1. Datenbank in BUSMASTER laden.
2. CAN-Schnittstelle konfigurieren.
3. CAN-Kommunikation starten.
4. Nachrichten werden automatisch dekodiert dargestellt.

## Hinweise

- Die Datenbanken beschreiben überwiegend die von den jeweiligen Steuergeräten
gesendeten Nachrichten.
- Empfangsnachrichten (RX) sind nicht zwangsläufig vollständig dokumentiert.
- Signalnamen, Skalierungen und Einheiten entsprechen dem jeweiligen Entwicklungsstand.
- Änderungen an Nachrichten-IDs sollten sorgfältig dokumentiert werden, um die
Kompatibilität zwischen den Steuergeräten sicherzustellen.

## Repository-Struktur

```
CAN_Matrix/
├── BMS.dbf
├── BMS-Zellen.dbf
├── Bamocar.dbf
├── DCDC.dbf
├── EAuto.dbf
├── IVT-Mod.dbf
├── Motorsteuergeraet.dbf
└── Stromsensor.dbf
```

## Lizenz

Siehe LICENSE-Datei.