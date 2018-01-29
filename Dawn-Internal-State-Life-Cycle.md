## Background
Due to [Electron's](https://electronjs.org/) roots in Chromium, it runs with the standard browser process model: a main process, to handle windows, and renderer processes, to actual handle display. For Dawn, the main process handles program start and networking; the single renderer handles everything else. A consequence of this two-process system is that which process running a particular file does matter, with complications if both deal with the same file (i.e. `Constants.js`).

Dawn likes to keep state within each [React component](https://reactjs.org/docs/react-component.html) to minimize overhead; state involving multiple components/files is handled by [Redux](https://redux.js.org/). 

## Main to Renderer
*See Electron's [webContents](https://electronjs.org/docs/api/web-contents) module, [Redux-Saga](https://redux-saga.js.org/)*

The `reduxDispatch` function in `RendererBridge.js` allows the main process to send Redux messages to the renderer process (Specifically to Redux-Saga's `ansibleSaga` function).

## Renderer to Main
*See Electron's [ipcMain](https://electronjs.org/docs/api/ipc-main), [ipcRenderer](https://electronjs.org/docs/api/ipc-renderer), [remote](https://electronjs.org/docs/api/remote), and [webContents](https://electronjs.org/docs/api/web-contents) modules*

Generally, this means using `ipcRenderer.send(<channel> [, info])` and `ipcMain.on(<channel>, (event, arg) => ...)`, where channel (for here) is the name of what you want to send (e.g. 'studentCodeStatus').

