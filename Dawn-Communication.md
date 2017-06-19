## With Runtime
### Uploading Student Code and Update Files
Due to complexities of file transfers, it has been resolved to use an outside SFTP implementation to deal with file uploads. To do so, we currently use the [ssh2](https://github.com/mscdex/ssh2#api) package's [SFTP-streams](https://github.com/mscdex/ssh2-streams/blob/master/SFTPStream.md) implementation as it is relatively OS-independent. All this systems requires is the IP address to the destination.

### Background Communications
Currently, the main mechanism for background communication is through sockets created from the Node.js [Dgram (UDP)](https://nodejs.org/dist/latest-v7.x/docs/api/dgram.html) and [Net (TCP)](https://nodejs.org/dist/latest-v7.x/docs/api/net.html) modules. To enforce typing and reduce data transfers, data will be passed as [Protocol Buffers](https://developers.google.com/protocol-buffers/docs/overview), implemented through the [protobuf.js](https://github.com/dcodeIO/ProtoBuf.js/wiki) package. This means that data, commonly represented as objects, will need to be converted to and from protobufs throughout the communication process; the current implementation can be found in [Ansible.js](https://github.com/pioneers/PieCentral/blob/master/dawn/main/ansible/Ansible.js). The schema for what is to be sent to and received from the robot is found in the [ansible-protos](https://github.com/pioneers/PieCentral/tree/master/ansible-protos) folder. Any changes made to this must be clearly communicated to all, as changes here will affect implementation on both Dawn and Runtime's sides.

## With Field Control
[LCM](https://lcm-proj.github.io/) is used as a guiding specification, and the implementation is based on [ws WebSockets library](https://github.com/websockets/ws) sending JSON back and forth on named channels to Field Control. Otherwise, treat it similarly to internal communications

## Internally
This will only deal with Main-Renderer communications. Component-Component communications will be under the explanation for Redux. Due to [Electron's](https://electron.atom.io/) roots in Chromium, it runs in the browser's main, renderer model. As a result, which process running a particular file does matter, with complications if both deal with the same file (i.e. `Constants.js`). In general, main-process deals with networking while renderer deals with logic and display.

### Renderer to Main
Sending information this way deals with Electron's [ipcMain](https://electron.atom.io/docs/api/ipc-main/) and [ipcRenderer](https://electron.atom.io/docs/api/ipc-renderer/) modules. Generally, this means using `ipcRenderer.send(<channel> [, info])` and `ipcMain.on(<channel>, (event, arg) => ...)`, where channel (for here) is the name of what you want to send (e.g. 'studentCodeStatus').

### Main to Renderer
Assuming only one renderer process (i.e. one window), then `RendererBridge` allows for the main process to imitate the renderer process. It does so by the [webContents](https://electron.atom.io/docs/api/web-contents/) module, using 'dispatch' as the channel name for which ipcRenderer in `sagas.js` can attach to. As such, regular Redux actions can be sent.