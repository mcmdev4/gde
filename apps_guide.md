# App Store

> The app store is an app that can download apps with their .deb link using qdi.

## Adding apps

To add apps to the app store you need a folder with the program's name and a file that called `app.conf`

- `app.conf` content example:
```
APP_NAME="Program"
APP_URL="https://example.com/program.deb"
```
- To get the app to show up on the app store move the folder with the `app.conf` inside to `/usr/share/gde-cr/apps`.

## Installing apps

To install the app, select what you want to install then press `enter`.










