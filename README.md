<h2 align="center">⚫ Mono Gargantua SDDM ⚪</h2>

<p align=center>
A monochromatic B&W theme for the <a href="https://github.com/sddm/sddm">SDDM Login Manager</a> featuring Gargantua
</p>

<h2 align=center>Preview</h2>
<center>
<img src="./Previews/1.png" alt="preview-1">
</center>

## Install
### From sources
> _Assumes that you've installed and configured SDDM correctly_ (if not [read more](https://wiki.archlinux.org/title/SDDM))

>  Please make sure you have the following dependencies installed:
>  `qt6-declarative`, `qt6-svg` (Qt6 is now required)

1. Open terminal, and clone the repository with:

   ```sh
   git clone <your-repo-url> ~/mono-gargantua-sddm
   ```

2. Them move it as follows:

   ```sh
   sudo mv ~/mono-gargantua-sddm /usr/share/sddm/themes/
   ```



## Configure

Edit the `/etc/sddm.conf` (with any text editor with **raised** privileges), so that it looks like this:

```sh
sudo nano /etc/sddm.conf  # use any text editor with raised privileges
---
[Theme]
Current=mono-gargantua-sddm
   ```

### Language and time format

- You can also change the time format.
- To change the default wallpaper put desired image in the `mono-gargantua-sddm/Backgrounds/` folder and add the name of the image followed by its extension (`.jpg` or `.png`) in `theme.conf` file.
- You can also customize it further if you wish in the `theme.conf`
(blur, form position, etc).
## Credits

This theme is a modified version of [Tokyo Night SDDM](https://github.com/siddrs/tokyo-night-sddm) by [siddrs](https://github.com/siddrs), which is based on [Sugar Dark for SDDM](https://github.com/MarianArlt/sddm-sugar-dark) by [Marian Arlt](https://github.com/MarianArlt).

- **Original SDDM Sugar Candy**: [Marian Arlt](https://github.com/MarianArlt)
- **Tokyo Night SDDM**: [siddrs](https://github.com/siddrs)
- **Modifications and customization**: [Lixomensch](https://github.com/Lixomensch)

Copyright notice: The wallpaper included in this project is from Interstellar and is used as a visual asset. If you are the copyright holder and would like it removed, please contact me and I will remove it.

## License

[GNU General Public License v3.0](COPYING)
