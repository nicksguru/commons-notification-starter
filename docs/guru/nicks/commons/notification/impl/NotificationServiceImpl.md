# NotificationServiceImpl

`guru.nicks.commons.notification.impl.NotificationServiceImpl` — module `notification-starter`.

`NotificationService` implementation that fans each message out to all provided `NotificationTransport` instances in parallel (virtual threads via `FutureUtils`) and succeeds if at least one transport succeeds. Instantiate it in a `@Configuration` class with all transport beans injected.

## Overview

- Constructor: `NotificationServiceImpl(Collection<? extends NotificationTransport<T>> transports, Predicate<Feature> featureTester)`.
- Transports are deduplicated, order-preserved and wrapped in an immutable list; their (proxy-unwrapped) class names are logged at startup.
- Refuses to start without a `featureTester` (`NullPointerException` for a null predicate) or with an empty transports collection (`IllegalArgumentException`: `'No notification transports defined'`).
- `send(...)` runs all transports concurrently, catches every `RuntimeException` per transport, and logs a combined result line (`TransportClass[OK]` / `TransportClass[ERROR: message]`).
- `wrapErrorNotifier(...)` evaluates the feature predicate on every invocation, so toggling the feature changes behavior without a restart.

## Wiring

```java
import guru.nicks.commons.feature.FeatureTester;
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.impl.NotificationServiceImpl;
import guru.nicks.commons.notification.service.NotificationService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.List;

@Configuration
public class NotificationConfig {

    @Bean
    public NotificationService<AppNotificationCategory> notificationService(
            List<NotificationTransport<AppNotificationCategory>> transports,
            FeatureTester featureTester) {

        return new NotificationServiceImpl<>(transports, featureTester);
    }
}
```

`FeatureTester` (from the feature-toggle starter) implements the `Predicate<Feature>` needed by `wrapErrorNotifier(...)`.

## Examples

### Failing transports are non-fatal

If one transport throws, the exception is captured and reported in the log; `send(...)` still returns `true` as long as another transport succeeded:

```java
// transports: [logTransport, slackTransport]
boolean sent = notificationService.send(
        AppNotificationCategory.REMOTE_CALL_FAILED, "Gateway down", Map.of());
// sent == true even if slackTransport failed, as long as logTransport worked
// sent == false only when ALL transports failed (error is logged with per-transport results)
```

### Alert-or-log notifier

```java
import java.util.function.BiConsumer;

BiConsumer<String, Throwable> notifier = notificationService.wrapErrorNotifier(
        MyFeatures.OUTBOX_STUCK, AppNotificationCategory.REMOTE_CALL_FAILED, log);
notifier.accept("Outbox stuck", exception);   // alerts or logs, depending on feature state
```

## Notes

- Send operations run in parallel via `FutureUtils.getInParallel(...)` — a slow transport does not block the others.
- Failures are logged at `ERROR` when all transports fail, `WARN` when some fail, `DEBUG` when all succeed.
- Subclassing hook: the `protected sendViaTransport(...)` method wraps a single transport call; override it to add per-transport behavior (metrics, filtering).

## See Also

- [NotificationService](../service/NotificationService.md) — interface, overloads and `wrapErrorNotifier` semantics
- [NotificationTransport](../NotificationTransport.md) — transport contract
- [NotificationTransportImplLog](NotificationTransportImplLog.md), [NotificationTransportImplEmail](NotificationTransportImplEmail.md), [NotificationTransportImplSlack](NotificationTransportImplSlack.md) — built-in transports
- [Module README](../../../../../../README.md)
- Cucumber tests: [NotificationService.feature](../../../../../../src/test/resources/cucumber/NotificationService.feature)
