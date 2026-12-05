# NotificationTransportImplLog

`guru.nicks.commons.notification.impl.NotificationTransportImplLog` — module `notification-starter`.

`NotificationTransport` that writes notifications to the application log at the level declared by the category. Keep it always enabled: it is the zero-configuration fallback that guarantees notifications survive when e-mail/Slack are down.

## Overview

- Stateless and generic: `new NotificationTransportImplLog<>()` — no constructor arguments, no dependencies.
- Log line format: `"<category description>: <message> (<context as JSON>)"` — the context part is omitted for an empty/null map and rendered with `TransformUtils.stringify(context, false)`.
- The log level comes from `category.getLogLevel()`: `ERROR`, `WARN`, `DEBUG` and `TRACE` map to the same-named log calls; every other level (e.g. `INFO`) logs at `INFO`.
- The Javadoc recommendation: always have at least one (fallback) transport — this is the natural candidate.

## Wiring

```java
import guru.nicks.commons.notification.NotificationCategory;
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

## Examples

### What a send produces

```java
transport.send(
        AppNotificationCategory.REMOTE_CALL_FAILED,   // Level.ERROR
        "Payment gateway timed out",
        Map.of("gateway", "stripe"));
// log.error("Remote call failed: Payment gateway timed out ({\"gateway\":\"stripe\"})")
```

A `Level.WARN` category logs via `log.warn(...)`, and a null/empty context drops the parenthesized part:

```java
transport.send(AppNotificationCategory.PAYMENT_DECLINED, "Card charge failed", Map.of());
// log.warn("Payment declined: Card charge failed")
```

## Notes

- `category` must not be null (`NullPointerException` otherwise); `message` may be null — it is rendered as the string `'null'` by the format call.
- Log lines contain the message content; rely on your logging pipeline's masking if notifications carry sensitive data.

## See Also

- [NotificationTransport](../NotificationTransport.md) — the transport contract
- [NotificationCategory](../NotificationCategory.md) — log level and description source
- [NotificationServiceImpl](NotificationServiceImpl.md) — where transports are registered
- [NotificationTransportImplSlack](NotificationTransportImplSlack.md), [NotificationTransportImplEmail](NotificationTransportImplEmail.md) — push-style alternatives
- [Module README](../../../../../../README.md)
