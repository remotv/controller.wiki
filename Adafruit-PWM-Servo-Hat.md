![](https://cdn-learn.adafruit.com/assets/assets/000/052/348/medium640/adafruit_products_3416-01.jpg?1521599181)

The Raspberry Pi is a wonderful little computer, but one thing it isn't very good at is controlling DC Servo Motors - these motors need very specific and repetitive timing pulses to set the position. Instead of asking the Pi Linux kernel to send these signals, pop on Adafruit's handy HAT or Bonnet.

These boards add the capability to control 16 servos with perfect timing. They can also do PWM up to 1.6 KHz with 12 bit precision, all completely free-running.

Works with any servo that can be powered by 5V and take 3.3V logic level signals.

The Adafruit 16-Channel 12-bit PWM/Servo HAT or Bonnet (or other PCA9685 based hat or bonnet) will drive up to 16 servos or PWM outputs over I2C with only 2 pins. The on-board PWM controller will drive all 16 channels simultaneously with no additional Raspberry Pi processing overhead. What's more, you can stack up to 62 of them to control up to 992 servos - all with the same 2 pins!

# Library Installation

You'll need to install the Adafruit_PCA9685 python model. This may also require enabling I2C. If you are using a Raspberry pi, you can enable I2C in the `Interfacing Options` menu of raspi-config. 

```sudo raspi-config```

Once that's done, from your command line run the following command

```sudo python -m pip install adafruit-pca9685
```

# Configuration options

| Variable     | Default Value | Description                                     |
| ------------ | ------------- | ----------------------------------------------- |
| `address`    | `0x40`        | The I2C address of the board                    |
| `pwm_freq`   | `60`          | The frequency at which to pulse width modulate  |
| `more_debug` | `False`       | Enables more verbose debugging when set to True |

# Hardware Setup

The built in support expects continuous rotation servos with mounted wheels on header 0 and 1. The right servo should be connected to header 0, and the left header 1. If your robot is steering the wrong direction, try swapping the servo headers.

# Button JSON

This is the JSON for the supported buttons.

```json
[
 {"label":"left","command":"l","hot_key":"a"},
 {"label":"back left","command":"bl","hot_key":"q"},
 {"label":"forward","command":"f","hot_key":"w"},
 {"label":"backward","command":"b","hot_key":"s"},
 {"label":"back right","command":"br","hot_key":"e"},
 {"label":"right","command":"r","hot_key":"d"}
]
```
