<table dir="auto">
    <thead>
        <tr>
            <th style="text-align: center;">name</th>
            <th style="text-align: center;">action</th>
            <th>example</th>
            <th>note</th>
        </tr>
    </thead>
    <tbody>
        <tr>
    <td style="text-align: center">getAccessToken</td>
    <td style="text-align: center">1</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 1,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {}
    }
}</pre>
    </td>
    <td>Needs to be a userToken.<br/> result object -> data
        <pre lang="json">{
    "tobitAccessToken": "testToken"
}</pre> </td>
</tr><tr>
    <td style="text-align: center">setAccessToken</td>
    <td style="text-align: center">2</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 2,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "tobitAccessToken": "testToken"
        }
    }
}</pre>
    </td>
    <td>The token is a renewToken.<br/> default result object.
         </td>
</tr><tr>
    <td style="text-align: center">getKeyValue</td>
    <td style="text-align: center">3</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 3,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "key": "myKey"
        }
    }
}</pre>
    </td>
    <td>result object -> data.
        <pre lang="json">{
    "value": "myValue"
}</pre> </td>
</tr><tr>
    <td style="text-align: center">setKeyValue</td>
    <td style="text-align: center">4</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 4,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "key": "myKey",
            "value": "myValue"
        }
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr><tr>
    <td style="text-align: center">refreshChaynsIdIcons</td>
    <td style="text-align: center">5</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 5,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {}
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr><tr>
    <td style="text-align: center">closeWindow</td>
    <td style="text-align: center">6</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 6,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {}
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr><tr>
    <td style="text-align: center">resizeWindow</td>
    <td style="text-align: center">7</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 7,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "x": 566,
            "y": 1200
        }
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr><tr>
    <td style="text-align: center">getSavedIntercomChats</td>
    <td style="text-align: center">8</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 8,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "itemId": "eyJhIjoiXFxcXHctdGpcXGRhdmlkXFxhcmNoaXZlXFx1c2VyXFwxMDAwNDAwMFxcaW4iLCJyIjo2NSwicyI6MzR9Cg=="
        }
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr><tr>
    <td style="text-align: center">setIntercomChatData</td>
    <td style="text-align: center">9</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 9,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "somedata": "asjhdajhsd",
            "moredata": "ddddddddddd"
        }
    }
}</pre>
    </td>
    <td><div style="margin-bottom: 5px;">default result object.</div> Everything in data you will get back with call 8 under data.Message.MessageData.intercom.data.more data.
         </td>
</tr><tr>
    <td style="text-align: center">download</td>
    <td style="text-align: center">10</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 10,
    "value": {
        "callback": "path.callbackName",
        "id": "b3546680-1ac2-11e7-b54f-e7385e90e951",
        "parameter": {},
        "data": {
            "url": "https://....",
            "name": "xyc.pdf"
        }
    }
}</pre>
    </td>
    <td>default result object.
         </td>
</tr>
    </tbody>
</table>

### How to update the table?
To update the table, use the [generateTableScript](./json-native-calls-generatetablescript).
Update the [generateTableScript wiki entrie](./json-native-calls-generatetablescript) and executes the script after that in the chrome console. Then replace the content of this entrie with your clipboard.