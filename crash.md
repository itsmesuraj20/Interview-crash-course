# Complete Interview Answers - Java Full Stack (200+ Questions)

## Java Answers (40 Questions)

### Core Java

**1. What are the main features of Java 8?**
- Lambda expressions for functional programming
- Stream API for data processing
- Optional class to avoid NullPointerException
- Method references (::)
- Default and static methods in interfaces
- New Date/Time API (java.time package)
- Functional interfaces (@FunctionalInterface)
- Parallel streams for concurrent processing

**2. Explain the difference between JDK, JRE, and JVM.**
- **JVM (Java Virtual Machine)**: Runtime environment that executes Java bytecode
- **JRE (Java Runtime Environment)**: JVM + libraries needed to run Java applications
- **JDK (Java Development Kit)**: JRE + development tools (compiler, debugger, etc.)

**3. What is the difference between equals() and == in Java?**
- **==**: Compares reference/memory address for objects, values for primitives
- **equals()**: Compares content/value of objects (can be overridden)
```java
String s1 = new String("hello");
String s2 = new String("hello");
s1 == s2; // false (different references)
s1.equals(s2); // true (same content)
```

**4. Explain method overloading vs method overriding.**
- **Overloading**: Same method name, different parameters (compile-time polymorphism)
- **Overriding**: Child class provides specific implementation of parent method (runtime polymorphism)

**5. What are checked and unchecked exceptions?**
- **Checked**: Must be handled at compile time (IOException, SQLException)
- **Unchecked**: Runtime exceptions, not mandatory to handle (NullPointerException, ArrayIndexOutOfBoundsException)

**6. How does garbage collection work in Java?**
GC automatically manages memory by:
- Identifying objects no longer referenced
- Marking unreachable objects for deletion
- Sweeping/compacting memory
- Common algorithms: Serial, Parallel, G1, ZGC

**7. What is the difference between String, StringBuilder, and StringBuffer?**
- **String**: Immutable, thread-safe, creates new object for modifications
- **StringBuilder**: Mutable, not thread-safe, better performance
- **StringBuffer**: Mutable, thread-safe, synchronized methods

**8. Explain the concept of multithreading in Java.**
Multithreading allows concurrent execution of multiple threads:
- Extends Thread class or implements Runnable interface
- Benefits: Better resource utilization, responsiveness
- Challenges: Synchronization, deadlocks, race conditions

**9. What are lambda expressions and when would you use them?**
Anonymous functions for functional programming:
```java
// Before Java 8
Comparator<String> comp = new Comparator<String>() {
    public int compare(String a, String b) {
        return a.compareTo(b);
    }
};

// With Lambda
Comparator<String> comp = (a, b) -> a.compareTo(b);
```

**10. What is the Stream API and its benefits?**
Functional approach to process collections:
- Declarative programming style
- Built-in parallel processing
- Lazy evaluation
- Rich set of operations (filter, map, reduce)

### Advanced Java

**11. Explain the concept of reflection in Java.**
Ability to inspect and manipulate classes, methods, fields at runtime:
```java
Class<?> clazz = MyClass.class;
Method method = clazz.getMethod("methodName");
method.invoke(objectInstance);
```

**12. What are annotations and how do you create custom annotations?**
Metadata for classes, methods, fields:
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface MyAnnotation {
    String value() default "";
}
```

**13. What is the difference between synchronized and volatile keywords?**
- **synchronized**: Provides mutual exclusion and memory visibility
- **volatile**: Ensures memory visibility but not atomicity

**14. Explain the producer-consumer problem and how to solve it.**
Classic concurrency problem solved using:
- BlockingQueue (recommended)
- wait()/notify() with synchronized blocks
- Semaphores or CountDownLatch

**15. What are generics and why are they useful?**
Type parameters for classes/methods:
- Type safety at compile time
- Eliminates type casting
- Code reusability
```java
List<String> list = new ArrayList<>(); // Type safe
```

**16. What is the difference between ArrayList and LinkedList?**
- **ArrayList**: Dynamic array, fast random access O(1), slow insertion/deletion O(n)
- **LinkedList**: Doubly linked list, fast insertion/deletion O(1), slow random access O(n)

**17. Explain HashMap internal working.**
- Uses array of buckets with hash function
- Hash collision handled by chaining (linked list/red-black tree)
- Load factor determines when to resize
- Java 8+ converts chains to trees when size > 8

**18. What are design patterns? Name a few you've used.**
Reusable solutions to common problems:
- **Singleton**: One instance (Database connection)
- **Factory**: Object creation (DriverManager)
- **Observer**: Event handling (Spring Events)
- **Builder**: Complex object construction

**19. What is dependency injection?**
Design pattern where dependencies are provided externally:
- Reduces coupling between classes
- Improves testability
- Spring Framework implements DI container

**20. Explain the concept of immutable objects.**
Objects whose state cannot be changed after creation:
- String, Integer, LocalDate are immutable
- Benefits: Thread safety, caching, security
- Make fields final, no setters, defensive copying

### Java 8+ Features

**21. What are Optional classes and how do they prevent NullPointerException?**
Container for potentially null values:
```java
Optional<String> optional = Optional.ofNullable(getString());
optional.ifPresent(System.out::println);
String result = optional.orElse("default");
```

**22. Explain functional interfaces with examples.**
Interfaces with single abstract method:
```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
Calculator add = (a, b) -> a + b;
```

**23. What are method references in Java 8?**
Shorthand for lambda expressions:
```java
// Lambda
list.forEach(x -> System.out.println(x));
// Method reference
list.forEach(System.out::println);
```

**24. Explain parallel streams and their use cases.**
Automatic parallelization of stream operations:
```java
list.parallelStream()
    .filter(x -> x > 10)
    .collect(Collectors.toList());
```
Use for CPU-intensive operations on large datasets.

**25. What are default methods in interfaces?**
Methods with implementation in interfaces:
```java
interface MyInterface {
    default void defaultMethod() {
        System.out.println("Default implementation");
    }
}
```

**26. Explain the concept of CompletableFuture.**
Asynchronous programming support:
```java
CompletableFuture<String> future = CompletableFuture
    .supplyAsync(() -> fetchData())
    .thenApply(data -> processData(data));
```

**27. What are the new date and time APIs in Java 8?**
java.time package replacing Date/Calendar:
- LocalDate, LocalTime, LocalDateTime
- ZonedDateTime for timezone
- Period and Duration for time amounts
- Immutable and thread-safe

**28. What is the difference between map() and flatMap()?**
- **map()**: One-to-one transformation
- **flatMap()**: One-to-many transformation, flattens nested structures
```java
// map: Stream<String> -> Stream<Integer>
stream.map(String::length)

// flatMap: Stream<List<String>> -> Stream<String>
stream.flatMap(List::stream)
```

**29. Explain collectors in Stream API.**
Utility for collecting stream results:
```java
// Group by
Map<String, List<Person>> byCity = people.stream()
    .collect(Collectors.groupingBy(Person::getCity));

// Custom collector
Collector<String, ?, String> joining = Collectors.joining(", ");
```

**30. What are the performance implications of using streams?**
- Overhead for simple operations on small collections
- Benefits for complex operations and parallel processing
- Lazy evaluation improves performance
- Boxing/unboxing overhead with primitives

### Memory Management & Performance

**31. Explain different types of memory areas in JVM.**
- **Heap**: Object storage (Young + Old generation)
- **Stack**: Method calls, local variables
- **Method Area**: Class metadata, constants
- **PC Register**: Current instruction pointer
- **Native Method Stack**: Native method calls

**32. What causes OutOfMemoryError and how to resolve it?**
Causes:
- Memory leaks (unclosed resources)
- Large object allocation
- Insufficient heap size

Solutions:
- Increase heap size (-Xmx)
- Profile and fix memory leaks
- Optimize data structures

**33. What are weak references and when would you use them?**
References that don't prevent garbage collection:
- WeakReference, SoftReference, PhantomReference
- Use cases: Caches, event listeners, observer patterns

**34. Explain JVM tuning parameters.**
- **-Xms**: Initial heap size
- **-Xmx**: Maximum heap size
- **-XX:NewRatio**: Old/Young generation ratio
- **-XX:+UseG1GC**: G1 garbage collector
- **-XX:MaxGCPauseMillis**: GC pause time target

**35. What is memory leak in Java and how to detect it?**
Objects not garbage collected despite being unused:
- Detection: Profilers (JVisualVM, MAT), heap dumps
- Common causes: Static collections, listeners, unclosed resources

**36. Explain the concept of finalize() method.**
Called before garbage collection (deprecated in Java 9):
- Unreliable timing
- Performance impact
- Use try-with-resources instead

**37. What are the different garbage collection algorithms?**
- **Serial GC**: Single-threaded, small applications
- **Parallel GC**: Multi-threaded, default for server applications
- **G1 GC**: Low latency, large heaps
- **ZGC**: Ultra-low latency, very large heaps

**38. How do you profile Java applications?**
Tools and techniques:
- JProfiler, YourKit for comprehensive profiling
- JVisualVM for basic monitoring
- Application Performance Monitoring (APM) tools
- JFR (Java Flight Recorder) for production

**39. What is the difference between heap and stack memory?**
- **Stack**: Thread-local, method calls, primitives, references
- **Heap**: Shared, objects, garbage collected

**40. Explain the concept of thread pool and its benefits.**
Pre-created threads for task execution:
```java
ExecutorService executor = Executors.newFixedThreadPool(10);
executor.submit(() -> doWork());
```
Benefits: Resource management, reduced thread creation overhead

## Spring Boot Answers (40 Questions)

### Spring Boot Basics

**41. What is Spring Boot and what are its advantages?**
Framework for creating production-ready Spring applications:
- Auto-configuration
- Embedded servers (Tomcat, Jetty)
- Starter dependencies
- Production-ready features (metrics, health checks)
- Minimal configuration

**42. Explain the concept of auto-configuration in Spring Boot.**
Automatically configures beans based on:
- Classpath dependencies
- Existing beans
- Property values
Uses @EnableAutoConfiguration and condition annotations

**43. What is the difference between Spring and Spring Boot?**
- **Spring**: Core framework requiring extensive configuration
- **Spring Boot**: Opinionated framework with sensible defaults and auto-configuration

**44. What are Spring Boot starters?**
Pre-configured dependency descriptors:
- spring-boot-starter-web: Web applications
- spring-boot-starter-data-jpa: JPA with Hibernate
- spring-boot-starter-security: Security features

**45. Explain the Spring Boot application architecture.**
Layered architecture:
- **Controller**: Handle HTTP requests
- **Service**: Business logic
- **Repository**: Data access
- **Model**: Data entities

**46. What is @SpringBootApplication annotation?**
Combination of three annotations:
```java
@SpringBootConfiguration // Configuration class
@EnableAutoConfiguration // Auto-configuration
@ComponentScan // Component scanning
```

**47. How does Spring Boot handle configuration?**
Configuration sources (priority order):
1. Command line arguments
2. System properties
3. application.properties/yml
4. Default properties

**48. What are profiles in Spring Boot?**
Environment-specific configurations:
```properties
# application-dev.properties
spring.datasource.url=jdbc:mysql://localhost/dev_db

# application-prod.properties
spring.datasource.url=jdbc:mysql://prod-server/prod_db
```
Activate with: `spring.profiles.active=dev`

**49. Explain the concept of Spring Boot Actuator.**
Production-ready features:
- Health checks (/actuator/health)
- Metrics (/actuator/metrics)
- Application info (/actuator/info)
- Environment details (/actuator/env)

**50. What is the purpose of application.properties file?**
Central configuration file for:
- Database connections
- Server port
- Logging levels
- Custom application properties

### Dependency Injection & IoC

**51. What is Inversion of Control (IoC)?**
Design principle where control is transferred to framework:
- Framework manages object lifecycle
- Dependencies injected rather than created
- Promotes loose coupling

**52. Explain different types of dependency injection.**
- **Constructor injection**: Dependencies via constructor (recommended)
- **Setter injection**: Dependencies via setter methods
- **Field injection**: Direct field injection (not recommended)

**53. What are the different bean scopes in Spring?**
- **Singleton**: One instance per container (default)
- **Prototype**: New instance per request
- **Request**: One per HTTP request
- **Session**: One per HTTP session
- **Application**: One per ServletContext

**54. What is the difference between @Component, @Service, and @Repository?**
Stereotype annotations for semantic clarity:
- **@Component**: Generic component
- **@Service**: Business logic layer
- **@Repository**: Data access layer (adds exception translation)

**55. Explain @Autowired annotation and its alternatives.**
Dependency injection annotation:
```java
@Autowired
private UserService userService;

// Alternatives
@Inject // JSR-330
@Resource // JSR-250
```

**56. What is constructor injection vs setter injection?**
- **Constructor**: Dependencies provided during object creation (immutable, required dependencies)
- **Setter**: Dependencies set after object creation (optional dependencies)

**57. How do you handle circular dependencies?**
Solutions:
- Use setter injection instead of constructor
- @Lazy annotation
- Redesign to avoid circular dependency
- ApplicationContextAware interface

**58. What is @Qualifier annotation used for?**
Resolves ambiguity when multiple beans of same type exist:
```java
@Autowired
@Qualifier("primaryUserService")
private UserService userService;
```

**59. Explain the concept of Spring container.**
Core of Spring framework managing beans:
- ApplicationContext (recommended)
- BeanFactory (basic container)
- Handles bean lifecycle, DI, AOP

**60. What are the lifecycle methods of Spring beans?**
```java
@PostConstruct
public void init() { /* initialization */ }

@PreDestroy
public void cleanup() { /* cleanup */ }
```

### Spring Boot Features

**61. How do you create RESTful web services using Spring Boot?**
```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        return ResponseEntity.ok(user);
    }
    
    @PostMapping
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User saved = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(saved);
    }
}
```

**62. What is @RestController vs @Controller?**
- **@Controller**: Returns view names for MVC
- **@RestController**: @Controller + @ResponseBody, returns data directly

**63. Explain different HTTP status codes you would use in REST APIs.**
- **200 OK**: Successful GET
- **201 Created**: Successful POST
- **204 No Content**: Successful DELETE
- **400 Bad Request**: Invalid input
- **401 Unauthorized**: Authentication required
- **404 Not Found**: Resource not found
- **500 Internal Server Error**: Server error

**64. How do you handle exceptions in Spring Boot?**
```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleUserNotFound(UserNotFoundException ex) {
        ErrorResponse error = new ErrorResponse("USER_NOT_FOUND", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
}
```

**65. What is @ResponseBody annotation?**
Indicates return value should be written directly to HTTP response body:
- Automatic serialization to JSON/XML
- Included in @RestController

**66. How do you validate input in Spring Boot?**
```java
@PostMapping("/users")
public ResponseEntity<User> createUser(@Valid @RequestBody CreateUserRequest request) {
    // Validation handled automatically
}

public class CreateUserRequest {
    @NotBlank
    @Size(min = 2, max = 50)
    private String name;
    
    @Email
    private String email;
}
```

**67. Explain content negotiation in Spring Boot.**
Automatic response format based on:
- Accept header
- URL extension (.json, .xml)
- Request parameter (format=json)

**68. How do you implement security in Spring Boot?**
```java
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2Login();
        return http.build();
    }
}
```

**69. What is Spring Boot DevTools?**
Development productivity features:
- Automatic restart on classpath changes
- Live reload for static resources
- Remote debugging capabilities
- Property defaults for development

**70. How do you test Spring Boot applications?**
```java
@SpringBootTest
class UserServiceTest {
    
    @Autowired
    private UserService userService;
    
    @MockBean
    private UserRepository userRepository;
    
    @Test
    void shouldFindUserById() {
        // Test implementation
    }
}

@WebMvcTest(UserController.class)
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void shouldReturnUser() throws Exception {
        mockMvc.perform(get("/api/users/1"))
            .andExpect(status().isOk());
    }
}
```

### Advanced Spring Boot

**71. How do you implement caching in Spring Boot?**
```java
@EnableCaching
@Service
public class UserService {
    
    @Cacheable("users")
    public User findById(Long id) {
        return userRepository.findById(id);
    }
    
    @CacheEvict("users")
    public void deleteUser(Long id) {
        userRepository.deleteById(id);
    }
}
```

**72. Explain Spring Boot microservices architecture.**
Architectural pattern with:
- Independent deployable services
- API communication (REST/messaging)
- Service discovery (Eureka)
- Load balancing
- Circuit breakers (Hystrix/Resilience4j)
- Distributed configuration

**73. How do you implement distributed configuration?**
Spring Cloud Config:
- Centralized configuration server
- Git-based configuration storage
- Environment-specific properties
- Dynamic refresh capabilities

**74. What is Spring Cloud and its components?**
Microservices toolkit:
- **Config**: Centralized configuration
- **Gateway**: API gateway
- **Circuit Breaker**: Fault tolerance
- **Service Discovery**: Service registration
- **Load Balancer**: Client-side load balancing

**75. How do you handle transactions in Spring Boot?**
```java
@Transactional
@Service
public class TransferService {
    
    @Transactional(propagation = Propagation.REQUIRED)
    public void transferMoney(Long fromId, Long toId, BigDecimal amount) {
        accountService.debit(fromId, amount);
        accountService.credit(toId, amount);
    }
}
```

**76. Explain @Transactional annotation.**
Declarative transaction management:
- **propagation**: Transaction propagation behavior
- **isolation**: Isolation level
- **rollbackFor**: Exceptions causing rollback
- **readOnly**: Read-only optimization

**77. How do you implement messaging in Spring Boot?**
```java
// RabbitMQ
@RabbitListener(queues = "user.queue")
public void handleUserMessage(UserEvent event) {
    processUserEvent(event);
}

// Kafka
@KafkaListener(topics = "user-events")
public void handleKafkaMessage(UserEvent event) {
    processUserEvent(event);
}
```

**78. What are Spring Boot metrics and monitoring?**
Actuator endpoints for monitoring:
- Application metrics (JVM, HTTP requests)
- Custom metrics with Micrometer
- Integration with monitoring systems (Prometheus, Grafana)
- Distributed tracing (Zipkin, Jaeger)

**79. How do you deploy Spring Boot applications?**
Deployment options:
- **JAR**: java -jar application.jar
- **WAR**: Traditional application servers
- **Docker**: Containerized deployment
- **Cloud**: AWS, Azure, GCP platforms
- **Kubernetes**: Container orchestration

**80. Explain externalized configuration in Spring Boot.**
Configuration outside the application:
- Environment variables
- Command line arguments
- Configuration files
- Configuration servers
- Cloud configuration services

## Hibernate Answers (30 Questions)

### Hibernate Basics

**81. What is Hibernate and what are its advantages?**
Object-Relational Mapping (ORM) framework:
- Eliminates boilerplate JDBC code
- Database independence
- Automatic SQL generation
- Caching mechanisms
- Lazy loading
- Transaction management

**82. Explain the architecture of Hibernate.**
Core components:
- **Configuration**: Database and mapping info
- **SessionFactory**: Thread-safe factory for sessions
- **Session**: Single-threaded, short-lived
- **Transaction**: Unit of work
- **Query**: HQL/Criteria API
- **Criteria**: Type-safe queries

**83. What is ORM and how does Hibernate implement it?**
Object-Relational Mapping bridges object-oriented and relational paradigms:
- Maps Java objects to database tables
- Annotations or XML for configuration
- Automatic CRUD operations
- Handles relationships and associations

**84. What is the difference between Hibernate and JDBC?**
- **JDBC**: Manual SQL, connection management, result set handling
- **Hibernate**: Automatic SQL generation, object mapping, caching, lazy loading

**85. What are the core interfaces of Hibernate?**
- **Configuration**: Bootstrap settings
- **SessionFactory**: Session factory
- **Session**: Persistence context
- **Transaction**: Transaction boundary
- **Query**: Database queries

**86. Explain Session and SessionFactory in Hibernate.**
- **SessionFactory**: Heavy-weight, thread-safe, one per application
- **Session**: Light-weight, not thread-safe, one per request/transaction

**87. What is the difference between save(), persist(), and merge()?**
```java
// save() - returns generated ID
Serializable id = session.save(entity);

// persist() - void return, JPA standard
session.persist(entity);

// merge() - returns merged entity
Entity merged = session.merge(entity);
```

**88. What are the different states of Hibernate objects?**
- **Transient**: Not associated with session
- **Persistent**: Associated with session and database
- **Detached**: Was persistent, session closed
- **Removed**: Marked for deletion

**89. Explain the concept of lazy loading.**
Deferred loading of associations:
```java
@Entity
public class User {
    @OneToMany(fetch = FetchType.LAZY)
    private List<Order> orders; // Loaded when accessed
}
```

**90. What is the N+1 select problem and how to solve it?**
Problem: One query + N additional queries for associations
Solutions:
- **@BatchSize**: Batch fetching
- **JOIN FETCH**: Eager loading with joins
- **@EntityGraph**: JPA 2.1 solution
- **Criteria with fetch**: Programmatic joins

### Hibernate Configuration

**91. How do you configure Hibernate in a Spring Boot application?**
```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost/mydb
spring.datasource.username=user
spring.datasource.password=password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**92. What is hibernate.cfg.xml file?**
Traditional Hibernate configuration file:
```xml
<hibernate-configuration>
    <session-factory>
        <property name="hibernate.connection.url">jdbc:mysql://localhost/mydb</property>
        <property name="hibernate.dialect">org.hibernate.dialect.MySQL8Dialect</property>
        <mapping class="com.example.User"/>
    </session-factory>
</hibernate-configuration>
```

**93. Explain different database connection pooling options.**
- **HikariCP**: Default in Spring Boot 2+, high performance
- **Tomcat JDBC**: Tomcat connection pool
- **Commons DBCP**: Apache commons pool
- **C3P0**: Legacy connection pool

**94. What are Hibernate dialects?**
Database-specific SQL generation:
- MySQL8Dialect
- PostgreSQL95Dialect
- Oracle12cDialect
- H2Dialect

**95. How do you configure second-level cache in Hibernate?**
```java
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class User {
    // entity definition
}

// Configuration
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.ehcache.EhCacheRegionFactory
```

**96. What is the difference between first-level and second-level cache?**
- **First-level**: Session-scoped, always enabled, prevents duplicate queries within session
- **Second-level**: SessionFactory-scoped, optional, shares data across sessions

**97. Explain different cache providers for Hibernate.**
- **EhCache**: Popular, feature-rich
- **Hazelcast**: Distributed caching
- **Infinispan**: Red Hat's distributed cache
- **Caffeine**: High-performance Java 8+ cache

**98. How do you enable SQL logging in Hibernate?**
```properties
# Show SQL
spring.jpa.show-sql=true

# Format SQL
spring.jpa.properties.hibernate.format_sql=true

# Show parameter values
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE
```

**99. What are the different fetching strategies in Hibernate?**
- **FetchType.LAZY**: Load when accessed (default for collections)
- **FetchType.EAGER**: Load immediately (default for @ManyToOne, @OneToOne)
- **@Fetch(FetchMode.JOIN)**: Join fetch
- **@Fetch(FetchMode.SUBSELECT)**: Subselect fetch

**100. How do you configure batch processing in Hibernate?**
```properties
spring.jpa.properties.hibernate.jdbc.batch_size=20
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
spring.jpa.properties.hibernate.jdbc.batch_versioned_data=true
```

### Hibernate Mappings & Relationships

**101. Explain different types of associations in Hibernate.**
- **@OneToOne**: Single entity relationship
- **@OneToMany**: Parent to multiple children
- **@ManyToOne**: Multiple entities to single parent
- **@ManyToMany**: Multiple entities to multiple entities

**102. What is the difference between @OneToMany and @ManyToOne?**
```java
// @OneToMany (Parent side)
@Entity
public class User {
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<Order> orders;
}

// @ManyToOne (Child side)
@Entity
public class Order {
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

**103. How do you implement Many-to-Many relationships?**
```java
@Entity
public class Student {
    @ManyToMany
    @JoinTable(
        name = "student_course",
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses;
}

@Entity
public class Course {
    @ManyToMany(mappedBy = "courses")
    private Set<Student> students;
}
```

**104. What is cascade in Hibernate mappings?**
Propagates operations to associated entities:
- **CascadeType.PERSIST**: Save operations
- **CascadeType.MERGE**: Update operations
- **CascadeType.REMOVE**: Delete operations
- **CascadeType.ALL**: All operations

**105. Explain orphan removal in Hibernate.**
Automatically deletes child entities when removed from parent collection:
```java
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Order> orders;
```

**106. What are the different inheritance mapping strategies?**
- **SINGLE_TABLE**: Single table with discriminator column
- **TABLE_PER_CLASS**: Table for each concrete class
- **JOINED**: Separate tables joined by foreign key

**107. How do you map composite primary keys?**
```java
@Entity
public class OrderItem {
    @EmbeddedId
    private OrderItemId id;
}

@Embeddable
public class OrderItemId {
    private Long orderId;
    private Long productId;
}
```

**108. What is @JoinColumn annotation?**
Specifies foreign key column for associations:
```java
@ManyToOne
@JoinColumn(name = "department_id", referencedColumnName = "id")
private Department department;
```

**109. Explain fetch types: LAZY vs EAGER.**
- **LAZY**: Load when accessed, prevents unnecessary data loading
- **EAGER**: Load immediately, may cause performance issues

**110. How do you handle bi-directional relationships?**
```java
// Use mappedBy to indicate relationship owner
@Entity
public class User {
    @OneToMany(mappedBy = "user")
    private List<Order> orders;
    
    public void addOrder(Order order) {
        orders.add(order);
        order.setUser(this); // Maintain bi-directional relationship
    }
}
```

## Spring MVC Answers (25 Questions)

### Spring MVC Basics

**111. What is Spring MVC architecture?**
Model-View-Controller pattern implementation:
- **Model**: Data and business logic
- **View**: Presentation layer
- **Controller**: Handles user input and coordinates

**112. Explain the flow of request processing in Spring MVC.**
1. DispatcherServlet receives request
2. HandlerMapping determines controller
3. Controller processes request
4. ModelAndView returned
5. ViewResolver resolves view
6. View renders response

**113. What is DispatcherServlet and its role?**
Front controller managing request lifecycle:
- Entry point for all requests
- Delegates to appropriate handlers
- Coordinates view resolution
- Handles exceptions

**114. What are the main components of Spring MVC?**
- **DispatcherServlet**: Front controller
- **HandlerMapping**: Maps URLs to controllers
- **Controller**: Request handler
- **ModelAndView**: Model and view data
- **ViewResolver**: Resolves view names to actual views
- **View**: Renders response

**115. What is ModelAndView in Spring MVC?**
Container for model data and view information:
```java
@RequestMapping("/users/{id}")
public ModelAndView getUser(@PathVariable Long id) {
    User user = userService.findById(id);
    ModelAndView mav = new ModelAndView("userDetail");
    mav.addObject("user", user);
    return mav;
}
```

**116. Explain @RequestMapping annotation.**
Maps HTTP requests to handler methods:
```java
@RequestMapping(value = "/users", method = RequestMethod.GET)
public String getUsers() { }

// Shorthand annotations
@GetMapping("/users")
@PostMapping("/users")
@PutMapping("/users/{id}")
@DeleteMapping("/users/{id}")
```

**117. What is the difference between @PathVariable and @RequestParam?**
```java
// @PathVariable - extracts from URL path
@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) { }

// @RequestParam - extracts from query parameters
@GetMapping("/users")
public List<User> getUsers(@RequestParam(defaultValue = "0") int page) { }
```

**118. How do you handle form submission in Spring MVC?**
```java
@PostMapping("/users")
public String createUser(@ModelAttribute User user, BindingResult result) {
    if (result.hasErrors()) {
        return "userForm";
    }
    userService.save(user);
    return "redirect:/users";
}
```

**119. What is @ModelAttribute annotation?**
Binds request parameters to model objects:
- Method level: Adds attributes to all requests
- Parameter level: Binds form data to objects

**120. How do you implement file upload in Spring MVC?**
```java
@PostMapping("/upload")
public String handleFileUpload(@RequestParam("file") MultipartFile file) {
    if (!file.isEmpty()) {
        // Save file
        file.transferTo(new File("uploads/" + file.getOriginalFilename()));
    }
    return "redirect:/success";
}
```

### Controllers & Views

**121. What are different return types from controller methods?**
- **String**: View name
- **ModelAndView**: Model and view
- **ResponseEntity**: Full HTTP response
- **@ResponseBody**: Direct response body
- **void**: For direct response writing

**122. How do you implement RESTful services using Spring MVC?**
```java
@RestController
@RequestMapping("/api/users")
public class UserRestController {
    
    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {
        return userService.findById(id)
            .map(user -> ResponseEntity.ok(user))
            .orElse(ResponseEntity.notFound().build());
    }
}
```

**123. What is content negotiation in Spring MVC?**
Automatically selects response format based on:
```java
@GetMapping(value = "/users/{id}", produces = {"application/json", "application/xml"})
public User getUser(@PathVariable Long id) {
    return userService.findById(id);
}
```

**124. How do you handle exceptions in Spring MVC?**
```java
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(UserNotFoundException.class)
    public ModelAndView handleUserNotFound(UserNotFoundException ex) {
        ModelAndView mav = new ModelAndView("error");
        mav.addObject("message", ex.getMessage());
        return mav;
    }
}
```

**125. What is @ExceptionHandler annotation?**
Handles specific exceptions in controllers:
```java
@Controller
public class UserController {
    
    @ExceptionHandler(ValidationException.class)
    public String handleValidation(ValidationException ex, Model model) {
        model.addAttribute("error", ex.getMessage());
        return "errorPage";
    }
}
```

**126. Explain view resolvers in Spring MVC.**
Resolves logical view names to actual views:
```java
@Bean
public ViewResolver viewResolver() {
    InternalResourceViewResolver resolver = new InternalResourceViewResolver();
    resolver.setPrefix("/WEB-INF/views/");
    resolver.setSuffix(".jsp");
    return resolver;
}
```

**127. What is the difference between redirect and forward?**
- **Redirect**: New HTTP request, URL changes, client-side
- **Forward**: Same request, URL unchanged, server-side

```java
// Redirect
return "redirect:/users";

// Forward
return "forward:/users";
```

**128. How do you implement internationalization (i18n)?**
```java
@Bean
public MessageSource messageSource() {
    ResourceBundleMessageSource messageSource = new ResourceBundleMessageSource();
    messageSource.setBasename("messages");
    return messageSource;
}

@Bean
public LocaleResolver localeResolver() {
    SessionLocaleResolver resolver = new SessionLocaleResolver();
    resolver.setDefaultLocale(Locale.ENGLISH);
    return resolver;
}
```

**129. What are interceptors in Spring MVC?**
Pre/post-processing of requests:
```java
public class LoggingInterceptor implements HandlerInterceptor {
    
    @Override
    public boolean preHandle(HttpServletRequest request, 
                           HttpServletResponse response, 
                           Object handler) {
        log.info("Request: {}", request.getRequestURI());
        return true;
    }
}
```

**130. How do you implement custom validators?**
```java
@Component
public class UserValidator implements Validator {
    
    public boolean supports(Class<?> clazz) {
        return User.class.equals(clazz);
    }
    
    public void validate(Object target, Errors errors) {
        User user = (User) target;
        if (user.getEmail() == null || !user.getEmail().contains("@")) {
            errors.rejectValue("email", "invalid.email");
        }
    }
}
```

### Advanced Spring MVC

**131. How do you implement AJAX calls with Spring MVC?**
```java
@PostMapping("/users/validate")
@ResponseBody
public Map<String, Boolean> validateUser(@RequestParam String email) {
    boolean isValid = userService.isEmailAvailable(email);
    return Collections.singletonMap("available", isValid);
}
```

**132. What is @ResponseEntity and when to use it?**
Complete HTTP response with status, headers, and body:
```java
@GetMapping("/users/{id}")
public ResponseEntity<User> getUser(@PathVariable Long id) {
    User user = userService.findById(id);
    if (user == null) {
        return ResponseEntity.notFound().build();
    }
    return ResponseEntity.ok()
        .header("Custom-Header", "value")
        .body(user);
}
```

**133. How do you implement content compression?**
```java
@Configuration
public class CompressionConfig {
    
    @Bean
    public FilterRegistrationBean<CompressionFilter> compressionFilter() {
        FilterRegistrationBean<CompressionFilter> registration = 
            new FilterRegistrationBean<>();
        registration.setFilter(new CompressionFilter());
        registration.addUrlPatterns("/*");
        return registration;
    }
}
```

**134. What are different scopes available in Spring MVC?**
- **Request**: Per HTTP request
- **Session**: Per HTTP session
- **Application**: Per ServletContext
- **Singleton**: One instance (default)
- **Prototype**: New instance each time

**135. How do you handle concurrent requests in Spring MVC?**
- Thread-safe services (stateless)
- Synchronized blocks for shared resources
- Concurrent collections
- Database-level concurrency control
- Optimistic/pessimistic locking

## Angular Answers (35 Questions)

### Angular Basics

**136. What is Angular and what are its key features?**
TypeScript-based web framework:
- Component-based architecture
- Two-way data binding
- Dependency injection
- Routing and navigation
- HTTP client
- Form handling
- Testing utilities

**137. What is the difference between AngularJS and Angular?**
- **AngularJS**: JavaScript-based, MVC architecture
- **Angular**: TypeScript-based, component architecture, mobile-first

**138. Explain the Angular architecture and building blocks.**
Core building blocks:
- **Components**: UI building blocks
- **Services**: Business logic
- **Modules**: Feature organization
- **Directives**: DOM manipulation
- **Pipes**: Data transformation
- **Guards**: Route protection

**139. What are components in Angular?**
Building blocks of Angular applications:
```typescript
@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})
export class UserComponent {
  user: User;
  
  constructor(private userService: UserService) {}
}
```

**140. What is data binding and its types?**
- **Interpolation**: {{expression}}
- **Property binding**: [property]="value"
- **Event binding**: (event)="handler()"
- **Two-way binding**: [(ngModel)]="property"

**141. What are directives in Angular?**
Classes that add behavior to elements:
- **Component directives**: Components with templates
- **Structural directives**: Change DOM structure (*ngIf, *ngFor)
- **Attribute directives**: Change appearance (ngClass, ngStyle)

**142. What is the difference between structural and attribute directives?**
- **Structural**: Add/remove DOM elements (*ngIf, *ngFor, *ngSwitch)
- **Attribute**: Change element appearance/behavior (ngClass, ngStyle, ngModel)

**143. Explain the component lifecycle hooks.**
```typescript
export class MyComponent implements OnInit, OnDestroy {
  
  ngOnInit() { /* Initialization */ }
  ngOnChanges() { /* Input changes */ }
  ngDoCheck() { /* Change detection */ }
  ngAfterContentInit() { /* Content projection */ }
  ngAfterViewInit() { /* View initialization */ }
  ngOnDestroy() { /* Cleanup */ }
}
```

**144. What is dependency injection in Angular?**
Design pattern for providing dependencies:
```typescript
@Injectable({
  providedIn: 'root'
})
export class UserService {
  constructor(private http: HttpClient) {}
}

@Component({...})
export class UserComponent {
  constructor(private userService: UserService) {}
}
```

**145. What are services in Angular?**
Classes for business logic and data sharing:
```typescript
@Injectable()
export class DataService {
  private data = new BehaviorSubject<any[]>([]);
  
  getData() {
    return this.data.asObservable();
  }
  
  updateData(newData: any[]) {
    this.data.next(newData);
  }
}
```

### Angular Components & Templates

**146. How do you create a component in Angular?**
```bash
ng generate component user-profile
```

```typescript
@Component({
  selector: 'app-user-profile',
  template: `
    <div class="profile">
      <h2>{{user.name}}</h2>
      <p>{{user.email}}</p>
    </div>
  `
})
export class UserProfileComponent {
  @Input() user: User;
}
```

**147. What is component communication in Angular?**
Methods for components to communicate:
- **Parent to Child**: @Input properties
- **Child to Parent**: @Output events
- **Sibling components**: Shared services
- **ViewChild**: Direct component reference

**148. Explain @Input and @Output decorators.**
```typescript
// Child component
@Component({...})
export class ChildComponent {
  @Input() data: string;
  @Output() dataChange = new EventEmitter<string>();
  
  updateData(newData: string) {
    this.dataChange.emit(newData);
  }
}

// Parent template
<app-child [data]="parentData" (dataChange)="onDataChange($event)"></app-child>
```

**149. What is template reference variable?**
References to DOM elements or components:
```html
<input #userInput type="text">
<button (click)="processInput(userInput.value)">Submit</button>

<app-child #childComponent></app-child>
<button (click)="childComponent.someMethod()">Call Child</button>
```

**150. How do you implement two-way data binding?**
```html
<!-- Using ngModel -->
<input [(ngModel)]="username" type="text">

<!-- Custom two-way binding -->
<app-custom [(value)]="data"></app-custom>
```

```typescript
// Custom component
@Component({...})
export class CustomComponent {
  @Input() value: string;
  @Output() valueChange = new EventEmitter<string>();
  
  onValueChange(newValue: string) {
    this.valueChange.emit(newValue);
  }
}
```

**151. What are pipes in Angular?**
Transform data in templates:
```html
<!-- Built-in pipes -->
{{ user.name | uppercase }}
{{ user.salary | currency:'USD':'symbol':'1.2-2' }}
{{ user.birthDate | date:'fullDate' }}

<!-- Chaining pipes -->
{{ user.name | slice:0:10 | uppercase }}
```

**152. How do you create custom pipes?**
```typescript
@Pipe({
  name: 'truncate'
})
export class TruncatePipe implements PipeTransform {
  
  transform(value: string, limit: number = 50): string {
    if (!value) return '';
    return value.length > limit ? value.substring(0, limit) + '...' : value;
  }
}
```

**153. What is ngFor and ngIf directives?**
```html
<!-- ngFor - iterate over collections -->
<div *ngFor="let user of users; index as i; trackBy: trackByUserId">
  {{i + 1}}. {{user.name}}
</div>

<!-- ngIf - conditional rendering -->
<div *ngIf="user.isActive; else inactiveUser">
  User is active
</div>
<ng-template #inactiveUser>
  User is inactive
</ng-template>
```

**154. How do you handle events in Angular?**
```html
<button (click)="onClick($event)">Click</button>
<input (keyup.enter)="onEnterKey($event)" 
       (focus)="onFocus()" 
       (blur)="onBlur()">
```

```typescript
onClick(event: Event) {
  console.log('Button clicked', event);
}

onEnterKey(event: KeyboardEvent) {
  console.log('Enter pressed', (event.target as HTMLInputElement).value);
}
```

**155. What is ViewChild and ContentChild?**
```typescript
@Component({...})
export class ParentComponent {
  @ViewChild('childRef') childComponent: ChildComponent;
  @ViewChild('inputRef') inputElement: ElementRef;
  @ContentChild(ChildComponent) projectedChild: ChildComponent;
  
  ngAfterViewInit() {
    this.childComponent.someMethod();
  }
}
```

### Angular Services & HTTP

**156. How do you create and use services?**
```typescript
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  
  constructor(private http: HttpClient) {}
  
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}

// Using in component
@Component({...})
export class UserComponent {
  users$ = this.apiService.getUsers();
  
  constructor(private apiService: ApiService) {}
}
```

**157. What is HTTP client in Angular?**
Service for HTTP communication:
```typescript
@Injectable()
export class UserService {
  
  constructor(private http: HttpClient) {}
  
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
  
  createUser(user: User): Observable<User> {
    return this.http.post<User>('/api/users', user);
  }
  
  updateUser(id: number, user: User): Observable<User> {
    return this.http.put<User>(`/api/users/${id}`, user);
  }
}
```

**158. How do you handle HTTP errors?**
```typescript
@Injectable()
export class UserService {
  
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users')
      .pipe(
        catchError(this.handleError<User[]>('getUsers', []))
      );
  }
  
  private handleError<T>(operation = 'operation', result?: T) {
    return (error: any): Observable<T> => {
      console.error(`${operation} failed:`, error);
      return of(result as T);
    };
  }
}
```

**159. What are observables and how are they used?**
Streams of data over time:
```typescript
// Creating observables
const data$ = new Observable(observer => {
  observer.next('Hello');
  observer.next('World');
  observer.complete();
});

// Using observables
data$.subscribe({
  next: value => console.log(value),
  error: err => console.error(err),
  complete: () => console.log('Complete')
});
```

**160. What is the difference between Promise and Observable?**
- **Promise**: Single value, eager execution, not cancellable
- **Observable**: Multiple values, lazy execution, cancellable, operators

**161. How do you implement interceptors?**
```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authToken = this.authService.getToken();
    const authReq = req.clone({
      headers: req.headers.set('Authorization', `Bearer ${authToken}`)
    });
    
    return next.handle(authReq);
  }
}

// Register in module
providers: [
  {
    provide: HTTP_INTERCEPTORS,
    useClass: AuthInterceptor,
    multi: true
  }
]
```

**162. What is CORS and how to handle it?**
Cross-Origin Resource Sharing - handled server-side:
```java
// Spring Boot
@CrossOrigin(origins = "http://localhost:4200")
@RestController
public class ApiController {
  // endpoints
}
```

**163. How do you implement authentication in Angular?**
```typescript
@Injectable()
export class AuthService {
  private currentUserSubject = new BehaviorSubject<User>(null);
  
  login(credentials: LoginCredentials): Observable<User> {
    return this.http.post<User>('/api/login', credentials)
      .pipe(
        tap(user => {
          localStorage.setItem('token', user.token);
          this.currentUserSubject.next(user);
        })
      );
  }
  
  logout() {
    localStorage.removeItem('token');
    this.currentUserSubject.next(null);
  }
  
  isAuthenticated(): boolean {
    return !!localStorage.getItem('token');
  }
}
```

**164. What are guards in Angular routing?**
Route protection mechanisms:
```typescript
@Injectable()
export class AuthGuard implements CanActivate {
  
  constructor(private authService: AuthService, private router: Router) {}
  
  canActivate(): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}
```

**165. How do you implement lazy loading?**
```typescript
// App routing module
const routes: Routes = [
  {
    path: 'users',
    loadChildren: () => import('./users/users.module').then(m => m.UsersModule)
  }
];

// Feature module
@NgModule({
  declarations: [UserListComponent],
  imports: [
    RouterModule.forChild([
      { path: '', component: UserListComponent }
    ])
  ]
})
export class UsersModule {}
```

### Angular Routing & Forms

**166. How do you implement routing in Angular?**
```typescript
// App routing module
const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'users/:id', component: UserDetailComponent },
  { path: '**', component: NotFoundComponent }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

**167. What are route parameters and query parameters?**
```typescript
// Route parameters
this.router.navigate(['/users', userId]);

// Query parameters
this.router.navigate(['/users'], { queryParams: { page: 1, size: 10 } });

// Reading parameters
constructor(private route: ActivatedRoute) {
  this.route.params.subscribe(params => {
    this.userId = params['id'];
  });
  
  this.route.queryParams.subscribe(params => {
    this.page = params['page'];
  });
}
```

**168. How do you implement nested routing?**
```typescript
const routes: Routes = [
  {
    path: 'users',
    component: UsersComponent,
    children: [
      { path: '', component: UserListComponent },
      { path: ':id', component: UserDetailComponent },
      { path: ':id/edit', component: UserEditComponent }
    ]
  }
];
```

**169. What are template-driven forms vs reactive forms?**
- **Template-driven**: Form logic in template, ngModel for binding
- **Reactive**: Form logic in component, FormControl/FormGroup

**170. How do you implement form validation?**
```typescript
// Reactive forms
export class UserFormComponent {
  userForm = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(2)]],
    email: ['', [Validators.required, Validators.email]],
    age: ['', [Validators.required, Validators.min(18)]]
  });
  
  constructor(private fb: FormBuilder) {}
  
  get name() { return this.userForm.get('name'); }
  get email() { return this.userForm.get('email'); }
}
```

```html
<form [formGroup]="userForm" (ngSubmit)="onSubmit()">
  <input formControlName="name">
  <div *ngIf="name?.invalid && name?.touched">
    <div *ngIf="name?.errors?.['required']">Name is required</div>
    <div *ngIf="name?.errors?.['minlength']">Name too short</div>
  </div>
</form>
```

**171. What are custom validators?**
```typescript
// Custom validator function
export function emailValidator(control: AbstractControl): ValidationErrors | null {
  const email = control.value;
  if (!email || email.includes('@')) {
    return null;
  }
  return { invalidEmail: true };
}

// Usage
userForm = this.fb.group({
  email: ['', [Validators.required, emailValidator]]
});
```

**172. How do you handle form submission?**
```typescript
onSubmit() {
  if (this.userForm.valid) {
    const formData = this.userForm.value;
    this.userService.createUser(formData).subscribe({
      next: (user) => console.log('User created', user),
      error: (error) => console.error('Error', error)
    });
  } else {
    this.markAllFieldsAsTouched();
  }
}

markAllFieldsAsTouched() {
  Object.keys(this.userForm.controls).forEach(key => {
    this.userForm.get(key)?.markAsTouched();
  });
}
```

**173. What is FormBuilder and FormGroup?**
```typescript
// FormBuilder - service for creating form controls
constructor(private fb: FormBuilder) {
  this.userForm = this.fb.group({
    name: ['initial value', Validators.required],
    email: ['', [Validators.required, Validators.email]],
    address: this.fb.group({
      street: [''],
      city: ['']
    })
  });
}

// FormGroup - collection of form controls
userForm: FormGroup = new FormGroup({
  name: new FormControl('', Validators.required),
  email: new FormControl('', Validators.email)
});
```

**174. How do you implement dynamic forms?**
```typescript
export class DynamicFormComponent {
  form: FormGroup;
  
  constructor(private fb: FormBuilder) {}
  
  createForm(fields: FormField[]) {
    const group: any = {};
    
    fields.forEach(field => {
      group[field.name] = new FormControl(
        field.value || '', 
        this.getValidators(field)
      );
    });
    
    this.form = new FormGroup(group);
  }
  
  getValidators(field: FormField): ValidatorFn[] {
    const validators = [];
    if (field.required) validators.push(Validators.required);
    if (field.minLength) validators.push(Validators.minLength(field.minLength));
    return validators;
  }
}
```

**175. What is the difference between pristine, dirty, touched, and untouched?**
- **pristine**: Form hasn't been changed
- **dirty**: Form has been changed
- **touched**: Field has been focused and blurred
- **untouched**: Field hasn't been focused

## MySQL Answers (30 Questions)

### MySQL Basics

**176. What are the advantages of MySQL over other databases?**
- Open source and free
- High performance and reliability
- ACID compliance
- Cross-platform compatibility
- Strong community support
- Rich ecosystem of tools
- Excellent documentation

**177. What are the different storage engines in MySQL?**
- **InnoDB**: Default, ACID compliant, foreign keys, row-level locking
- **MyISAM**: Fast reads, table-level locking, no foreign keys
- **Memory**: Data stored in RAM
- **Archive**: Compressed storage for archival
- **CSV**: Comma-separated values format

**178. What is the difference between MyISAM and InnoDB?**
- **MyISAM**: Table-level locking, no foreign keys, faster for read-heavy workloads
- **InnoDB**: Row-level locking, ACID compliance, foreign key support, crash recovery

**179. Explain ACID properties in database transactions.**
- **Atomicity**: All or nothing execution
- **Consistency**: Data integrity maintained
- **Isolation**: Concurrent transactions don't interfere
- **Durability**: Committed changes are permanent

**180. What are different types of SQL statements?**
- **DDL (Data Definition)**: CREATE, ALTER, DROP
- **DML (Data Manipulation)**: SELECT, INSERT, UPDATE, DELETE
- **DCL (Data Control)**: GRANT, REVOKE
- **TCL (Transaction Control)**: COMMIT, ROLLBACK, SAVEPOINT

**181. What is the difference between DELETE, DROP, and TRUNCATE?**
```sql
-- DELETE: Removes rows, can be rolled back, fires triggers
DELETE FROM users WHERE age < 18;

-- TRUNCATE: Removes all rows, cannot be rolled back, faster
TRUNCATE TABLE users;

-- DROP: Removes entire table structure
DROP TABLE users;
```

**182. Explain different types of joins in MySQL.**
```sql
-- INNER JOIN: Only matching rows
SELECT * FROM users u INNER JOIN orders o ON u.id = o.user_id;

-- LEFT JOIN: All rows from left table
SELECT * FROM users u LEFT JOIN orders o ON u.id = o.user_id;

-- RIGHT JOIN: All rows from right table
SELECT * FROM users u RIGHT JOIN orders o ON u.id = o.user_id;

-- FULL OUTER JOIN: All rows from both tables
SELECT * FROM users u LEFT JOIN orders o ON u.id = o.user_id
UNION
SELECT * FROM users u RIGHT JOIN orders o ON u.id = o.user_id;
```

**183. What are indexes and why are they important?**
Data structures that improve query performance:
```sql
-- Create index
CREATE INDEX idx_user_email ON users(email);

-- Composite index
CREATE INDEX idx_user_name_city ON users(name, city);

-- Unique index
CREATE UNIQUE INDEX idx_user_username ON users(username);
```
Benefits: Faster queries, efficient sorting
Drawbacks: Storage overhead, slower writes

**184. What is the difference between clustered and non-clustered indexes?**
- **Clustered**: Physical order of data matches index order (primary key in InnoDB)
- **Non-clustered**: Separate structure pointing to data rows

**185. How do you optimize MySQL queries?**
- Use appropriate indexes
- Avoid SELECT *
- Use LIMIT for large result sets
- Optimize WHERE clauses
- Use EXPLAIN to analyze query execution
- Normalize database design
- Use connection pooling

### Advanced MySQL

**186. What are stored procedures and functions?**
```sql
-- Stored procedure
DELIMITER //
CREATE PROCEDURE GetUserOrders(IN userId INT)
BEGIN
    SELECT * FROM orders WHERE user_id = userId;
END //
DELIMITER ;

-- Call procedure
CALL GetUserOrders(123);

-- Function
DELIMITER //
CREATE FUNCTION CalculateAge(birthDate DATE) 
RETURNS INT
READS SQL DATA
BEGIN
    RETURN YEAR(CURDATE()) - YEAR(birthDate);
END //
DELIMITER ;

-- Use function
SELECT name, CalculateAge(birth_date) as age FROM users;
```

**187. What are triggers in MySQL?**
```sql
-- Before insert trigger
CREATE TRIGGER before_user_insert
    BEFORE INSERT ON users
    FOR EACH ROW
    SET NEW.created_at = NOW();

-- After update trigger
CREATE TRIGGER after_user_update
    AFTER UPDATE ON users
    FOR EACH ROW
    INSERT INTO user_audit (user_id, action, timestamp)
    VALUES (NEW.id, 'UPDATE', NOW());
```

**188. How do you implement database normalization?**
Process of organizing data to reduce redundancy:
- **1NF**: Eliminate repeating groups
- **2NF**: Remove partial dependencies
- **3NF**: Remove transitive dependencies
- **BCNF**: Every determinant is a candidate key

**189. What are different normal forms?**
```sql
-- Unnormalized
CREATE TABLE orders (
    id INT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    products TEXT -- "Product1,Product2,Product3"
);

-- 1NF: Atomic values
CREATE TABLE orders (
    id INT,
    customer_name VARCHAR(100),
    customer_email VARCHAR(100),
    product_name VARCHAR(100)
);

-- 2NF: Remove partial dependencies
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    product_name VARCHAR(100)
);

-- 3NF: Remove transitive dependencies
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT
);
```

**190. How do you handle database transactions?**
```sql
-- Start transaction
START TRANSACTION;

-- Perform operations
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- Commit if successful
COMMIT;

**191. What is deadlock and how to prevent it?**
Situation where two or more transactions wait for each other:
```sql
-- Prevention strategies
-- 1. Always access tables in same order
-- 2. Keep transactions short
-- 3. Use appropriate isolation levels
-- 4. Use timeouts

-- Detection and resolution
SET innodb_deadlock_detect = ON;
SET innodb_lock_wait_timeout = 50;
```

**192. Explain different isolation levels.**
```sql
-- READ UNCOMMITTED: Dirty reads allowed
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

-- READ COMMITTED: No dirty reads
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- REPEATABLE READ: No dirty/non-repeatable reads (MySQL default)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- SERIALIZABLE: Highest isolation, prevents phantom reads
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

**193. How do you implement database replication?**
Master-slave replication setup:
```sql
-- Master configuration (my.cnf)
[mysqld]
log-bin=mysql-bin
server-id=1

-- Slave configuration (my.cnf)
[mysqld]
server-id=2
relay-log=relay-log

-- Create replication user on master
CREATE USER 'replica'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replica'@'%';

-- Configure slave
CHANGE MASTER TO
    MASTER_HOST='master-server',
    MASTER_USER='replica',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=154;

START SLAVE;
```

**194. What is sharding in databases?**
Horizontal partitioning across multiple servers:
- **Range-based**: Partition by value ranges
- **Hash-based**: Partition by hash function
- **Directory-based**: Lookup service for shard location

Benefits: Improved performance, scalability
Challenges: Complex queries, rebalancing

**195. How do you backup and restore MySQL databases?**
```bash
# Full database backup
mysqldump -u username -p database_name > backup.sql

# Backup with specific options
mysqldump -u username -p --single-transaction --routines --triggers database_name > backup.sql

# Backup multiple databases
mysqldump -u username -p --databases db1 db2 db3 > backup.sql

# Restore database
mysql -u username -p database_name < backup.sql

# Binary log backup for point-in-time recovery
mysqlbinlog mysql-bin.000001 | mysql -u username -p
```

### Performance & Security

**196. How do you monitor MySQL performance?**
```sql
-- Show running processes
SHOW PROCESSLIST;

-- Show server status
SHOW STATUS LIKE 'Threads_connected';
SHOW STATUS LIKE 'Slow_queries';

-- Enable slow query log
SET GLOBAL slow_query_log = ON;
SET GLOBAL long_query_time = 2;

-- Performance schema queries
SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY avg_timer_wait DESC LIMIT 10;
```

**197. What are slow query logs and how to use them?**
```sql
-- Enable slow query log
SET GLOBAL slow_query_log = ON;
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';
SET GLOBAL long_query_time = 1;

-- Analyze with mysqldumpslow
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
```

**198. How do you secure a MySQL database?**
Security best practices:
```sql
-- Remove anonymous users
DELETE FROM mysql.user WHERE User='';

-- Remove test database
DROP DATABASE IF EXISTS test;

-- Set strong passwords
ALTER USER 'root'@'localhost' IDENTIFIED BY 'strong_password';

-- Limit user privileges
CREATE USER 'app_user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT, UPDATE ON app_db.* TO 'app_user'@'localhost';

-- Use SSL connections
GRANT ALL ON *.* TO 'ssl_user'@'%' IDENTIFIED BY 'password' REQUIRE SSL;

-- Configuration security
-- Disable networking if not needed
skip-networking=1

-- Change default port
port=3307
```

**199. What are user privileges and roles in MySQL?**
```sql
-- Create user
CREATE USER 'john'@'localhost' IDENTIFIED BY 'password';

-- Grant privileges
GRANT SELECT ON database.* TO 'john'@'localhost';
GRANT INSERT, UPDATE ON database.table TO 'john'@'localhost';
GRANT ALL PRIVILEGES ON database.* TO 'admin'@'localhost';

-- Create role (MySQL 8.0+)
CREATE ROLE 'app_read', 'app_write';
GRANT SELECT ON app_db.* TO 'app_read';
GRANT INSERT, UPDATE, DELETE ON app_db.* TO 'app_write';

-- Assign roles to users
GRANT 'app_read' TO 'john'@'localhost';
SET DEFAULT ROLE 'app_read' TO 'john'@'localhost';

-- Show privileges
SHOW GRANTS FOR 'john'@'localhost';
```

**200. How do you implement database connection pooling?**
Connection pooling with HikariCP (Spring Boot default):
```properties
# application.properties
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.pool-name=SpringBootJPAHikariCP
spring.datasource.hikari.max-lifetime=1200000
spring.datasource.hikari.connection-timeout=30000
```

## Bonus Integration Questions

### Full Stack Integration

**How would you integrate Angular with Spring Boot REST APIs?**

**Frontend (Angular):**
```typescript
@Injectable({
  providedIn: 'root'
})
export class ApiService {
  private baseUrl = 'http://localhost:8080/api';

  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(`${this.baseUrl}/users`);
  }

  createUser(user: User): Observable<User> {
    return this.http.post<User>(`${this.baseUrl}/users`, user);
  }
}

// Component
@Component({...})
export class UserComponent implements OnInit {
  users: User[] = [];

  constructor(private apiService: ApiService) {}

  ngOnInit() {
    this.loadUsers();
  }

  loadUsers() {
    this.apiService.getUsers().subscribe({
      next: (users) => this.users = users,
      error: (error) => console.error('Error loading users', error)
    });
  }
}
```

**Backend (Spring Boot):**
```java
@RestController
@RequestMapping("/api/users")
@CrossOrigin(origins = "http://localhost:4200")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping
    public ResponseEntity<List<User>> getAllUsers() {
        List<User> users = userService.findAll();
        return ResponseEntity.ok(users);
    }

    @PostMapping
    public ResponseEntity<User> createUser(@Valid @RequestBody User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.status(HttpStatus.CREATED).body(savedUser);
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        return userService.findById(id)
            .map(user -> ResponseEntity.ok(user))
            .orElse(ResponseEntity.notFound().build());
    }
}
```

**How do you handle cross-origin requests between Angular and Spring Boot?**

**Solution 1: @CrossOrigin annotation**
```java
@RestController
@CrossOrigin(origins = {"http://localhost:4200", "https://myapp.com"})
public class ApiController {
    // controller methods
}
```

**Solution 2: Global CORS configuration**
```java
@Configuration
public class CorsConfig {

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOriginPatterns(Arrays.asList("*"));
        configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(Arrays.asList("*"));
        configuration.setAllowCredentials(true);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", configuration);
        return source;
    }
}
```

**How would you implement authentication across the full stack?**

**Spring Boot (Backend):**
```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {

    @Autowired
    private AuthenticationManager authenticationManager;

    @Autowired
    private JwtTokenUtil jwtTokenUtil;

    @PostMapping("/login")
    public ResponseEntity<JwtResponse> login(@RequestBody LoginRequest request) {
        Authentication authentication = authenticationManager
            .authenticate(new UsernamePasswordAuthenticationToken(
                request.getUsername(), request.getPassword()));

        UserDetails userDetails = (UserDetails) authentication.getPrincipal();
        String token = jwtTokenUtil.generateToken(userDetails);

        return ResponseEntity.ok(new JwtResponse(token));
    }
}

// JWT Security Configuration
@Configuration
@EnableWebSecurity
public class JwtSecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .cors().and()
            .csrf().disable()
            .authorizeHttpRequests(authz -> authz
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .addFilterBefore(jwtAuthenticationFilter(), 
                UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }
}
```

**Angular (Frontend):**
```typescript
@Injectable()
export class AuthService {
  private tokenKey = 'auth-token';

  constructor(private http: HttpClient, private router: Router) {}

  login(credentials: LoginCredentials): Observable<AuthResponse> {
    return this.http.post<AuthResponse>('/api/auth/login', credentials)
      .pipe(
        tap(response => {
          localStorage.setItem(this.tokenKey, response.token);
        })
      );
  }

  logout() {
    localStorage.removeItem(this.tokenKey);
    this.router.navigate(['/login']);
  }

  getToken(): string | null {
    return localStorage.getItem(this.tokenKey);
  }

  isAuthenticated(): boolean {
    const token = this.getToken();
    return token != null && !this.isTokenExpired(token);
  }
}

// HTTP Interceptor for adding token
@Injectable()
export class AuthInterceptor implements HttpInterceptor {

  constructor(private authService: AuthService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = this.authService.getToken();
    
    if (token) {
      const authReq = req.clone({
        headers: req.headers.set('Authorization', `Bearer ${token}`)
      });
      return next.handle(authReq);
    }
    
    return next.handle(req);
  }
}

// Route Guard
@Injectable()
export class AuthGuard implements CanActivate {
  
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}
```

**How do you handle file upload from Angular to Spring Boot?**

**Angular (Frontend):**
```typescript
@Component({...})
export class FileUploadComponent {
  selectedFile: File | null = null;

  onFileSelected(event: any) {
    this.selectedFile = event.target.files[0];
  }

  uploadFile() {
    if (this.selectedFile) {
      const formData = new FormData();
      formData.append('file', this.selectedFile);

      this.http.post('/api/upload', formData, {
        reportProgress: true,
        observe: 'events'
      }).subscribe({
        next: (event) => {
          if (event.type === HttpEventType.UploadProgress) {
            const progress = Math.round(100 * event.loaded / (event.total || 1));
            console.log(`Upload progress: ${progress}%`);
          } else if (event.type === HttpEventType.Response) {
            console.log('File uploaded successfully', event.body);
          }
        },
        error: (error) => console.error('Upload error:', error)
      });
    }
  }
}
```

```html
<input type="file" (change)="onFileSelected($event)">
<button (click)="uploadFile()" [disabled]="!selectedFile">Upload</button>
```

**Spring Boot (Backend):**
```java
@RestController
@RequestMapping("/api")
public class FileUploadController {

    @PostMapping("/upload")
    public ResponseEntity<Map<String, String>> uploadFile(
            @RequestParam("file") MultipartFile file) {
        
        try {
            if (file.isEmpty()) {
                return ResponseEntity.badRequest()
                    .body(Map.of("error", "File is empty"));
            }

            // Save file
            String fileName = StringUtils.cleanPath(file.getOriginalFilename());
            Path uploadPath = Paths.get("uploads");
            
            if (!Files.exists(uploadPath)) {
                Files.createDirectories(uploadPath);
            }

            Path filePath = uploadPath.resolve(fileName);
            Files.copy(file.getInputStream(), filePath, 
                StandardCopyOption.REPLACE_EXISTING);

            return ResponseEntity.ok()
                .body(Map.of("message", "File uploaded successfully",
                           "fileName", fileName));

        } catch (IOException e) {
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(Map.of("error", "Failed to upload file"));
        }
    }
}

// Configuration for file upload
@Configuration
public class FileUploadConfig {

    @Bean
    public MultipartConfigElement multipartConfigElement() {
        MultipartConfigFactory factory = new MultipartConfigFactory();
        factory.setMaxFileSize(DataSize.parse("10MB"));
        factory.setMaxRequestSize(DataSize.parse("10MB"));
        return factory.createMultipartConfig();
    }
}
```

**How would you implement real-time features using WebSocket?**

**Spring Boot (Backend):**
```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(new ChatWebSocketHandler(), "/websocket/chat")
                .setAllowedOrigins("http://localhost:4200");
    }
}

@Component
public class ChatWebSocketHandler extends TextWebSocketHandler {

    private final Set<WebSocketSession> sessions = Collections.synchronizedSet(new HashSet<>());

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        sessions.add(session);
        System.out.println("Connection established: " + session.getId());
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        // Broadcast message to all connected clients
        synchronized (sessions) {
            for (WebSocketSession s : sessions) {
                if (s.isOpen()) {
                    s.sendMessage(message);
                }
            }
        }
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        sessions.remove(session);
        System.out.println("Connection closed: " + session.getId());
    }
}
```

**Angular (Frontend):**
```typescript
@Injectable({
  providedIn: 'root'
})
export class WebSocketService {
  private socket: WebSocket | null = null;
  private messagesSubject = new Subject<string>();

  messages$ = this.messagesSubject.asObservable();

  connect() {
    this.socket = new WebSocket('ws://localhost:8080/websocket/chat');

    this.socket.onopen = (event) => {
      console.log('WebSocket connected');
    };

    this.socket.onmessage = (event) => {
      this.messagesSubject.next(event.data);
    };

    this.socket.onclose = (event) => {
      console.log('WebSocket disconnected');
    };

    this.socket.onerror = (error) => {
      console.error('WebSocket error:', error);
    };
  }

  sendMessage(message: string) {
    if (this.socket && this.socket.readyState === WebSocket.OPEN) {
      this.socket.send(message);
    }
  }

  disconnect() {
    if (this.socket) {
      this.socket.close();
    }
  }
}

@Component({...})
export class ChatComponent implements OnInit, OnDestroy {
  messages: string[] = [];
  newMessage = '';

  constructor(private webSocketService: WebSocketService) {}

  ngOnInit() {
    this.webSocketService.connect();
    this.webSocketService.messages$.subscribe(message => {
      this.messages.push(message);
    });
  }

  sendMessage() {
    if (this.newMessage.trim()) {
      this.webSocketService.sendMessage(this.newMessage);
      this.newMessage = '';
    }
  }

  ngOnDestroy() {
    this.webSocketService.disconnect();
  }
}
```

**How do you deploy a full-stack application?**

**Docker Deployment:**
```dockerfile
# Frontend Dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist/* /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

# Backend Dockerfile
FROM openjdk:17-jdk-slim
VOLUME /tmp
COPY target/app.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: myapp
      MYSQL_ROOT_PASSWORD: rootpassword
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  backend:
    build: ./backend
    ports:
      - "8080:8080"
    depends_on:
      - mysql
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/myapp
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: rootpassword

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

**How would you implement logging across all layers?**

**Spring Boot (Backend):**
```java
// Logback configuration (logback-spring.xml)
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>logs/application.%d{yyyy-MM-dd}.log</fileNamePattern>
        </rollingPolicy>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="STDOUT"/>
        <appender-ref ref="FILE"/>
    </root>
</configuration>

// Logging in components
@Service
@Slf4j
public class UserService {
    
    public User findById(Long id) {
        log.info("Finding user with id: {}", id);
        try {
            User user = userRepository.findById(id).orElse(null);
            if (user != null) {
                log.debug("Found user: {}", user.getUsername());
            } else {
                log.warn("User not found with id: {}", id);
            }
            return user;
        } catch (Exception e) {
            log.error("Error finding user with id: {}", id, e);
            throw e;
        }
    }
}

// Request/Response logging interceptor
@Component
@Slf4j
public class RequestLoggingInterceptor implements HandlerInterceptor {
    
    @Override
    public boolean preHandle(HttpServletRequest request, 
                           HttpServletResponse response, 
                           Object handler) {
        log.info("Request: {} {}", request.getMethod(), request.getRequestURI());
        return true;
    }
    
    @Override
    public void afterCompletion(HttpServletRequest request, 
                              HttpServletResponse response, 
                              Object handler, 
                              Exception ex) {
        log.info("Response: {} - Status: {}", 
                request.getRequestURI(), response.getStatus());
    }
}
```

**Angular (Frontend):**
```typescript
// Custom logging service
export enum LogLevel {
  DEBUG = 0,
  INFO = 1,
  WARN = 2,
  ERROR = 3
}

@Injectable({
  providedIn: 'root'
})
export class LoggingService {
  private logLevel = LogLevel.INFO;

  debug(message: string, ...args: any[]) {
    this.log(LogLevel.DEBUG, message, args);
  }

  info(message: string, ...args: any[]) {
    this.log(LogLevel.INFO, message, args);
  }

  warn(message: string, ...args: any[]) {
    this.log(LogLevel.WARN, message, args);
  }

  error(message: string, error?: any) {
    this.log(LogLevel.ERROR, message, error);
    // Send to backend logging service
    this.sendToServer(LogLevel.ERROR, message, error);
  }

  private log(level: LogLevel, message: string, args?: any) {
    if (level >= this.logLevel) {
      const timestamp = new Date().toISOString();
      const levelName = LogLevel[level];
      
      switch (level) {
        case LogLevel.DEBUG:
          console.debug(`[${timestamp}] DEBUG: ${message}`, args);
          break;
        case LogLevel.INFO:
          console.info(`[${timestamp}] INFO: ${message}`, args);
          break;
        case LogLevel.WARN:
          console.warn(`[${timestamp}] WARN: ${message}`, args);
          break;
        case LogLevel.ERROR:
          console.error(`[${timestamp}] ERROR: ${message}`, args);
          break;
      }
    }
  }

  private sendToServer(level: LogLevel, message: string, error?: any) {
    // Send critical errors to backend
    const logEntry = {
      timestamp: new Date().toISOString(),
      level: LogLevel[level],
      message: message,
      error: error?.toString(),
      userAgent: navigator.userAgent,
      url: window.location.href
    };

    // HTTP call to backend logging endpoint
    this.http.post('/api/logs', logEntry).subscribe({
      error: (err) => console.error('Failed to send log to server', err)
    });
  }
}

// HTTP Error interceptor with logging
@Injectable()
export class ErrorInterceptor implements HttpInterceptor {

  constructor(private logger: LoggingService) {}

  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        this.logger.error(`HTTP Error: ${error.status} - ${error.message}`, error);
        return throwError(() => error);
      })
    );
  }
}
```

**How do you monitor and debug a full-stack application?**

**Monitoring Setup:**
```java
// Spring Boot Actuator
@Configuration
public class ActuatorConfig {
    
    @Bean
    public HealthIndicator customHealthIndicator() {
        return new AbstractHealthIndicator() {
            @Override
            protected void doHealthCheck(Health.Builder builder) {
                // Custom health checks
                if (isSystemHealthy()) {
                    builder.up().withDetail("status", "All systems operational");
                } else {
                    builder.down().withDetail("status", "System issues detected");
                }
            }
        };
    }
}

// Custom metrics
@Component
public class CustomMetrics {
    
    private final Counter userRegistrationCounter;
    private final Timer userLoginTimer;
    
    public CustomMetrics(MeterRegistry meterRegistry) {
        this.userRegistrationCounter = Counter.builder("user.registrations")
            .description("Number of user registrations")
            .register(meterRegistry);
            
        this.userLoginTimer = Timer.builder("user.login.duration")
            .description("User login duration")
            .register(meterRegistry);
    }
    
    public void incrementUserRegistration() {
        userRegistrationCounter.increment();
    }
    
    public void recordLoginTime(Duration duration) {
        userLoginTimer.record(duration);
    }
}
```

**Application Properties for Monitoring:**
```properties
# Actuator endpoints
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=always

# Logging
logging.level.com.yourcompany=DEBUG
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.hibernate.type.descriptor.sql.BasicBinder=TRACE

# Database monitoring
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.generate_statistics=true
```

This comprehensive answer guide covers all 200+ questions with practical examples, code snippets, and real-world scenarios. Each answer is designed to demonstrate both theoretical knowledge and practical implementation skills that would be valuable in a Genpact interview setting.

-- Or rollback if error
ROLLBACK;

-- Savepoints
START TRANSACTION;
INSERT INTO users (name) VALUES ('John');
SAVEPOINT sp1;
INSERT INTO users (name) VALUES ('Jane');
ROLLBACK TO sp1; -- Only rolls back to savepoint
COMMIT;
```