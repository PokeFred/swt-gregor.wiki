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
- [x] Abgleich mit Projekt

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
        
- [ ] Für Backend-External erstellt
    - [ ] Überprüft, ob konsistent mit Implmementierung


### Aufgabe 2: Integration von Entwurfsmustern in das OOD-Klassendiagramm
- [x] Entwurfsmuster implementiert
    - [x] Factory-Method (Erzeugungssmuster/Creational Pattern)
        - Beispiel: create Methode in der Klasse UserService
            - [x] Muss noch ein Objekt davon returnen
            - im uml müssen nur die services ausgeschrieben sein. modals sind egal 
        - https://www.geeksforgeeks.org/system-design/factory-method-for-designing-pattern/
        - ![Pattern UML Example](https://media.geeksforgeeks.org/wp-content/uploads/20240401155141/FactoryMethodDesignPattern.jpg)
        - [x] Kontrolliert
            - [x] Abstrakte Factory und Abstrakte objekte 
    - [x] Proxy (Strukturmuster/Structural Pattern)
        - Beispiel: MqttService (Backend-External), Wrapped MqttAsyncClient, um einen konfigurierten Mqtt client bereitzustellen
        - https://www.geeksforgeeks.org/system-design/proxy-design-pattern/
        - ![Pattern UML Example](https://media.geeksforgeeks.org/wp-content/uploads/20240205165856/proxypatternclassdiagram.webp)
        - Proxy leitet Befehle an das echte Objekt weiter
        - [x] Kontrolliert
    - [x] State Pattern (Verhaltensmuster/Behavioral Pattern)
        - [ ] Nutzung der States auch im Frontend (handle methoden der einzelnen states sinnvoll genutzt)
        - Beispiel: CourseState Klasse. Benutzt im CourseModel
        - https://www.geeksforgeeks.org/system-design/state-design-pattern/
        - ![Pattern UML Example](https://media.geeksforgeeks.org/wp-content/uploads/20240212160624/ClassDiagramState.webp)
        - [x] Kontrolliert

- [x] Entwurfsmuster im Klassendiagramm markiert
    - Farblich oder mit Notation
- [x] Begründung, warum man die Patterns nutzt

- Nur Patterns nutzen, die in der VL aufgelistet wurden

---

## Implementierung
- Verschoben als Tickets (Issues) im Github Project.

---

## Sonstiges
- [ ] Ungenutzte Klassen/Methoden löschen
- [ ] Kontrolle, ob schichtprinzip durchgeführt
- [ ] Fragen, ob daten von Frontend nach Backend direkt in model gemapped werden sollen (wegen DTO pattern, ansonsten DTOs nutzen)
- [ ] Vor der Prüfung die Ports, die zum Debuggen offen sind in Docker (z.B. DB) auskommentieren.
  - Weil Docker Internes Netzwerk & keine geöffneten Ports => Keine Security Tokens (bsp. API-Tokens) nötig
- [ ] Readme im Github.
- [ ] Backend anstatt Svelte Backend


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
- model
    - Fachklassen
    - Werden in der Datenbank persistent abgebildet
- repository
    - Datenbankzugriffe
    - Create, Read, Update Delete (CRUD)
- service
    - Fachlogik
    - Nutzt models, repositories, um Fachlogik zu implementieren

### Implementierung:
- Beispielcode zur implementation von Klassen im Cheat Sheet von Cedric
    - DTO
    - Model
    - Repository
    - Service
    - Controller
- Bei POST und PATCH beim controller müsste man einen check machen, ob richtige Daten ankommen
- @CrossOrigin anstatt Cors