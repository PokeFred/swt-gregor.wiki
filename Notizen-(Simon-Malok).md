# TODO-Liste

---

## Praktikum 1

### Aufgabe 1: Rollenverteilung
- [x] Rollen definieren und zuweisen

### Aufgabe 2: Technologiestack
- [x] Evaluation anhand Kriterien
- [x] Auswahl des Tech-Stacks

---

## Praktikum 2

### Aufgabe 1: Verteilungsdiagramm
- [x] Diagramm erstellen
- [ ] Abgleich mit Projekt

### Aufgabe 2: GitHub
- [x] Repository erstellen
- [x] Tutoren und Professoren einladen
- [x] User-Stories als Issues anlegen

---

## Praktikum 3

### Aufgabe 1: Projektstruktur anlegen

- [x] Backend External (Spring boot)
- [x] Mqtt Broker (Mosquitto)
- [x] Backend (Spring boot)
- [x] Database (Mysql)
- [x] Frontend (Svelte Kit)


### Aufgabe 2: Test des Build-Prozesses
- [x] Backend External
- [x] Mqtt Broker
- [x] Backend
- [x] Database
- [x] Frontend


### Aufgabe 3: Sprint-Planning
- [x] User Stories an Teammitgliedern zuweisen

---

## Praktikum 5

### Aufgabe 1: OOD-Klassendiagramme (UML) für Backend-Systeme
- [ ] Für Backend erstellt
    - [ ] Überprüft, ob konsistent mit Implmementierung
        
- [ ] Für Backend-External erstellt (?)
    - [ ] Überprüft, ob konsistent mit Implmementierung


### Aufgabe 2: Integration von Entwurfsmustern in das OOD-Klassendiagramm
- [ ] Entwurfsmuster implementiert
    - [x] Factory-Method (Erzeugungssmuster/Creational Pattern)
        - Beispiel: get Methode in der Klasse UserService
    - [x] DTO (Strukturmuster/Structural Pattern)
        - Beispiel: Klassen im dto Ordner
        - Fragen ob pattern in ordnung
        - https://www.baeldung.com/java-dto-pattern
    - [ ] State oder Iterator (Verhaltensmuster/Behavioral Pattern)
        - hinschreiben wo es im code ist

- [ ] Entwurfsmuster im Klassendiagramm markiert
    - Farblich oder mit Notation
- [ ] Begründung, warum man die Patterns nutzt

---

## Implementierung
- [ ] Locations von Backend-External nach Backend (via MQTT) persistent speichern
- [ ] State Klassen persistent speichern (LocationModel)
- [ ] CourseModel hilfsangebote variable
- [ ] GET und PATCH route für personality (update geht nicht)
- [ ] Apartment Controller
- [ ] Fürs profile GET und PATCH route (Fürs updaten)
- [ ] Eine Seite mit Kursangeboten
    - [ ] Eine Seite zum Erstellen
    - [ ] GET, PATCH, POST, DELETE methoden
    - [ ] filter methode (GET)
- [ ] Eine Seite mit Wohnungen
    - [ ] Eine Seite zum Erstellen
    - [ ] GET, PATCH, POST, DELETE methoden
    - [ ] filter methode (GET)
- [ ] Eine Seite mit Locations
    - [ ] GET, ALL methoden
- [ ] Login (Wilkokmmen) Seite verfeinern (Wohnungen, Angebote etc. sehen)

---

## Sonstiges
- [ ] Ungenutzte Klassen/Methoden löschen (z.B. Utils, NoPersonalityException)
- [ ] State aus model ordner verschieben (vielleicht)
    - Gucken ob es dort rein gehört (wird als submodal angezeigt)
- [ ] Kontrolle, ob schichtprinzip durchgeführt
- [ ] Fragen, ob daten von Frontend nach Backend direkt in model gemapped werden sollen (wegen DTO pattern, ansonsten DTOs nutzen)


---

## Hinweise

### Klassendiagramm:
- Alle im Modell dargestellten Klassen mussen in der Implementierung vorhanden sein.
- Assoziationen aus dem Modell sind korrekt in Code umzusetzen.
- Vererbungsbeziehungen sind entsprechend der Modellierung korrekt zu implementieren oder bei Bedarf durch alternative Entwurfsmuster zuersetzen.
- Schnittstellen (Interfaces) und abstrakte Klassen sind gemäß der UML-Notation
zu modellieren und in der Implementierung entsprechend zu realisieren
- Halten Sie ihr Klassendiagramm übersichtlich! Methoden und Attribute
sollen grunds¨atzlich nicht im Klassendiagramm mit modelliert werden.
Ausnahme: Bei den Klasssen, die an einem Entwurfsmuster beteiligt sind, mussen Sie alle relevanten Methoden und Attribute mit modellieren.
Achten Sie dabei auf die korrekten Sichtbarkeiten (public, private, protected) von
Attributen und Methoden gemäß den UML-Konventionen.

### Schichten Backend:
1. Präsentationsschicht
    - controller
2. Geschäftslogikschicht
    - service
3. Datenzugriffsschicht
    - repository

### Nutzung von Model/DTO:
- controller:
    - dto
- service:
    - model
- repository:
    - model

### Ordnerstruktur Backend:
- config
    - Konfigurationen wie z.B. MQTT, Cors (Cross-Origin Resource Sharing)
- controller
    - REST-Controller (Representational State Transfer)
    - Schnittstelle
- dto
    - Data Transfer Objects
    - Für der Datentransfer von Backend zu Frontend mithilfe eines controllers
- exception? (wahrscheinlich entfernen)
    - ...
- model
    - Fachklassen
    - Werden in der Datenbank persistent abgebildet
- repository
    - Datenbankzugriffe
    - Create, Read, Update Delete (CRUD)
- service
    - Fachlogik
    - Nutzt models, repositories, um Fachlogik zu implementieren
- utils? (wahrscheinlich entfernen)
    - ...

### Implementierung:
- Beispielcode zur implementation von Klassen im Cheat Sheet von Cedric
    - DTO
    - Model
    - Repository
    - Service
    - Controller