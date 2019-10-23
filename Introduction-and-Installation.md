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
