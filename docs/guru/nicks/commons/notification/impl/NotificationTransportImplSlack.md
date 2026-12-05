# NotificationTransportImplSlack

`guru.nicks.commons.notification.impl.NotificationTransportImplSlack` — module `notification-starter`.

`NotificationTransport` that posts notifications to Slack as Markdown messages with a level-based emoji in the title. Wire it with a `LightweightSlackService` (one per Slack webhook) to funnel category-aware alerts into a channel.

## Overview

- Constructor: `NotificationTransportImplSlack(LightweightSlackService slackService, ObjectMapper objectMapper, String originator)`; arguments are validated (service/mapper not null, `originator` not blank).
- Message title = `category.format(originator)` prefixed with an emoji chosen by log level: `ERROR` → `:exclamation:`, `WARN` → `:warning:`, anything else → `:information_source:`.
- Message body = the message text; a non-empty `messageContext` is appended as a fenced code block with pretty-printed JSON (falling back to `toString()` if JSON serialization fails).
- Delegates the actual posting to `slackService.sendMarkdown(title, text)`.

## Wiring

```java
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.impl.NotificationTransportImplSlack;
import guru.nicks.commons.notification.service.LightweightSlackService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class NotificationConfig {

    @Bean
    public NotificationTransport<AppNotificationCategory> slackTransport(
            LightweightSlackService slackService, ObjectMapper objectMapper) {
        return new NotificationTransportImplSlack<>(slackService, objectMapper, "order-service");
    }
}
```

For creating the `LightweightSlackService` bean, see [LightweightSlackServiceImpl](LightweightSlackServiceImpl.md).

## Examples

### What a send produces

```java
transport.send(
        AppNotificationCategory.REMOTE_CALL_FAILED,   // Level.ERROR
        "Payment gateway timed out",
        Map.of("gateway", "stripe"));
// posts to Slack (via sendMarkdown):
//   title: ":exclamation: [error] order-service - Remote call failed"
//   text:  "Payment gateway timed out\n```\n{ \"gateway\" : \"stripe\" }\n```"
```

Without a context the body is just the plain message text — no code fence is added.

## Notes

- `category` must not be null and `message` must not be blank (`ValiDsl` checks; blank message throws `IllegalArgumentException`).
- Slack formatting rules still apply downstream: the Markdown section text is truncated to 3000 characters by `LightweightSlackServiceImpl.MAX_TEXT_LENGTH`.
- The injected `ObjectMapper` is used only for pretty-printing the context; failures degrade to `Map.toString()` inside the code fence.

## See Also

- [NotificationTransport](../NotificationTransport.md) — the transport contract
- [NotificationCategory](../NotificationCategory.md) — title formatting and level → emoji mapping
- [LightweightSlackService](../service/LightweightSlackService.md), [LightweightSlackServiceImpl](LightweightSlackServiceImpl.md) — the underlying Slack client
- [NotificationServiceImpl](NotificationServiceImpl.md) — where transports are registered
- [Module README](../../../../../../README.md)
- Cucumber tests: [LightweightSlackService.feature](../../../../../../src/test/resources/cucumber/LightweightSlackService.feature)
