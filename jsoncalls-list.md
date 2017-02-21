<table dir="auto">
    <thead>
        <tr>
            <th style="text-align: center; width:15%">Name</th>
            <th style="text-align: center; width:7%">Action</th>
            <th style="width:68%">Example</th>
            <th style="width:10%">Note</th>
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
        "id": 0,
        "parameter": {},
        "data": {}
    }
}</pre>
    </td>
    <td>default result object.
        
    </td>
</tr><tr>
    <td style="text-align: center">setAccessToken</td>
    <td style="text-align: center">2</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 2,
    "value": {
        "callback": "path.callbackName",
        "id": 0,
        "parameter": {},
        "data": {
            "tobitAccessToken": "testToken"
        }
    }
}</pre>
    </td>
    <td>result object -> data.
        <pre lang="json">{
    "tobitAccessToken": "testToken"
}</pre>
    </td>
</tr><tr>
    <td style="text-align: center">getKeyValue</td>
    <td style="text-align: center">3</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 3,
    "value": {
        "callback": "path.callbackName",
        "id": 0,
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
}</pre>
    </td>
</tr><tr>
    <td style="text-align: center">setKeyValue</td>
    <td style="text-align: center">4</td>
    <td style="width:auto">
        <pre lang="json">{
    "action": 4,
    "value": {
        "callback": "path.callbackName",
        "id": 0,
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
        "id": 0,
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
        "id": 0,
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
        "id": 0,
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
        "id": 0,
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
</tr>
    </tbody>
</table>