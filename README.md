# Zmanim Card for Home Assistant (`v2.1.1`)

An endless-scroll **Halachic Zmanim & Hebrew Calendar** Lovelace card for Home Assistant.

![Zmanim Card Preview](https://raw.githubusercontent.com/binyaminyblatt/ha-zmanim-card/main/docs/preview.png)

> **Important:** **We require you to install [`zmanim-forecast`](https://github.com/binyaminyblatt/ha-zmanim-forecast) to make it work.** Home Assistant's built-in Jewish Calendar integration only provides today's times; `zmanim-forecast` adds the future-day lookup service powered by Home Assistant's `hdate` engine.

## Features
- **Pinned Upcoming Zman (`highlight_position`)**: Locks the next upcoming zman at your chosen row from the top (`1–10`). As times pass, rows shift upward automatically so the highlighted row stays in place.
- **Endless Proactive Scrolling + Day Banners**: Scroll into tomorrow, Shabbat, and future weeks with Hebrew date, Gregorian date, and Parasha/Holiday badges on the date row. (Automatically refreshes day banners across midnight, including on Shabbat.)
- **Optional ChaiTables Sunrise & Sunset (`sunrise_sunset_source`)**: Optionally override `netz_hachama` and `shkia` using your **[ChaiTables (`ha-chaitables`)](https://github.com/binyaminyblatt/ha-chaitables)** integration (`chaitables_visible`, `chaitables_mishor`, or `chaitables_astronomical`), falling back gracefully to `zmanim_forecast` if unavailable.
- **Seconds Display (`show_seconds`)**: Toggle `HH:MM:SS` / `h:mm:ss AM/PM` formatting for sunrise (`netz_hachama`) and sunset (`shkia`) in the visual editor or YAML.
- **Shabbat & Yom Tov Lock (`shabbat_lock`)**: Automatically locks scrolling and hides interactive jump controls from candle lighting until Havdalah.
- **Live Countdown (`show_countdown`)**: Displays `בעוד X דק׳` / `in Xm` on the highlighted row.
- **Inactivity Auto-Reset (`auto_reset_seconds`)**: Snaps smoothly back to the pinned position after inactivity.
- **Visual Config Editor**: Toggle which zmanim to include, `sunrise_sunset_source`, `show_seconds`, language (`he`, `en`, `both`), `12h`/`24h`, appearance (`glass`, `card` with Light/Dark theme support, `transparent`), and `highlight_color`.

## Installation

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=binyaminyblatt&repository=ha-zmanim-card&category=plugin)

1. First, install **[Zmanim Forecast (`ha-zmanim-forecast`)](https://github.com/binyaminyblatt/ha-zmanim-forecast)** and add it under **Settings → Devices & Services → Add Integration**.
2. *(Optional)* Install **[ChaiTables (`ha-chaitables`)](https://github.com/binyaminyblatt/ha-chaitables)** if you want visible, mishor, or astronomical sunrise/sunset times from ChaiTables.
3. **One-click HACS install:** Click the badge above to add `binyaminyblatt/ha-zmanim-card` to HACS and install **Zmanim Card** (or add `https://github.com/binyaminyblatt/ha-zmanim-card` as a custom repository → **Dashboard**, or copy `zmanim-card.js` to `config/www/zmanim-card.js` and register `/local/zmanim-card.js` as a JavaScript Module resource).
4. Add **Custom: Zmanim Card** (`custom:zmanim-card`) to any dashboard.
