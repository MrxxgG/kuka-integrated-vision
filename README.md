# KUKA Integrated Vision – kamerabasiertes Pick-and-Place

C++-Anwendung unter Linux, die einen KUKA-Industrieroboter (KR 6 R900 sixx) kamerabasiert steuert: Objekte werden per Kamera erkannt, lokalisiert und vom Roboter automatisch gegriffen.

Hochschulprojekt an der Hochschule Bielefeld (HSBI), 10/2025 – 04/2026.

![KUKA Integrated Vision](kuka_code.jpeg)
https://lnkd.in/p/euUkt2JY


## Funktionen

- **Objekterkennung mit OpenCV:** Erkennung und Lokalisierung aller Objekte im Arbeitsbereich
- **Koordinatentransformation:** Umrechnung von Pixel- in Roboterkoordinaten
- **Automatische Zielauswahl:** Das Objekt mit dem geringsten Abstand zum Referenzkoordinatensystem wird als erstes gegriffen
- **Kommunikation PC – Robotersteuerung:** TCP/IP über KUKA EthernetKRL, direkte Ethernet-Verbindung
- **Qt5-Oberfläche:** Echtzeit-Statusanzeige für Objekterkennung, Armbewegung und Greifvorgang

## Technologien

| Bereich | Eingesetzt |
|---|---|
| Sprache | C++ |
| Betriebssystem | Linux |
| Bildverarbeitung | OpenCV |
| Oberfläche | Qt5 |
| Kommunikation | TCP/IP, KUKA EthernetKRL |
| Entwicklungsumgebung | Code::Blocks |
| Versionsverwaltung | Git |

## Ablauf

1. Die Kamera nimmt den Arbeitsbereich auf.
2. OpenCV erkennt die Objekte und bestimmt ihre Position im Bild.
3. Die Pixelkoordinaten werden in Roboterkoordinaten umgerechnet.
4. Die Anwendung wählt das nächstgelegene Objekt aus.
5. Die Zielkoordinaten werden per TCP/IP über EthernetKRL an die Robotersteuerung gesendet.
6. Der Roboter fährt zum Objekt, greift es und legt es ab.
7. Die Qt5-Oberfläche zeigt jeden Schritt in Echtzeit an.

## Ergebnis

In der ersten Version erkannte das System nur ein einziges Objekt. Nach der Überarbeitung des Codes erkennt es alle Objekte im Arbeitsbereich und arbeitet sie der Reihe nach ab, beginnend mit dem nächstgelegenen. Die vollständigen Pick-and-Place-Abläufe wurden am realen Roboter in Betrieb genommen.

## Dokumentation

Die Projektdokumentation liegt im Repository.

## Kontakt

Godlov Tabow Manfouo – Mechatronik-Student (B.Sc.), Hochschule Bielefeld
[LinkedIn](https://www.linkedin.com/in/gtmanfouo/) · [Portfolio](https://uptalent.site/godlov-tman)
