# From-Zero-to-Embedded-Engineer
## Asynchronous & Event-Driven 
### 1. Asynchronous Programming
General Concept
Synchronous (Blocking): Traditionally, code executes in a synchronous manner. When you call a function, the CPU waits (idles) until that function completes before moving to the next task.

Asynchronous (Non-blocking): In contrast, asynchrony allows you to issue a command and immediately move on to other tasks. Once the initial job is finished, the system notifies you via a callback or interrupt.

In Embedded Programming
In Microcontrollers (MCUs), the CPU is typically much faster than peripherals like UART, I2C, or ADC.

The Issue (Synchronous): If you use a delay() function or wait for a UART transmission flag, the CPU becomes "blocked," making it unable to handle other critical tasks.

The Solution (Asynchronous): Peripherals are configured to operate independently (often using DMA or Interrupts). The CPU simply issues a "Send this data" command and then immediately returns to processing logic or reading other sensors.

### 2. Event-Driven Programming
General Concept
This is a programming paradigm where the program's execution flow is determined by Events: such as a button press, incoming sensor data, or a timer expiration.

Instead of using a massive while(1) loop to check everything (Polling), the system remains idle (or enters a low-power sleep mode) until an event occurs.

In Embedded Programming (Active Kernel - AK Model)
Your Bootcamp roadmap mentions the AK Kernel and Event-Driven systems. The structure typically includes:

Event Queue: A buffer that holds events waiting to be processed.

Event Loop: A continuous loop that checks the queue. If an event is present, it dispatches it to the appropriate Handler.

Tasks/FSM (Finite State Machine): Specific tasks that transition between states based on the received events.

### 3. The Relationship between Asynchronous and Event-Driven
In practical embedded systems (like the AK-mOS you are about to study), these two concepts go hand-in-hand:

Asynchrony is the Execution: You command a sensor to read data without waiting for it.

Event-Driven is the Response: Once the sensor finishes, it generates a "Data_Ready" Event. The event-driven system intercepts this message and triggers the corresponding Task to process the data.
