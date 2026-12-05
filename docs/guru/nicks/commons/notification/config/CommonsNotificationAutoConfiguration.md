# CommonsNotificationAutoConfiguration

`guru.nicks.commons.notification.config.CommonsNotificationAutoConfiguration` — module `notification-starter`.

Spring Boot auto-configuration for the notification module: registers an `EmailService` bean (backed by `EmailServiceImpl`) whenever none is defined. Add the starter dependency and inject `EmailService` — no other setup is required for e-mail sending.

## Overview

- Registered in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`, so it activates automatically with the starter on the classpath.
- Single conditional bean:
  - `emailService(JavaMailSender mailSender, FreemarkerTemplateService templateService)` — guarded by `@ConditionalOnMissingBean(EmailService.class)`, so defining your own `EmailService` bean disables the default one.
- Requires (from the classpath / other starters): a `JavaMailSender` (Spring Boot mail support) and a `FreemarkerTemplateService` bean (Freemarker starter).
- Other notification building blocks (`NotificationServiceImpl`, transports, `LightweightSlackServiceImpl`) are deliberately not auto-configured — see the wiring examples in their docs.

## Quick Start

1. Add the starter dependency:

```xml
<dependency>
    <groupId>guru.nicks.commons</groupId>
    <artifactId>notification-starter</artifactId>
</dependency>
```

2. Configure the mail server with standard Spring Boot properties:

```yaml
spring:
  mail:
    host: smtp.example.com
    port: 587
    username: no-reply@example.com
    password: ${SMTP_PASSWORD}
```

3. Inject and use:

```java
import guru.nicks.commons.notification.service.EmailService;
import org.springframework.stereotype.Service;

import java.util.Map;

@Service
public class Mailer {

    private final EmailService emailService;

    public Mailer(EmailService emailService) {
        this.emailService = emailService;
    }

    public void sendWelcome(String address) {
        emailService.sendHtmlWithTemplate("no-reply@example.com", address,
                "Welcome!", "welcome.ftl", Map.of("name", "John"));
    }
}
```

## Examples

### Replacing the default EmailService

Define your own bean — the auto-configured one backs off:

```java
import guru.nicks.commons.notification.service.EmailService;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.mail.javamail.JavaMailSender;
import guru.nicks.commons.service.FreemarkerTemplateService;

@Configuration
public class NotificationConfig {

    @Bean
    public EmailService emailService(JavaMailSender mailSender,
            FreemarkerTemplateService templateService) {
        return new EmailServiceImpl(mailSender, templateService); // or a subclass
    }
}
```

## Notes

- The starter registers only the `EmailService`; for the multi-transport `NotificationService`, assemble `NotificationServiceImpl` plus transport beans yourself (see [NotificationServiceImpl](../impl/NotificationServiceImpl.md)).
- Sending without a mail server configuration fails at injection time (no `JavaMailSender` bean) — make sure `spring.mail.host` is set.

## See Also

- [EmailService](../service/EmailService.md) — the produced interface
- [EmailServiceImpl](../impl/EmailServiceImpl.md) — the produced implementation and its dependencies
- [Module README](../../../../../../README.md)
