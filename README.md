# gde

**A TUI application written in shell and `dialog` that's *almost* a Desktop Environment.**

<!-- TODO: add a screenshot or a short terminal recording (e.g. asciinema) here -->
<!-- ![gde screenshot](docs/screenshot.png) -->

`gde` gives you a menu-driven, windowed-style interface right in your terminal, with no graphical server required. It is built entirely with shell scripting and [`dialog`](https://invisible-island.net/dialog/), so it stays small, hackable and easy to run anywhere you have a terminal.

## Requirements

- `bash` <!-- TODO: confirm which shell you target -->
- [`dialog`](https://invisible-island.net/dialog/)

On Debian / Ubuntu:

```sh
sudo apt install dialog
```

## Installation

### Run from source

```sh
git clone https://github.com/mcmdev4/gde.git
cd gde
chmod +x GDE.sh
./GDE.sh
```

### Debian package

The repository contains the Debian packaging layout (`DEBIAN/` and `usr/bin/`).

### Installing from apt
Download 1.2 from releases and select `Initialise UDR Repository`, then do:

``` sh
sudo apt update
sudo apt install gde
```

## Usage

```sh
./GDE.sh
```

## Functions
This is what gde can do:

### Editing scripts
You can choose an aditor and create/edit text in the current folder.

### App Store
See [`apps_guide.md`](apps_guide.md) for the guide to apps.

### XSH
XSH is a custom shell built for this project.

## Project status

`gde` is under active development. Expect rough edges, and feedback is welcome.

## Contributing

Issues and pull requests are welcome. If you find a bug or have an idea, please open an issue.
