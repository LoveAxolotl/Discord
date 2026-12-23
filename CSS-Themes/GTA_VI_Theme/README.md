# GTA VI Theme

Allowes you to use Discord's limited edition GTA theme.

![Discord's Home/DMs Icon](https://i.imgur.com/eAzRve5.png)

## Themes
* [Theme-Dark](./Theme-Dark/Theme-Dark.css.css): theme-dark
* [Theme-Darker](./Theme-Dark/Theme-Darker.css): theme-darker
* [Theme-Midnight](./Theme-Dark/Theme-Midnight.css): theme-midnight
* [Theme-Light](./Theme-Light.css): theme-light
* [Theme-High-Contrast](./Theme-High-Contrast.css): high-contrast-mode

## Todo:
* Import the [GTA VI Theme](./GTA_VI.theme.css)
* Import the variables based on what theme you use!
* The imports should look like this:
  ```css
  /* The main theme */
  @import url("https://github.com/LoveAxolotl/Discord/raw/refs/heads/main/CSS-Themes/GTA_VI_Theme/GTA_VI.theme.css");
  /* The variables based on what theme you use (Theme-Dark/Theme-Dark in this example) */
  @import url("https://github.com/LoveAxolotl/Discord/raw/refs/heads/main/CSS-Themes/GTA_VI_Theme/Theme-Dark/Theme-Dark.css");
  /* If you use High-Contrast */
  @import url("https://github.com/LoveAxolotl/Discord/raw/refs/heads/main/CSS-Themes/GTA_VI_Theme/Theme-High-Contrast.css");
  ```
  Replace "Theme-Dark" in the @import url with your actual theme (See [Themes](./README.md#themes)).

* Make sure the @import rules are at the top of your theme.

## Why?
* The theme won't work without the required css variables.

* Now you only have to import the css variables you need based on what theme you use.

* Otherwise you will have ~2k lines of css variables you won't use because you can't use all themes at once.