## Development

#### Installation
1. Clone this repository
2. Run <code>npm i</code>


#### DevServer
1. Run <code>npm start</code> to fire up the dev server
2. Open `http://localhost:7070`

#### Building
Use `npm run build` to build the project in production.

Use `npm run build:qa` to build the project with source-maps in qa.

#### Debug functions
Debug functions could be found under `window.cwl`.

```javascript
window.cwl = {
    ConsoleLogger: {
        LEVELS, // ENUM
        setLevel // Function takes LEVELS ENUM
    },
    ENV, // ENUM
    changeEnv, // Function takes ENV ENUM
    TAPPIDS, // ENUM with selected TappIds
    loadTapp // Function takes TappIds 
};
```