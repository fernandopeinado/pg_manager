# PG Manager Agent Guidelines

## Build, Lint, and Test Commands

### Building the Project
```bash
# Clean and build the project
mvn clean install

# Build with native image profile (GraalVM)
mvn clean install -Pnative

# Build Docker image
mvn docker:build

# Push Docker image
mvn docker:push

# Check for dependency issues
mvn dependency:tree

# Run code compilation as linting
mvn compile
```

### Running Tests
```bash
# Run all tests
mvn test

# Run a single test class
mvn test -Dtest=MyTestClass

# Run a single test method
mvn test -Dtest=MyTestClass#myTestMethod

# Run tests with verbose output
mvn test -X

# Run tests with specific profile
mvn test -Pnative
```

## Code Style Guidelines

### Java Conventions
- Use Java 21 with Spring Boot 3.5.0
- Follow standard Spring Boot naming conventions and architecture
- Use 4 spaces for indentation (no tabs)
- Use camelCase for variable and method names
- Use UPPER_SNAKE_CASE for constants and static final fields
- Use PascalCase for class and interface names
- Use snake_case for database column mappings (when applicable)
- Keep methods focused and single-responsibility
- Prefer Java 8+ features (Stream API, Optional, Lambda expressions)

### Import Organization
- Group imports in standard order: java, javax, jakarta, org, com, br
- Keep imports sorted alphabetically within each group
- Use explicit imports (avoid wildcard imports except for static imports)
- Place blank lines between import groups for readability

### File Structure
- Main package: `br.com.cas10.pgman`
- Sub-packages follow functional grouping: `jobs`, `index`, `ash`
- Services use `@Service` annotation
- Configuration uses `@Configuration` annotation
- Components use `@Component` annotation
- Job classes are scheduled and annotated with `@Transactional`

### Error Handling
- Use try-catch blocks for operations that may throw exceptions
- Log exceptions with meaningful context messages using System.out/System.err
- Prefer checked exceptions for recoverable conditions (IOException, SQLException)
- Use runtime exceptions for programming errors
- Implement proper resource cleanup using try-with-resources where applicable
- For Elasticsearch operations, catch and log bulk operation errors

### Database Access Patterns
- Use `NamedParameterJdbcTemplate` for parameterized queries
- Use `RowMapper` lambda expressions for result set mapping
- Load SQL queries from resources via `SqlResourceLoader`
- Mark database jobs with `@Transactional` annotation
- Configure HikariCP connection pool with proper size limits (maxPoolSize: 5)

### Configuration
- Use `@ConfigurationProperties(prefix = "pgman")` for type-safe config binding
- Use `@Value` annotation for individual property injection
- Store configuration in `application.yml`
- Externalize sensitive values (DB credentials, Elasticsearch credentials) via environment variables
- Validate properties using `@Validated` annotation

### Elasticsearch Integration
- Use `RestHighLevelClient` for Elasticsearch operations
- Use `BulkRequest` for batch indexing
- Create index templates with proper mappings before indexing
- Implement retry logic with `initialized` flag pattern for ES startup
- Include `@timestamp` field in all indexed documents

### Job Scheduling
- Use `@EnableScheduling` on configuration class
- Implement periodic jobs as `@Service` components
- Use `ExportQueue` for async data transfer between jobs and indexing
- Log job execution with timestamps using `LocalDateTime.now()`

### Thread Safety
- Use `BlockingDeque` for thread-safe queue operations
- Use `LinkedBlockingDeque` with bounded capacity
- Monitor queue occupancy and implement flush on critical levels
- Avoid shared mutable state in singleton beans

### Naming Conventions (Specific)
- Job classes: `XxxJob` (e.g., `DatabasesJob`, `ConnectionsJob`)
- Snapshot classes: `XxxSnapshot` for data transfer objects
- Services: `XxxService` (e.g., `IndexService`)
- Queues: `XxxQueue` for async operations
- Properties: `XxxProperties` for configuration classes
- Elasticsearch index constants: `INDEX_XXX_NAME`, `INDEX_XXX_NAME_PREFIX`
