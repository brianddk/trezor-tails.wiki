## Brave-Browser

Requires modules `{brave_browser}`

Todo

- [ ] Take `user_namespace` hack out of module
- [ ] Consider baselining all work off Brave

## TrezorCTL

Requires modules `{python_trezor}`, suggested module `{electrum_btc}`

[TrezorCTL](https://wiki.trezor.io/Using_trezorctl_commands_with_Trezor) is the official command line utility for interfacing with your Trezor wallet.  It is nice to have this in a self contained isolated OS since some of the install procedures for some OSes can be difficult, though likely less difficult than this module.

Of all the offerings, this is by far the largest to install.  It includes all the Trezor ethereum support and as such requires a lot of compiled libraries.  This in turn requires compilers and build utilities to be installed.  You can choose to make all packages installed in this module as "Install only Once".  The OS packages are only used to build the python packages.

As noted in the [[TrezorLib|Verified-Applications#TrezorLib]] section, installing this (or `trezorlib`) will break the in-box version of Electrum (v3.3.8).  To fix this install the Electrum module in this repo since it puts Electrum in an AppImage deployment.

## TrezorLib

Requires modules `{python_trezor}`, suggested module `{electrum_btc}`

[TrezorLib](https://wiki.trezor.io/API#Python-trezor) (aka python-trezor) is installed as part of [[TrezorCTL|Verified-Applications#TrezorCTL]].  Though `trezorctl` uses the `python-trezor` libraries extensively, it is not the only consumer.  Other applications such as Electrum will use it as well.  Unfortunately, as of this writing, the latest edition of TrezorLib (v0.12.0) is incompatible with the latest version of Electrum (v3.3.8).  To fix this install the Electrum module in this repo since it puts Electrum in an AppImage deployment.

## Chromium-Browser

Requires modules `{chromium}`

Chromium is the open-source upstream base for the popular Chrome browser.  Unfortunately since Chromium only offers nightly builds you may find the browser notoriously flaky.  If you are doing anything in Chromium, you may consider trying it in [[Brave|Verified-Applications#Brave-Browser]] as well.  When installing this module you will want to answer "Install Always" to the prompts

## Magnum

Requires modules `{brave_browser}` or `{chromium}`

Magnum is a popular multi-coin Trezor web-wallet.  Since this wallet uses WebUSB, it requires either `brave_browser` or `chromium`

## Electron-Cash

Requires modules `{electron_bch}`

Electron Cash is a clone of Electrum tailored to Bitcion Cash (BCH).

## Electrum

Requires modules `{electrum_btc}`, suggested modules `{python_trezor}`

Electrum is a popular Bitcoin wallet.  Although Tails comes pre-loaded with Electrum, if you install the `python_trezor` module you will need to load the `electrum_btc` module as well.  This is due to a conflict in the python libraries that Electrum was originally coded for and the updates that the `python_trezor` provides.

Since this module installs the full Electrum AppImage, all conflicts are resolved.

## MyEtherWallet

Requires modules `{brave_browser, bridge}`

## MyCrypto

Requires modules `{brave_browser, bridge}`

## Trezor-Beta-Wallet

Can be used by either installing `{brave_browser}`, or `{bridge, ttb_bridge}`

## Trezor-Bridge

Requires modules `{bridge}`

Todo

- [ ] Take TTB enablement out and move to a new `{ttb_bridge}` module

## Trezor-Password-Manger

Requires modules `{brave_browser}`

Todo

- [ ] Determine if there is any work to persist extensions

## Trezor-Web-Wallet

Can be used by either installing `{brave_browser}`, or `{bridge, ttb_bridge}`

Optional ways to use it:
* Through Tor Browser `{bridge, ttp_bridge}`
* Through Brave Browser `{brave_browser}`

Todo

- [ ] Consider requiring this to run under Brave