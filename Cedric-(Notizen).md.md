```bash
$ git clone https://github.com/PokeFred/swt-gregor.git
$ cd swt-gregor
$ docker compose up -d --build

$ cd Backend
$ chmod +x ./gradlew
$ ./gradlew run

$ docker compose down && docker compose up -d --build
$ docker logs swt_frontend
$ docker logs swt_backend
```

## Base Controller
- `<backend>/src/main/java/de/gregor/swt/controller/UserController.java`
- Session Stuff is in UserController too

## User
- `<backend>/src/main/java/de/gregor/swt/service/UserService.java`
- `<backend>/src/main/java/de/gregor/swt/repository/UserRepository.java`
- `<backend>/src/main/java/de/gregor/swt/model/UserModel.java`
- `<backend>/src/main/java/de/gregor/swt/dto/UserDTO.java`

## Session
- `<backend>/src/main/java/de/gregor/swt/service/SessionService.java`
- `<backend>/src/main/java/de/gregor/swt/repository/SessionRepository.java`
- `<backend>/src/main/java/de/gregor/swt/model/SessionModel.java`
- `<backend>/src/main/java/de/gregor/swt/dto/SessionDTO.java`
