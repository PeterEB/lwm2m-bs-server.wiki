<a name="Overview"></a>
<br />
********************************************
## 1. Overview

[**OMA Lightweight M2M**](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0) (LWM2M) is a resource constrained device management protocol relies on [**CoAP**](https://tools.ietf.org/html/rfc7252). And **CoAP** is an application layer protocol that allows devices to communicate with each other RESTfully over the Internet.  

**coap-shepherd**, **coap-node** and **lwm2m-bs-server** modules aim to provide a simple way to build and manage a **LWM2M** machine network. 

![coap-shepherd net](https://raw.githubusercontent.com/PeterEB/documents/master/coap-shepherd/media/lwm2m_net.png)  

### LWM2M Client: coap-node

* It is an implementation of LWM2M Client managed by a **coap-shepherd** Server.
* It follows most parts of **LWM2M** specification to meet the requirements of a machine network and devices management.
* It uses [smartobject](https://github.com/PeterEB/smartobject) as its fundamental of resource organizing on devices. **smartobject** can help you create smart objects with IPSO data model, and it also provides a scheme to help you abstract your hardware into smart objects. You may like to use **smartobject** to create many plugins for your own hardware or modules, i.e., temperature sensor, humidity sensor, light control. Here is a [tutorual of how to plan resources](https://github.com/PeterEB/smartobject/blob/master/docs/resource_plan.md) with smartobject.

<br />

#### Acronyms and Abbreviations

* **Server**: LWM2M Server (server running with [coap-shepherd](https://github.com/PeterEB/coap-shepherd))  
* **Client** or **Client Device**: LWM2M Client (machine running with [coap-node](https://github.com/PeterEB/coap-node))  
* **Bootstrap Server**: LWM2M Bootstrap Server (bootstrap server running with [lwm2m-bs-server](https://github.com/PeterEB/lwm2m-bs-server))
* **cnode**: instance of CoapNode Class  

<a name="Features"></a>
<br />
********************************************
## 2. Features

* Constrained Application Protocol (CoAP)  
* Based on [node-coap](https://github.com/mcollina/node-coap), a node.js CoAP client/server library  
* CoAP services at machine node is off-the-shelf  
* Hierarchical data model in Smart-Object-style (IPSO) let you easily create Resources on the Client Device  
* Client/server interaction through LWM2M-defined interfaces  

<a name="Installation"></a>
<br />
********************************************
## 3. Installation

> $ npm install coap-node --save

<a name="Usage"></a>
<br />
********************************************
## 4. Usage

Client-side example (the following example is how you use `coap-node` on a machine node):

* Step 1: Resources initialzation.
```js
var SmartObject = require('smartobject');

// initialize Resources that follow IPSO definition
var so = new SmartObject();

// initialize your Resources
// oid = 'temperature', iid = 0
so.init('temperature', 0, {
    sensorValue: 21,
    units: 'C'
});

// oid = 'lightCtrl', iid = 0
so.init('lightCtrl', 0, {
    onOff: false
});
```

* Step 2: Client device initialzation.
```js
var CoapNode = require('coap-node');

// Instantiate a machine node with a client name and your smart object
var cnode = new CoapNode('my_first_node', so);

cnode.on('registered', function () {
    // If the registration procedure completes successfully, 'registered' will be fired

    // after registered, start your application
});

// register to a Server with its ip and port
cnode.register('192.168.0.77', 5683, function (err, rsp) {
    console.log(rsp);      // { status: '2.05' }
});
```

Server-side example (please go to [coap-shepherd](https://github.com/PeterEB/coap-shepherd) document for details):

```js
var cnode = cserver.find('my_first_node');

cnode.read('/temperature/0/sensorValue', function (err, rsp) {
    console.log(rsp);      // { status: '2.05', data: 21 }
});

cnode.write('/lightCtrl/0/onOff', true, function (err, rsp) {
    console.log(rsp);      // { status: '2.04' }
});
```

<a name="CoapNodeClass"></a>
<br />
********************************************
## 5. CoapNode Class
Exposed by `require('coap-node')`.  
  
* An instance of this class is denoted as **cnode** in this document. Configurations of connection are read from the `config.js` file in the `lib` folder of the module.  

<a name="API_CoapNode"></a>
<br />
********************************************
### new CoapNode(clientName, so[, devAttrs])
Create a new instance of CoapNode class.

**Arguments:**  

1. `clientName` (_String_): Name of the Client Device, it should be unique in the network.  
2. `so` (_Object_): An smart object that holds all Resources on the device. This object should be an instance of the [SmartObject](https://github.com/PeterEB/smartobject) class.
3. `devAttrs` (_Object_): Attributes of the Device. The following table shows the details of each property within devAttrs.  

    |  Property      | Type   | Required | Description |
    |----------------|--------|----------|-------------|
    |  lifetime      | Number | optional | Registration will be removed by the server if a new registration or update from cnode is not received within `lifetime` seconds. Default is 86400 (seconds) |
    |  version       | String | optional | Minimum supported LWM2M version                                                                                                                             |
    |  manuf         | String | optional | Manufacturer name                                                                                                                                           |
    |  model         | String | optional | Model name                                                                                                                                                  |
    |  serial        | String | optional | Serial Number                                                                                                                                               |
    |  devType       | String | optional | Type of the device                                                                                                                                          |
    |  firmware      | String | optional | Current firmware version of the device                                                                                                                      |
    |  hwVer         | String | optional | Current hardware version of the device                                                                                                                      |
    |  swVer         | String | optional | Current software version of the device                                                                                                                      |
    |  availPwrSrc   | Number | optional | Power source. (0: DC power; 1: Internal Battery; 2: External Battery; 4: Power over Ethernet; 5: USB; 6: AC power; 7: Solar                                 |
    |  pwrSrcVoltage | Number | optional | Present voltage for Available Power Sources                                                                                                                 |

**Returns:**  

* (_Object_): cnode.

**Examples:** 

```js
var CoapNode = require('coap-node'),
    SmartObject = require('smartobject');

var so = new SmartObject();

so.init('temperature', 0, {
    sensorValue: 21,
    units: 'C'
});

var cnode = new CoapNode('foo_name', so, {
    lifetime: 60000,
    version: 'v1.0.0'
});
```

<a name="API_getSmartObject"></a>
<br />
********************************************
### getSmartObject()
Get SmartObject on the cnode. You can access its Resources with [read](https://github.com/PeterEB/smartobject#API_read)/[write](https://github.com/PeterEB/smartobject#API_write)/[exec](https://github.com/PeterEB/smartobject#API_exec) methods provided by SmartObject class. 

**Arguments:**  

1. none

**Returns:**  

* (_Object_): SmartObject.

**Examples:** 

```js
var so = cnode.getSmartObject();

so.read('temperature', 0, 'sensorValue', function (err, data) {
    if (!err)
        console.log(data);  // 21
});

so.write('humidity', 1, 'sensorValue', 15.4, function (err, data) {
    if (!err)
        console.log(data);  // 15.4
});
```

<a name="API_configure"></a>
<br />
********************************************
### configure(ip, port[, opts])


**Arguments:**  

1. `ip` (_String_): Server ip address.  
2. `port` (_String_ | _Number_): Server port.  
3. `opts` (_Object_): The options with possible properties given in the following table.

| Property   | Type   | Description                                             |
|------------|--------|---------------------------------------------------------|
| 'lifetime' | Number | Specify the lifetime of the registration in seconds.    |
| 'pmax'     | Number | The default value the LwM2M Client should use for the Maximum Period of an Observation in the absence of this parameter being included in an Observation. |
| 'pmin'     | Number | The default value the LwM2M Client should use for the Minimum Period of an Observation in the absence of this parameter being included in an Observation. |

**Returns:**  

* (_Number_): Short Server Id.

**Examples:** 

```js
coapNode.configure('192.168.1.113', 5683, {
    lifetime: 600,
    pmax: 30,
    pmin: 1
});

coapNode.configure('leshan.eclipse.org', 5683, {
    lifetime: 300
});
```

<a name="API_bootstrap"></a>
<br />
********************************************
### bootstrap(ip, port[, callback])
Send a Bootstrap request to the Bootstrap Server. The Bootstrap Server will configure some Resources of the Bootstrap Information. When finished, cnode will fire a `bootstrapped` event. After successfully bootstrapped, cnode will register the configured Servers.

**Arguments:**  

1. `ip` (_String_): Bootstrap Server ip address.  
2. `port` (_String_ | _Number_): Bootstrap Server port. 
3. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.04', '4.00' and '4.08'.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('bootstrapped', function () {
    console.log('cnode bootstrap finished');
});

cnode.bootstrap('leshan.eclipse.org', 5783, function (err, rsp) {
    console.log(rsp);   // { status: '2.04' }
});
```

<a name="API_registerAllCfg"></a>
<br />
********************************************
### registerAllCfg([callback])
Send a register request to Servers that has been configured by `configure()` or the Bootstrap Server. When succeeds, cnode will fire a `registered` event and a `login` event. After successfully register, cnode will select a free UDP port to communicate with the Server.

**Arguments:**  

1. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.01', '2.04', '4.00', '4.04', '4.05', '4.08' and '5.00'.
    * `rsp.data` (_Array_): The details of each server response.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('registered', function () {
    console.log('cnode registered to the Server');
});

cnode.registerAllCfg(function (err, rsp) {
    console.log(rsp);   // { status: '2.01', data: 
                        //     [ { shortServerId: 2, status: '2.01' }
                        //       { shortServerId: 3, status: '2.01' } ]
                        // }
});
```

<a name="API_register"></a>
<br />
********************************************
### register(ip, port[, callback])
Send a register request to the Server. When succeeds, cnode will fire a `registered` event and a `login` event. After successfully register, cnode will select a free UDP port to communicate with the Server.

**Arguments:**  

1. `ip` (_String_): Server ip address.  
2. `port` (_String_ | _Number_): Server port.  
3. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.01', '2.04', '4.00', '4.04', '4.05', '4.08' and '5.00'.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('registered', function () {
    console.log('cnode registered to the Server');
});

cnode.register('127.0.0.1', 5683, function (err, rsp) {
    console.log(rsp);   // { status: '2.01' }
});
```

<a name="API_deregister"></a>
<br />
********************************************
### deregister([callback])
Send a deregister request to the Server. The Server will remove the cnode from the registry. When succeeds, cnode will fire a `deregistered` event and a `logout` event. 

**Arguments:**  

1. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.02', '4.04', '4.08' and '5.00'.
    * `rsp.data` (_Array_): The details of each server response.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('deregistered', function () {
    console.log('cnode deregistered form the Server');
});

cnode.deregister(function (err, rsp) {
    console.log(rsp);   // { status: '2.02', data: 
                        //     [ { shortServerId: 2, status: '2.02' }
                        //       { shortServerId: 3, status: '2.02' } ]
                        // }
});
```

<a name="API_update"></a>
<br />
********************************************
### update(attrs[, callback])
Set device attributes of the cnode and send an update request to the Server. After each successfully update, cnode will change the Client UDP port that communicate with the Server.

**Arguments:**  

1. `attrs` (_Object_): Device attributes.  

    |  Property  | Type   | Required |
    |------------|--------|----------|
    | lifetime   | Number | optional | 
    | version    | String | optional |

2. `callback` (_Function_): `function (err, rsp) { }`. Get called after the Server accomplishes the update. `rsp` is the response object with a status code to tell whether this operation is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.00', '2.04', '4.00', '4.04', '4.08' and '5.00'.
    * `rsp.data` (_Array_): The details of each server response.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.update({ lifetime: 12000 }, function (err, rsp) {
    console.log(rsp);   // { status: '2.04', data: 
                        //     [ { shortServerId: 2, status: '2.04' }
                        //       { shortServerId: 3, status: '2.04' } ]
                        // }
});
```

<a name="API_checkout"></a>
<br />
********************************************
### checkout([duration, ][callback])
Send a checkout request to inform the Server that this cnode is going to sleep. When succeeds, cnode will fire a `logout` event. 

* After received a successful acknowledgement, device can use power saving mode, or even power off.
* If cnode checks out with a given duration, for example 300 seconds, the Server knows this cnode is going to sleep and expects that this cnode will wake up and check in at 300 seconds later. If cnode does not check in, the Server will take it as an offline Client.
* If cnode checks out without the duration, the Server knows this cnode is going to sleep but has no idea about when it will wake up and check in again. The Server will always take it as a sleeping Client, until cnode check in.
* Note: After successfully checkout, cnode will not only stop reporting but also clear all the report settings. The Server should re-issue the observeReq(), when the Client goes online again, if needed.

**Arguments:**  

1. `duration` (_Number_): How many seconds from now that this cnode will check in again. 

2. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.04', '4.04', '4.08' and '5.00'.
    * `rsp.data` (_Array_): The details of each server response.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('logout', function () {
    console.log('cnode has logged out from the network.');
});

cnode.checkout(30, function (err, rsp) {
    console.log(rsp);   // { status: '2.04', data: 
                        //     [ { shortServerId: 2, status: '2.04' }
                        //       { shortServerId: 3, status: '2.04' } ]
                        // }
});
```

<a name="API_checkin"></a>
<br />
********************************************
### checkin([callback])
Send a checkin request to inform the Server that this cnode wake up from sleep. When succeeds, cnode will fire a `login` event. 

**Arguments:**  

1. `callback` (_Function_): `function (err, rsp) { }`, where `rsp` is the response object with a status code to tell whether this request is successful.  

    * `rsp.status` (_String_): [Status code](#StatusCode) of the response. Possible status code is '2.04', '4.04', '4.08' and '5.00'.
    * `rsp.data` (_Array_): The details of each server response.

**Returns:**  

* (none)

**Examples:** 

```js
cnode.on('login', function () {
    console.log('cnode has logged in the network.');
});

cnode.checkin(function (err, rsp) {
    console.log(rsp);   // { status: '2.04', data: 
                        //     [ { shortServerId: 2, status: '2.04' }
                        //       { shortServerId: 3, status: '2.04' } ]
                        // }
});
```
<a name="EVT_bootstrapped"></a>
<br />
********************************************
### Event: 'bootstrapped'
`function () { }`
Fired when the cnode successfully bootstraps to the Bootstrap Server.  

<a name="EVT_registered"></a>
<br />
********************************************
### Event: 'registered'
`function () { }`
Fired when the cnode successfully registers to the Server.  

<a name="EVT_deregistered"></a>
<br />
********************************************
### Event: 'deregistered'
`function () { }`
Fired when the cnode successfully deregisters from the Server.  

<a name="EVT_login"></a>
<br />
********************************************
### Event: 'login'
`function () { }`
Fired when the cnode connects and login to the Server successfully.  

<a name="EVT_logout"></a>
<br />
********************************************
### Event: 'logout'
`function () { }`
Fired when the cnode disconnects and logout from the Server successfully.  

<a name="EVT_offline"></a>
<br />
********************************************
### Event: 'offline'
`function () { }`
Fired when the cnode loses its connection to the Server.  

<a name="EVT_reconnect"></a>
<br />
********************************************
### Event: 'reconnect'
`function () { }`
Fired when the cnode starts to reconnect to the Server..  

<a name="EVT_announce"></a>
<br />
********************************************
### Event: 'announce'
`function (msg) { }`
Fired when there is an announce from the Server.  

* msg (_String_): the announce messages.

<a name="EVT_error"></a>
<br />
********************************************
### Event: 'error'
`function (err) { }`
Fired when there is an error occurred.  

<a name="StatusCode"></a>
<br />
********************************************
## 5. Status Code

|  Code  | Status                | Description                                                                 |
|--------|-----------------------|-----------------------------------------------------------------------------|
| '2.00' | OK                    | Everything is fine                                                          |
| '2.01' | Created               | The Server accepted this creating request successfully                      |
| '2.02' | Deleted               | The Server accepted this deleting request successfully                      |
| '2.04' | Changed               | The Server accepted this writing request successfully                       |
| '4.00' | Bad Request           | There is an unrecognized attribute/parameter within the request message     |
| '4.04' | Not Found             | This cnode has not register on the Server                                   |
| '4.05' | Method Not Allowed    | If the Server not allowed for registration, then you will get this response |
| '4.08' | Timeout               | Request timeout                                                             |
| '5.00' | Internal Server Error | The Server has some trouble                                                 |
