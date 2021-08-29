# What are hidden variables?

While simply changing accent colors might be satisfactory for some users, many will wish to customize Slate more. Luckily, Slate offers a wide variety of variables to change around to your liking. These variables are not listed by default in the theme file.

### Variable File Locations

- [Slate/src/_root.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_root.scss)
- [Slate/src/_dark.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_dark.scss)
- [Slate/src/_light.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_light.scss)

### Why aren't these listed in the theme file?
Two reasons:
* These are subject to change frequently, as these are heavily used in development. If we were to deploy these "Hidden" variables through the theme file, we wouldn't have a way to automatically update variables. This makes it more complicated for users, when they have to redownload a theme file, and much harder for contributors.
* Many of these can be used to accidentally render the user experience unusable if not used properly.

---

# Root Variables
These variables are listed under `:root` in the Slate source code.

### What are root variables?
Root variables are values that are not affected by theme mode changes. In other words, if you turn on light or dark mode these values will not change. For example, the toolbar will stay dark across modes because it's variables are stored here in `:root`.

Source Location: [Slate/src/_root.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_root.scss)

### **Metadata**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--slate-version` | Slate version identifier. | Plain Text | `'Slate [version]'` |
| `--slate-palette` | Specifies the active palette in the Appearance tab. | Plain Text | `'Primer'` |

### **Roundness**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--border-radius` | Global roundness used on most components. | CSS Roundness Units | `3px` |
| `--button-border-radius` | Roundness used on [inputs](https://github.com/DiscordStyles/Slate/blob/master/src/inputs) and smaller components. | CSS Roundness Units | `2px` |
| `--avatar-radius` | Roundness for avatars | CSS Roundness Units | `calc(var(--border-radius) / 2)` |
| `--server-radius` | Roundness for server icons | CSS Roundness Units | `var(--border-radius)` |

### **Primary Coloring**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--accent-solid` | Shorthand for the accent color with an alpha of `1`. | RGBA Color Codes | `rgba(var(--accent), 1)` |
| `--bd-blue` | Replaces BandagedBD's default bd-blue color scheme in settings. | Color Codes | `var(--accent-solid)` |
| `--bd-blue-hover` | Replaces BandagedBD's `hover` state of bd-blue. | Color Codes | `var(--accent-solid)` |

### **ASW Fallbacks**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--noasw-padding` | Fallback of `--server-container-padding` value in case Gibbu's AdjustableServerWidth fails to load. | CSS Sizing Units | `calc(var(--container, 0) - 4px);` |
| `--noasw-base` | Base width of the guilds list to fallback in case ASW fails to load. | CSS Sizing Units | `var(--container, 72px)` |
| `--noasw-channel-header` | Specifies the offset on the channel header to fallback in case ASW fails to load. | CSS Sizing Units | `0` |

### **Spacing**
_Reducing these values too much may render the UI unusable._
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--spacing` | Global spacing value used across the app. | CSS Sizing Units | `10px` |
| `--spacing-third` | Shorthand for a third of `--spacing`. | CSS Sizing Units | `calc(var(--spacing) / 3)` |
| `--spacing-half` | Shorthand for half of `--spacing`. | CSS Sizing Units | `calc(var(--spacing) / 2)` |
| `--spacing-double` | Shorthand for 2x the value of `--spacing`. | CSS Sizing Units | `calc(var(--spacing) * 2)` |
| `--spacing-triple` | Shorthand for 3x the value of `--spacing`. | CSS Sizing Units | `calc(var(--spacing) * 3)` |

### **Fonts**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--font-family-sans-serif` | Global Sans-serif font used throughout the app. | CSS Font Families | `-apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue', Arial, sans-serif` |
| `--font-family-monospace` | Monospaced font used in codeblocks and editors. | CSS Font Families | `Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace` |

### **Text Scaling**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--font-size` | Normal font scale used in the app. | CSS Font Sizes | `12px` |
| `--font-size-sm` | Small font scale used in the app. | CSS Font Sizes | `11px` |
| `--font-size-xsm` | Subtext font scale used in the app. | CSS Font Sizes | `9px` |
| `--font-size-md` | Medium font scale used in the app. | CSS Font Sizes | `14px` |
| `--font-size-lg` | Large font scale used in the app. | CSS Font Sizes | `28px` |
| `--font-size-xl` | Extra Large font scale used in the app. | CSS Font Sizes | `32px` |
| `--font-size-xxl` | Header font scale used in the app. | CSS Font Sizes | `42px` |
| `--line-height` | Normal line height scale. | CSS Line Height Units | `1.5` |
| `--line-height-sm` | Small line height scale. | CSS Line Height Units | `1` |

### Chat sizing
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--chat-font-size` | Used for: Message text and username. | CSS Sizing Units | `var(--font-size)` |
| `--chat-font-size-sm` | Used for: Codeblocks | CSS Sizing Units | `var(--font-size-sm)` |
| `--chat-font-size-xsm` | Used for: Timestamps | CSS Sizing Units | `var(--font-size-xsm)` |
| `--chat-avatar-size` | Used for: Avatar | CSS Sizing Units | `var(--avatar-size)` |

### **Font Weights**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--font-weight-light` | Light (Header) font weight used on text. | CSS Font Weights | `300` |
| `--font-weight-normal` | Normal font weight used on text. | CSS Font Weights | `400` |
| `--font-weight-semibold` | Semibold font weight used on text. | CSS Font Weights | `600` |
| `--font-weight-bold` | Bold font weight used on text. | CSS Font Weights | `700` |

### **Titlebar**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--titlebar-height` | Height of the win32/macOS titlebars. | CSS Sizing Units | `28px` |
| `--win32-close-background-hover` | Background of the win32 close button on hover. | Color Codes | `#e81123` |
| `--win32-close-background-active` | Background of the win32 close button on click. | Color Codes | `#bf0f1d` |

### **Toolbar (Fixed Dark Mode Vars)**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--toolbar-height` | Height of the toolbar. | CSS Sizing Units | `50px` |
| `--toolbar-text-normal` | Normal text color used in the toolbar. | Color Codes | `#d1d5da` |
| `--toolbar-text-muted` | Secondary text color used in the toolbar. | Color Codes | `#959da5` |
| `--toolbar-text-focus` | Active text color used in the toolbar. | Color Codes | `#ffffff` |
| `--toolbar-search-background` | Background of search bars in the toolbar. | Color Codes | `#161a1d` |
| `--toolbar-search-border` | Border color of search bars in the toolbar. | Color Codes | `var(--toolbar-border)` |
| `--toolbar-background` | Main neutral state background used in the toolbar. | Color Codes | `#1d2125` |
| `--toolbar-background-hover` | Main hover state background used in the toolbar. | Color Codes | `#2f363d` |
| `--toolbar-background-active` | Main active state background used in the toolbar. | Color Codes | `#444d56` |
| `--toolbar-background-alt` | Alternate (Lighter) background used mainly in the titlebar. | Color Codes | `#24292e` |
| `--toolbar-border` | Border color used in the toolbar. | Color Codes | `#141414` |

### **Inputs**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--input-height` | Determines the height inputs such as buttons, textareas, etc... | CSS Sizing Units | `25px` |

### **List Items**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--item-height` | Determines the height of an item in list-format (excludes sidebar entries below). | CSS Sizing Units | `34px` |

### **Sidebars**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--sidebar-width` | Width of sidebars (channels/members list). | CSS Sizing Units | `260px` |
| `--member-height` | Height of member entries. _Changing this variable can affect lazyloading_ | CSS Sizing Units | `42px` |
| `--channel-height` | Height of channel entries. _Changing this variable can affect lazyloading_ | CSS Sizing Units | `32px` |

### **Avatars**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--avatar-size-xsm` | Extra small width/height of profile pictures. | CSS Sizing Units | `18px` |
| `--avatar-size-sm` | Small width/height of profile pictures. | CSS Sizing Units | `24px` |
| `--avatar-size` | Width/height of profile pictures. | CSS Sizing Units | `28px` |
| `--avatar-size-lg` | Large width/height of profile pictures. | CSS Sizing Units | `45px` |
| `--avatar-size-xl` | Extra large width/height of profile pictures. | CSS Sizing Units | `64px` |

### **Modals**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--backdrop` | Color used on open modal backdrops. | RGBA Color Codes | `rgba(0, 0, 0, 0.4)` |

### **Elevation**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--elevation-1` | Low elevation for popouts and tooltips. | CSS Box-Shadow | `0 8px 24px rgba(0,0,0,0.15)` |
| `--elevation-2` | High elevation for modals. | CSS Box-Shadow | `0 2px 7px rgba(12, 7, 7, 0.7)` |

### **Status Colors**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--status-green` | Color used to indicate successful actions. | RGB Color Codes | `40, 167, 69` |
| `--status-yellow` | Color used to indicate warnings. | RGB Color Codes | `219, 171, 9` |
| `--status-red` | Color used to indicate dangerous or failed actions. | RGB Color Codes | `215, 58, 73` |
| `--status-purple` | Color used to indicate streaming or neutral actions. | RGB Color Codes | `89, 54, 149` |
| `--status-grey` | Color used to indicate indeterminate actions. | RGB Color Codes | `117, 128, 142` |
| `--discord-pink` | Discord's pink color used in premium branding and server boosts. | RGB Color Codes | `255, 115, 250` |

### **Settings modal variables**
| Variable | Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--settings-min-height` | The minimum height for the settings modals. | CSS Sizing Units | `450px` |
| `--settings-max-height` | The maximum height for the settings modals. | CSS Sizing Units | `650px` |
| `--settings-min-width` | The minimum width for the settings modals. | CSS Sizing Units | `960px` |
| `--settings-max-width` | The maximum width for the settings modals. | CSS Sizing Units | `960px` |

### **Other variables**
| Variable | Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--cursor` | Cursor used when hovering over clickable items. | CSS Cursor property | `default` |

---

# Dark mode
These variables are listed under:
`.theme-dark,
html.theme-dark #app-mount .theme-light .root-1gCeng,
html.theme-dark .force-theme.theme-light` 
in the Slate source code. The extra class names are due to discord not using dark mode globally and forcing light mode on some components.

### What are dark mode variables?
Dark mode variables are the variables that the theme applies only when dark mode is enabled. Here, you will find the main theme-specific coloring on the main app that allows Slate to adapt to both color modes seamlessly.

Source Location: [Slate/src/_dark.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_dark.scss)

### **Text and Borders**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--base-border` | Primary border color used throughout the app. | Color Codes | `#141414` |
| `--text-normal` | Primary text/icon color used throughout the app. | Color Codes | `#d1d5da` |
| `--text-muted` | Secondary text/icon color used throughout the app. | Color Codes | `#959da5` |
| `--text-focus` | Focused text/icon color used throughout the app (use `--white` to contrast primary backgrounds). | Color Codes | `#ffffff` |
| `--text-link` | Shorthand for `--link-colour`. Not placed in _root, since discord has higher a specificity variable of the same name. | Color Codes | `rgb(var(--link-colour));` |

### **Backgrounds**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--background` | Base level 1 general use background color. Used on popouts, modals, channels, etc... | Color Codes | `#24292e` |
| `--background-light` | Base Level 2 general use background color used to contrast against `--background`. Ligher than lv1. | Color Codes | `#2f363d` |
| `--background-dark` | Base level 0 general use background color used to contrast against `--background`. Darker than lv1. | Color Codes | `#1d2125` |
| `--background-alt` | Alternate background used in specific scenarios (such as chat). Lighter than `--background`, but darker than `--background-light`. | Color Codes | `#2a3036` |

### **Guilds**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--guilds-background` | Used mainly for user customization. Applies only to the server container. Equivalent to `--background` with the default palette applied. | Color Codes | `var(--background)` |

### **White**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--white` | Pure white general-use color variable used to contrast against primary (accent or colored) backgrounds. | Color Codes | `#ffffff` |

### **Scrollbars**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--scrollbar-background` | Coloring of scrollbars in their default state. | Color Codes | `rgba(255,255,255,0.1)` |
| `--scrollbar-background-hover` | Coloring of scrollbars in their hovered state. | Color Codes | `rgba(255,255,255,0.2)` |
| `--scrollbar-background-active` | Coloring of scrollbars in their active (clicked) state. | Color Codes | `rgba(255,255,255,0.3)` |

### **Interaction**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--background-modifier-hover` | Generally used to indicate a hovered state on items. | Color Codes | `var(--background-light)` |
| `--background-modifier-active` | Generally used to indicate an active (clicked) state on items. | Color Codes | `#444d56` |
| `--background-modifier-selected` | Generally used to indicate a selected state on items. | Color Codes | `var(--accent-solid)` |

### **Syntax Highlighting**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--syntax-blue` | Blue color used in codeblock highlighting. | Color Codes | `#79b8ff` |
| `--syntax-purple` | Purple color used in codeblock highlighting. | Color Codes | `#b392f0` |
| `--syntax-grey` | Grey color used in codeblock highlighting. | Color Codes | `#959da5` |
| `--syntax-grey-alt` | Alternate grey color used in codeblock highlighting. | Color Codes | `#d1d5da` |
| `--syntax-orange` | Orange color used in codeblock highlighting. | Color Codes | `#ffab70` |
| `--syntax-green` | Green color used in codeblock highlighting. | Color Codes | `#56b6c2` |

---

# Light Mode
These variables are listed under:
`.theme-light,
html.theme-light #app-mount .theme-light .root-1gCeng,
html.theme-light .force-theme.theme-light` 
in the Slate source code. The extra class names are due to discord not using dark mode globally and forcing light mode on some components.

### What are light mode variables?
Light mode variables are the variables that the theme applies only when light mode is enabled. Here, you will find the main theme-specific coloring on the main app that allows Slate to adapt to both color modes seamlessly.

Source Location: [Slate/src/_light.scss](https://github.com/DiscordStyles/Slate/blob/master/src/_light.scss)

### **Text and Borders**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--base-border` | Primary border color used throughout the app. | Color Codes | `#e1e4e8` || `--base-border` | Primary border color used throughout the app. | Color Codes | `#e1e4e8` |
| `--secondary-border` | Secondary border color **exclusive to light mode** used mainly on secondary buttons. | Color Codes | `#d1d5da` |
| `--text-normal` | Primary text/icon color used throughout the app. | Color Codes | `#24292e` |
| `--text-muted` | Secondary text/icon color used throughout the app. | Color Codes | `#6a737d` |
| `--text-focus` | Focused text/icon color used throughout the app (use `--white` to contrast primary backgrounds). | Color Codes | `#000000` |
| `--text-link` | Shorthand for `--link-colour`. Not placed in _root, since discord has higher a specificity variable of the same name. | Color Codes | `rgb(var(--link-colour));` |

### **Backgrounds**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--background` | Base level 1 general use background color. Used on popouts, modals, channels, etc... | Color Codes | `#f6f8fa` |
| `--background-light` | Base Level 2 general use background color used to contrast against `--background`. Ligher than lv1. | Color Codes | `#ffffff` |
| `--background-dark` | Base level 0 general use background color used to contrast against `--background`. Darker than lv1. | Color Codes | `#ffffff` |
| `--background-alt` | Alternate background used in specific scenarios (such as chat). Lighter than `--background`, but darker than `--background-light`. | Color Codes | `#ebeef1` |

### **Guilds**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--guilds-background` | Used mainly for user customization. Applies only to the server container. Equivalent to `--background` with the default palette applied. | Color Codes | `var(--background)` |

### **White**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--white` | Pure white general-use color variable used to contrast against primary (accent or colored) backgrounds. | Color Codes | `#ffffff` |

### **Scrollbars**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--scrollbar-background` | Coloring of scrollbars in their default state. | Color Codes | `rgba(0,0,0,0.3)` |
| `--scrollbar-background-hover` | Coloring of scrollbars in their hovered state. | Color Codes | `rgba(0,0,0,0.4)` |
| `--scrollbar-background-active` | Coloring of scrollbars in their active (clicked) state. | Color Codes | `rgba(0,0,0,0.5)` |

### **Interaction**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--background-modifier-hover` | Generally used to indicate a hovered state on items. | Color Codes | `#f2f2f2` |
| `--background-modifier-active` | Generally used to indicate an active (clicked) state on items. | Color Codes | `#e5e5e5` |
| `--background-modifier-selected` | Generally used to indicate a selected state on items. | Color Codes | `var(--accent-solid)` |

### **Syntax Highlighting**
| Variable| Description | Valid Values | Default Value |
| ----- | --- | ---- | --- |
| `--syntax-blue` | Blue color used in codeblock highlighting. | Color Codes | `#79b8ff` |
| `--syntax-purple` | Purple color used in codeblock highlighting. | Color Codes | `#b392f0` |
| `--syntax-grey` | Grey color used in codeblock highlighting. | Color Codes | `#6a737d` |
| `--syntax-grey-alt` | Alternate grey color used in codeblock highlighting. | Color Codes | `#24292e` |
| `--syntax-orange` | Orange color used in codeblock highlighting. | Color Codes | `#ffab70` |
| `--syntax-green` | Green color used in codeblock highlighting. | Color Codes | `#56b6c2` |

---