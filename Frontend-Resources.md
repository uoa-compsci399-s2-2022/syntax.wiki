# Interface
#### Editor
<img src="https://i.imgur.com/GbcE0gK.png" alt="Editor (dark mode)" width="50%" /><img src="https://i.imgur.com/8wLahnf.png" alt="Editor (light mode)" width="50%" />

#### Home Page
<img src="https://i.imgur.com/WjYekpE.png" alt="Home page (dark mode)" width="50%" /><img src="https://i.imgur.com/6Gxf73k.png" alt="Home page (light mode)" width="50%" />

#### Sign In Page (via Google)
<img src="https://i.imgur.com/DjeHkxX.png" alt="Sign in page (dark mode)" width="50%" /><img src="https://i.imgur.com/t1nY8nY.png" alt="Sign in page (light mode)" width="50%" />

# Frontend Resources
## React Component Library

[NextUI](https://nextui.org/) is our chosen component library. It provides a large variety of UI components, including Button, Modal, Input, Dropdown, Avatar, etc.

Light and dark mode are implemented using NextUI's `useTheme()` hook and `<NextThemesProvider>` from the [next-themes](https://github.com/pacocoursey/next-themes) package.

## Icon Set

* [Heroicons](https://heroicons.com/) - used for icons throughout the app (excluding the note toolbar)
* [Material Design icons](https://react-icons.github.io/react-icons/icons?name=md) - used for the note toolbar

Material Design icons are utilised to supplement the markdown icons (bold, italic, underline, etc.) that are missing from Heroicons.

## Code Block Themes
The code block node was designed with two themes to match dark and light mode respectively:

* [One Dark theme](https://github.com/codemirror/theme-one-dark) (dark mode)
* [Tomorrow theme](https://thememirror.net/tomorrow) (light mode)

<img src="https://i.imgur.com/o02XNU9.png" alt="Code block (dark mode)" width="50%" /><img src="https://i.imgur.com/Rwj1njF.png" alt="Code block (light mode)" width="50%" />