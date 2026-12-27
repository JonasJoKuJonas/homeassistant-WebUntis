# Home Assistant Untis

### Inofficial custom component to access Untis data in Home Assistant

[![HACS Badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/custom-components/hacs)
![Version](https://img.shields.io/github/v/release/JonasJoKuJonas/homeassistant-WebUntis)
[![Downloads](https://img.shields.io/github/downloads/JonasJoKuJonas/homeassistant-WebUntis/total)](https://tooomm.github.io/github-release-stats/?username=JonasJoKuJonas&repository=HomeAssistant-WebUntis)
![HACS Install Badge](https://img.shields.io/badge/dynamic/json?color=41BDF5&logo=home-assistant&label=integration%20installations&suffix=%20installs&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.webuntis.total)
[![Latest Release](https://img.shields.io/github/release-date/JonasJoKuJonas/homeassistant-WebUntis?style=flat&label=Latest%20Release)](https://github.com/JonasJoKuJonas/homeassistant-WebUntis/releases)
[![Open Issues](https://img.shields.io/github/issues/JonasJoKuJonas/homeassistant-WebUntis?style=flat&label=Open%20Issues)](https://github.com/JonasJoKuJonas/homeassistant-WebUntis/issues)
[![Discord](https://img.shields.io/discord/1090218586565509170?style=flat&logo=discord&logoColor=white&label=Discord&color=7289da)](https://discord.gg/34EHnHQaPm)

---

## Features

| Feature | Description | Link |
|---------|-------------|------|
| **30-Day Calendar** | Displays all lessons in the calendar or calendar-card for the upcoming month. | [Entities & Services](docs/ENTITIES_AND_SERVICES.md) |
| **Lesson Sensors** | Includes school start/end times and next lesson, useful for wake-up automations. | [Examples & Automations](docs/EXAMPLES_AND_AUTOMATIONS.md) |
| **Lesson Change Notifications** | Get notified for cancellations, room changes, teacher changes, and lesson swaps. | [Notification Options](docs/OPTIONAL_CONFIGURATIONS.md#notification-options) |
| **Live Timetable (Live Activities)** | Display the current timetable in a live view on your phone or tablet. (Currently only available for iOS) | [Live Activities](docs/OPTIONAL_CONFIGURATIONS.md#live-activities) |
| **Fetch Lessons Service** | Request lessons for a specific date range. | [`webuntis.get_timetable`](docs/ENTITIES_AND_SERVICES.md#-webuntisget_timetable) |
| **Count Lessons Service** | Count lessons by subject within a given date range. | [`webuntis.count_lessons`](docs/ENTITIES_AND_SERVICES.md#-webuntiscount_lessons) |
| **Homework List & Dashboard Card** | Structured homework sensor plus a ready-made card that mirrors the WebUntis "Hausaufgaben" page, incl. print button. | [WebUntis Homework Card](docs/WEBUNTIS_HOMEWORK_CARD.md) |
| **Messages** | Sensor with the unread WebUntis messages ("Mitteilungen"), an event and an optional notification for new messages, optionally with attachment links. Opt-in. | [Entities & Services](docs/ENTITIES_AND_SERVICES.md#sensorname_messages) |


---

## Setup
[![Open in Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=JonasJoKuJonas&repository=Homeassistant-WebUntis)

You can install WebUntis via the HA Marketplace or manually. For detailed instructions, see the dedicated setup guide:

[**Setup & Installation Guide**](docs/SETUP.md)


---

## 📖 Documentation

- **Entities & Services** – Full list of entities, their German/English names, and available services:
  [Entities & Services](docs/ENTITIES_AND_SERVICES.md)
- **Optional Configurations** – All configuration options for filters, calendars, lessons, notifications, live timetable, and backend:
  [Optional Configurations](docs/OPTIONAL_CONFIGURATIONS.md)
- **Examples & Automations** – Ready-to-use automations and template snippets for common use cases:
  [Examples & Automations](docs/EXAMPLES_AND_AUTOMATIONS.md)

---

## Dashboard Card for Timetable

For a better visual experience in Home Assistant, you can use the HA-Timetable-Card. It is designed to work with the timetable data provided by this integration and offers a more detailed and flexible way to display your timetable.

> [!NOTE]
> While this integration provides a calendar entitiy with the upcoming 30 days, the timetable card can request and display timetable data for a larger date range.

Check it out here: https://github.com/KingDando8430/HA-Timetable-Card

See the [WebUntis x Timetable Card Documentation](https://github.com/KingDando8430/HA-Timetable-Card/blob/main/documentation/WebUntis.md) for more information.

---

## Dashboard Card for Homework

A bundled custom Lovelace card renders the homework list grouped just like the WebUntis "Hausaufgaben"
page (Bald fällig / Noch nicht abgeschlossen / Verpasst), including a print button. The integration
registers it automatically — no manual file copying or Lovelace resource setup required.

See [WebUntis Homework Card](docs/WEBUNTIS_HOMEWORK_CARD.md) for configuration options.

---

## [![Join our Discord](https://discordapp.com/api/guilds/1090218586565509170/widget.png?style=banner2)](https://discord.gg/34EHnHQaPm)


## 💖 Support Me

I’m a 19-year-old software developer from Germany, creating projects like this in my free time. If you like my work, consider supporting me:

<a href="https://www.buymeacoffee.com/Jonas_JoKu" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/default-orange.png" alt="Buy Me A Coffee" height="41" width="174" ></a>

<a href="https://www.paypal.com/donate/?hosted_button_id=29CAZV3ZHWDMW">
  <img src="https://raw.githubusercontent.com/andreostrovsky/donate-with-paypal/925c5a9e397363c6f7a477973fdeed485df5fdd9/blue.svg" alt="Donate with PayPal" height="40"/>
</a>


## Disclaimer
This project is not affiliated with WebUntis or Untis GmbH. It is an independent integration developed by hobby developers. All trademarks and logos and icons belong to their respective owners. Use this integration at your own risk. The developer is not responsible for any issues or damages that may arise from using this integration.
