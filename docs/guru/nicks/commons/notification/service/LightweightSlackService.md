# LightweightSlackService

`guru.nicks.commons.notification.service.LightweightSlackService` — module `notification-starter`.

Interface for posting messages to Slack via incoming webhooks. Reach for it when you want alert-style Slack messages without pulling in a full Slack SDK — the default implementation is a small `RestClient`-based poster.

## Overview

- `send(Map<String, ?> map)` — posts the map as JSON to a Slack webhook, following Slack's advanced message formatting spec.
- `sendPlainText(String text)` — convenience for `send(Map.of("text", text))`.
- `sendMarkdown(String title, String text)` — builds a structured message: a `header` block with the (emoji-capable) plain-text title plus a `section` block with `mrkdwn` text.
- The Javadoc encourages implementations to leverage retries and circuit breaking.
- There is no auto-configured bean — each instance needs its own webhook URL (per Slack channel), so you create and wire instances yourself.

## Quick Start

```java
import guru.nicks.commons.notification.impl.LightweightSlackServiceImpl;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.web.client.RestClient;

import java.net.URL;
import java.net.MalformedURLException;

LightweightSlackService slackService = new LightweightSlackServiceImpl(
        "order-service",                                        // name for logging only
        new URL("https://hooks.slack.com/services/XXX/YYY/ZZZ"),
        RestClient.create(),
        new ObjectMapper());

slackService.sendPlainText("Deployment finished");
```

## Examples

### Plain text

```java
slackService.sendPlainText("Cache warm-up started");
```

### Markdown with a title

The title goes into a Slack `header` block (`plain_text`, emojis enabled); the body into a `section` block (`mrkdwn`):

```java
slackService.sendMarkdown(
        "Deploy failed :x:",
        "*order-service* rollout failed at step 3\nCheck the CI logs for details.");
```

### Raw Slack payload

Full control over the JSON posted to the webhook (blocks, attachments, ...):

```java
import java.util.List;
import java.util.Map;

slackService.send(Map.of(
        "text", "Fallback text",
        "blocks", List.of(
                Map.of("type", "section",
                        "text", Map.of("type", "mrkdwn", "text", "*Alert* body")))));
```

## Notes

- `send(...)` serializes the map with the injected Jackson `ObjectMapper`; a serialization failure turns into `IllegalArgumentException` (`'Error serializing to JSON'`).
- Markdown section text longer than `LightweightSlackServiceImpl.MAX_TEXT_LENGTH` (3000 chars) is truncated, because Slack refuses to send sections with longer `text` values.

## See Also

- [LightweightSlackServiceImpl](../impl/LightweightSlackServiceImpl.md) — implementation, constructor wiring and payload details
- [NotificationTransportImplSlack](../impl/NotificationTransportImplSlack.md) — category-aware transport built on top of this service
- [Module README](../../../../../../README.md)
- Cucumber tests: [LightweightSlackService.feature](../../../../../../src/test/resources/cucumber/LightweightSlackService.feature)
