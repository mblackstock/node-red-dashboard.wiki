## Problem

As we all know, currently the dashboard nodes provide a global UI for all users/browsers who access it.  I've seen request on this group, and feedback from FRED users where they would like dashboards that present different information for individual users or groups of users.

For example, if data for a sensor coming in from MQTT is ‘owned’ by a certain user or group of users, it should be possible to target dashboards with data that only that user or members of the group are viewing. Similarly, it should be possible to receive input messages from dashboards that indicate which user and/or group they are coming from.  It would also be useful to change how the dashboard looks depending on the user that has logged in.

To support all this, we’d need a log in system and a way to protect the dashboard URL from users that haven’t logged in.

Toward addressing this feedback, I’ve started to implement a proof of concept by modifying the dashboard node package.

## Proof of concept so far 

(see multi-user-dashboard branch for work on this)

Supports a ‘dashboard token’ containing information about the user: specifically, the username and a list of ‘roles’ which are strings. The idea is that a user management system can generate a signed verifiable token (JWT) in a cookie that contains this information for use by the dashboard.

Configuration settings for the dashboard to redirect to a login page if there is no dashboard token presented on connection, set the JWT secret, etc.

If there is a dashboard token, and the dashboard is configured to use it, the system associates every dashboard connection to node red with the username and list of roles contained in the token.

To target a message to a specific user, or role, you include a message property when sending data to the dashboard: 'user' - send message only to this user’s dashboards, 'role' - send message to all user’s dashboards who have this role.

When a message is received by a dashboard, we include the user and roles in the message so that node logic can make requests or process data on a per-user or role basis.

Finally, I’ve added a ‘role’ configuration to the tab nodes. If this is set, tabs will be filtered by role: tabs with an ‘admin’ role will be shown only to users who have this role for example. If no role is specified, all users will be able to view the tab.

## Roughly how it works:

We assume a cookie containing a verifiable user name and list of roles is used on connection - using JWT for example. If this cookie is not present we, send a redirect message to the dashboard containing a configurable URL for user log in. (In the PoC I use a simple Node-RED flow for the login URL, and the cookie is not secured yet - work in progress).

Socket.io supports server-side groups called ‘rooms’. When a user connects, we check the cookie and add the socket to a user room, and one or more role rooms. This way we can target users and groups with messages based on message properties.

We associate a client socket with the user and their roles. When messages come in from the UI, we add these to the message before it goes into the flow logic.

When UI updates are sent to the dashboard, we check to see whether the tab roles are in the list of user roles for each socket. If not, the tabs are filtered out so that only users in a given tab role can see the tab. Tabs without a role are displayed to everyone.

## Open Issues

**State management.**  This is a big one, and currently the show stopper.  Currently the dashboard system saves state globally in RAM for each widget on the screen.  Still coming up to speed on how this is handled, but there appear to be 2 maps by node id: `currentValues` and `replayMessages`.  currentValues contains the current value of the widget, and replayMessages is used to initialize the widget for a new dashboard when it comes up.

Also, and related to this, the chart node (and perhaps others) send their current state back in an output message for persisting somewhere.  Since we would need to persist data on a per-user or role basis, it is not clear what it should send.

This could be solved by storing current data by user or role, and replaying messages by user or role, but the RAM-based storage system would need to be reworked significantly, and its not clear how chart output would work.

**User Management.**  For standalone node-red - it might be good to somehow connect this as an option to the built in NR user authentication system. Need to think about how this might be done, but should be straightforward to connect this to any user management system that can generate a jwt.

## Example Flow Fil

```
[
    {
        "id": "89ce4fe7.c750f",
        "type": "tab",
        "label": "Flow 1"
    },
    {
        "id": "2f7524e8.daa9ec",
        "type": "tab",
        "label": "Flow 2"
    },
    {
        "id": "6ca8bde.9eb2f44",
        "type": "influxdb",
        "z": "",
        "hostname": "test-influxdb.sensetecnic.com",
        "port": "8086",
        "protocol": "https",
        "database": "new_db",
        "name": "",
        "usetls": true,
        "tls": "f7f39f4e.896ae"
    },
    {
        "id": "90364798.1ea3a8",
        "type": "mqtt-broker",
        "z": "",
        "broker": "a1sonoiz0dw5pk.iot.us-west-2.amazonaws.com",
        "port": "8883",
        "tls": "9c027d41.cac91",
        "clientid": "pubClient",
        "usetls": true,
        "compatmode": true,
        "keepalive": "60",
        "cleansession": true,
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": ""
    },
    {
        "id": "1560bb0c.01c585",
        "type": "mqtt-broker",
        "z": "",
        "broker": "localhost",
        "port": "1883",
        "clientid": "mike-57694788",
        "usetls": false,
        "compatmode": true,
        "keepalive": "60",
        "cleansession": true,
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": ""
    },
    {
        "id": "9c027d41.cac91",
        "type": "tls-config",
        "z": "",
        "name": "366 Cert",
        "cert": "",
        "key": "",
        "ca": "",
        "certname": "3666662f35-certificate.pem.crt",
        "keyname": "3666662f35-private.pem.key",
        "caname": "ca-cert.pem",
        "verifyservercert": true
    },
    {
        "id": "dcb14a17.718fe8",
        "type": "aws-iot-device",
        "z": "",
        "name": "test",
        "mode": "broker",
        "clientId": "test",
        "region": "us-west-2",
        "awscerts": "/root/.agent/certs"
    },
    {
        "id": "932ee1d9.56286",
        "type": "tls-config",
        "z": "",
        "name": "00e",
        "cert": "/Users/mike/Desktop/cert-00e/00e23832dd-certificate.pem.crt",
        "key": "/Users/mike/Desktop/cert-00e/00e23832dd-private.pem.key",
        "ca": "/Users/mike/Desktop/cert-00e/ca-cert.pem",
        "certname": "",
        "keyname": "",
        "caname": "",
        "verifyservercert": true
    },
    {
        "id": "9beee9a1.01d5f8",
        "type": "mqtt-broker",
        "z": "",
        "broker": "a1sonoiz0dw5pk.iot.us-west-2.amazonaws.com",
        "port": "8883",
        "tls": "932ee1d9.56286",
        "clientid": "subClient",
        "usetls": true,
        "compatmode": true,
        "keepalive": "60",
        "cleansession": true,
        "willTopic": "",
        "willQos": "0",
        "willPayload": "",
        "birthTopic": "",
        "birthQos": "0",
        "birthPayload": ""
    },
    {
        "id": "834f2aad.5b08f8",
        "type": "ui_tab",
        "z": "",
        "name": "Home",
        "icon": "dashboard",
        "role": ""
    },
    {
        "id": "38d42df6.b088f2",
        "type": "ui_group",
        "z": "",
        "name": "Default",
        "tab": "bcef3061.bc64c",
        "disp": true,
        "width": "6"
    },
    {
        "id": "860bb900.466e98",
        "type": "ui_base",
        "theme": {
            "name": "theme-dark",
            "lightTheme": {
                "default": "#0094CE",
                "baseColor": "#0094CE",
                "baseFont": "Helvetica Neue",
                "edited": true,
                "reset": false
            },
            "darkTheme": {
                "default": "#097479",
                "baseColor": "#097479",
                "baseFont": "Helvetica Neue",
                "edited": true,
                "reset": false
            },
            "customTheme": {
                "name": "Untitled Theme 1",
                "default": "#4B7930",
                "baseColor": "#4B7930",
                "baseFont": "Helvetica Neue",
                "reset": false
            },
            "themeState": {
                "base-color": {
                    "default": "#097479",
                    "value": "#097479",
                    "edited": false
                },
                "page-titlebar-backgroundColor": {
                    "value": "#097479",
                    "edited": false
                },
                "page-backgroundColor": {
                    "value": "#111111",
                    "edited": false
                },
                "page-sidebar-backgroundColor": {
                    "value": "#000000",
                    "edited": false
                },
                "group-textColor": {
                    "value": "#10cfd8",
                    "edited": false
                },
                "group-borderColor": {
                    "value": "#555555",
                    "edited": false
                },
                "group-backgroundColor": {
                    "value": "#333333",
                    "edited": false
                },
                "widget-textColor": {
                    "value": "#eeeeee",
                    "edited": false
                },
                "widget-backgroundColor": {
                    "value": "#097479",
                    "edited": false
                },
                "widget-borderColor": {
                    "value": "#333333",
                    "edited": false
                }
            }
        },
        "site": {
            "name": "Node-RED Dashboard",
            "hideToolbar": "false",
            "allowSwipe": "false",
            "dateFormat": "DD/MM/YYYY",
            "sizes": {
                "sx": 48,
                "sy": 48,
                "gx": 6,
                "gy": 6,
                "cx": 6,
                "cy": 6,
                "px": 0,
                "py": 0
            }
        }
    },
    {
        "id": "8a7cec8a.94298",
        "type": "influxdb",
        "z": "",
        "hostname": "benji-db",
        "port": "8086",
        "protocol": "http",
        "database": "iotdb",
        "name": "Sensa-db"
    },
    {
        "id": "c3233b.0b476cc8",
        "type": "tls-config",
        "z": "",
        "name": "test-influxdb tlsconfig",
        "cert": "",
        "key": "",
        "ca": "",
        "certname": "",
        "keyname": "",
        "caname": "ca.pem",
        "verifyservercert": true
    },
    {
        "id": "64fb0a8c.b54864",
        "type": "influxdb",
        "z": "",
        "hostname": "influx-fe85613.mikeblackstock-f0ea.aivencloud.com",
        "port": "10462",
        "protocol": "https",
        "database": "test_db",
        "name": "aiven.io test",
        "usetls": true,
        "tls": "c3233b.0b476cc8"
    },
    {
        "id": "f7f39f4e.896ae",
        "type": "tls-config",
        "z": "",
        "name": "test-influxdb",
        "cert": "",
        "key": "",
        "ca": "",
        "certname": "",
        "keyname": "",
        "caname": "",
        "verifyservercert": false
    },
    {
        "id": "914bab43.af9708",
        "type": "ui_group",
        "z": "",
        "name": "Default",
        "tab": "",
        "disp": true,
        "width": "6"
    },
    {
        "id": "3f629a99.1e0526",
        "type": "ui_group",
        "z": "",
        "name": "Default",
        "tab": "834f2aad.5b08f8",
        "disp": true,
        "width": "6"
    },
    {
        "id": "bcef3061.bc64c",
        "type": "ui_tab",
        "z": "",
        "name": "Home",
        "icon": "dashboard",
        "role": ""
    },
    {
        "id": "5096a99d.1342b8",
        "type": "ui_text",
        "z": "89ce4fe7.c750f",
        "group": "3f629a99.1e0526",
        "order": 0,
        "width": 0,
        "height": 0,
        "name": "output",
        "label": "test output",
        "format": "{{msg.payload}}",
        "layout": "row-spread",
        "x": 470,
        "y": 100,
        "wires": []
    },
    {
        "id": "194a120.8cad1ee",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 40,
        "wires": [
            [
                "5278e68b.d18f18"
            ]
        ]
    },
    {
        "id": "5278e68b.d18f18",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "set user ted",
        "func": "msg.user = 'ted';\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 310,
        "y": 60,
        "wires": [
            [
                "5096a99d.1342b8"
            ]
        ]
    },
    {
        "id": "a2f53e7b.f6b5",
        "type": "http in",
        "z": "89ce4fe7.c750f",
        "name": "",
        "url": "/login",
        "method": "get",
        "upload": false,
        "swaggerDoc": "",
        "x": 140,
        "y": 200,
        "wires": [
            [
                "3f1aee02.76e802"
            ]
        ]
    },
    {
        "id": "3f1aee02.76e802",
        "type": "template",
        "z": "89ce4fe7.c750f",
        "name": "login page",
        "field": "payload",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "<!DOCTYPE html>\n<html>\n<head>\n<title>Page Title</title>\n</head>\n<body>\n\n<form action=\"/login\" method=\"POST\">\n  Username:<br>\n  <input type=\"text\" name=\"username\"><br>\n  Password:<br>\n  <input type=\"password\" name=\"password\"><br><br>\n  <input type=\"submit\" value=\"Submit\">\n</form>\n\n</body>\n</html>\n\n",
        "output": "str",
        "x": 310,
        "y": 200,
        "wires": [
            [
                "1e5a4d0b.44cdc3"
            ]
        ]
    },
    {
        "id": "1e5a4d0b.44cdc3",
        "type": "http response",
        "z": "89ce4fe7.c750f",
        "name": "",
        "statusCode": "",
        "headers": {},
        "x": 490,
        "y": 200,
        "wires": []
    },
    {
        "id": "918bad2a.5b459",
        "type": "http in",
        "z": "89ce4fe7.c750f",
        "name": "",
        "url": "/login",
        "method": "post",
        "upload": false,
        "swaggerDoc": "",
        "x": 130,
        "y": 240,
        "wires": [
            [
                "4cea5d56.3e0c04"
            ]
        ]
    },
    {
        "id": "30dd3282.3f428e",
        "type": "http response",
        "z": "89ce4fe7.c750f",
        "name": "",
        "statusCode": "",
        "headers": {},
        "x": 670,
        "y": 240,
        "wires": []
    },
    {
        "id": "4cea5d56.3e0c04",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "generate cookie",
        "func": "var userRole;\n\n// install jsonwebtoken library\nvar jwt = global.get('jwt');\n\nroles = ['user'];\n\nif (msg.payload.username === 'mike'\n    ||msg.payload.username === 'ted') {\n    roles.push('admin')\n}\n\nif (msg.payload.password === 'secret') {\n    var token = jwt.sign({\n            username: msg.payload.username,\n            roles: roles\n    }, 'secret', { expiresIn: '1h' });\n    msg.cookies = {\n        dashboard: token\n    };\n    msg.payload = \"success\";\n} else {\n    msg.payload = \"bad password\";\n}\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 320,
        "y": 240,
        "wires": [
            [
                "cbdcdb8d.4a18b8"
            ]
        ]
    },
    {
        "id": "42504b5d.763ff4",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "set user mike",
        "func": "msg.user = 'mike';\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 320,
        "y": 120,
        "wires": [
            [
                "5096a99d.1342b8"
            ]
        ]
    },
    {
        "id": "bbf7483c.098858",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 160,
        "wires": [
            [
                "42504b5d.763ff4"
            ]
        ]
    },
    {
        "id": "361f23ad.b9f92c",
        "type": "http in",
        "z": "89ce4fe7.c750f",
        "name": "",
        "url": "/logout",
        "method": "get",
        "upload": false,
        "swaggerDoc": "",
        "x": 130,
        "y": 280,
        "wires": [
            [
                "8c803983.a6eb48"
            ]
        ]
    },
    {
        "id": "7cd3389e.2c1ba8",
        "type": "http response",
        "z": "89ce4fe7.c750f",
        "name": "",
        "statusCode": "",
        "headers": {},
        "x": 490,
        "y": 280,
        "wires": []
    },
    {
        "id": "8c803983.a6eb48",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "delete cookie",
        "func": "\nmsg.cookies = {\n    dashboard: null\n};\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 320,
        "y": 280,
        "wires": [
            [
                "7cd3389e.2c1ba8"
            ]
        ]
    },
    {
        "id": "49b5e5de.da556c",
        "type": "ui_button",
        "z": "89ce4fe7.c750f",
        "name": "",
        "group": "3f629a99.1e0526",
        "order": 0,
        "width": 0,
        "height": 0,
        "label": "button",
        "color": "",
        "bgcolor": "",
        "icon": "",
        "payload": "",
        "payloadType": "str",
        "topic": "",
        "x": 290,
        "y": 400,
        "wires": [
            [
                "ca3b443e.6a2988"
            ]
        ]
    },
    {
        "id": "ca3b443e.6a2988",
        "type": "debug",
        "z": "89ce4fe7.c750f",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "true",
        "x": 440,
        "y": 420,
        "wires": []
    },
    {
        "id": "c4d1bc90.0b49b",
        "type": "ui_toast",
        "z": "89ce4fe7.c750f",
        "position": "top right",
        "displayTime": "3",
        "highlight": "",
        "outputs": 0,
        "ok": "OK",
        "cancel": "",
        "topic": "",
        "name": "",
        "x": 510,
        "y": 500,
        "wires": []
    },
    {
        "id": "645d31e3.95263",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "set user mike",
        "func": "msg.user = 'mike';\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 280,
        "y": 520,
        "wires": [
            [
                "c4d1bc90.0b49b"
            ]
        ]
    },
    {
        "id": "afbfeb4c.a5a138",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 480,
        "wires": [
            [
                "645d31e3.95263"
            ]
        ]
    },
    {
        "id": "6b235c78.49da04",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 120,
        "y": 360,
        "wires": [
            [
                "7a9c2414.39290c"
            ]
        ]
    },
    {
        "id": "c101b993.eb19d8",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "set role user",
        "func": "msg.role = 'admin';\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 290,
        "y": 580,
        "wires": [
            [
                "c4d1bc90.0b49b"
            ]
        ]
    },
    {
        "id": "852414c0.5952c8",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 600,
        "wires": [
            [
                "c101b993.eb19d8"
            ]
        ]
    },
    {
        "id": "44f66443.7b940c",
        "type": "ui_slider",
        "z": "89ce4fe7.c750f",
        "name": "",
        "label": "slider",
        "group": "3f629a99.1e0526",
        "order": 0,
        "width": 0,
        "height": 0,
        "passthru": true,
        "topic": "",
        "min": 0,
        "max": 10,
        "step": 1,
        "x": 440,
        "y": 380,
        "wires": [
            [
                "ca3b443e.6a2988"
            ]
        ]
    },
    {
        "id": "aba54d7.50b20b",
        "type": "http in",
        "z": "2f7524e8.daa9ec",
        "name": "",
        "url": "/hello-cookie",
        "method": "get",
        "swaggerDoc": "",
        "x": 210,
        "y": 300,
        "wires": [
            [
                "1ae03b7c.34f545"
            ]
        ]
    },
    {
        "id": "1ae03b7c.34f545",
        "type": "function",
        "z": "2f7524e8.daa9ec",
        "name": "Format cookies",
        "func": "msg.payload = JSON.stringify(msg.req.cookies,null,4);\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 420,
        "y": 300,
        "wires": [
            [
                "ce789d7a.6b52a"
            ]
        ]
    },
    {
        "id": "ce789d7a.6b52a",
        "type": "template",
        "z": "2f7524e8.daa9ec",
        "name": "page",
        "field": "payload",
        "fieldType": "msg",
        "format": "handlebars",
        "syntax": "mustache",
        "template": "<html>\n    <head></head>\n    <body>\n        <h1>Cookies</h1>\n        <p></p><a href=\"hello-cookie/add\">Add a cookie</a> &bull; <a href=\"hello-cookie/clear\">Clear cookies</a></p>\n        <pre>{{ payload }}</pre>\n    </body>\n</html>",
        "x": 610,
        "y": 300,
        "wires": [
            [
                "f56a9981.77c8e8"
            ]
        ]
    },
    {
        "id": "f56a9981.77c8e8",
        "type": "http response",
        "z": "2f7524e8.daa9ec",
        "name": "",
        "x": 830,
        "y": 300,
        "wires": []
    },
    {
        "id": "20fca5f2.9d78fa",
        "type": "change",
        "z": "2f7524e8.daa9ec",
        "name": "Redirect to /hello-cookie",
        "rules": [
            {
                "t": "set",
                "p": "statusCode",
                "pt": "msg",
                "to": "302",
                "tot": "num"
            },
            {
                "t": "set",
                "p": "headers",
                "pt": "msg",
                "to": "{}",
                "tot": "json"
            },
            {
                "t": "set",
                "p": "headers.location",
                "pt": "msg",
                "to": "/hello-cookie",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 630,
        "y": 360,
        "wires": [
            [
                "f56a9981.77c8e8"
            ]
        ]
    },
    {
        "id": "890112c3.255d8",
        "type": "function",
        "z": "2f7524e8.daa9ec",
        "name": "Add a cookie",
        "func": "msg.cookies = { };\nmsg.cookies[\"demo-\"+(Math.floor(Math.random()*1000))] = Date.now();\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 410,
        "y": 340,
        "wires": [
            [
                "20fca5f2.9d78fa"
            ]
        ]
    },
    {
        "id": "3535dc19.dd9ba4",
        "type": "function",
        "z": "2f7524e8.daa9ec",
        "name": "Clear cookies",
        "func": "// Find demo cookies and clear them\nvar cookieNames = Object.keys(msg.req.cookies).filter(function(cookieName) { return /^demo-/.test(cookieName);});\nmsg.cookies = {};\n\ncookieNames.forEach(function(cookieName) {\n    msg.cookies[cookieName] = null;\n});\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 420,
        "y": 380,
        "wires": [
            [
                "20fca5f2.9d78fa"
            ]
        ]
    },
    {
        "id": "5e42bc96.3c8f34",
        "type": "http in",
        "z": "2f7524e8.daa9ec",
        "name": "",
        "url": "/hello-cookie/add",
        "method": "get",
        "swaggerDoc": "",
        "x": 220,
        "y": 340,
        "wires": [
            [
                "890112c3.255d8"
            ]
        ]
    },
    {
        "id": "146a99b3.b52676",
        "type": "http in",
        "z": "2f7524e8.daa9ec",
        "name": "",
        "url": "/hello-cookie/clear",
        "method": "get",
        "swaggerDoc": "",
        "x": 220,
        "y": 380,
        "wires": [
            [
                "3535dc19.dd9ba4"
            ]
        ]
    },
    {
        "id": "cbdcdb8d.4a18b8",
        "type": "change",
        "z": "89ce4fe7.c750f",
        "name": "Redirect to /ui",
        "rules": [
            {
                "t": "set",
                "p": "statusCode",
                "pt": "msg",
                "to": "302",
                "tot": "num"
            },
            {
                "t": "set",
                "p": "headers",
                "pt": "msg",
                "to": "{}",
                "tot": "json"
            },
            {
                "t": "set",
                "p": "headers.location",
                "pt": "msg",
                "to": "/ui",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 520,
        "y": 240,
        "wires": [
            [
                "30dd3282.3f428e"
            ]
        ]
    },
    {
        "id": "49639a53.8e4a34",
        "type": "ui_chart",
        "z": "89ce4fe7.c750f",
        "name": "",
        "group": "3f629a99.1e0526",
        "order": 0,
        "width": 0,
        "height": 0,
        "label": "chart",
        "chartType": "line",
        "legend": "false",
        "xformat": "HH:mm:ss",
        "interpolate": "linear",
        "nodata": "",
        "ymin": "",
        "ymax": "",
        "removeOlder": 1,
        "removeOlderPoints": "",
        "removeOlderUnit": "3600",
        "cutout": 0,
        "colors": [
            "#1f77b4",
            "#aec7e8",
            "#ff7f0e",
            "#2ca02c",
            "#98df8a",
            "#d62728",
            "#ff9896",
            "#9467bd",
            "#c5b0d5"
        ],
        "x": 490,
        "y": 740,
        "wires": [
            [
                "521fafea.59fdd"
            ],
            []
        ]
    },
    {
        "id": "64c6c6bb.667e48",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 580,
        "y": 340,
        "wires": [
            []
        ]
    },
    {
        "id": "be2a272.c36eed8",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 660,
        "wires": [
            [
                "5a5cc0d0.beac8"
            ]
        ]
    },
    {
        "id": "4176c55e.19a87c",
        "type": "function",
        "z": "89ce4fe7.c750f",
        "name": "generate random",
        "func": "msg.payload = Math.random()*100;\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 470,
        "y": 680,
        "wires": [
            [
                "1616f93a.0a5897",
                "49639a53.8e4a34"
            ]
        ]
    },
    {
        "id": "1616f93a.0a5897",
        "type": "debug",
        "z": "89ce4fe7.c750f",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "true",
        "x": 490,
        "y": 560,
        "wires": []
    },
    {
        "id": "5a5cc0d0.beac8",
        "type": "change",
        "z": "89ce4fe7.c750f",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "user",
                "pt": "msg",
                "to": "mike",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 290,
        "y": 640,
        "wires": [
            [
                "4176c55e.19a87c"
            ]
        ]
    },
    {
        "id": "7a9c2414.39290c",
        "type": "change",
        "z": "89ce4fe7.c750f",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "user",
                "pt": "msg",
                "to": "ted",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 290,
        "y": 460,
        "wires": [
            [
                "c4d1bc90.0b49b"
            ]
        ]
    },
    {
        "id": "7aeaec00.e632a4",
        "type": "inject",
        "z": "89ce4fe7.c750f",
        "name": "",
        "topic": "",
        "payload": "",
        "payloadType": "date",
        "repeat": "",
        "crontab": "",
        "once": false,
        "x": 100,
        "y": 700,
        "wires": [
            [
                "3b0763a5.fc417c"
            ]
        ]
    },
    {
        "id": "3b0763a5.fc417c",
        "type": "change",
        "z": "89ce4fe7.c750f",
        "name": "",
        "rules": [
            {
                "t": "set",
                "p": "user",
                "pt": "msg",
                "to": "ted",
                "tot": "str"
            }
        ],
        "action": "",
        "property": "",
        "from": "",
        "to": "",
        "reg": false,
        "x": 290,
        "y": 700,
        "wires": [
            [
                "4176c55e.19a87c"
            ]
        ]
    },
    {
        "id": "521fafea.59fdd",
        "type": "debug",
        "z": "89ce4fe7.c750f",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "false",
        "x": 640,
        "y": 720,
        "wires": []
    }
]
```