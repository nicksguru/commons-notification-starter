# NotificationService

`guru.nicks.commons.notification.service.NotificationService` — module `notification-starter`.

Generic interface for sending notifications through all registered `NotificationTransport` beans, plus a helper that turns an error into either a real alert or a plain log line depending on a feature-toggle state. Inject it to keep notifications out of the critical path: implementations must never throw when transports fail.

## Overview

- `boolean send(T category, String message, Map<String, ?> messageContext)` — sends via all transports; returns `true` if at least one transport succeeded.
- Convenience overloads: `send(T, String)`, `send(T, String, Throwable)`, `send(T, String, Map, Throwable)` — the `Throwable` variants append a compact stack trace to the message.
- `BiConsumer<String, Throwable> wrapErrorNotifier(Feature feature, T category, Logger fallbackLogger)` — builds a notifier that alerts (feature enabled) or logs via the fallback logger (feature disabled); feature state is re-evaluated on every call.
- Implementations are expected to collect transports via constructor injection and to never let notification failures affect business logic.
- The type parameter `T` is your own `NotificationCategory` enum, giving type-safe send sites.

## Quick Start

```java
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.service.NotificationService;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class PaymentWatcher {

    private final NotificationService<AppNotificationCategory> notificationService;

    public PaymentWatcher(NotificationService<AppNotificationCategory> notificationService) {
        this.notificationService = notificationService;
    }

    public void onGatewayTimeout(String gateway) {
        boolean sent = notificationService.send(
                AppNotificationCategory.REMOTE_CALL_FAILED,
                "Payment gateway timed out",
                Map.of("gateway", gateway));
        // 'sent' is false only when ALL transports failed
    }
}
```

## Examples

### Sending a message with a cause

```java
import java.util.Map;

try {
    chargeCard(order);
} catch (RuntimeException e) {
    notificationService.send(
            AppNotificationCategory.PAYMENT_DECLINED,
            "Card charge failed",
            Map.of("orderId", order.getId()),
            e);   // message becomes 'Card charge failed: <compact stack trace>'
}
```

### Alert-or-log notifier for constructors / @PostConstruct

`wrapErrorNotifier(...)` is intended for Spring bean constructors and `@PostConstruct` methods: store the returned consumer and call it from failure paths. The feature (a Togglz `Feature`) decides per call whether to alert or just log, so the toggle can be flipped without a restart:

```java
import guru.nicks.commons.feature.FeatureTester;
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.service.NotificationService;
import lombok.extern.slf4j.Slf4j;
import org.slf4j.Logger;
import org.springframework.stereotype.Component;
import org.togglz.core.Feature;

import java.util.function.BiConsumer;

@Slf4j
@Component
public class OutboxWatcher {

    private final BiConsumer<String, Throwable> errorNotifier;

    public OutboxWatcher(NotificationService<AppNotificationCategory> notificationService,
            FeatureTester featureTester) {

        this.errorNotifier = notificationService.wrapErrorNotifier(
                MyFeatures.OUTBOX_STUCK,               // your Togglz Feature enum constant
                AppNotificationCategory.REMOTE_CALL_FAILED,
                log);                                   // fallback logger when feature is off
    }

    public void onStuckOutbox(String cause, Exception e) {
        errorNotifier.accept(cause, e);
    }
}
```

## Notes

- The `send(T, String, Throwable)` / `send(T, String, Map, Throwable)` overloads format the throwable with `ExceptionUtils.formatWithCompactStackTrace(...)` and concatenate it to the message with `": "`.
- `send(...)` returning `false` means every transport failed — the implementation logs an error listing per-transport results (`TransportClass[OK]` / `TransportClass[ERROR: message]`).
- `wrapErrorNotifier(...)` requires a `FeatureTester` bean and a Togglz `Feature`; the returned consumer either alerts (feature on) or calls `Logger.error(String, Throwable)` (feature off).

## See Also

- [NotificationServiceImpl](../impl/NotificationServiceImpl.md) — default implementation: transport collection and parallel fan-out
- [NotificationTransport](../NotificationTransport.md) — the channels messages are sent through
- [NotificationCategory](../NotificationCategory.md) — define your category enum
- [Module README](../../../../../../README.md)
- Cucumber tests: [NotificationService.feature](../../../../../../src/test/resources/cucumber/NotificationService.feature)
