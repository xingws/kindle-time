# kindle-time

[中文](README.md)

Use the clock on your Kindle.

![image](https://user-images.githubusercontent.com/11046969/212535636-9501936f-584c-4ce9-9a9a-ea7d0ac4e1c4.png)



Can visit [https://xingws.github.io/kindle-time/](https://xingws.github.io/kindle-time/).

This repo is a fork of [lecepin/kindle-time](https://github.com/lecepin/kindle-time); the original demo is available at [https://lecepin.github.io/kindle-time/](https://lecepin.github.io/kindle-time/).

### URL parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `fs` | Clock font size in rem. The date line uses `fs / 2.5` and the lunar date line uses `fs / 4`. | `7` |
| `r` | Rotate the screen display, in degrees (e.g. `90` rotates it 90 degrees). | `0` |
| `l` | Language of the weekday: `zh` for `星期X`, `en` for `SUN`...`SAT`. | `zh` |
| `s` | Show seconds (`1` or `true`), rendered smaller after the minutes. | `0` |

Defaults live in the `DEFAULTS` object at the top of `index.js`, so changing the default display only requires editing that one place. Parameters can be set individually or together, and each one overrides its default.

Multiple parameters are joined with `&` in any order, e.g. `https://xingws.github.io/kindle-time/?fs=10&r=90&s=1`.

For example: `https://xingws.github.io/kindle-time/?fs=10&r=90`:

![image](https://user-images.githubusercontent.com/11046969/212535887-d9fa8ec4-6795-455f-ae18-5f104dadf47c.png)

Seconds are hidden by default because they force the e-ink screen to refresh every second, which looks flickery and drains the battery. Enable them only when needed, e.g. `https://xingws.github.io/kindle-time/?s=1`.


### Screen always on

Do not turn off the screen settings.

In the system search box, enter `~ds`.

### Deploy

The site is pure static HTML/JS, published directly from the `main` branch:

1. Open `Settings` → `Pages`.
2. Set `Source` to `Deploy from a branch`, branch `main`, folder `/ (root)`.

After that, every push to `main` republishes [https://xingws.github.io/kindle-time/](https://xingws.github.io/kindle-time/).
