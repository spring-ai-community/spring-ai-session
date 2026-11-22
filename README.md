# Spring AI Session

> [!IMPORTANT]
> **This project moved into Spring AI.** The session is part of Spring AI since 2.1.0, and this repository will be archived on December 1, 2026.
>
> - **New applications:** use the [session in Spring AI](https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/memory/session/index.html).
> - **Applications on 0.10.0:** follow the [migration guide](docs/migration.md#moving-to-spring-ai-21).
> - **Features Spring AI does not have:** turn status, tool confirmation that survives a restart, and more session stores are in [spring-ai-session-extensions](https://github.com/spring-ai-community/spring-ai-session-extensions).
>
> Version 0.10.0 is the last release. It gets no further fixes, and there is no 0.11 of these artifacts. The rest of this page describes 0.10.0.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Java Version](https://img.shields.io/badge/Java-17%2B-orange)](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html)
[![Spring AI Session](https://img.shields.io/maven-central/v/org.springaicommunity/spring-ai-session-bom?label=Maven%20Central)](https://central.sonatype.com/artifact/org.springaicommunity/spring-ai-session-bom)

A [Spring AI](https://docs.spring.io/spring-ai/reference/) library that provides structured, event-sourced session management with context compaction for AI applications.

## Overview

Most AI frameworks store conversation history as a flat list of messages. That works for short conversations — but as sessions grow, you hit the model's context window. Truncating the oldest messages breaks tool-call sequences and discards coherent turns mid-conversation.

**Spring AI Session** solves this with:

- **Structured events** — every message is a `SessionEvent` with identity, timestamp, session ownership, and metadata
- **Turn-aware compaction** — configurable triggers fire when history grows too large; pluggable strategies decide what to keep, always respecting turn boundaries
- **Persistent repositories** — a clean SPI (`SessionRepository`) makes it trivial to swap the in-memory store for JDBC, Redis, or any other backend

## Modules

| Module | Artifact | Description |
|--------|----------|-------------|
| **Session Management** | `spring-ai-session` | `Session`, `SessionEvent`, `SessionService`, `SessionRepository` SPI, compaction framework, `SessionMemoryAdvisor` |
| **Session JDBC** | `spring-ai-session-jdbc` | JDBC-backed `SessionRepository` for PostgreSQL, MySQL, MariaDB, and H2 |
| **Session Auto-configuration** | `spring-ai-autoconfigure-session` | Spring Boot auto-configuration for `DefaultSessionService` (repository-agnostic) |
| **Session JDBC Auto-configuration** | `spring-ai-autoconfigure-session-jdbc` | Spring Boot auto-configuration for the JDBC repository |
| **Session JDBC Starter** | `spring-ai-starter-session-jdbc` | Spring Boot starter — pulls in the JDBC repository, auto-configurations, and `spring-boot-starter-jdbc` |
| **Session Test** | `spring-ai-session-test` | `AbstractSessionRepositoryContractTests`: the repository contract tests, for custom backends |
| **Session BOM** | `spring-ai-session-bom` | Bill of Materials for managing all module versions together |

## Quick Start

**1. Add the BOM:**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springaicommunity</groupId>
            <artifactId>spring-ai-session-bom</artifactId>
            <version>0.10.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

**2. Add a module dependency:**

```xml
<!-- Core only (in-memory repository) -->
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>spring-ai-session</artifactId>
</dependency>

<!-- Or JDBC starter (Spring Boot, recommended) -->
<dependency>
    <groupId>org.springaicommunity</groupId>
    <artifactId>spring-ai-starter-session-jdbc</artifactId>
</dependency>
```

**3. Wire a `SessionMemoryAdvisor` into your `ChatClient`:**

```java
SessionService sessionService = DefaultSessionService.builder().sessionRepository(InMemorySessionRepository.builder().build()).build();

SessionMemoryAdvisor advisor = SessionMemoryAdvisor.builder(sessionService)
    .defaultUserId("alice")
    .compactionTrigger(new TurnCountTrigger(20))
    .compactionStrategy(SlidingWindowCompactionStrategy.builder().maxEvents(10).build())
    .build();

ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(advisor)
    .build();

// Every call automatically loads history, appends messages, and compacts when needed
String answer = client.prompt()
    .user("What is Spring AI?")
    .advisors(a -> a.param(SessionMemoryAdvisor.SESSION_ID_CONTEXT_KEY, "session-abc"))
    .call()
    .content();
```

## Documentation

Full reference documentation: **[spring-ai-community.github.io/spring-ai-session](https://spring-ai-community.github.io/spring-ai-session/)**. Good places to start:

- [Getting Started](https://spring-ai-community.github.io/spring-ai-session/latest/getting-started/) — setup options (Spring Boot starter, JDBC manual, in-memory)
- [Session Concepts](https://spring-ai-community.github.io/spring-ai-session/latest/session-management/concepts/) — `Session`, `SessionEvent`, turns, and architecture
- [Context Compaction](https://spring-ai-community.github.io/spring-ai-session/latest/session-management/compaction/) — triggers, strategies, turn-boundary safety
- [ChatClient Integration](https://spring-ai-community.github.io/spring-ai-session/latest/chat-client/chat-client/) — `SessionMemoryAdvisor` setup and options
- [Migration Guide](https://spring-ai-community.github.io/spring-ai-session/latest/migration/) — upgrade notes and breaking changes

## Requirements

- Java 17+
- Spring AI `2.0.1+`
- Spring Boot `4.1.1+`
- Maven 3.6+

## Building

```bash
./mvnw clean install              # add -DskipTests to skip tests
```

Snapshot artifacts are published to the Central Portal snapshot repository; see
[Maven Repositories](https://spring-ai-community.github.io/spring-ai-session/latest-snapshot/getting-started/#maven-repositories)
for the `<repositories>` entry.

## License

Apache License 2.0

## Links

- [Issue Tracker](https://github.com/spring-ai-community/spring-ai-session/issues)
- [Spring AI Documentation](https://docs.spring.io/spring-ai/reference/)
- [Spring AI Community](https://github.com/spring-ai-community)

## Contributing

This repository takes no new contributions.
Send changes to the session itself to [Spring AI](https://github.com/spring-projects/spring-ai), and add-ons such as new session stores to [spring-ai-session-extensions](https://github.com/spring-ai-community/spring-ai-session-extensions).
