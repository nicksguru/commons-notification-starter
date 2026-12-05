# NotificationCategory

`guru.nicks.commons.notification.NotificationCategory` — module `notification-starter`.

Interface for notification categories: each category carries the log level notifications are logged at and a human-readable description. Implement it as an enum in your application to define the kinds of alerts your app emits (e.g. remote call failed, payment declined).

## Overview

- Two methods to implement: `getLogLevel()` (an `org.slf4j.event.Level`) and `getDescription()` (short category description, e.g. `'Remote call failed'`).
- Default method `format(String originator)` builds a message title in the shape `[loglevel] originator - description`.
- The title produced by `format(...)` is reused by the module's transports: `NotificationTransportImplLog` logs at the category's level, `NotificationTransportImplSlack` prepends a level-based emoji to it.
- Generic parameter of `NotificationTransport<T>` and `NotificationService<T>`, so your category enum flows through the whole notification pipeline, type-safely.

## Quick Start

Define an enum — that's the intended usage:

```java
import guru.nicks.commons.notification.NotificationCategory;
import org.slf4j.event.Level;

public enum AppNotificationCategory implements NotificationCategory {

    REMOTE_CALL_FAILED(Level.ERROR, "Remote call failed"),
    PAYMENT_DECLINED(Level.WARN, "Payment declined");

    private final Level logLevel;
    private final String description;

    AppNotificationCategory(Level logLevel, String description) {
        this.logLevel = logLevel;
        this.description = description;
    }

    @Override
    public Level getLogLevel() {
        return logLevel;
    }

    @Override
    public String getDescription() {
        return description;
    }
}
```

## Examples

### Building a message title with format()

`format(originator)` returns `[logLevel] originator - description`, with the level lowercased (`Locale.US` formatting). The originator is typically the application name.

```java
String title = AppNotificationCategory.REMOTE_CALL_FAILED.format("order-service");
// -> "[error] order-service - Remote call failed"
```

### Using categories with NotificationService

Categories are passed to every `send(...)` call; the transports decide how to render them (log level in the application log, emoji in Slack, etc.):

```java
import java.util.Map;

boolean sent = notificationService.send(
        AppNotificationCategory.REMOTE_CALL_FAILED,
        "Payment gateway timed out",
        Map.of("gateway", "stripe", "latencyMs", 30_000));
```

## Notes

- `format(...)` is a default method — override it only if you need a different title layout.
- `getDescription()` should be short: it appears in every log line and Slack header produced for the category.
- The log level drives behavior in `NotificationTransportImplLog` (`ERROR`/`WARN`/`DEBUG`/`TRACE` are mapped to the same-named log calls, anything else logs at `INFO`) and emoji selection in `NotificationTransportImplSlack`.

## See Also

- [NotificationTransport](NotificationTransport.md) — transports consume categories via `send(...)`
- [NotificationService](service/NotificationService.md) — sends through all registered transports
- [NotificationTransportImplLog](impl/NotificationTransportImplLog.md), [NotificationTransportImplSlack](impl/NotificationTransportImplSlack.md) — level-driven rendering
- [Module README](../../../../../README.md)
- Cucumber tests: [NotificationService.feature](../../../../../src/test/resources/cucumber/NotificationService.feature)
