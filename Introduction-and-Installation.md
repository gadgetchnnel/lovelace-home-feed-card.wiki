## Introduction
This is a custom Lovelace card for displaying a combination of persistent notifications, calendar events, and entities in the style of a feed.

![Example](https://user-images.githubusercontent.com/2099542/53899297-d0abb580-4031-11e9-8357-ac45c71e95f5.png)

## Installation

This can be installed two ways

### Using [HACS](https://github.com/custom-components/hacs) (a.k.a the Easy Way)

This is the easiest way of installing this and allows easy updates. Simply search for "Lovelace Home Feed Card" in the store and follow the instructions.

### Manually (a.k.a the Hard Way)

Download all files and place them in somewhere in the **www** folder under your Home Assistant config folder.

Reference the file under resources like this:

    resources:
      - url: /local/path/to/lovelace-home-feed-card.js?v=0.0.0
        type: js
