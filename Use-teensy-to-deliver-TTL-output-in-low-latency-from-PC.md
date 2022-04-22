Serial communication from an `ubuntu` PC to a `teensy` can go low latency via a software named `setserial`

run command: 
`sudo setserial /dev/ttyACM1 low_latency`
/dev/ttyACM1 is the device name of your teensy