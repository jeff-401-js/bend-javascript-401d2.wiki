The buffer module in Node.Js provides a way to handle streams of binary data.  The buffer object is a global object and not necessary to import to use.

When moving data around it is with the intention of doing something with it.  The amount that can be processed at any given time is limited so if more data is given than can be readily processed it needs somewhere to wait.  There is also a minimum amount that can be processed so if too little was given then it needs to wait for enough to arrive to be processed.  So the waiting area is what is called the buffer.

The buffer is a physical memory location usually somewhere in your RAM.  The reading uses the analogy of a bus station for what is taking place inside the buffer.  The passengers (data) arrive at different times and in different quantities to the station.  When a bus is loaded with passengers (data) it is then sent off on its trip and the next bus is ready to be loaded up.

The buffer doesn't control the speed or time of the incoming data but it does function as a place to collect it and control the flow that will be then sent on for processing.