# NotificationTransportImplEmail

`guru.nicks.commons.notification.impl.NotificationTransportImplEmail` — module `notification-starter`.

`NotificationTransport` that delivers every notification as an HTML e-mail rendered from a Freemarker template. Use it when notifications should reach a mailbox; pair it with `NotificationServiceImpl` and the auto-configured `EmailService`.

## Overview

- Constructor: `NotificationTransportImplEmail(EmailService emailService, String originator, String from, String to, String templateName)`; all arguments are validated (`originator`, `from`, `to`, `templateName` must not be blank).
- `originator` (e.g. application name) becomes the e-mail subject via `category.format(originator)` and the `title` template variable.
- On `send(...)`, three variables are put into the template context: `title` (category title), `message` (message text), `context` (the message context as a map with all values stringified).
- The `context` values are stringified (via `TransformUtils.stringify(value, true)`) because Freemarker requires string values when a map is iterated in a template.
- `to` is passed straight through, so comma-separated recipient lists work.

## Wiring

```java
import guru.nicks.commons.notification.NotificationCategory;
import guru.nicks.commons.notification.impl.NotificationTransportImplEmail;
import guru.nicks.commons.notification.service.EmailService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.Map;

@Configuration
public class NotificationConfig {

    @Bean
    public NotificationTransport<AppNotificationCategory> emailTransport(EmailService emailService) {
        return new NotificationTransportImplEmail<>(
                emailService,
                "order-service",                 // originator
                "no-reply@example.com",          // from
                "alerts@example.com",            // to (comma-separated for many)
                "notification.ftl");             // Freemarker template
    }
}
```

## Examples

### What a send produces

```java
transport.send(
        AppNotificationCategory.PAYMENT_DECLINED,
        "Card charge failed",
        Map.of("orderId", "42"));
// renders 'notification.ftl' with:
//   title   = "[warn] order-service - Payment declined"   (also the e-mail subject)
//   message = "Card charge failed"
//   context = {orderId=42}   (values stringified)
// then calls emailService.sendHtmlWithTemplate(from, to, title, templateName, context)
```

## Notes

- `category` must not be null (`NullPointerException` otherwise); `messageContext` may be null — it is normalized to an empty map.
- The same template is reused for every category and message; differentiate visually via the `title`/`context` variables inside the template.

## See Also

- [NotificationTransport](../NotificationTransport.md) — the transport contract
- [NotificationCategory](../NotificationCategory.md) — how `format(originator)` builds the title/subject
- [EmailService](../service/EmailService.md), [EmailServiceImpl](EmailServiceImpl.md) — the underlying mail sender
- [NotificationServiceImpl](NotificationServiceImpl.md) — where transports are registered
- [Module README](../../../../../../README.md)
