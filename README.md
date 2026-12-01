# Byte of Geek - Home Assistant Template Sensors

Welcome to the **Byte of Geek Home Assistant Template Sensors** repository!

This repository contains example Home Assistant template sensors featured in videos on my [Byte of Geek YouTube channel](https://www.youtube.com/@ByteofGeek).

You can use these examples to follow along with my videos and adapt the templates for your own Home Assistant setup.

## Available Template Sensors

The following examples accompany **5 Useful Home Assistant Template Sensors**, Day 6 of my **12 Days of Smart Home Christmas 2026** series.

**[Watch 5 Useful Home Assistant Template Sensors on YouTube](https://youtu.be/jQtFE6u0r7o)**

| Template | Description |
|---|---|
| [Dew Point](templates/dew-point.yaml) | Calculates an approximate dew point using temperature and humidity readings. |
| [Live Electricity Cost](templates/live-electricity-cost.yaml) | Calculates the current running cost using a power sensor and day/night electricity tariffs. Includes a supporting tariff sensor. |
| [Rooms Currently Heating](templates/rooms-currently-heating.yaml) | Counts rooms reporting that they are heating, using compatible climate entities. |
| [Open Contact Sensors](templates/open-contact-sensors.yaml) | Lists open doors, windows or gates, and flags unavailable contacts. |
| [Low Battery Devices](templates/low-battery-devices.yaml) | Lists battery sensors with readings below a chosen threshold. |

More examples may be added as they're featured in future videos.

## Using These Templates

Create these sensors through **Settings > Devices & services > Helpers > Create helper > Template**, then select the sensor option, as demonstrated in the video.

1. Open the file for the template you want to use and review its comments.
2. Replace the example entity IDs, tariff rates and other settings with those for your own installation.
3. Copy only the Jinja template beneath `state:` into the helper's **State** template field, leaving out the surrounding YAML.
4. Set the name, unit of measurement, device class and state class shown in the file. Leave other settings blank.
5. Save the helper and check that the sensor works as expected.

For Live Electricity Cost, create the tariff sensor first, then the running-cost sensor. Check that the running-cost template references the actual entity ID of your tariff sensor.

You will need to adapt these examples to your own Home Assistant setup.

## About Byte of Geek

I'm Simon, and I've been using Home Assistant for over six years, with an interest in smart home technology going back even further.

On Byte of Geek, I share Home Assistant tutorials, smart home guides, product reviews and practical examples to help you get more out of your technology.

**Find out more:**

- [Byte of Geek on YouTube](https://www.youtube.com/@ByteofGeek)
- [Byte of Geek Website](https://www.byteofgeek.com/)

## Support Byte of Geek

If you've found these templates useful and would like to support the work that goes into creating my videos and tutorials, there are a couple of ways you can help:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support_the_channel-FFDD00?style=flat)](https://www.buymeacoffee.com/byteofgeek)

Make a one-off contribution to support the channel.

[![YouTube Membership](https://img.shields.io/badge/YouTube-Become_a_Member-FF0000?style=flat)](https://www.youtube.com/channel/UCU2nsuXb1xP_5DSgsik8J0Q/join)

Support the channel through a monthly YouTube membership.

There's absolutely no obligation. Watching my videos, leaving a comment and subscribing to the channel are all great ways to show your support too!

Thanks for your support!

## Disclaimer

These templates are provided for educational purposes and are supplied without warranty. Always review and test configurations before using them in your own Home Assistant environment.
