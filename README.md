# Yet another EventSourced CQRS DDD app [![Build Status](https://travis-ci.org/daggerok/yet-another-event-sourcing.svg?branch=master)](https://travis-ci.org/daggerok/yet-another-event-sourcing)
## Build and run

Requires JDK 8 (Kotlin, Spring Boot 2.x era; built and tested on Zulu 8); the Maven wrapper is included, no local Maven needed. The tests need no database.

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)   # macOS; on Linux point it to any JDK 8
./mvnw -B package                                   # build and run the tests
java -jar target/*.jar                              # run on http://localhost:8080, requests in integration-tests.http
```

CI: GitHub Actions, [ci.yml](.github/workflows/ci.yml), builds with JDK 8.


links:

* [assertj completable futures testing](https://github.com/joel-costigliola/assertj-examples/blob/master/assertions-examples/src/test/java/org/assertj/examples/CompletableFutureAssertionsExamples.java)
* [useful habr article .NET](https://habr.com/ru/post/146429/)
* [github repo .NET](https://github.com/AlexShkor/CQRS-Event-Sourcing-ASP-NET-MVC)

<!--

### Reference Documentation
For further reference, please consider the following sections:

* [Official Apache Maven documentation](https://maven.apache.org/guides/index.html)
* [Spring Configuration Processor](https://docs.spring.io/spring-boot/docs/{bootVersion}/reference/htmlsingle/#configuration-metadata-annotation-processor)
* [Spring Web Starter](https://docs.spring.io/spring-boot/docs/{bootVersion}/reference/htmlsingle/#boot-features-developing-web-applications)
* [Spring Data JPA](https://docs.spring.io/spring-boot/docs/{bootVersion}/reference/htmlsingle/#boot-features-jpa-and-spring-data)
* [Spring Data MongoDB](https://docs.spring.io/spring-boot/docs/{bootVersion}/reference/htmlsingle/#boot-features-mongodb)
* [Mustache](https://docs.spring.io/spring-boot/docs/{bootVersion}/reference/htmlsingle/#boot-features-spring-mvc-template-engines)

### Guides
The following guides illustrate how to use some features concretely:

* [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
* [Serving Web Content with Spring MVC](https://spring.io/guides/gs/serving-web-content/)
* [Building REST services with Spring](https://spring.io/guides/tutorials/bookmarks/)
* [Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
* [Accessing Data with MongoDB](https://spring.io/guides/gs/accessing-data-mongodb/)

-->
