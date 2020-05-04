## Brave-Browser

Todo

- [ ] Take `user_namespace` hack out of module
- [ ] Consider baselining all work off Brave

## TrezorCTL

Requires modules `{python-trezor}`, suggested module `{electrum}`

[TrezorCTL](https://wiki.trezor.io/Using_trezorctl_commands_with_Trezor) is the official command line utility for interfacing with your Trezor wallet.  It is nice to have this in a self contained isolated OS since some of the install procedures for some OSes can be difficult, though likely less difficult than this module.

Of all the offerings, this is by far the largest to install.  It includes all the Trezor ethereum support and as such requires a lot of compiled libraries.  This in turn requires compilers and build utilities to be installed.  You can choose to make all packages installed in this module as "Install only Once".  The OS packages are only used to build the python packages.

As noted in the [[TrezorLib|Verified-Applications#TrezorLib]] section, installing this (or `trezorlib`) will break the in-box version of Electrum (v3.3.8).  To fix this install the Electrum module in this repo since it puts Electrum in an AppImage deployment.

## TrezorLib

Requires modules `{python-trezor}`, suggested module `{electrum}`

[TrezorLib](https://wiki.trezor.io/API#Python-trezor) (aka python-trezor) is installed as part of [[TrezorCTL|Verified-Applications#TrezorCTL]].  Though `trezorctl` uses the `python-trezor` libraries extensively, it is not the only consumer.  Other applications such as Electrum will use it as well.  Unfortunately, as of this writing, the latest edition of TrezorLib (v0.12.0) is incompatible with the latest version of Electrum (v3.3.8).  To fix this install the Electrum module in this repo since it puts Electrum in an AppImage deployment.

## Chromium-Browser

Requires modules `{chromium}`

Chromium is the open-source upstream base for the popular Chrome browser.  Unfortunately since Chromium only offers nightly builds you may find the browser notoriously flaky.  If you are doing anything in Chromium, you may consider trying it in [[Brave|Verified-Applications#Brave-Browser]] as well.  When installing this module you will want to answer "Install Always" to the prompts

## Magnum

Requires modules `{brave}`

## Crypto-Wallet

***Blocked by Cloudflare***

Todo

- [ ] Move to WIP
- [ ] Try with system proxy on Tor
- [ ] Try with other Brave channels
- [ ] Try with Chrome

## Electron-Cash

Requires modules `{electron-cash}`

## Electrum

Requires modules `{electrum}`, suggested modules `{python-trezor}`

## MyEtherWallet

Requires modules `{brave, bridge}`

## MyCrypto

Requires modules `{brave, bridge}`

## Trezor-Beta-Wallet

Can be used by either installing `{brave}`, or `{bridge, ttb_bridge}`

## Trezor-Bridge

Todo

- [ ] Take TTB enablement out and move to a new `{ttb_bridge}` module

## Trezor-Password-Manger

Requires modules `{brave}`

Todo

- [ ] Determine if there is any work to persist extensions

## Trezor-Web-Wallet

Optional ways to use it:
* Through Tor Browser `{bridge, ttp_bridge}`
* Through Brave Browser `{brave}`

Todo

- [ ] Consider requiring this to run under Brave