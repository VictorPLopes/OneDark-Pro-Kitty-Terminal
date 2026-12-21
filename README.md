# ARCHIVED - OBSOLETE

**The source code for OneDark-Pro Kitty has been moved to [OneDark-Pro Terminal](https://github.com/VictorPLopes/OneDark-Pro-Terminal/)**, which also includes themes for many other terminal apps. These files were also added to the broader [iTerm Color Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes) repo.

Besides, this theme has been added to the [official Kitty themes](https://github.com/kovidgoyal/kitty-themes), so **there's no need to add it separately**.

**The documentation below is heavily outdated and the code here will not receive further updates**, so please **follow the aforementioned repositories** for updates to this theme. This repository will still be kept in the public archive, as it also contains my configuration file for Kitty (which won't be updated either, since I've long migrated to Ghostty).

# OneDark-Pro Theme for Kitty

I like to keep my software consistent and uniform, which is why I try to use the same theme on most of my apps. This is why I made a Kitty color scheme inspired by my favorite theme, [Binaryify's OneDark-Pro theme for Visual Studio Code](https://github.com/Binaryify/OneDark-Pro).

![Kitty Terminal](./screenshots/one-dark-pro.png)

## Screenshots

### Fish, Kitty Terminal, Kubuntu 24

![Linux](./screenshots/one-dark-pro-kubuntu.png)

## Pre-requisites

- If you are using the Starship Prompt, [my OneDark-Pro preset for Starship](https://github.com/VictorPLopes/OneDark-Pro-Starship) is highly recommended. If you aren't, you can still use the theme, but it won't be as consistent and I highly recommend you give Starship a try.

## How to install

The installation process is simple, just follow the steps below:

- Download the latest version of the theme to your `kitty-themes` folder with the following command:

```bash
wget "https://raw.githubusercontent.com/VictorPLopes/OneDark-Pro-Kitty-Terminal/main/themes/OneDark-Pro.conf" -P ~/.config/kitty/themes
```

- Create a symlink:

```bash
ln -s ~/.config/kitty/themes/OneDark-Pro.conf ~/.config/kitty/current-theme.conf
```

- Apply the theme to Kitty:

```bash
printf '\ninclude ./current-theme.conf' >> ~/.config/kitty/kitty.conf
```

## Add tabs, transparency and other QoL changes (like in the screenshots)

To add tabs to Kitty, simply add the following text to your kitty.conf file:

```conf
# Set up the tab bar
tab_bar_min_tabs            1
tab_bar_edge                top
tab_bar_style               powerline
tab_powerline_style         round
tab_title_template          {title}{' :{}:'.format(num_windows) if num_windows > 1 else ''}
```

For transparency and blur, you can copy the following code. As far as I know, only KDE Plasma supports blur:

```conf
# Set up the background
background_opacity 0.75
background_blur 16
```

You can also add a nice margin to the terminal by adding the following text to the file:

```conf
# Set up the window margin
window_margin_width 8
```

Alternatively, you can copy [my kitty.conf file](./kitty.conf) to `~/.config/kitty`, which already has everything mentioned above (and the theme enabled):

```bash
wget "https://raw.githubusercontent.com/VictorPLopes/OneDark-Pro-Kitty-Terminal/main/kitty.conf" -P ~/.config/kitty
```

## Support me

If you like this theme, and my work, you can always support me via **[Ko-fi](https://ko-fi.com/victorplopes)**.

<a href='https://ko-fi.com/S6S7DTZCA' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi2.png?v=3' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## [CHANGELOG](./CHANGELOG.md)
