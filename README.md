# method-profiler-spring-boot-starter

[![Maven Central](https://img.shields.io/maven-central/v/com.jyvee.spring/method-profiler-spring-boot-starter)](https://central.sonatype.com/artifact/com.jyvee.spring/method-profiler-spring-boot-starter)
[![License](https://img.shields.io/github/license/rahimalizada/method-profiler-spring-boot-starter)](LICENSE)

A Spring Boot starter for timing methods. Put `@Profiled` on a public method of a Spring bean, and each call
logs how long it took and records a Java Flight Recorder (JFR) event.

```java
@RestController
public class GreetingController {

  @Profiled
  @GetMapping("/greeting")
  public String greeting() {
    return "Hello, World!";
  }
}
```

Each call logs a line such as:

```text
GreetingController.greeting: 12 ms
```

## Quick start

Prerequisites: Java 25 and Spring Boot 4.

1. Add the dependency. The latest version is on the Maven Central badge above.

   ```xml
   <dependency>
     <groupId>com.jyvee.spring</groupId>
     <artifactId>method-profiler-spring-boot-starter</artifactId>
     <version>1.0.15</version>
   </dependency>
   ```

2. Put `@Profiled` on the methods to time. The starter configures itself; there is nothing to enable.

## Usage

- `@Profiled` works on **public** methods of Spring beans. Spring's proxies do not see calls from inside the
  same class, so a method called by another method of its own class is not timed.
- The log level is `INFO` by default. Pick another with `@Profiled(ProfiledLevel.DEBUG)`; the levels are
  `TRACE`, `DEBUG`, `INFO`, `WARN` and `ERROR`. The line is logged only when that level is on for the
  `com.jyvee.spring.methodprofiler.aspect.ProfiledAdvice` logger.
- Each call also records a `com.jyvee.spring.methodprofiler.aspect.ProfiledEvent` JFR event with the class
  and method name. Start a recording (for example `java -XX:StartFlightRecording ...`) and open it in JDK
  Mission Control to see them.
- A call that throws is not logged and records no event.

## Configuration

| Property                                   | Default | What it does                      |
| ------------------------------------------ | ------- | --------------------------------- |
| `method-profiler.logging-enabled`          | `true`  | Log each call's duration.         |
| `method-profiler.event-publishing-enabled` | `true`  | Record a JFR event for each call. |

With both set to `false`, the starter adds nothing to the application.

## Building

```sh
mvn verify
```

## Contributing

Issues and pull requests are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Report a security
vulnerability privately, as [SECURITY.md](SECURITY.md) says.

## License

[Apache License 2.0](LICENSE).
