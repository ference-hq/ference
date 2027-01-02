# Ference

Ference is a spreadsheet for inference. This Mac app uses AI prompts to get data from texts, and functions to calculate with that data.

Tables, texts, prompts, and functions are on a canvas. They are called bundles. Connect two bundles to use the result of the first one as the input of the second one. Functions run again automatically when their input changes. Prompts run only when you click Run. If a prompt gives a wrong value, type the correct value over it. Later runs keep the correction. As in a spreadsheet, you can find, sort, and add up values.

![The Ference window with the Cash example. Lines connect tables, texts, prompts, and functions. The result is at the top: Below £0, 8 February.](docs/window.png)

## Requirements

- A Mac with Apple silicon and macOS 27 or later
- For prompts: an API key for Claude or another model, or a local model

## Install

### With Homebrew

1. If Ference is already in the Applications folder, quit it and move it to the Trash. Your workspaces, settings, and API keys stay.
2. In Terminal, run `brew install ference-hq/ference/ference`.
3. When Homebrew asks if you trust the package, type `y`.

This also adds the command `ference` to [Terminal](https://ference.dev/guide/terminal-and-scripts).

### Without Homebrew

1. Download [Ference.app.zip](https://github.com/ference-hq/ference/releases/latest/download/Ference.app.zip).
2. Open the zip file.
3. Move Ference to the Applications folder.

### Update

Ference checks for a new version at each start, and shows each new version one time. To check again, choose Ference > Check for Updates.

Click Update. Ference gets the new version from GitHub, and checks its signature. When no prompt runs, it starts again with the new version. Your workspaces, settings, and API keys stay the same.

If you installed Ference with Homebrew, you can also quit Ference, and run `brew update` and `brew upgrade ference` in Terminal.

To update from 0.2.1 or an earlier version, quit Ference and do the installation steps again.

## Get started

Choose File > Examples > Cash. The example contains its results, so you need no API key. For a tour, choose Help > Tour.

The user guide is in the app (Help > Guide), and on [ference.dev](https://ference.dev/guide). It starts with a spreadsheet, and replaces one part of it on each page. It also has a page for each topic:

- [Find, sort, and add up](https://ference.dev/guide/find-and-sort)
- [Files](https://ference.dev/guide/files) and [web addresses](https://ference.dev/guide/web-addresses)
- [Models and keys](https://ference.dev/guide/models-and-keys)
- [Prompts](https://ference.dev/guide/prompts), and [formulas and functions](https://ference.dev/guide/formulas-and-functions)
- [Typespaces](https://ference.dev/guide/typespaces)
- [Agents](https://ference.dev/guide/agents)
- [Terminal and scripts](https://ference.dev/guide/terminal-and-scripts), and all [commands](https://ference.dev/guide/commands)
- [Privacy](https://ference.dev/guide/privacy)
- [Editions](https://ference.dev/guide/editions)
- [Words](https://ference.dev/guide/words)

## Privacy

Ference sends nothing from your workspaces to Geodica. It has no user accounts and no usage tracking. API keys are in the macOS Keychain.

Ference gets a small settings file from ference.dev at each start, every 6 hours while it is open, and when you use the command `doctor`. ference.dev then receives the IP address of your Mac.

When you run a prompt, Ference sends it with its data to the provider of the model. With a local model, this data stays on your Mac. For data from a web address, or for a typespace from git or a web address, Ference sends a request to that site. The page [Privacy](https://ference.dev/guide/privacy) lists each case in which Ference sends data. The [privacy notice](https://ference.dev/privacy) has more information.

## Report a problem

First, type `doctor` in the command line, or run `ference doctor` in Terminal. It checks all parts of Ference, and shows how to correct each fault.

If this does not help, choose Help > Report Issue, or [open an issue on GitHub](https://github.com/ference-hq/ference/issues/new/choose). You need a GitHub account. Issues are public. Do not include API keys, names, or private data. The output of `doctor` contains the names of your workspaces, files, and sites.

## Uninstall

1. In Settings, click Remove next to Claude key, each model that you added, and each site. This deletes the API keys from the Keychain.
2. Quit Ference, and move it to the Trash. If you installed it with Homebrew, run `brew uninstall ference` instead.
3. To delete your data, move these items to the Trash:
   - `~/Documents/Ference` (workspaces)
   - `~/Library/Application Support/Ference` (app data)
   - `~/Library/Preferences/com.geodica.ference.plist` (settings)

## Versions

The [changelog](CHANGELOG.md) lists the changes in each version. The [releases page](https://github.com/ference-hq/ference/releases) has all versions. Geodica signs each version, and Apple notarises it.

## Licence

You can use Ference free of charge. An organisation can also use it free of charge, for a maximum of 5 people. If more than 5 people use it, each of them needs Ference Pro, or the organisation needs Ference Enterprise. See [LICENSE.md](LICENSE.md).

Ference Pro and Ference Enterprise are not available yet. See [Pricing](https://ference.dev/pricing).
