local-filesystem-links
======================

[![Zovo](https://img.shields.io/badge/zovo.one-Extension%20Suite-7c3aed?style=flat-square&logo=googlechrome&logoColor=white)](https://zovo.one)
[![Chrome Web Store](https://img.shields.io/badge/Chrome-Web%20Store-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://chrome.google.com/webstore)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

> Firefox extension that adds clickable file:// links to your browser, enabling direct access to local files and directories from web pages.

Part of the [Zovo](https://zovo.one) developer tools family.

## Overview
--------
This is the alien-local-filesystem-links extension for Mozilla Firefox.

It contains:

* extension source code (src/)
* native app source code (native-host/)
* tests (test/)
* documentation (doc/)


Features
--------
- Adds a click event to every link that is including `file://` or `smb://` in `href` tag. (smb not working yet)
- Shows a link icon close to the link. Icon can be disabled in preferences.
- Dynamic loaded content supported because link events are delegated with `$(document).on(...)`
- Supports links with double and tripple slashes (e.g. file:// or file:///)
- (Not available: Right click context menu that opens a text selection that contains a file link + option to reveal the directory of a directly linked file.)
- Whitelist option to enable local links only at a specific url e.g. `*.trello.com`
- Statusbar icon for displaying if links are active for current tab & for easier access to addon settings
- Option to change the default text link behaviour (open or reveal)
- Localization (current languages German, English, Russian)


Screenshots
--------
![Addon at local test server](/doc/screenshots/addon_in_action.png)
![Context menu](/doc/screenshots/addon_context_menu.png)


License
-------
* GPLv3 or later
* www.mozilla.org/MPL/ v2 or later

## Install

### From Chrome Web Store
Coming soon to Chrome Web Store.

### From Source
See [README.dev.md](README.dev.md) for development setup.

```bash
# Clone the repository
git clone https://github.com/theluckystrike/webextension_local_filesystem_links.git
cd webextension_local_filesystem_links

# Install dependencies
npm install

# Build the extension
npm run build
```

Load in Firefox: open `about:debugging`, click **This Firefox**, and select the `dist/` folder.

## Usage

- Click any `file://` link on a webpage to open it directly
- Use the statusbar icon to toggle links active/inactive
- Configure whitelist to enable local links only on specific domains
- Right-click to reveal file in directory

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## See Also

- [awesome-chrome-extensions-dev](https://github.com/theluckystrike/awesome-chrome-extensions-dev) - Awesome list of tools for Chrome extension development
- [chrome-extension-starter-mv3](https://github.com/theluckystrike/chrome-extension-starter-mv3) - Production-ready Chrome Extension starter template
- [Zovo](https://zovo.one) - Your complete extension suite

---

Built by [Zovo](https://zovo.one)


Start developing
----------------
See README.dev.md


Donations
---------
If you like the extension and you want to support the development - please consider to donate. Any donations are greatly appreciated.

* AWolf81 - current main developer:
    * [Paypal.me to AWolf81](https://www.paypal.me/awlf81) (coding contributions)
    * What are we doing with the donations?
        * Buy a code signing certificate (needed for Windows) cost around 100 USD
        * Incentive / motivation - this helps to stay motivated.

* Feinstaub - original author and addon management:
    * No direct donations possible yet (waiting for something private and decentrally organized like [GNU Taler](https://taler.net/en))
        * [Some people do not use Paypal](https://github.com/feinstaub/webextension_local_filesystem_links/issues/98#issuecomment-357984115), maybe because of https://de.wikipedia.org/wiki/PayPal#Kritik
    * Any donation that supports a Free Software community helps to maintain a technical and social environment where the development of software like this addon are possible.  If you have no idea which community you would like to support, I recommend these organisations:
        * **KDE**: https://www.kde.org/community/donations/others.php
            * Vision: ["A world in which everyone has control over their digital life and enjoys freedom and privacy."](https://dot.kde.org/2016/04/05/kde-presents-its-vision-future)
            * [supports Bitpay](https://bitpay.com/990273/donate)
        * **Free Software Foundation**: https://www.fsf.org/about/ways-to-donate
        * **Software Freedom Conservancy**: https://sfconservancy.org/donate
            * ["helps promote, improve, develop, and defend Free, Libre, and Open Source Software (FLOSS) projects"](https://sfconservancy.org/about/)
        * **Mozilla**: https://donate.mozilla.org/de/
    * For Germany, there are related organisations which help Free Software indirectly by supporting the underlying values:
        * **DigitalCourage**: https://digitalcourage.de/ueber-uns
            * "Digitalcourage arbeitet für eine lebenswerte Welt im digitalen Zeitalter."
            * "setzt sich seit 1987 für Grundrechte und Datenschutz ein"
        * **Forum InformatikerInnen für Frieden und gesellschaftliche Verantwortung e.V.**: https://www.fiff.de
            * "FIfF wurde 1984 [...] aus einer historischen Situation heraus gegründet, als es galt, das Schweigen einer Zunft zu brechen, die so maßgeblich an der Entwicklung automatisierter und informatisierter Kriegsführung beteiligt war."
