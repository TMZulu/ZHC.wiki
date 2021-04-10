# Emergency Offload
Emergency offload is a system in ZHC designed to potentially save or at least mitigate the impact on the server from a HC or Zeus disconnecting with units assigned to it. 

In the instance of a disconnection, all the AI owned by client will be dumped to the server for it to handle processing. In the event of this, this system will immediately stop everything and start to offload all of the dropped AI to HCs in order to prevent a potential crash.
