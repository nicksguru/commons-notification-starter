# LightweightSlackServiceImpl

`guru.nicks.commons.notification.impl.LightweightSlackServiceImpl` — module `notification-starter`.

`LightweightSlackService` implementation: a minimal REST client that POSTs JSON to a Slack incoming-webhook URL using Spring `RestClient`, with Resilience4j (default settings) available for retries and circuit breaking around it. Create one instance per Slack channel/webhook — this is deliberately not a Spring bean.

## Overview

- Constructor: `LightweightSlackServiceImpl(String serviceName, URL webHookUrl, RestClient restClient, ObjectMapper objectMapper)`.
- `serviceName` is used only in log lines — the webhook URL contains a secret token and is never logged.
- `send(Map<String, ?>)` serializes the map to JSON and POSTs it with `Content-Type: application/json`.
- `sendMarkdown(String title, String text)` composes Slack blocks: a `header` block (`plain_text`, emojis enabled) and a `section` block (`mrkdwn`).
- Markdown section text is truncated to `MAX_TEXT_LENGTH` (public constant, `3000`) because Slack refuses longer section `text` values.

## Wiring

One bean per webhook (i.e. per Slack channel). Constructor arguments are validated with `ValiDsl`: `serviceName` must not be blank, `webHookUrl` must not be null and must not contain a `$` (a sanity check for unexpanded environment variables):

```java
import guru.nicks.commons.notification.impl.LightweightSlackServiceImpl;
import guru.nicks.commons.notification.service.LightweightSlackService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

import java.net.MalformedURLException;
import java.net.URL;

@Configuration
public class SlackConfig {

    @Bean
    public LightweightSlackService alertsSlackService(ObjectMapper objectMapper) throws MalformedURLException {
        return new LightweightSlackServiceImpl(
                "order-service",
                new URL("https://hooks.slack.com/services/T000/B000/XXXX"),
                RestClient.create(),
                objectMapper);
    }
}
```

The `RestClient`/`ObjectMapper` beans normally come from Spring Boot auto-configuration.

## Examples

### Send through the interface

```java
slackService.sendPlainText("Deployment finished");
slackService.sendMarkdown("Deploy failed :x:", "*order-service* step 3 failed");
```

## Notes

- The Javadoc explains why this cannot be a Feign client: Feign clients themselves may need this service for sending error alerts — hence plain `RestClient`.
- Logging is content-safe by default: `INFO` logs only the service name; the JSON body is logged at `TRACE` only.
- Failed HTTP calls surface as `RestClient` exceptions — wrap the bean (or the call site) in retry/circuit-breaking if needed.

## See Also

- [LightweightSlackService](../service/LightweightSlackService.md) — interface and payload conventions
- [NotificationTransportImplSlack](NotificationTransportImplSlack.md) — category-aware transport that uses this service
- [Module README](../../../../../../README.md)
- Cucumber tests: [LightweightSlackService.feature](../../../../../../src/test/resources/cucumber/LightweightSlackService.feature)
