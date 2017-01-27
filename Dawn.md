
## Dawn - Runtime Communication
Currently, the main mechanism for most communication is through sockets created from the Node.js [Dgram (UDP)](https://nodejs.org/dist/latest-v6.x/docs/api/dgram.html) and [Net (TCP)](https://nodejs.org/dist/latest-v6.x/docs/api/net.html) packages.

## Testing and Linting
### [Chai](http://chaijs.com/) and [Mocha](https://mochajs.org/)
The Test-Driven Development framework for JavaScript, Mocha is used to test Dawn for edge cases. Chai is included to allow for greater flexibility on how to test items. We currently test various [actions](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/actions/test), or IPC messages, and [reducers](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/reducers/test), or state changes. It can be run through `make dawn-test` in the top dawn directory.

### [Fake Runtime](https://github.com/pioneers/PieCentral/blob/master/dawn/fake-runtime/FakeRuntime.js)
Given the high probability that there will be only one working test robot, Fake Runtime is created to test protocol and APIs. It tests to make sure both sides can decode and encode protobufs as defined [here](https://github.com/pioneers/PieCentral/tree/master/ansible-protos). It also tests how Dawn deals with different kinds of sensor data and message amount, with the latter customizable (SENDRATE measured in ms).

### [ESLint](http://eslint.org/)
To maintain code quality, Dawn uses ESLint to enforce good practices. In doing so, it will fail to compile one's work unless it is fully complaint with current rules, which is currently based off of AirBnb's [best practices](https://github.com/airbnb/javascript). Any modifications for the rules can be created in [.eslintrc](https://github.com/pioneers/PieCentral/blob/master/dawn/.eslintrc) or [.eslintignore](https://github.com/pioneers/PieCentral/blob/master/dawn/.eslintignore). Please try to minimize changes on these as extensive changes may negate the benefits of linting.