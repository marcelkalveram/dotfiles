# dotfiles

zsh-based dotfiles including Brew, Mackup and MacOS defaults

Based on https://github.com/driesvints/dotfiles, inspired by https://github.com/webpro/awesome-dotfiles

## Setup instructions

1. Clone this repository into `$HOME/.dotfiles`

2. Run the install file:

```
cd $HOME/.dotfiles
chmod +x ./install.sh && ./install.sh
```

## Additional steps

### Install Non-App Store apps

- Google Chrome
- Cursor
- Espanso
- Rectangle
- Alfred
- 1Password
- Claude: `brew install --cask claude`
- Notion: `brew install --cask notion`
- Ghostty (or Warp): `brew install --cask ghostty`
- Logitech+ Options

### Additional steps

- Remove unneeded apps from Dock
- Set up Espanso shortcuts: console.log() and emails
- Configure Finder sidebar items
- Sign in to Google and sync accounts
- Restore fonts from backup drive
- Restore .ssh folder from backup drive
- In Cursor, run Shift + Command + P > Install 'cursor' command in PATH
- Install Cursor extensions
- Remove CMD+K agent keyboard shortcut in Cursor
