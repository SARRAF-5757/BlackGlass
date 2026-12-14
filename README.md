## Just Pleasant Round Glassiness

![main](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/BlackGlass.png)

## Transparent PDF Viewer

![pdf image](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/BG_PDF.png)

## Transparent Findbar

![findbar image](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/BG_Findbar.png)

## Clean Searchbar

![searchbar image](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/BG_SearchBar.png)

## Transparent settings

![Transparent Settings Image](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/Transparent_Settings.png)

# Why?

There are a lot of zen browser skins out there but none of them give me all the things I want exactly. And some skins just break fundamental functionalities of the browser due to them not being maintained anymore. So I tried (almost) all of them and gathered bits and pieces from each that I liked along with some of my own redesigns to create BlackGlass.

# What is BlackGlass?

As the name suggests, this theme is designed and maintained to only work with a certain layout and look a certain way. Transparent with dark overlays (sorry light mode fans) with the unified sidebar mode on the right. No other configuration is guaranteed to look good. My goal is to keep the tweaks as minimal as possible (most of them are transparency related) so that it is easy for me to maintain with the changes Zen devs decide to push out.
Every tweak can be turned on or off from the mod settings in Sine (see [Settings](#settings)).

# Dependencies

This is not a complete skin. I personally use (well-maintained) zen mods and feel that it's unnecessary to bake them into my skin when it already exists as a standalone. So if you want the complete look, you'll have to install and configure the following mods-

- [Transparent Zen](https://zen-browser.app/mods/642854b5-88b4-4c40-b256-e035532109df/?q=transparent)
- [Zen Internet (for transparent websites)](https://addons.mozilla.org/en-US/firefox/addon/zen-internet/)
- [Better CtrlTab Panel](https://zen-browser.app/mods/72f8f48d-86b9-4487-acea-eb4977b18f21/?q=better+c)
- [Bookmark Toolbar Tweaks](https://zen-browser.app/mods/ea1a5ace-f698-4b45-ab88-6e8bd3a563f0/?q=Bookmark)
- [Quietify (nice media playing indicator)](https://zen-browser.app/mods/fd24f832-a2e6-4ce9-8b19-7aa888eb7f8e/?q=quietif)
- [Superpins](https://zen-browser.app/mods/ad97bb70-0066-4e42-9b5f-173a5e42c6fc/?q=Super)
- [hide-scrollbars](https://addons.mozilla.org/en-US/firefox/addon/hide-scrollbars/)

# To Replicate

1. Install [Sine](https://github.com/CosmoCreeper/Sine)
2. Go to the Sine mods tab in your browser's settings
3. Search for **BlackGlass** in the marketplace and install it (or, in the box under "or, add your own locally from a GitHub repo.", type in `SARRAF-5757/BlackGlass` and hit install)
4. Click the settings button on the BlackGlass mod card to turn features on or off
5. Get mods mentioned in the [Dependencies](#dependencies) section, especially Transparent Zen, and apply the following settings in the mod settings page (the empty tab image I used is [this](https://github.com/SARRAF-5757/BlackGlass/blob/main/BlackGlass/images/zen_logo.png?raw=true))
   ![Transparent Zen Settings](https://raw.githubusercontent.com/SARRAF-5757/BlackGlass/main/.github/readme-images/Transparent_Zen%20Settings.png)
6. Enjoy!

# Settings

Every feature has its own toggle in the Sine settings dialog. Features marked *off* are opt-in.

| Section | Setting | Default |
| --- | --- | --- |
| Tabs | Dark glass backgrounds on hovered and selected tabs | on |
| Tabs | Dark glass backgrounds on Essentials | on |
| Tabs | Dim icons of unloaded tabs | on |
| Tabs | Glass hover effect on the New Tab button | on |
| Folders | Card background behind open folders | on |
| Folders | Glass background on folder and tab group labels | on |
| Folders | Vertical tree line next to tab groups | on |
| Folders | Indent nested subfolders | on |
| URL Bar | Center the URL bar text | on |
| URL Bar | Hide top sites until you start typing | on |
| URL Bar | Hide the Firefox Multi-Account Containers icon | off |
| URL Bar | Dark glass URL bar background | on |
| Sidebar | Hide the back and forward buttons | on |
| Sidebar | Auto-hide the buttons above the URL bar | off |
| Find Bar | Floating glass find bar in the bottom right corner | on |
| Find Bar | Hide the "Highlight All" checkbox | off |
| Find Bar | Hide the "Match Case" checkbox | off |
| Find Bar | Hide the "Whole Words" checkbox | off |
| Find Bar | Hide the "Match Diacritics" checkbox | on |
| Glance | Move the Glance buttons to the right | off |
| Glance | Fade the Glance buttons until you hover them | off |
| Extensions | Custom icons for Dark Reader, Zen Internet, Transparent Zen and Bitwarden | on |
| Extensions | Glass backgrounds in the extensions menu (only enable when pinned above Essentials) | off |
| Pages | Transparent settings pages | on |
| Pages | Transparent PDF viewer | on |

# To-Do

- [x] <del>Transparent sidebar in compact mode</del> (the Transparent Zen mod mentioned earlier recently added this)
- [ ] No-border mod in compact mode
- [x] Glance buttons on the right
- [x] Auto hiding top section (above the URL bar)
- [x] Refine transparent settings page(s)
- [ ] Redesign the Ctrl-Tab panel (the mod's design is kinda ugly)
- [x] Add Sine config support
- [x] Hide back-forward buttons to remove mod dependency
- [x] Bake no top sites into BlackGlass
- [ ] Publish on Sine

### Credits

I would've loved to give credits in the actual code to indicate which part is taken from which skin but it's so thoroughly mixed up that I honestly can't track it down anymore. But the tab styling was inspired by [Nebula](https://github.com/JustAdumbPrsn/Zen-Nebula), pdf viewer from [Natsumi](https://github.com/greeeen-dev/natsumi-browser), transparent sidebar in compact mode (not implemented yet) from [Arc 2.0](https://github.com/YashjitPal/Arc-2.0), and some more bits and pieces from [ZenZero](https://github.com/sameerasw/ZenZero), [Neo Zen](https://github.com/JustVibingWhileCoding/Neo-Zen?tab=readme-ov-file).
