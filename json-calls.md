## ChaynsWebLight native JSONCalls

### content
* [general](#general)
* [config object](#config-object)
* [result object](#result-object)
* [list of all JSONCalls](#list-of-all-jsoncalls)
* [deprecated native functions](#deprecated-native-functions)

----

### general
The JSONCalls are used to communicate with the environments like DavidClient or Clipinc.  
This is not the [JSON chaynsCalls docu](https://wiki.tobit.com/doku.php?id=produkte:chayns:chaynscalls).

```javascript
/* DavidClient Windows */
document.defaultView.external.jsonCall(config);
document.defaultView.external.callbackFunction(result);

/* DavidClient Mac */
window.external.jsonCall(config);
window.external.callbackFunction(result);

/* ClipInc */
document.defaultView.external.jsonCall(config);
document.defaultView.external.callbackFunction(result);
```

----

### config object

| key             	|         type        	| description                                                	|
|-----------------	|:-------------------:	|------------------------------------------------------------	|
| action          	|        number       	| actionId                                                   	|
| value.callback  	|        string       	| path to callback function                                  	|
| value.id        	|        number       	| unique id that indentify the call instance in the callback 	|
| value.parameter 	| object(string: any) 	| contained in callback without modification                 	|
| data            	| object(string: any) 	| call specific data                                         	|

```json
{
  "action": "1",
  "value": {
    "callback": "path.callbackName",
    "id": 1,
    "parameter": {},
    "data": {}
  }
}
```

----

### result object

| key             	       |         type        	        | description                                                	                        |
|-------------------  |:-------------------------:   |------------------------------------------------------------	|
| id        	               | number       	                 | unique id that passed with config 	                                |
| parameter 	       | object(string: any)           | parameter property from config object                	        |
| data            	       | object(string: any)           | result data                                                                     	|
| status                    | object                            	| only on error                                        	                                |
| status.code           | number                   	| status enum                                      	                                |
| status.description | string 	                        | optional error descripion            	                                        |

```json
{
    "id": 1,
    "parameter": {},
    "data": {},
    "status":{
         "code": 1,
         "description"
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
A list of all JSONCalls can be found at the [JSONCalls List Wiki Page](Jsoncalls-list).

----

#### deprecated native functions 
Used in older Versions of DavidClient and ClipInc.

##### document.defaultView.external (Clipinc)
* document.defaultView.external.chayns.getAccessToken();
* document.defaultView.external.chayns.setAccessToken(accessToken);
* document.defaultView.external.chayns.getKeyValue(key);
* document.defaultView.external.chayns.putKeyValue(key, value);
* document.defaultView.external.chayns.refreshDisplay();
* document.defaultView.external.window.close();
* document.defaultView.external.window.resizeTo(x, y);

##### document.parentWindow.external (David Windows)
* document.parentWindow.external.Chayns.GetAccessToken()
* document.parentWindow.external.Chayns.SetAccessToken(accessToken);
* document.parentWindow.external.Chayns.GetKeyValue(key);
* document.parentWindow.external.Chayns.PutKeyValue(key, value);
* document.parentWindow.external.Chayns.RefreshDisplay();
* document.parentWindow.external.Window.Close();
* document.parentWindow.external.Window.ResizeTo(x, y);
