# Dunes for Omarchy

A surreal desert theme for [Omarchy](https://omarchy.org/) with a dark and a light mode. Night has plum shadows, sand-colored text and an apricot accent. Day has bleached sand, dark plum text and a burnt orange accent.

The theme has eight places. Each place has a night wallpaper and a day wallpaper with the same composition. Each of the 16 wallpapers has a silent intro that settles into the desktop image.

![The eight places of Dunes, with night on the left side and day on the right side](screenshots/gallery.webp)

## Install

Dunes needs Omarchy 4.7 or later.

```sh
omarchy theme install https://github.com/bjarneo/omarchy-dunes-theme.git
```

To change between night and day, run `omarchy theme mode toggle`.

To apply this theme again, run `omarchy theme set dunes`.

To select the next wallpaper, run `omarchy theme bg next`.

To enable the intros, run `omarchy theme bg intro enable`. Hyprland animations must also be on.

## Preview

[![Dunes with Neovim, Pixeltop and Cliamp on the night wallpaper Breaker](preview.png)](preview.png)

## Wallpapers

| Place | Wallpapers | Intro by night | Intro by day |
| --- | --- | --- | --- |
| Eclipse | A black sun rests in circles of sand. [Night](backgrounds/dark/1-eclipse.webp), [Day](backgrounds/light/1-eclipse.webp) | The sun rises out of the ground, and a ring of light grows along its edge. [Play](backgrounds/dark/intros/1-eclipse.mp4) | The sun sinks out of the sky, and round waves run through the sand. [Play](backgrounds/light/intros/1-eclipse.mp4) |
| Well | A black pool holds a moon that is not in the sky. [Night](backgrounds/dark/2-well.webp), [Day](backgrounds/light/2-well.webp) | The moon moves across the pool and stops in the middle. [Play](backgrounds/dark/intros/2-well.mp4) | The sand opens like an eye and shows the pool. [Play](backgrounds/light/intros/2-well.mp4) |
| Hourglass | Sand falls from a second desert that hangs upside down. [Night](backgrounds/dark/3-hourglass.webp), [Day](backgrounds/light/3-hourglass.webp) | The first grains fall, and the stream lights both deserts. [Play](backgrounds/dark/intros/3-hourglass.mp4) | The second desert comes out of the mist, and the sand starts to fall. [Play](backgrounds/light/intros/3-hourglass.mp4) |
| Veil | A giant figure sits under a cloth that becomes the dunes. [Night](backgrounds/dark/4-veil.webp), [Day](backgrounds/light/4-veil.webp) | The sand lifts like a cloth, and a halo grows behind the head. [Play](backgrounds/dark/intros/4-veil.mp4) | The wind stops, and the cloth sinks around the figure. [Play](backgrounds/light/intros/4-veil.mp4) |
| Ascent | A ribbon of sand climbs from a dune to the moon. [Night](backgrounds/dark/5-ascent.webp), [Day](backgrounds/light/5-ascent.webp) | The ribbon leaves the crest and lights the edge of the moon. [Play](backgrounds/dark/intros/5-ascent.mp4) | A loose cloud of sand becomes one ribbon and climbs. [Play](backgrounds/light/intros/5-ascent.mp4) |
| Breaker | A wave of sand curls around a small moon. [Night](backgrounds/dark/6-breaker.webp), [Day](backgrounds/light/6-breaker.webp) | A low dune grows into the wave. [Play](backgrounds/dark/intros/6-breaker.mp4) | The wave rolls in and curls around the moon. [Play](backgrounds/light/intros/6-breaker.mp4) |
| Spiral | A dune turns into a spiral with a glow in its center. [Night](backgrounds/dark/7-spiral.webp), [Day](backgrounds/light/7-spiral.webp) | The hill sinks and turns, and light wakes in the center. [Play](backgrounds/dark/intros/7-spiral.mp4) | The sand runs out of the spiral, and the center opens. [Play](backgrounds/light/intros/7-spiral.mp4) |
| Manta | A giant ray glides above the dunes. [Night](backgrounds/dark/8-manta.webp), [Day](backgrounds/light/8-manta.webp) | The ray rises out of the sand. [Play](backgrounds/dark/intros/8-manta.mp4) | The ray beats its wings and climbs. [Play](backgrounds/light/intros/8-manta.mp4) |

Each WebP image measures 6144 × 3456 pixels. Each H.264 intro runs for 5.25 seconds at 3840 × 2160 and 24 frames per second.

## Desktop

[`theme.toml`](theme.toml) holds both modes. It sets these parts of the desktop:

- The palette has sand, clay, dry grass and stone in place of bright colors.
- Windows have round corners, one thin border and a long, soft shadow.
- The animations start fast and end slowly.
- The lock screen shows the wallpaper without blur, with a large, thin clock on the left side.

## Fonts

`DunesThin.ttf` and `DunesText.ttf` are two weights of Jost with a new name. The SIL Open Font License in [`fonts/OFL.txt`](fonts/OFL.txt) covers them.
