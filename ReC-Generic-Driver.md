This library provides an out-of-the box solution for the development of experiments with the ReC Generic Driver protocol.

#State Machine
In the e-lab laboratory, experiments are controlled using the ReC (Remote Experiment Control) Generic Driver, a standard protocol for all experiments. It is based on a state machine with 4 possible states, as well as 4 transition states, where states in bold are **active states**, for which functions shall be defined as explained [[here|Adding-a-new-protocol]].
- **stopping**
- stopped
- **configuring**
- configured
- **starting**
- **started**
- reseting
- reseted

#Communication
Communication between software (user) and hardware is made through a serial connection. This is handled by the library (baudrate can be changed at `user_define.h`, default 115200).

Information is passed from the computer to the Arduino with standardized *commands*, and from it to the computer in a preformated string - *data*.

The execution of the experiment uses *protocols*. The same apparatus can be runned in different modes, for example an optical apparatus can be used to measure the refraction index of a material or to study Fresnell's equations. In this case the configurations and *data* retrieved would necessarily be different.
> If by now you are not sure of what a protocol means, just stick to protocol 1.
> Protocol 0 is to be used only for presenting help messages or for debug purposes.

##Commands
The software (user) interacts with the following commands:
### `cfg` - Configuration string.
It accepts a minimum of 2 and a maximum of 1 + `NARGUMENTS` arguments. The first argument is always the protocol number. The following `NARGUMENTS` arguments, separated by spaces or `\r` will be stored at `param` vector.

  Example for a 3 parameters (`NARGUMENTS` = 3) experiment:
```
cfg 2 45 9 24
```
  This command configures the experiment to run [protocol #2] with parameters:

  Variable | Value
  ------------ | -------------
  p_run         | 2
  expr.param[0] | 45
  expr.param[1] | 9
  expr.param[2] | 24

  > You should not use p_run unless you know what you are doing

  > Note that the number of parameters must be the same for all protocols (but not all need to be used)

  > Only integer values are accepted. If you are on the need for decimal values, consider modifing the scale (using miliseconds instead of seconds for example)

  This commands runs function `configuring()` for the selected protocol.

### `str` - Start instruction.
After receiving this command the experiment will start executing by running function `starting()` of the selected protocol. No arguments are needed. When this function ends, function `started()` of the selected protocol will start.
### `stp` - Stop instruction.
After receiving this command the experiment will stop executing by running function `stopping()` of the selected protocol. No arguments are needed.
### `rst` - Reset instruction.
Normally not used. No arguments are needed.
### `cur` - Print current configuration.
Normally not used. No arguments are needed.

##Data
Data is to be sent back in the `started()` function as soon as available (no action required from the user). Data transmission starts with a `DAT\r` and ends with a `END\r`. Data is to be sent in lines. In each line values are separated by a `\t` and end with a `\r`.
Example:
```C

//Begin data transmission
Serial.print("DAT\r");
if (DEBUG) Serial.println("\n");

//New line of data
Serial.print(1);
Serial.print("\t");
Serial.print(2);
Serial.print("\t");
//...
Serial.print(101);
Serial.print("\r");
if (DEBUG) Serial.println("\n");
//end of data line (multiple lines can be added here

//End data transmission
Serial.print("END\r");
if (DEBUG) Serial.println("\n");
```
