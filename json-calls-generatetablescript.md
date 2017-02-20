```javascript
const getWrapper = (body) => (
    `<table dir="auto">
    <thead>
        <tr>
            <th style="text-align: center; width:15%">Name</th>
            <th style="text-align: center; width:7%">Action</th>
            <th style="width:68%">Example</th>
            <th style="width:10%">Note</th>
        </tr>
    </thead>
    <tbody>
        ${body}
    </tbody>
</table>`
);

const getRow = ({name, action, data = {}, note = {}}) => (
    `<tr>
    <td style="text-align: center">${name}</td>
    <td style="text-align: center">${action}</td>
    <td style="width:auto">
        <pre lang="json">${JSON.stringify({
        "action": action,
        "value": {
            "callback": "path.callbackName",
            "id": 0,
            "parameter": {},
            "data": data
        }
    }, null, 4)}</pre>
    </td>
    <td>${note.text || ''}
        ${note.json ? `<pre lang="json">${JSON.stringify(note.json, null, 4)}</pre>` : ''}
    </td>
</tr>`
);


const outputTable = (config) => {
    const rows = config.map(itemConfig => getRow(itemConfig));

    console.log(getWrapper(rows.join('')));
};

const config = [
    {
        name: 'getAccessToken',
        action: 1,
        data: {},
        note: {
            text: 'default result object.'
        }
    },
    {
        name: 'setAccessToken',
        action: 2,
        data: {
            tobitAccessToken: 'testToken'
        },
        note: {
            text: 'result object - data.',
            json: {
                    tobitAccessToken: 'testToken'                
            }
        }
    }
];

outputTable(config);
```