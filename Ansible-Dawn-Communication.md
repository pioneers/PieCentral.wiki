## Introduction and Overview

This page will detail how Runtime communicates with Dawn. The code is contained primarily in `Ansible.py`, with relative protos stored in [PieCentral/ansible-protos](https://github.com/pioneers/PieCentral/tree/master/ansible-protos). 

There are two forms of communication with Dawn: UDP and TCP. UDP is used for constant data transfer where it is not critical to not lose packets. TCP is used to send data where it is critical to not lose information. Communication with Dawn happens in three processes, which are spawned by `runtime.py`. These three processes are `UDPSendClass`, `UDPRecvCLass`, `TCPClass`. `UDPSendClass` spawns two threads, one for packaging and one for sending. `UDPRecvClass` does not spawn threads, and receives and unpackages in succession. `TCPClass` spawns two threads, one for sending and one for receiving.

See [Dawn Runtime Network Protocol] (https://github.com/pioneers/PieCentral/wiki/Dawn-Runtime-Network-Protocol) for specific networking details.

## Starting the Processes

All processes are started by `runtime.py` via the `spawn_process` function. Initially, on startup, only the `UDPRecvClass` class is spawned. This is because runtime needs to learn the IP of Dawn, and can only do so after receiving one packet. After determining the IP of Dawn and it is stored into `StateManager`, `BAD_EVENTS.NEW_IP` is triggered which now spawns `UDPSendClass` and `TCPClass`. Only one Dawn instance can be connected at a time. Whenever Dawn disconnects, `BAD_EVENTS.DAWN_DISCONNECTED` is triggered which terminates all the processes and then respawns just `UDPRecvClass`. This is the same as the initial state.     





