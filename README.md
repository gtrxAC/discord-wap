> [!IMPORTANT]
> Discord WAP is no longer actively developed. While it will still continue to function, we suggest trying out Discofi ([J2ME](https://github.com/gtrxAC/Discofi), [Android](https://github.com/gtrxAC/Discofi-Android)) on supported devices for a safer experience.
>
> Using a public instance of Discord WAP may cause your account to get temporarily restricted, so it is highly recommended to host your own instance.
>
> For a more actively maintained fork, see https://github.com/powerCord1/discord-wap

# Discord WAP
Discord proxy client for old mobile browsers with Wireless Application Protocol 1.x or HTML support.

## Status
### Working
* Server, channel, and DM lists
  * Note: due to page size limitations, only the most recently used channels are shown (WML version)
* Message sending
* File attachment uploads (up to 20MB)
* Replying with ping on or off
* Message options (editing, deleting, SMS sharing, opening links)
* Message history with pagination
* Settings (e.g. message load count, themes)
* Message timestamps
* Attachments and profile pictures (HTML "touch" and "standard" layouts)
### Not implemented
* Threads
* Emojis

## How to use
A public instance is hosted at http://gtrxac.fi/wap or http://146.59.80.3/wap, but it is recommended to host your own instance if possible.

Using a secondary/alt account is recommended for safety, especially when using public instances hosted by unknown people. However, when using third-party clients, Discord has been known to sometimes restrict or temporarily disable newly created accounts. This may also affect accounts that don't have two-factor authentication or a verified phone number. If your alt account is likely to get restricted, it may be worth using your main account instead.

You will need:
* A Discord account
* A way to get that account's token, e.g. a web browser with support for developer tools (most PC browsers, or Kiwi Browser on Android)
* A phone that supports xHTML/HTML or WAP 1.x/WML 1.1 or higher
* A data transfer technology that is available in your region (usually GPRS)

Steps:
* Get your account's token using, for example, [this guide](https://github.com/NotNexuss/Get-Discord-Token).
* Configure your phone's internet access point settings. In particular, set the APN (access point name) to your carrier's APN, and set the WAP gateway's IP address to one of the IPs listed [here](https://nbpfan.bs0dd.net/index.php?lang=eng&page=wap%2Fmain). Guides for certain phone brands are provided [here](https://lpcwiki.miraheze.org/wiki/GPRS_configuration).
* Go to your phone's browser and enter the instance's address, for example `http://gtrxac.fi/wap`.
* When the page loads, enter your account's token and select `Log in`.
* For quick access in the future, you should add the main menu (Servers/DMs/Settings selection) to your bookmarks. This bookmark will contain your account's token.

## Self-hosting
1. Install [Node.js](https://nodejs.org).
2. Clone this repository.
3. Copy `.env.example` to `.env`.
4. Edit the variables inside the `.env` file as you see fit.
5. Open a terminal in the folder of the cloned repository.
6. Run `npm i` and `node .`
