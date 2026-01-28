# Homebrew Tap for DodoNest

This is the official Homebrew tap for [DodoNest](https://github.com/bluewave-labs/dodonest), a macOS menu bar organizer.

## Installation

```bash
brew tap bluewave-labs/dodonest
brew install --cask dodonest
```

## Updating

```bash
brew update
brew upgrade --cask dodonest
```

## Uninstallation

```bash
brew uninstall --cask dodonest
brew untap bluewave-labs/dodonest
```

## About DodoNest

DodoNest is a native macOS application for organizing and rearranging your menu bar items. It uses macOS Accessibility APIs to simulate Command+drag operations, allowing you to easily swap positions of menu bar items.

### Features

- Visual menu bar layout - See all your menu bar items in one place
- Drag-and-drop reordering - Drag items onto each other to swap their positions
- Search functionality - Quickly find any menu bar item by name
- Real-time sync - Items are displayed in their actual menu bar order
- Menu bar icon - Quick access from the menu bar
- Multilingual support - English, Turkish, German, French, Spanish, Japanese, Chinese

### Requirements

- macOS 14.0 (Sonoma) or later
- Accessibility permission (required to move menu bar items)

## License

MIT License - see the [main repository](https://github.com/bluewave-labs/dodonest) for details.
