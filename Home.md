![bulb-basic-title](https://user-images.githubusercontent.com/43282496/162046452-ea1c1263-d15e-4fa0-bfc7-6c7e85e82d4e.png)

<a href="https://nodered.org/" target="_blank">Node-RED</a> UI Widget Bulb basic node for <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a>. Easy to use for display bulb (for turn on/off) on Node-RED Dashboard.

![palette-node](https://user-images.githubusercontent.com/43282496/162044876-50d64b6f-a14f-4222-b71b-fa963f3294a4.png)

### Getting Started
1. First, install <a href="https://nodered.org/docs/getting-started/local" target="_blank">Node-RED</a> by follow Node-RED installation guideline.

2. Install <a href="https://flows.nodered.org/node/node-red-dashboard" target="_blank">Node-RED Dashboard</a> by follow Node-RED Dashboard installation guideline.

3. Install this package at user data directory `~/.node-red`

```
npm install @studiobox/node-red-contrib-ui-widget-bulb-basic
```

4. Start Node-RED 

```
node-red
```

### Dashboard Example

![example-bulb-basic](https://user-images.githubusercontent.com/43282496/162043482-1b446731-8e0b-472e-a917-c564426822ba.png)

### Usage

#### Add UI Widget Thermometer Node

![usage-add-node](https://user-images.githubusercontent.com/43282496/162050517-682e6bd9-f017-447c-b702-8b42c3eb1165.png)

#### Node Settings

![widget-settings](https://user-images.githubusercontent.com/43282496/159112367-83c602d5-632b-47f0-a1ab-3ce5591e8b89.png)

#### Widget Display

![widget-display](https://user-images.githubusercontent.com/43282496/159112338-5bddcab9-baf8-430f-90e5-9b3fe030bb83.png)

#### Description

* No. `1` : Title - Thermometer's title
* No. `2` : Top Area Color - Thermometer's mercury color at top area
* No. `3` : Middle Area Color - Thermometer's mercury color at middle area
* No. `4` : Bottom Area Color - Thermometer's mercury color at bottom area
* No. `5` : Min. Temperature - Mininum temperature of thermometer for display
* No. `6` : Max. Temperature - Maxinum temperature of thermometer for display
* No. `7` : Unit - Unit for display, includes °C and °F
* No. `8` : Scale - Thermometer size for display, includes 'normal' and 'small'

### API Input
Using `msg` object.

| Property     | Mandatory   | Type      | Description |
| ------------ |:-----------:|:---------:| ----------- |
| payload      | Yes         | `boolean` | `true` : for turn on bulb.<br/>`false` : for turn off bulb. |

### Usage Examples

After install, see usage examples at Node-RED Import menu. Examples at `@studiobox/node-red-contrib-ui-widget-bulb-basic`.

### Change Logs

[See change logs detail](./Change-Logs)