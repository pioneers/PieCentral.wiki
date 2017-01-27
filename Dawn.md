## State Container: [Redux](http://redux.js.org/) and [redux-saga](https://redux-saga.github.io/redux-saga/)
In short, Redux imagines all data will reside in a store, which basically an object (similar to Python dictionaries, Java Maps, Ruby Hashes). Actions are called to initiate changes, and reducers actually create the changes. redux-saga creates threads to deal better with asynchronous reducers.

### Actions

## Dawn - Runtime Communication
Current updates to the communication's protocol can be found in this [doc](https://docs.google.com/document/d/1zN5c_VyqbmLbXPO8RW_ODcLZ3kIE3QjsvbnsvyxSwtE/edit).

### Manual Communications: Student Code and Update Files
Due to complexities in guaranteeing file integrity, it has been resolved to use an SFTP implementation to deal with larger files. To do so, we currently use the [ssh2](https://github.com/mscdex/ssh2#api) package's [SFTP-streams](https://github.com/mscdex/ssh2-streams/blob/master/SFTPStream.md) implementation as it is relatively OS-independent.

### Background Communications
Currently, the main mechanism for background communication is through sockets created from the Node.js [Dgram (UDP)](https://nodejs.org/dist/latest-v6.x/docs/api/dgram.html) and [Net (TCP)](https://nodejs.org/dist/latest-v6.x/docs/api/net.html) modules. To reduce latency, most data will be passed as [Protocol Buffers](https://developers.google.com/protocol-buffers/docs/overview), implemented through the [protobuf.js](https://github.com/dcodeIO/ProtoBuf.js/wiki) package. This means that data, commonly represented as objects, will need to be converted to and from protobufs throughout the communication process; the current implementation can be found in [Ansible.js](https://github.com/pioneers/PieCentral/blob/master/dawn/main/ansible/Ansible.js). The schema for what is to be sent to and received from the robot is found in the [ansible-protos](https://github.com/pioneers/PieCentral/tree/master/ansible-protos) folder. Any changes made to this must be clearly communicated to all, as changes here will affect implementation on both Dawn and Runtime's sides.

## Testing and Linting
### [Chai](http://chaijs.com/) and [Mocha](https://mochajs.org/)
The Test-Driven Development framework for JavaScript, Mocha is used to test Dawn for edge cases. Chai is included to allow for greater flexibility on how to test items. We currently test various [actions](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/actions/test), or IPC messages, and [reducers](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/reducers/test), or state changes. It can be run through `make dawn-test` in the top dawn directory.

### [Fake Runtime](https://github.com/pioneers/PieCentral/blob/master/dawn/fake-runtime/FakeRuntime.js)
Given the high probability that there will be only one working test robot, Fake Runtime is created to test protocol and APIs. It tests to make sure both sides can decode and encode protobufs as defined [here](https://github.com/pioneers/PieCentral/tree/master/ansible-protos). It also tests how Dawn deals with different kinds of sensor data and message amount, with the latter customizable (SENDRATE measured in ms).

### [ESLint](http://eslint.org/)
To maintain code quality, Dawn uses ESLint to enforce good practices. In doing so, it will fail to compile one's work unless it is fully complaint with current rules, which is currently based off of AirBnb's [best practices](https://github.com/airbnb/javascript). Any modifications for the rules can be created in [.eslintrc](https://github.com/pioneers/PieCentral/blob/master/dawn/.eslintrc) or [.eslintignore](https://github.com/pioneers/PieCentral/blob/master/dawn/.eslintignore). Please try to minimize changes on these as extensive changes may negate the benefits of linting.