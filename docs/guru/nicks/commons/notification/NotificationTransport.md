# NotificationTransport

`guru.nicks.commons.notification.NotificationTransport` — module `notification-starter`.

Interface for a single notification channel (e-mail, Slack, log, ...) used by `NotificationService` to fan out messages. Implement it to add a custom destination, then register the implementation as a Spring bean.

## Overview

- Single method to implement: `void send(T category, String message, Map<String, ?> messageContext)`.
- `T` is constrained to `NotificationCategory`, so transports can route/filter/render per category (e.g. log at the category's level).
- Transports may silently skip messages (filter by category) or apply throttling — the Javadoc explicitly encourages filtering and throttling inside implementations.
- Implementations are encouraged to be Spring beans annotated with rate limiting and circuit breaking annotations.
- Out of the box, the module provides three transports: log, e-mail and Slack (see See Also).

## Quick Start

A minimal custom transport that forwards to an internal messaging system:

```java
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.NotificationTransport;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
public class NotificationTransportImplSms implements NotificationTransport<AppNotificationCategory> {

    @Override
    public void send(AppNotificationCategory category, String message, Map<String, ?> messageContext) {
        // call your SMS gateway here; may throw a RuntimeException -
        // NotificationServiceImpl treats transport failures as non-fatal
    }
}
```

Once the bean exists, `NotificationServiceImpl` picks it up automatically (constructor injection collects all `NotificationTransport` beans).

## Examples

### Reading the message context

`messageContext` is a key/value map meant to be appended after the message text (e.g. rendered as JSON, or as template variables):

```java
@Override
public void send(AppNotificationCategory category, String message, Map<String, ?> messageContext) {
    String details = (messageContext == null) ? "" : messageContext.toString();
    // category.getLogLevel() / category.getDescription() / category.format(originator) are available too
}
```

### Wiring the built-in transports

The bundled transports are plain classes (not beans) — expose them as beans with constructor arguments from your own `@Configuration`:

```java
import guru.nicks.commons.notification.impl.NotificationTransportImplLog;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class NotificationConfig {

    @Bean
    public NotificationTransport<AppNotificationCategory> logTransport() {
        return new NotificationTransportImplLog<>();
    }
}
```

## Notes

- `send(...)` implementations may throw `RuntimeException` — `NotificationServiceImpl` catches failures per transport and considers the message delivered if at least one transport succeeds.
- `messageContext` may be `null` or contain non-string values; each built-in transport normalizes it in its own way (e.g. `NotificationTransportImplEmail` stringifies values for Freemarker iteration).

## See Also

- [NotificationCategory](NotificationCategory.md) — the category contract
- [NotificationService](service/NotificationService.md) — fans out to all transports
- [NotificationServiceImpl](impl/NotificationServiceImpl.md) — collects transports and parallelizes sends
- [NotificationTransportImplLog](impl/NotificationTransportImplLog.md), [NotificationTransportImplEmail](impl/NotificationTransportImplEmail.md), [NotificationTransportImplSlack](impl/NotificationTransportImplSlack.md) — built-in transports
- [Module README](../../../../../README.md)
- Cucumber tests: [NotificationService.feature](../../../../../src/test/resources/cucumber/NotificationService.feature)
