# EmailService

`guru.nicks.commons.notification.service.EmailService` — module `notification-starter`.

Interface for sending HTML e-mails, either straight from a pre-built body or rendered from a Freemarker template. Inject the auto-configured bean whenever your app needs to deliver HTML mail (verification e-mails, alerts, reports).

## Overview

- `sendHtml(String from, String to, String subject, String body)` — sends an already-rendered HTML body.
- `sendHtmlWithTemplate(String from, String to, String subject, String templateName, Map<?, ?> templateContext)` — renders `templateName` via `FreemarkerTemplateService` and sends the result as HTML.
- `to` accepts multiple comma-separated addresses.
- The auto-configuration registers the default implementation (`EmailServiceImpl`) only if no other `EmailService` bean exists.
- The Javadoc encourages implementations to leverage retries and circuit breaking.

## Quick Start

```java
import guru.nicks.commons.notification.service.EmailService;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class WelcomeMailer {

    private final EmailService emailService;

    public WelcomeMailer(EmailService emailService) {
        this.emailService = emailService;
    }

    public void sendWelcome(String address) {
        emailService.sendHtmlWithTemplate(
                "no-reply@example.com",
                address,
                "Welcome!",
                "welcome.ftl",
                Map.of("name", "John"));
    }
}
```

## Examples

### Plain HTML body

```java
import guru.nicks.commons.notification.service.EmailService;

emailService.sendHtml(
        "no-reply@example.com",
        "user@example.com,admin@example.com",   // comma-separated list
        "Maintenance window",
        "<p>Planned maintenance on Sunday, 02:00 UTC.</p>");
```

### HTML from a Freemarker template

`templateContext` entries become template variables; values may be any object Freemarker can render:

```java
import guru.nicks.commons.notification.service.EmailService;

import java.util.Map;

emailService.sendHtmlWithTemplate(
        "no-reply@example.com",
        "user@example.com",
        "Password reset",
        "password-reset.ftl",
        Map.of("userName", "jdoe", "resetUrl", "https://example.com/reset?token=..."));
```

## Notes

- Template rendering is delegated to `FreemarkerTemplateService` (a bean provided by the Freemarker starter) — template names are resolved by that service, not by this interface.
- `sendHtmlWithTemplate(...)` simply renders first and then delegates to `sendHtml(...)`, so both methods send UTF-8 HTML (`setText(body, true)`).

## See Also

- [EmailServiceImpl](../impl/EmailServiceImpl.md) — default implementation and wiring
- [CommonsNotificationAutoConfiguration](../config/CommonsNotificationAutoConfiguration.md) — how the bean is registered
- [Module README](../../../../../../README.md)
- Cucumber tests: [EmailService.feature](../../../../../../src/test/resources/cucumber/EmailService.feature)
