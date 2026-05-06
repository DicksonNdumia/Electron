```
 on this day I just came across Electron.js A web Framework used to create cross platform desktop application using:
JavaScript,
HTML,
CSS.

```

#### Installation procedure
> the  entry point should be main.js this will run the code.
````Bash
   npm init
````

### Installing of Electron Dependencies
To install the electron this generates the package.json file and the package-lock.json
```Bash
npm install electron --save-dev
```

``` json

{
  "name": "my-electron-app",
  "version": "1.0.0",
  "description": "Hello World!",
  "main": "main.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Dickson Nduia",
  "license": "MIT",
  "devDependencies": {
    "electron": "23.1.3"
  }
}
```

```js
console.log("Hello From Electron")
```


This command will tell the Electron executable to look for the main script in the current directory 
and run it in dev mode.
To execute this script, add electron . to the start command in the scripts field of my package.json.

```json
{
  "name": "my-electron-app",
  "version": "1.0.0",
  "description": "Hello World!",
  "main": "main.js",
  "scripts": {
    "start": "electron .",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "Jane Doe",
  "license": "MIT",
  "devDependencies": {
    "electron": "23.1.3"
  }
}
```

### Running The application
```Bash
npm run start
```

### then Created a simple HTML document

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8"/>
    <!-- https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP -->
    <meta
            http-equiv="Content-Security-Policy"
            content="default-src 'self'; script-src 'self'"
    />
    <meta
            http-equiv="content-security-policy"
            content="default-src 'self'; script-src 'self'"
    />
    <title>Hello from Electron renderer!</title>
</head>
<body>
<h1>Hello from Electron renderer!</h1>
<p>👋</p>
</body>
</html>
```

### Loading up the HTML to create the desktop window

```js
const { app, BrowserWindow } = require("electron/main");

const createWindow = () => {
    const win = new BrowserWindow({
        title: "Hello",
        width: 800,
        height: 600,
    });

    win.loadFile("index.html");
};

app.whenReady().then(() => {
    createWindow();

    app.on("activate", () => {
        if (BrowserWindow.getAllWindows().length === 0) {
            createWindow();
        }
    });
});

app.on("window-all-closed", () => {
    if (process.platform !== "darwin") {
        app.quit();
    }
});

```


###  Debugging from VS Code
this involves creating a .vscode folder and launch.json
```json
{
  "version": "0.2.0",
  "compounds": [
    {
      "name": "Main + renderer",
      "configurations": ["Main", "Renderer"],
      "stopAll": true
    }
  ],
  "configurations": [
    {
      "name": "Renderer",
      "port": 9222,
      "request": "attach",
      "type": "chrome",
      "webRoot": "${workspaceFolder}"
    },
    {
      "name": "Main",
      "type": "node",
      "request": "launch",
      "cwd": "${workspaceFolder}",
      "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron",
      "windows": {
        "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron.cmd"
      },
      "args": [".", "--remote-debugging-port=9222"],
      "outputCapture": "std",
      "console": "integratedTerminal"
    }
  ]
}
```

Electron applications are set up using npm packages. The Electron executable
is installed in devDependencies and run via scripts in package.json.

Electron runs the JavaScript entry point defined in the "main" field.
This file controls the main process, which:
- Manages the app lifecycle
- Creates native windows
- Handles system-level operations

Renderer processes handle the UI.
They behave like web pages and can load:
- Local HTML files
- Remote URLs

Next step: Learn how to enable secure communication between
the main process and renderer process.


### Preload
To bridge Electron's different process types together, 
we will need to use a special script called a preload.
- Add a new preload.js script that exposes selected properties of Electron's process.
versions object to the renderer process in a versions global variable.

```js
const { contextBridge } = require('electron')

contextBridge.exposeInMainWorld('versions', {
  node: () => process.versions.node,
  chrome: () => process.versions.chrome,
  electron: () => process.versions.electron
  // we can also expose variables, not just functions
})
```

```js
main.js

const { app, BrowserWindow } = require('electron')

const path = require('node:path')

const createWindow = () => {
  const win = new BrowserWindow({
    width: 800,
    height: 600,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js')
    }
  })

  win.loadFile('index.html')
}

app.whenReady().then(() => {
  createWindow()
})
```