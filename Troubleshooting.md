Log File
https://klippylyzer.github.io/




CAN Bus Troubleshooting

Run

sudo apt install can-utils 

you'll get a canbusload tool, you can then run 

canbusload -t can0@<your can bitrate> 

to monitor the actual load on the bus.	

	
	
canbusload -t can0@1000000

ip -details -statistics link show can0	