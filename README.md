# Global Health

Global Health is a modified version of the Honeycomb widget originally provided with Zabbix.

The widget was adapted during an internship project to provide a more compact visualization of monitoring information on Zabbix dashboards.

## Description

The original Zabbix Honeycomb widget represents monitored elements using hexagonal cells.

Global Health modifies this visualization by replacing the hexagonal cells with square cells. The objective is to reduce the space occupied by each element and allow more information to be displayed within the same dashboard area.

## Main modifications

* Replaced hexagonal cells with square cells.
* Reduced the space occupied by individual cells.
* Modified the layout and spacing between cells.
* Renamed the widget from **Honeycomb** to **Global Health**.
* Adapted the widget interface and associated resources to the new visualization.

## Origin

This project is based on the Honeycomb widget included in Zabbix.

Original project:

https://github.com/zabbix/zabbix

The original Zabbix source code, copyright notices and applicable license notices have been retained.

## Project structure

```text
globalhealth/
├── actions/
├── assets/
├── includes/
├── views/
├── manifest.json
├── widget.php
├── LICENSE
└── README.md
```

## Installation

This widget is intended to be used with Zabbix 8.

Copy the `globalhealth` widget directory into the appropriate Zabbix frontend widgets directory.

The widget can then be added to a Zabbix dashboard from the widget selection interface.

> Installation paths may vary depending on the Zabbix installation and deployment method.

## Purpose

This project was developed as part of an internship.

The objective was to study the implementation of an existing Zabbix widget and adapt its graphical representation to improve information density within Zabbix dashboards.

## License

This project is based on source code from Zabbix and is distributed under the terms of the **GNU Affero General Public License version 3 (AGPL-3.0)**.

Copyright and license notices from the original Zabbix source code have been preserved.

For more information about Zabbix:

https://www.zabbix.com/
