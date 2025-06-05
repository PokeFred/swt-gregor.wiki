# Guides
```shell
$ git clone https://github.com/PokeFred/swt-gregor.git
$ cd swt-gregor
$ docker compose up -d --build

$ docker compose down
```

## Ports
```
Frontend
https://127.0.0.1:3000

Backend
http://127.0.0.1:3001

Backend-External
http://127.0.0.1:3002

Database
http://127.0.0.1:3306
```

## Frontend
```shell
# base setup
$ cd frontend
$ npm install

# Development-Mode
$ npm run dev

# Production-Mode
$ npm run build
$ npm start
```

## Backend
```shell
# base setup
$ cd Backend
$ .\gradlew.bat init

# Development-Mode
$ .\gradlew.bat run

# Production-Mode
$ .\gradlew.bat build
$ java -jar backend-0.0.0.jar
```

## Backend-External
Same as the normal backend (use `backend-external`-Folder)

# Praktikumsaufgaben

## Praktikum 01
1. Teambildung :white_check_mark:
2. Definition des Technologiestack :white_check_mark:

## Praktikum 02
1. Verteilungsdiagramm :white_check_mark:
2. GitHub einrichten :white_check_mark:

## Praktikum 03
1. Projektstruktur in Maven anlegen :white_check_mark:
2. Test des Build-Prozesses :white_check_mark:
3. Planen Sie Ihren ersten Sprint (Sprint-Planning) :white_check_mark:

# Tutorials
- https://malshani-wijekoon.medium.com/spring-boot-folder-structure-best-practices-18ef78a81819
- https://spring.io/guides/gs/accessing-data-mysql
- https://www.baeldung.com/lombok-builder-inheritance

# Docs
- https://eclipse.dev/paho/files/javadoc/org/eclipse/paho/client/mqttv3/package-summary.html
- https://docs.spring.io/spring-framework/reference/core.html
- https://docs.spring.io/spring-boot/reference/using/index.html
- https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/context/annotation/Configuration.html
