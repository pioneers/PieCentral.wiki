
## Testing
### [Chai](http://chaijs.com/)
The Test-Driven Development framework for JavaScript, Chai is used to test Dawn for edge cases. It currently tests various [actions](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/actions/test), or IPC messages, and [reducers](https://github.com/pioneers/PieCentral/tree/master/dawn/renderer/reducers/test), or state changes. It can be run through `make dawn-test` in the top dawn directory. 
### [Fake Runtime](https://github.com/pioneers/PieCentral/blob/master/dawn/fake-runtime/FakeRuntime.js)
Given the high probability that there will be only one working test robot, Fake Runtime is created to test protocol and APIs. It tests to make sure both sides can decode and encode protobufs as defined [here](https://github.com/pioneers/PieCentral/tree/master/ansible-protos). It also tests how Dawn deals with different kinds of sensor data and message amount, with the latter customizable (SENDRATE measured in ms).