# Alert Desk for Splunk

**Download:** [alert_desk_for_splunk-1.0.0.tgz](https://github.com/zmour/alert_desk_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Turns the alerts that you already have into cases: grouped, assigned, with a due time, a note and a reason. No change to your alerts, no Enterprise Security needed.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Cloud Platform or Splunk Enterprise. The owner of the reports must be able to read index=_audit
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on the search head that runs your alerts. No setup.

## What it writes

Its own KV store collections: cases, journal, rules, history. Your alerts are never changed.

## Limits

- Splunk records an alert in _audit when Add to Triggered Alerts is on. The others are not followed
- A case holds the name, the times and the number of firings, not the results of the alert: those stay in the triggered alert until it expires
- Names of people are free text: nobody receives an email from the app by default
- On a search head cluster, install it with the deployer

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Alerts](.github/screenshots/2_alerts.png)

![Case](.github/screenshots/3_case.png)

![Stats](.github/screenshots/4_stats.png)

![Guide](.github/screenshots/5_guide.png)
