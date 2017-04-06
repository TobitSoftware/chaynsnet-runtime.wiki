## ChaynsWebLight JSON NativeCalls

### content
* [general](#general)
* [config object](#config-object)
* [result object](#result-object)
* [list of all JSONCalls](#list-of-all-jsoncalls)

----

### general
The  JSON NativeCalls are used to communicate with the environments like DavidClient or Clipinc.  
This is not the [JSON chaynsCalls docu](https://wiki.tobit.com/doku.php?id=produkte:chayns:chaynscalls).

```javascript
window.external.jsonCall(JSON.stringify(config));
```

----

### config object

| key             	|         type        	| description                                                	|
|-----------------	|:-------------------:	|------------------------------------------------------------	|
| action          	|        number       	| actionId                                                   	|
| value.callback  	|        string       	| path to callback function                                  	|
| value.id        	|        string      	| unique uuid (v1) that indentify the call instance in the callback 	|
| value.parameter 	| object(string: any) 	| contained in callback without modification                 	|
| value.data         	| object(string: any) 	| call specific data                                         	|

```json
{
  "action": 1,
  "value": {
    "callback": "path.callbackName",
    "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
    "parameter": {},
    "data": {}
  }
}
```

----

### result object

| key             	       |         type        	        | description                                                	                        |
|-------------------  |:-------------------------:   |------------------------------------------------------------	|
| id        	               | string       	                 | uuid that passed with config 	                                |
| parameter 	       | object(string: any)           | parameter property from config object                	        |
| data            	       | object(string: any)           | result data                                                                     	|
| status                    | object                            	| contains the status information (also on success)                |
| status.code           | number                   	| status enum                                      	                                |
| status.description | string 	                        | optional error descripion            	                                        |

```json
{
    "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
    "parameter": {},
    "data": {},
    "status":{
         "code": 1
     }
}
```

##### status enum
```json
{
  "Error": -2,
  "NotAvailable": -1,
  "Success": 1
}
```

----

### list of all JSONCalls
A list of all JSONCalls can be found at the [JSON NativeCalls List Wiki Page](./json-native-calls/json-native-calls-list).
