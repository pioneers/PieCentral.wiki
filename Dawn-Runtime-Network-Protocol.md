## Initial Configuration - 3 Total Connections, 2 UDP and 1 TCP

Dawn and Runtime initially in Idle State
Dawn sends Ansible.proto messages over UDP with IP address to Runtime at 20 Hz
Runtime receives Ansible.proto message, IP is saved, and starts sending Runtime.proto messages at 2Hz over UDP as the Heartbeat
In Connected Network State

Connection Initiation Order
[UDP] Dawn → Runtime on Port 1236
[UDP] Dawn ← Runtime on Port 1235
[TCP] Runtime ↔ Dawn on Port 1234

Console Logging
Runtime sends Notification.proto message over TCP to Dawn on port 1234
             
Copying Student Code Over
Student presses upload button and the Upload flag is currently toggled in Dawn
If Dawn not in logical idle state, Dawn errors
Dawn scps to Runtime file with 
Student code
Named Peripherals
Dawn sends NotificationMessage.proto over TCP on port 1234
Runtime receives uncorrupted scp file and sends NotificationMessage.proto over TCP back on port 1234
If Dawn does not receive any TCP message, waits 1 second and resends NotificationMessage at max 3 more times
If no response over TCP, Dawn errors out

Restarting the Robot
Same as initial configuration

Running and Stopping Student Code
To start student code, Dawn will send UDP messages on port 1236 with the robot state to either teleop or auto. Runtime will handle state change
Runtime’s UDP messages back on port 1235 will reflect the state change by changing robot state to teleop or auto respectively.
To stop student code, Dawn will send UDP messages on port 1236 with the robot state to idle. Runtime will handle state change
Runtime’s UDP messages back on port 1235 will reflect the state change by changing robot state to idle. 
E-Stop
Dawn sends message to Runtime -> EStop field toggled
Runtime sends all future UDP message to Dawn with EStop field toggled and handles E-STOP
Turn the robot off and on again to get out of E-Stop

Runtime Updates
Dawn SCP’s new files in a tarball over to file location determined by devops
Devops runs correct script to update runtime
Will then run initial configuration for Runtime

Logical States:
Idle
Used when the runtime is running and student code is not running, regardless if Dawn is connected
Runtime will continuously listen and receive on UDP port 1235
If Dawn is connected:
Runtime continues to send over sensor data over UDP on port 1236 with robot state set as idle
Dawn continues sends joystick data over UDP on port 1235 with robot state set as idle
Autonomous
Used when student wishes to run autonomous code. 
Dawn sends UDP messages to runtime on port 1235 with student code status as AUTO
Runtime sends back UDP messages to dawn on port 1236 with robot status as AUTO
TeleOp
Used when student wishes to run teleop code. 
Dawn sends UDP messages to runtime on port 1235 with student code status as TELEOP
Runtime sends back UDP messages to dawn on port 1236 with robot status as TELEOP
EStop
Used when student wishes to immediately stop all actions from the robot
Network States:
Idle → Connected → EStop




Runtime.proto - Proto for sending messages from Runtime to Dawn
syntax = "proto3";
message RuntimeData {
	enum State {
		STUDENT_CRASHED = 0;
		STUDENT_RUNNING = 1;
		STUDENT_STOPPED = 2;
		TELEOP = 3;
		AUTO = 4;
		ESTOP = 5;
		IDLE = 6;
	}
	message SensorData {
		string device_type = 1;
		string device_name = 2;
		float value = 3;
		uint64 uid = 4;
		uint32 int_device_type = 5; 
	}
	State robot_state = 1;
	repeated SensorData sensor_data = 2;
}

message TCPData {
	string console_output = 1;
}

