<a name="Overview"></a>
<br />
********************************************
## 1. Overview

[**OMA Lightweight M2M**](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0) (LWM2M) is a resource constrained device management protocol relies on [**CoAP**](https://tools.ietf.org/html/rfc7252). And **CoAP** is an application layer protocol that allows devices to communicate with each other RESTfully over the Internet.  

**coap-shepherd**, **coap-node** and **lwm2m-bs-server** modules aim to provide a simple way to build and manage a **LWM2M** machine network. 
* Server-side library: [**coap-shepherd**](https://github.com/PeterEB/coap-shepherd)
* Client-side library: [**coap-node**](https://github.com/PeterEB/coap-node)
* Bootstrap server library: **lwm2m-bs-server** (this module)
* [**A simple demo webapp**](https://github.com/PeterEB/quick-demo)

![coap-shepherd net](https://raw.githubusercontent.com/PeterEB/documents/master/coap-shepherd/media/lwm2m_net.png)  

### LWM2M Bootstrap Server: lwm2m-bs-server

* It is a **LWM2M** Bootstrap Server application framework running on node.js.  

<br />

#### Acronyms and Abbreviations

* **Server**: LWM2M Server (server running with [coap-shepherd](https://github.com/PeterEB/coap-shepherd))  
* **Client** or **Client Device**: LWM2M Client (machine running with [coap-node](https://github.com/PeterEB/coap-node))  
* **bsServer**: instance of BootstrapServer Class  
* **cnode**: instance of CoapNode Class  

<a name="Features"></a>
<br />
********************************************
## 2. Features

* Constrained Application Protocol (CoAP)  
* Based on [node-coap](https://github.com/mcollina/node-coap), a node.js CoAP client/server library  

<a name="Installation"></a>
<br />
********************************************
## 3. Installation

> $ npm install lwm2m-bs-server --save  

<a name="Usage"></a>
<br />
********************************************
## 4. Usage

This example shows how to start a bootstrap server and set a client bootstrap configuration after the server is ready:

```js
var bsServer = require('lwm2m-bs-server');

bsServer.on('ready', function () {
	console.log('Bootstrap server is ready.');

    bsServer.configure('node1', { 
        serverURI: 'coap://leshan.eclipse.org:5683',
        lifetime: 600
    }, function (err, data) {
        if (err)
            console.log(err);
        else 
            console.log(data + ' add a new config');
    });
});

bsServer.start(function (err) {
    if (err) 
        console.log(err);
});
```

<a name="bsServerClass"></a>
<br />
********************************************
## 5. Bootstrap Server Class

Exposed by `require('lwm2m-bs-server')`

* This class brings you a LWM2M Bootstrap Server. This document uses `bsServer` to denote the instance of this class. 

<a name="API_start"></a>
<br />
********************************************
### bsServer.start([callback])
Start the bsServer.  

**Arguments:**  

1. `callback` (_Function_): `function (err) { }`. Get called after starting procedure is done.  

**Returns:**  

* (none)

**Examples:** 

```js
bsServer.start(function (err) {
    console.log('server is started.');
});
```

<a name="API_stop"></a>
<br />
********************************************
### bsServer.stop([callback])
Stop the bsServer.

**Arguments:**  

1. `callback` (_Function_): `function (err) { }`. Get called after stopping procedure is done.  

**Returns:**  

* (none)

**Examples:** 

```js
bsServer.stop(function (err) {
    console.log('server stopped.');
});
```

<a name="API_list"></a>
<br />
********************************************
### bsServer.list([clientNames])
list client configurations on bsServer.  

**Arguments:**  

1. `clientNames` (_Array_): 

**Returns:**  

* (_Object_): client configurations. 

**Examples:** 

```js
// list all of client configurations.
bsServer.list();
/*
{
    'node1': {
        '0': {
            serverURI: 'coap://leshan.eclipse.org:5683',
            lifetime: 600
        },
        '1':{
            serverURI: 'coap://192.168.1.109:5683',
            lifetime: 240
        }
    },
    'node2': {
        '0': {
            serverURI: 'coap://192.168.1.108:5683',
            lifetime: 180
        }
    }
}
*/

// list the client configurations by clientName
bsServer.list('node1');
/*
{
    '0': {
        serverURI: 'coap://leshan.eclipse.org:5683',
        lifetime: 600
    },
    '1':{
        serverURI: 'coap://192.168.1.109:5683',
        lifetime: 240
    }
}
*/
```

<a name="API_configure"></a>
<br />
********************************************
### bsServer.configure(clientName, config[, callback])


**Arguments:**  

1. `clientName` (_String_): Client name.
2. `config` (_Object_): Information about a cliect configurations.

| Property              | Type    | Description                                             |
|-----------------------|---------|---------------------------------------------------------|
| 'serverURI'           | String  |               |
| 'securityMode'        | Number  |               |
| 'pubKeyId'            | Opaque  |               |
| 'serverPubKeyId'      | Opaque  |               |
| 'secretKey'           | Opaque  |               |
| 'smsSecurityMode'     | Number  |               |
| 'smsBindingKeyParam'  | Opaque  |               |
| 'smsBindingSecretKey' | Opaque  |               |
| 'lwm2mServerSmsNum'   | Number  |               |
| 'shortServerId'       | Number  |               |
| 'clientHoldOffTime'   | Number  |               |
| 'lifetime'            | Number  |               |
| 'defaultMinPeriod'    | Number  |               |
| 'defaultMaxPeriod'    | Number  |               |
| 'disableTimeout'      | Number  |               |
| 'notificationStoring' | Boolean |               |
| 'binding'             | String  |               |

3. `callback` (_Function_): `function (err) { }`. Get called after stopping procedure is done.  

**Returns:**  

* (none)

**Examples:** 

```js
var config = {
    serverURI: 'coap://192.168.1.110:5683',
    lifetime: 600,
    defaultMinPeriod: 10,
    defaultMaxPeriod: 300
};

bsServer.configure('node1', config, function (err, data) {
    if (err)
        console.log(err);
    else 
        console.log(data + ' add a new config');
});
```

<a name="API_remove"></a>
<br />
********************************************
### bsServer.remove([clientName[, configId[, callback]]])


**Arguments:**  

1. `clientName` (_String_): Client name.
2. `configId` (_Number_): `configId` is the config id when finding for a config in Client configurations.
3. `callback` (_Function_): `function (err) { }`. Get called after stopping procedure is done.  

**Returns:**  

* (none)

**Examples:** 

```js
// remove all of client configurations
bsServer.remove(function (err, data) {
    console.log('remove all of client configs');
});

// remove the client configurations by clientName
bsServer.remove('node1', function (err, data) {
    console.log('remove all configs of node1');
});

// remove the config by clientName
bsServer.remove('node2', 1, function (err, data) {
    console.log('remove node2 config 1');
});
```
<a name="EVT_bootstrapped"></a>
<br />
********************************************
### Event: 'bootstrapped'
`function (clientName) { }`
Fired when a client successfully bootstraps.  

<a name="EVT_error"></a>
<br />
********************************************
### Event: 'error'
`function (err) { }`
Fired when there is an error occurred.  


