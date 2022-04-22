Two tricks were used to lower latency and variance of latency:

1. use `setserial` command 
Serial communication from an `ubuntu` PC to a `teensy` can go low latency via a software named `setserial`

run command: 
`sudo setserial /dev/ttyACM1 low_latency`
/dev/ttyACM1 is the device name of your teensy


2. add `os.nice(-20)` in `BMI_core_func` in `spiketag.realtime.BMI.py`
```python
    def BMI_core_func(self, gui_queue):
        '''
        A daemon process dedicated on reading data from PCIE and update
        the shared memory with other processors: shared_arr 

        This process func starts when self.start()
                          it ends with self.stop()
        '''
        os.nice(-20) # makes this process almost real-time priority
```

But then it requires `sudo` to run BMI experiment.