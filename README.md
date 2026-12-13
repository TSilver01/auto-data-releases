# auto-data releases

Setup files for auto-data, a small Windows app that shows IB Gateway positions
in a log window. It is read-only: it cannot place, change or cancel orders.

Each [release](https://github.com/TSilver01/auto-data-releases/releases) holds
the setup file and `latest.json`, which gives its version, size and SHA-256. The
installed app reads `latest.json` when it starts and updates itself from here.

The setup files are not signed.
