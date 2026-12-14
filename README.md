# [Nicks.Guru](https://nicks.guru) Commons Notification Starter

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/notification-starter?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/notification-starter?label=&color=orange&cacheSeconds=10800)

Starter for sending notifications.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261214.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>guru.nicks.commons</groupId>
        <artifactId>notification-starter</artifactId>
    </dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-notification-starter/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.notification` — core types

| Class                                                                                  | Purpose                                                                                   |
|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| [NotificationCategory](docs/guru/nicks/commons/notification/NotificationCategory.md)   | Notification category contract: log level + description, formats alert titles             |
| [NotificationTransport](docs/guru/nicks/commons/notification/NotificationTransport.md) | Single notification channel (log / e-mail / Slack / custom) used by `NotificationService` |

#### `guru.nicks.commons.notification.config` — auto-configuration

| Class                                                                                                                       | Purpose                                                              |
|-----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| [CommonsNotificationAutoConfiguration](docs/guru/nicks/commons/notification/config/CommonsNotificationAutoConfiguration.md) | Registers the default `EmailService` bean unless you define your own |

#### `guru.nicks.commons.notification.impl` — implementations

| Class                                                                                                         | Purpose                                                                           |
|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| [EmailServiceImpl](docs/guru/nicks/commons/notification/impl/EmailServiceImpl.md)                             | Renders Freemarker templates and sends HTML mail via `JavaMailSender`             |
| [LightweightSlackServiceImpl](docs/guru/nicks/commons/notification/impl/LightweightSlackServiceImpl.md)       | Minimal `RestClient`-based Slack webhook poster (one instance per channel)        |
| [NotificationServiceImpl](docs/guru/nicks/commons/notification/impl/NotificationServiceImpl.md)               | Fans messages out to all transports in parallel; success if at least one succeeds |
| [NotificationTransportImplEmail](docs/guru/nicks/commons/notification/impl/NotificationTransportImplEmail.md) | Delivers notifications as template-rendered e-mails                               |
| [NotificationTransportImplLog](docs/guru/nicks/commons/notification/impl/NotificationTransportImplLog.md)     | Logs notifications at the category's level — the always-on fallback transport     |
| [NotificationTransportImplSlack](docs/guru/nicks/commons/notification/impl/NotificationTransportImplSlack.md) | Posts notifications to Slack as Markdown with level-based emoji titles            |

#### `guru.nicks.commons.notification.service` — service interfaces

| Class                                                                                              | Purpose                                                                       |
|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|
| [EmailService](docs/guru/nicks/commons/notification/service/EmailService.md)                       | HTML e-mail sending, straight body or Freemarker template                     |
| [LightweightSlackService](docs/guru/nicks/commons/notification/service/LightweightSlackService.md) | Slack webhook posting: raw JSON, plain text or Markdown with header block     |
| [NotificationService](docs/guru/nicks/commons/notification/service/NotificationService.md)         | Multi-transport notification sending plus feature-gated alert-or-log notifier |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code.
**[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2027 [nicks.guru](https://nicks.guru). All rights reserved.
