```bash
$ git clone https://github.com/PokeFred/swt-gregor.git
$ cd swt-gregor
$ docker compose up -d --build

$ cd backend
$ chmod +x ./gradlew
$ ./gradlew run

$ cd frontend
$ npm install # pnpm install
$ npm run dev # pnpm dev

$ docker compose down && docker compose up -d --build
$ docker logs swt_frontend
$ docker logs swt_backend
```

## How to write a controller

```
1. all
2. filter
3. get
4. post
5. patch
6. delete
```

## Modeling and Data Guide (Cheat Sheet)
Notes:
- User is just needed internal, not as request (no DTO to Model)

```java
@RequestMapping("/user")
public class UserController {
    private final UserService service;

    @Autowired
    public UserController(UserService service) {
        this.service = service;
    }

    @GetMapping("/")
    public ResponseEntity<List<UserDTO>> all() {
        try {
            List<UserDTO> users = this.service.getAll()
                .stream()
                .map(UserDTO::new)
                .collect(Collectors.toList());

            return new ResponseEntity<>(users, HttpStatus.OK);
        } catch (Exception exception) {
            System.out.println(exception.getMessage());
            return new ResponseEntity<>("Error: internal server error.", HttpStatus.INTERNAL_SERVER_ERROR);
        }
    }

    public static class UpdateData {
        private String identifier;

        @JsonCreator
        public UpdateData(@JsonProperty("identifier") String identifier) {
            this.identifier = identifier;
        }
    }

    @PostMapping
    public ResponseEntity<Void> update(@RequestBody UpdateData data) {
        try {
            System.out.println(data.identifier);
            return new ResponseEntity<>(HttpStatus.OK);
        } catch (Exception exception) {
            System.out.println(exception.getMessage());
            return new ResponseEntity<>("Error: internal server error.", HttpStatus.INTERNAL_SERVER_ERROR);
        }
    }
}
```

```java
@Service
public class UserService {
    private final UserRepository repository;

    @Autowired
    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public List<UserModel> getAll() {
        List<UserModel> arr = new ArrayList<>();
        repository.findAll().forEach(arr::add);

        return arr;
    }
}
```

```java
public interface UserRepository extends CrudRepository<UserModel, String> {}
```

```java
@Entity
public class UserModel {
    @Id
    private String identifier;
    // ... private not final attributes

    public UserModel() {} // Empty Constructor (No Parameter)

    public String getIdentifier() {
        return this.identifier;
    }

    public void setIdentifier(String identifier) {
        this.identifier = identifier;
    }

    // ... public getter & setter for the attributes
}
```

```java
public class UserDTO {
    private final String identifier;
    // ... private final attributes

    public UserDTO(UserModel model) {
        this.identifier = model.getIdentifier();
        // ... attributes
    }

    public String getIdentifier() {
        return this.identifier;
    }
    // ... public getter for the attributes
}
```

| Annotation     | Sinn/Zweck                    |
|----------------|-------------------------------|
| @GetMapping    | Abrufen einer Ressource       |
| @PostMapping   | Erstellen einer Ressource     |
| @PutMapping    | Aktualisieren einer Ressource |
| @DeleteMapping | Löschen einer Ressource       |


| Annotation     | Sinn/Zweck                    |
|----------------|-------------------------------|
| @RequestBody   | `public static class UpdateData {}`<br />`public ResponseEntity<Void> test(@RequestBody TestData data) {}` |
| @RequestParam  | Route: `/all?limit=5`<br /><br />`@GetMapping("/all")`<br />`public ResponseEntity<Void> test(@RequestParam(required = false, defaultValue = "10") int limit) {}` |
| @PathVariable  | `@GetMapping("/test/{id}")`<br />`public ResponseEntity<TestDTO> get(@PathVariable String id) {}` |

## Frontend (Roadmap)
- routes
    - (app)
        - app
            - courses
            - profile
                - [ ] +page.server.ts
                - [x] +page.svelte **[GET => /app/profile; Profile Page]**
            - [ ] +page.svelte **[GET => /app; Home Page with Fast Links]**
        - [x] +layout.server.ts
        - [x] +layout.svelte
    - (auth)
        - login
            - [x] +page.server.ts
            - [X] +page.svelte **[GET => /login; Login Page]**
        - logout
            - [x] +server.ts **[GET => /logout; Logout-Redirect Page]**
        - register
            - [x] +page.server.ts
            - [X] +page.svelte **[GET => /register; Sign up Page]**
    - (public)
        - [x] +page.svelte **[GET => /; Welcome Page]**
    - [X] +layout.server.ts
    - [X] +layout.svelte

## Backend (Roadmap)
- controller
    - [ ] AuthController
    - [x] UserController
    - [ ] SessionController
- service
    - [x] UserService
    - [x] SessionService
- repository
    - [x] UserRepository
    - [x] SessionRepository
- model
    - [x] UserModel
    - [x] SessionModel
- dto
    - [x] UserDTO
    - [x] SessionDTO

## Notes for work

- Profile [GET, PATCH]
- Personality [GET, PATCH]

## ToDo

- UserController
  - [ ] List<UserDTO> all()
  - [ ] List<UserDTO> filter()
    - Filter Options ?
  - [ ] UserDTO get(String identifier)
  - [ ] void post()
  - [ ] void patch(String identifier)
  - [ ] void delete (String identifier)
- SessionController
  - [ ] List<SessionDTO> all()
  - [ ] List<SessionDTO> filter()
    - Filter Options ?
  - [ ] SessionDTO get(String identifier)
  - [ ] void post()
  - [ ] void patch(String identifier)
  - [ ] void delete (String identifier)
- ApartmentController
  - [x] List<ApartmentDTO> all()
  - [ ] List<ApartmentDTO> filter()
    - Filter Options ?
  - [x] ApartmentDTO get(String identifier)
  - [x] void post()
  - [x] void patch(String identifier)
  - [x] void delete (String identifier)
- CoursesController
  - [x] List<CourseDTO> all()
  - [ ] List<CourseDTO> filter()
    - Filter Options ?
  - [x] CourseDTO get(String identifier)
  - [x] void post()
  - [x] void patch(String identifier)
  - [x] void delete (String identifier)
- LocationController (not created yet)
  - [ ] List<LocationDTO> all()
  - [ ] List<LocationDTO> filter()
    - Filter Options ?
  - [ ] LocationDTO get(String identifier)
  - [ ] void post()
  - [ ] void patch(String identifier)
  - [ ] void delete (String identifier)

## Future Work

- [Controller] all()/filter() -> needing pagination
- [Controller] post()/patch() -> data checks on form body
- [Controller] * -> roles to check authorization

<br />

- UserService
  - [x] boolean exists(String identifier)
  - [x] boolean existsByEmail(String email)
  - [x] List<UserModel> all()
  - [x] List<UserModel> filter(args...)
  - [x] Optional<UserModel> get(String identifier)
  - [x] Optional<UserModel> getByEmail(String email)
  - [x] Optional<UserModel> getBySession(SessionModel session)
  - [x] void create(args...)
  - [x] void update(args...)
  - [x] void delete(String identifier)
- SessionService
  - [x] boolean exists(String identifier)
  - [x] List<SessionModel> all()
  - [x] List<SessionModel> filter(args...)
  - [x] Optional<SessionModel> get(String identifier)
  - [x] Optional<SessionModel> getByUser(String user)
  - [x] void create(args...)
  - [x] void update(args...)
  - [x] void delete(String user)
  - [x] boolean isValid(SessionModel session)
- ApartmentService
  - [x] boolean exists(String identifier)
  - [x] List<ApartmentModel> all()
  - [x] List<ApartmentModel> filter(args...)
  - [x] Optional<ApartmentModel> get(String identifier)
  - [x] void create(args...)
  - [x] void update(args...)
  - [x] void delete(String identifier)
- CoursesService
  - [x] boolean exists(String identifier)
  - [x] List<CourseModel> all()
  - [x] List<CourseModel> filter(args...)
  - [x] Optional<CourseModel> get(String identifier)
  - [x] void create(args...)
  - [x] update(args...)
  - [x] void delete(String identifier)
- LocationService
  - [x] boolean exists(String identifier)
  - [x] List<LocationModel> all()
  - [x] List<LocationModel> filter(args...)
  - [x] Optional<LocationModel> get(String identifier)
  - [x] void create(args...)
  - [x] void update(args...)
  - [x] void delete(String identifier)
