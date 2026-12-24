# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff.

## 1.0.1 - 2026-12-24

### Features

- Say in the note what venue an address's network serves, such as an airport or a hotel ([`18f78e6`](https://github.com/internetdata/qradar-plugin/commit/18f78e697d1aa13a2440a2c65335705b4acb713f))

### Fixes

- Security: escape every value the note shows, since whoever runs an address chooses its hostname and WHOIS company, and could put a link or markup of their own in an analyst's note ([`6adf4ef`](https://github.com/internetdata/qradar-plugin/commit/6adf4ef756dd1a6b388fae586b0157dd4c1c40ae))

## 1.0.0 - 2026-12-16

### Features

- Enrich IP Address artifacts in QRadar SOAR with a note on the incident ([`8d657b5`](https://github.com/internetdata/qradar-plugin/commit/8d657b58aaacbee464f78c94b6aa495abc2464b3))
