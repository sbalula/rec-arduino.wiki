> Find/Replace all `?` with the protocol number, where `?` must be a positive integer. Do not skip numbers

1) Add a file named `p?.h` according to the following model:
```Cpp
//Protocol ? class


//Defining every function is opcional, as they can be defined as common for all protocols
//Defining them here will override the default only for this protocol

extern class P?: public proto {
  public:
    void stopping() {
      if (DEBUG) Serial.println("?_stopping");
    }

    void configuring() {
      if (DEBUG) Serial.println("?_configuring");
    }

    void starting() {
      if (DEBUG) Serial.println("?_starting");
    }

    void started() {
      if (DEBUG) Serial.println("?_started");
    }
} PP?;
```
2) Change the value of `NPROTOCOLS` in `user_define.h` for the appropriate number (number of diferent protocols used in the experiment).
```
#define NPROTOCOLS ?
```


3) Write the intended code within the following functions:
- `stopping()`
  This function shall include the code needed for the experiment to safely stop.
- `configured()`
  Where the experiment is to become ready for the starting command.
- `starting()`
  Start of the protocol.
- `started()`
  This function starts after starting() has been completed and shall be used for the transmission of data.

> If one of the above functions is to be used in several protocols, consider defining it at `pdefault.h`.
In this case clear the references to this functions at `p?.h`.

4) When you think the code has been fully tested, turn off debug mode at `user_define.h`
```C
#define DEBUG 0 //1 for ON, 0 for OFF
```