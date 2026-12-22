# [<img src="https://s3.internetdata.io/internetdata-public/brand/mark.svg" alt="InternetData" height="28"/>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=qradar-plugin) InternetData for QRadar SOAR

[![license](https://img.shields.io/github/license/internetdata/qradar-plugin)](LICENSE)

The [InternetData](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=qradar-plugin) app for IBM QRadar SOAR. It looks up an IP Address artifact from its Actions menu and writes the answer as a note on the incident: where the address is, the venue its network serves, its network and company, its abuse contact, and whether it's a VPN, a proxy, a Tor node, a privacy relay or hosting.

## Getting Started

Build the app with IBM's `resilient-sdk` and import it under **Administrator Settings** > **Apps** on a SOAR platform with an Edge Gateway (App Host):

```console
git clone --depth 1 https://github.com/internetdata/qradar-plugin
cd qradar-plugin
pip install resilient-sdk
resilient-sdk package -p fn_internetdata --validate
```

That writes `fn_internetdata/dist/app-fn_internetdata-<version>.zip`. Then set `api_key` in the app's configuration to a key from [app.internetdata.io/api/keys](https://app.internetdata.io/api/keys?utm_source=readme&utm_medium=referral&utm_campaign=qradar-plugin). A free key, with no card, answers the basics; a [paid plan](https://internetdata.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=qradar-plugin), at the volume you need, adds the rest. The app's **Test** button reads the key's details and spends no lookup.

## What it adds

| Object | Name | What it does |
|---|---|---|
| Function | `fn_internetdata_look_up_ip_address` | Looks up one IPv4 or IPv6 address and returns the whole answer, with each detection listed under `detections` |
| Rule | InternetData: Look Up IP Address | Runs the workflow from an IP Address artifact's Actions menu |
| Workflow | `example_internetdata_look_up_ip_address` | Calls the function and writes the answer as a rich-text note on the incident |

The [app's README](fn_internetdata/README.md) has the function's inputs, an example answer and the workflow's scripts. Every request names `internetdata-qradar-soar/<version>` in its User-Agent.

## Development

`fn_internetdata` keeps the layout of IBM's `resilient-community-apps`, so the folder is what a pull request there adds. Its tests run with `pytest-resilient-circuits`, and `resilient-sdk validate` runs them with pylint and bandit.

## Other Integrations

There are official InternetData client libraries available for many languages including PHP, Python, Go, Java, and Ruby. See our GitHub at https://github.com/internetdata for more.

## About InternetData

Geolocation, anonymity, ownership, network, service and domain data for any IP address, AS or domain, by API or as databases you download.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.internetdata.io/internetdata-public/brand/logo-dark.svg"><img src="https://s3.internetdata.io/internetdata-public/brand/logo.svg" alt="InternetData" height="40"/></picture>](https://internetdata.io/?utm_source=readme&utm_medium=referral&utm_campaign=qradar-plugin)

## License

This project is licensed under the [MIT License](LICENSE).
