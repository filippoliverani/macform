# Macform

![A laptop on a barren moon surface, its right half turning into a green landscape with terminal windows](.github/macform.jpeg)

One command sets up an Apple Silicon Mac as my development box. It applies my macOS settings, installs Homebrew and everything in [`Brewfile`](Brewfile), then runs my other configuration repos.

This is my personal setup. It is public so you can read it and borrow from it, but it is not a general-purpose installer. Read [`install`](install) and [`Brewfile`](Brewfile) before running anything.

## Warning

`install` uses `sudo` and changes system-wide settings. Among other things it:

- installs every pending macOS software update
- renames the computer, to `ABC` unless you set [`COMPUTER_NAME`](#configuration)
- turns on the firewall and stealth mode
- deletes the spelling, suggestions, language modeling, Quick Look and Siri analytics data in `~/Library`, then locks those files and folders
- disables Power Nap

`bootstrap` then runs the bootstrap scripts of [five other configuration repos of mine](#what-it-does).

There is no uninstall script. Run it only on a machine you are happy to configure this way.

## Install

Before you start:

1. Run `xcode-select --install` and wait for it to finish. `bootstrap` needs `git`, which comes with the Command Line Tools.
2. Sign in to the App Store, or the Mac App Store entries in `Brewfile` fail.

Then run `bootstrap` with the name you want for the computer:

```sh
curl -fsSL https://raw.githubusercontent.com/filippoliverani/macform/main/bootstrap | COMPUTER_NAME=mybox bash
```

To update later, run the same command. `bootstrap` pulls the latest version into `~/.macform` and applies everything again, including the computer name, so set `COMPUTER_NAME` every time.

`install` carries on when one of these steps fails, and prints what to fix:

- `brew bundle incomplete: fix the entries above and rerun` when some `Brewfile` entries fail
- `Racket packages not installed: fix the error above and rerun` when the Racket packages fail
- `Skipped reduceTransparency: grant the terminal Full Disk Access and rerun` when the Reduce transparency setting can't be written

## Configuration

| Variable        | Default | Purpose                                           |
| --------------- | ------- | ------------------------------------------------- |
| `COMPUTER_NAME` | `ABC`   | Computer, host, local host and SMB (NetBIOS) name |

To change what gets installed, edit `Brewfile`. To change the macOS settings, edit `install`. In a fork, also edit `bootstrap`: change the clone URL, and remove or replace the loop that runs my other repos.

## What it does

`bootstrap` clones this repo to `~/.macform`, links `Brewfile` to `~/.Brewfile` and runs `install`, which:

- installs pending macOS software updates
- sets the computer name
- writes macOS defaults for Finder, Dock, keyboard, trackpad, mouse and Chrome
- sets system-wide behavior: dark mode, fewer animations, no automatic spelling correction, screenshots saved to `~/Downloads`
- installs Homebrew and turns off its analytics
- installs everything in `Brewfile`: formulae, casks, Mac App Store apps and VS Code extensions
- installs the `gh-dash` GitHub CLI extension and the `berkeley` and `xrepl` Racket packages

`bootstrap` then runs the bootstrap scripts of my other configuration repos: [dotfiles](https://github.com/filippoliverani/dotfiles), [zshell](https://github.com/filippoliverani/zshell), [determinal](https://github.com/filippoliverani/determinal), [simsalavim](https://github.com/filippoliverani/simsalavim) and [turbomux](https://github.com/filippoliverani/turbomux).

## Security

Please report security issues privately through [GitHub security advisories](https://github.com/filippoliverani/macform/security/advisories/new).

## License

[MIT](LICENSE)
