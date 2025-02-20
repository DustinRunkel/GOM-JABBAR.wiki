# Interface Design

At a minimum, when a testing session is initiated, an exchange of various metadata must take place. The first of which is an acknowledgment request to begin a session. It is important to note, communication device must be decided at compile time via a configuration file on the device. You cannot expect the device to talk via TCP if no TCP server has been established. 

## Test request message

Desktop to device data fields:

```
Desktop Message:
    Version (32-bit hex): The version of gom-jabbar the desktop is using
    Desktop ID: The desktops ID
``` 

```
Device Message:
   Version (32-bit hex): A value indicating the compatibility of the device and desktop versions, if a lower version, the desktop should downgrade the communication protocol 
   Device ID: A default device ID
```

Once compatibility has been established, an ID's have been traded, we can move to the next stage in communications, which is relaying the list of available tests, called the "Test manifest request".

```
Test Manifest:
   Test: 
      Name (string):
      UUID (32-bit hex): Unique identifier of the test
      ReturnType (string): Return type
      Severity (Enum): CRITICAL, HIGH, MEDIUM, or LOW
   Page(optional integer): Page number will be sent too much data is requested at once. 
```