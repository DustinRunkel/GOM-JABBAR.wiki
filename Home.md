# Gom Jabbar Wiki

Here will we keep our design and architectural documents. 

# Intro

This project houses 2 repositories, one of them is for a desktop GUI. The other contains application code for a generic built-in-test manager for embedded devices.

This project solves the industry wide problem of having to homebrew self testing software by providing a generic interface to a low-code testing environment. This way testing can be rapidly, and dynamically designed, without having to recompile and re-flash device code. 

# Device Intro

The device is where some of the logic is going to take place. In our BSP(Board support package)/SDK, there are methods to access bare-metal hardware. These methods will be the methods under test, we are fortunate enough to have an SDK, but other people in the industry must write this themselves. There is little we can do to prevent this, as every board will be different and it will meet different needs. But, what we can do is lighten the burden of testing these methods on actual, by using some clever technical wizardry. 

At a basic level, GOM-JABBAR is taking what is already there, and exposing it to an endpoint for test. Because of some limitations of the language, and in order to avoid binary bloat, making a template class, and passing a function pointer to an element under test would be in order. Simply generating a test handler for every function at compile time would result in a file 2x as big. Which would hurt prospects for customers using a multi-boot solution, where more than one image must be squeezed on a tiny section of flash. 

# In Action

So, lets consider an example of the software in action. Let's say we have a register RPI_REG_0, and a function to read this register `int read_reg0()`. When a session begins, the gui will send a test manifest request, which will return methods of interest. The device might return `{ functions: { code: "1", name: "read_reg0", returnType: "int64" }  }` or something similar. The GUI will then inform the user of all the methods available for test. Meanwhile on the device a few things happen. A device heartbeat is initiated, that sends a ping to the GUI at a certain rate, indicating the device is powered and connected, and a testing session is active. At the same time a watchdog function is initiated. So, if a critical test fails, the device can reboot itself. If the result of reading RPI_REG_0 is a panic, the heartbeat stops, and the result of the error can be stored in NVMe, to be read when the watchdog restarts the device (or the test can be outright aborted). This allows the session to continue, or halt completely when the device stops sending heartbeat messages.

The GUI will handle the results of these functions, and compare them to nominal values provided by the user. The user can compare them against a constant value, chain method calls, via a drag n' drop interface. The GUI should also be able to show a run history, and the user should be able to run a previous run schedule, if desired. This develops a run schedule that can be saved and restored for later use. The run schedule should be in a universal file format, such as .csv or .xml. This way, the desktop application can run headless, and be used in a server-like remote environment. 

The GUI application should also be able to save nominal runs, and logs for later review.   