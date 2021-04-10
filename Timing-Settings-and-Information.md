### Init Delay
The delay from the mission starting to the offload system starting.

### Cycle Delay
Delay between cycles for the entire ZHC system.

### Check Delay
Delay between the offload system checking for units that are not offloaded. 

### Offload Delay
Time the offload system will take per group being offloaded to HCs. Lowering this will speed up the rate of offload to HCs. Please note that lowering this value too much may result in some issues such as naked units. This is the purpose of the Naked Unit Failsafe. The failsafe is not invulnerable though, and may result in some units not being caught still being naked.

### Emergency Offload Delay
Time the Emergency Offload System will take per group being offloaded to remaining HC. The Emergency Offload System will be triggered when a Zeus or HC that has units assigned to them disconnects/crashes.

### Rebalancing delay
Delay between HC rebalance cycles.
