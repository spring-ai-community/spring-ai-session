# Session JDBC — Overview & Setup

!!! warning "This project moved into Spring AI"
    This page describes version 0.10.0, the last release. The repository will be archived on December 1, 2026.

    - **In Spring AI 2.1:** [JDBC Repository](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/integrations/stores/session-jdbc.html).
    - **What changed:** [a new schema](../migration.md#jdbc-a-new-schema) in the migration guide. It also shows how to copy the old data.
    - **In the session extensions:** more session stores, starting with [Kafka](https://spring-ai-community.github.io/spring-ai-session-extensions/latest/session-repositories/kafka/).

`spring-ai-session-jdbc` provides a JDBC-backed implementation of `SessionRepository`
that stores session data in two relational tables. It supports PostgreSQL, MySQL, MariaDB,
and H2 out of the box.

---

## Tables

```
AI_SESSION          — session metadata (id, user_id, TTL, metadata JSON, event_version)
AI_SESSION_EVENT    — event log (FK → AI_SESSION, ON DELETE CASCADE)
```

`AI_SESSION_EVENT` rows are ordered by a monotonic `seq` column (insertion order) and carry
`synthetic` and `archived` flags. Compaction archives events in place rather than deleting
them, so the full history stays searchable.

---

## Dependency

With the [BOM](../getting-started.md#add-the-bom-recommended) imported, no version is needed:

```xml
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>spring-ai-session-jdbc</artifactId>
</dependency>
```

---

## Schema

DDL scripts are bundled on the classpath. Each supported database has a dialect (auto-detected
from the database metadata) and a schema script:

| Database | Dialect class | Script |
|---|---|---|
| PostgreSQL | `PostgresJdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-postgresql.sql` |
| MySQL / MariaDB | `MysqlJdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-mysql.sql` |
| H2 | `H2JdbcSessionRepositoryDialect` | `org/springframework/ai/session/jdbc/schema-h2.sql` |

Other databases are rejected at startup with an `IllegalStateException`. To use one,
implement `JdbcSessionRepositoryDialect` and pass it via
`JdbcSessionRepository.builder().dialect(...)`, or open an issue or contribute a dialect.

With the auto-configuration, set
[`initialize-schema`](auto-configuration.md#schema-initialisation) to apply the script on
startup. Otherwise use Spring Boot's SQL initialisation:

```yaml
spring:
  sql:
    init:
      schema-locations: classpath:org/springframework/ai/session/jdbc/schema-postgresql.sql
```

Or copy the script into your migration tool (Flyway, Liquibase).

---

## Manual bean setup

```java
@Bean
SessionRepository sessionRepository(DataSource dataSource) {
    return JdbcSessionRepository.builder()
        .dataSource(dataSource)   // SQL dialect is auto-detected from the database metadata
        .build();
}

@Bean
SessionService sessionService(SessionRepository sessionRepository) {
    return DefaultSessionService.builder().sessionRepository(sessionRepository).build();
}
```

The builder accepts optional overrides:

```java
JdbcSessionRepository.builder()
    .dataSource(dataSource)
    .dialect(new PostgresJdbcSessionRepositoryDialect())  // explicit dialect
    .transactionManager(txManager)                        // custom tx manager
    .jsonMapper(customJsonMapper)                         // custom JSON serialization
    .build();
```

---

## Using the repository

```java
@Autowired SessionRepository sessions;

// Create a session
Session session = sessions.save(Session.builder()
    .id(UUID.randomUUID().toString())
    .userId("alice")
    .build());

// Append a message event
sessions.appendEvent(SessionEvent.builder()
    .id(UUID.randomUUID().toString())
    .sessionId(session.id())
    .timestamp(Instant.now())
    .message(new UserMessage("Hello"))
    .build());

// Query events
List<SessionEvent> events = sessions.findEvents(session.id(), EventFilter.builder().build());
```

---

## Design notes

**Message serialisation** — each `SessionEvent`'s wrapped `Message` is stored in three
columns: `message_type` (enum name), `message_content` (plain text), and `message_data`
(JSON for tool calls and tool responses). This avoids Jackson polymorphism on Spring AI
message types.

**Optimistic concurrency** — the `event_version` column on `AI_SESSION` is incremented on
every `appendEvent` that appends a new event and every successful `applyCompaction` call.
`applyCompaction` claims the version slot with `UPDATE … WHERE event_version = ?` before
modifying the event log, so concurrent compactions cannot both succeed.

**Cross-session search** — `findEventsByUserId` is one query that joins `AI_SESSION` and
`AI_SESSION_EVENT`, filters, sorts by timestamp and applies the page in the database.

**`synthetic` column** — stored as a dedicated `BOOLEAN` column (not only in the metadata
JSON blob) so `EventFilter.excludeSynthetic()` translates to a SQL predicate instead of
an in-process scan.

**`EventFilter.keyword()`/`keywords()`** translate to `LOWER(...) LIKE ? ESCAPE '!'`
predicates — one for `keyword`, one per term for `keywords`, joined with `AND`/`OR` per
`matchMode`. Terms are always bound as JDBC parameters, and `%`, `_` and `!` are escaped so
they match literally, as in the in-memory repository.

**`EventFilter.lastN()` keeps turns whole with at most one extra query.** The newest N
rows come from `ORDER BY seq DESC LIMIT ?`. When that window is full, its oldest row is
not a `USER` event and the filter neither searches text nor hides `USER` events, a second
query fetches the rows between the nearest preceding matching `USER` event and the window
(`seq >= (SELECT MAX(seq) … WHERE message_type = 'USER' AND seq < ?)`), bounded by one
turn and served by the `(session_id, seq)` index. Cross-session reads use a plain `LIMIT`.

**`EventFilter.pattern()` falls back to in-memory filtering.** Java regex cannot be
translated to portable SQL — each database has its own regex dialect, none a superset of
Java's (backreferences, lookaround, named groups). When `pattern` is set, every other
criterion is still pushed down to SQL, but pagination (`lastN`/`page`/`pageSize`) is
deferred: the SQL-filtered rows are fetched, re-checked with `EventFilter.matches()` in
Java, and paginated afterward, as `InMemorySessionRepository` does. Expect a `pattern`
query to scan more history than an equivalent `keyword`/`keywords` query.

---

## See also

- [Auto-configuration](auto-configuration.md) — let Spring Boot wire everything automatically
- [Session Concepts](../session-management/concepts.md) — `SessionRepository` SPI details
- [Context Compaction](../session-management/compaction.md) — optimistic-lock compaction with JDBC
