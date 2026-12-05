# EmailServiceImpl

`guru.nicks.commons.notification.impl.EmailServiceImpl` — module `notification-starter`.

Default `EmailService` implementation: renders Freemarker templates with `FreemarkerTemplateService` and sends HTML mail via Spring's `JavaMailSender`. You rarely instantiate it yourself — the auto-configuration creates it as a bean unless you define your own `EmailService`.

## Overview

- `sendHtmlWithTemplate(...)` renders the template first, then delegates to `sendHtml(...)`.
- `sendHtml(...)` builds a `MimeMessage` through `MimeMessageHelper` with UTF-8 encoding and `setText(body, true)` (HTML).
- Invalid addresses/subjects throw `IllegalArgumentException` wrapping the `MessagingException` (`'Failed to construct email message: ...'`).
- Logging is content-safe by default: at `INFO` only `to` and `subject` are logged; the full body appears at `TRACE` only.

## Wiring

The auto-configuration registers this bean unless an `EmailService` bean already exists:

```java
// done for you by CommonsNotificationAutoConfiguration:
@Bean
public EmailService emailService(JavaMailSender mailSender, FreemarkerTemplateService templateService) {
    return new EmailServiceImpl(mailSender, templateService);
}
```

Dependencies you must provide (or get from other starters):

- `JavaMailSender` — standard Spring Boot e-mail support, configured via `spring.mail.*` properties.
- `FreemarkerTemplateService` — Freemarker starter bean used to render templates.

To customize behavior (e.g. add Resilience4j annotations), subclass or replace the bean:

```java
import guru.nicks.commons.notification.impl.EmailServiceImpl;
import guru.nicks.commons.service.FreemarkerTemplateService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.mail.javamail.JavaMailSender;

@Configuration
public class NotificationConfig {

    @Bean
    public EmailService emailService(JavaMailSender mailSender,
            FreemarkerTemplateService templateService) {
        // your own subclass, e.g. with retry/circuit-breaker annotations
        return new EmailServiceImpl(mailSender, templateService);
    }
}
```

## Examples

### Call through the interface

```java
import guru.nicks.commons.notification.service.EmailService;

import java.util.Map;

emailService.sendHtmlWithTemplate(
        "no-reply@example.com", "user@example.com",
        "Welcome", "welcome.ftl", Map.of("name", "John"));
```

## Notes

- The class is not a Spring bean itself; bean-ness comes from the auto-configuration (or your own `@Bean` method).
- Subclasses are encouraged (per the Javadoc) to be Spring beans annotated with rate limiting and circuit breaking annotations.

## See Also

- [EmailService](../service/EmailService.md) — interface and calling conventions
- [CommonsNotificationAutoConfiguration](../config/CommonsNotificationAutoConfiguration.md) — bean registration
- [Module README](../../../../../../README.md)
- Cucumber tests: [EmailService.feature](../../../../../../src/test/resources/cucumber/EmailService.feature)
