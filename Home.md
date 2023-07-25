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

#### Add UI Widget Bulb Basic Node

![usage-add-node](https://user-images.githubusercontent.com/43282496/162050517-682e6bd9-f017-447c-b702-8b42c3eb1165.png)

#### Node Settings

![node-settings](https://user-images.githubusercontent.com/43282496/162054520-aae34540-96a0-4ba8-a865-3b3043b568e8.png)
![scale](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-bulb-basic/assets/43282496/1b2ec449-149a-4279-84d0-1c899f61ac31)

#### Widget Display

![widget-display](https://user-images.githubusercontent.com/43282496/162054946-4c9382af-7284-464d-ae74-e7462e8a7252.png)

#### Description

* No. `1` : Title - Bulb's title
* No. `2` : Color - Bulb color
  
![bulb-color](https://user-images.githubusercontent.com/43282496/162061625-3d59c67f-cf23-4abe-84e5-a2418b32453c.png)

* No. `3` : Scale - Bulb scale 

Normal size - display area fixed height 200px

![normal size](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-bulb-basic/assets/43282496/e9de254d-2dcf-4e5f-8545-52484e1a95e0)

Small size - display area fixed height 100px

![small size](https://github.com/jatu-studiobox/node-red-contrib-ui-widget-bulb-basic/assets/43282496/add91812-294d-45f9-afae-d88cdf31185c)

### API Input
Using `msg` object.

| Property     | Mandatory   | Type      | Description |
| ------------ |:-----------:|:---------:| ----------- |
| payload      | Yes         | `boolean` | `true` : for turn on bulb.<br/>`false` : for turn off bulb. |

### Usage Examples

After install, see usage examples at Node-RED Import menu. Examples at `@studiobox/node-red-contrib-ui-widget-bulb-basic`.

### Change Logs

[See change logs detail](./Change-Logs)