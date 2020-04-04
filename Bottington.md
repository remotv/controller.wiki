# From Amazon to Bottington: A DIY Bot Guide for Remo.tv

### By S.A. Youngblood (Chad)

![](https://lh6.googleusercontent.com/sU-Ye3OaqaXIrTlqJEDLqBpLsdjOW2vbOuhMvNfmAmSFecw1VBo-yX_JhgDkbLOgGUeTFrfI5r0Fw1WquSagZa9JczcwGJWgyRrcqPWpeT3RtnIx2Rq-IZiqHwkNs5Y9bDxKGm3L)
_Figure 1: A picture of the original Bottington_

## Intro

If you are reading this guide, then you most likely have found and enjoyed many of the unique telepresence robots available at remo.tv; and are wondering how to build one yourself. This guide will hopefully give you the information you need to take you from a driver to a remocaster. However, if this guide is not completely clear feel free to ask any questions you have in the #not-yet-implemented channel on the [Discord](https://discord.gg/cczJfYk) server.

Please note that the robot build that is covered in this guide is meant for use indoors only. This form factor of robot may have issues getting around on grass, soil, or even rough sidewalks. As such if you are looking to construct an outdoor robot, use the information below more as an informational pamphlet than a step-by-step guide.

Additionally, the style of robot that this guide covers is a 4 wheel drive acrylic chassis robot. While not the cheapest way to become a remocaster, the acrylic chassis style bot offers flexibility and expandability, while being relatively easy to build.

**WARNING: Building a robot or working with electronics can be dangerous for yourself, for others, to the property and to the components used. By using this guide you assume all responsibility for safe operation of your robot and for the quality of your construction. If you have questions or concerns with this document or construction of the bot in general, please seek assistance from a knowledgeable person. This document comes with no guarantees and is provided As-Is.**

## Tools and Parts

### Robot parts list

| Name                           | Link                                                                                                                                                                    | Notes                                                                        |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Chassis - YIKESHU 4 wheels     | [Amazon](https://www.amazon.com/gp/product/B075LD4FPN/ref=oh_aui_detailpage_o07_s00?ie=UTF8&psc=1)                                                                      | Not my favorite version but is cheap, it works, and is available             |
| SD Card (minimum 8 GB in size) | [Amazon](https://www.amazon.com/gp/product/B073K14CVB/ref=ox_sc_act_title_1?smid=ATVPDKIKX0DER&psc=1)                                                                   | 16 GB is cheaper than 8 GB                                                   |
| USB Speaker                    | [Amazon](https://www.amazon.com/gp/product/B075M7FHM1/ref=oh_aui_detailpage_o05_s00?ie=UTF8&psc=1)                                                                      | _Optional_, but required for TTS                                             |
| Logitech C270 Webcam           | [Amazon](https://www.amazon.com/gp/product/B004FHO5Y6/ref=oh_aui_detailpage_o05_s02?ie=UTF8&psc=1)                                                                      | Includes mic                                                                 |
| Raspberry Pi 3                 | [Amazon](https://www.amazon.com/gp/product/B01CD5VC92/ref=oh_aui_detailpage_o06_s01?ie=UTF8&psc=1)                                                                      | RasPi 3b+ is also an option but is untested with this guide                  |
| Adafruit DC Motor Hat          | [Amazon](https://www.amazon.com/Adafruit-Stepper-Motor-HAT-Raspberry/dp/B00TIY5JM8/ref=sr_1_2?ie=UTF8&qid=1522551128&sr=8-2&keywords=Adafruit+DC+%26+Stepper+Motor+HAT) | Can be also picked up from [Adafruit](https://www.adafruit.com/product/2348) |
| USB Battery                    | [Amazon](https://www.amazon.com/Upgraded-Anker-Candy-Bar-High-Speed-Technology/dp/B06XS9RMWS/ref=sr_1_20?s=wireless&ie=UTF8&qid=1524279752&sr=1-20&keywords=Anker)      | Any battery with > 2A output                                                 |
| Rechargeable AA and charger    | [Amazon](https://www.amazon.com/gp/product/B01FJAPXJI/ref=ox_sc_act_title_1?smid=ATVPDKIKX0DER&psc=1)                                                                   | 4 AA batteries needed                                                        |
| USB A to USB Micro-B cable     | [Amazon](https://www.amazon.com/gp/product/B0711PVX6Z/ref=ox_sc_act_title_1?smid=ATVPDKIKX0DER&psc=1)                                                                   | 3' recommended                                                               |

### Other required parts (that most people will already have on hand)

| Name                    | Use                 | Note                                                                                                                                                                                                                          |
| ----------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2A USB charger w/ cable | Set up & recharging | [Official Raspberry Pi](https://www.amazon.com/Official-Raspberry-Foundation-Power-Supply/dp/B01LCNF8FU/ref=sr_1_3?ie=UTF8&qid=1528643951&sr=8-3&keywords=RASPBERRY+PI+UNIVERSAL+POWER+SUPPLY) power supply highly recommended |

### Tools (required)

| Name                       | Use          | Notes                               |
| -------------------------- | ------------ | ----------------------------------- |
| Soldering Iron             | Construction |                                     |
| Solder                     | Construction |                                     |
| Small Phillips screwdriver | Construction |                                     |
| Needle nose pliers         | Construction |                                     |
| Tape                       | Construction | Wide blue painters tape recommended |

### Optional things (to make construction easier)

| Name                                                                                                                                     | Use                      | Note                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ | -------------------------------------------------------------- |
| 22 AWG insulated wire (2 colors)                                                                                                         | Construction             | Use to extend motor wires                                      |
| Zip-Ties                                                                                                                                 | Construction             | Used for wire management                                       |
| [M2.5 Standoffs and screws](https://www.adafruit.com/product/3299)                                                                       | Construction             | Used to prevent shorts                                         |
| [E6000](https://www.amazon.com/E6000-230010-Craft-Adhesive-Ounces/dp/B007TSYNG8/ref=sr_1_3?ie=UTF8&qid=1528051291&sr=8-3&keywords=e6000) | Construction & Operation | Used to hold the wheels to the motors                          |
| [3M Command Picture Hanging Strips](https://www.amazon.com/dp/b073xs3chv/ref=emc_b_5_t)                                                  | Construction             | Used to hold batteries in place but allow them to be removable |

## Hardware Construction

It is now time to build your new robot. This is a lot easier than it might appear from the pictures or the massive list. Most of the instructions for building the bots individual sub-components have already been written by another party, and whenever possible I will link to their instructions instead of writing my own. Now let's get down to melting some metal, tightening some bolts, and applying some tape.

### Soldering

There are two things that need to be assembled using soldering. These components are the Adafruit DC and Stepper Motor HAT which needs the headers attached to the yellow DC motors when need to have wires attached to them.

To assemble the Adafruit DC and Stepper Motor HAT for Raspberry Pi, follow the linked [instructions on the Adafruit Learning System](https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/assembly).

For the motors, which were included in the chassis, use a soldering iron and solder to attach the included wires to the motors. Attach one black and one red wire to each motor. If the red and black wire are attached in a pair, attach a paired set of wires to each motor. Does not matter which terminal of the motor you attach which color of wire to, as any polarity issues will be corrected later in the instructions.

For ease of construction, use needle nose piers to bend the one end of the wires into hooks, as the hook may help hold the wires in place while you solder them to the motors.

See _Figure 3_ below for a photographic walk-through on soldering the wires.

1. Get one motor and one set of black and red wires
2. Bend hooks into the stripped ends of the wire and feed them into the terminals on the motors
3. solder on of the wires to the motor
4. solder the other wire to the motor

![](https://lh3.googleusercontent.com/wQpMaCZCjrhaftyGXRCUvhIzrD7I30duTCIHZSshgdq_J2q_1__-QOgkpXaGChnsmpWsdWTIP1AeZvd950hC0pfl6Vxl7nGvGSMznWzzFvnKvSdou8PNmR2v3KRgvJnXo09hogtN)
_Figure 3_

### Protecting the Pi and the HAT

Now that the Adafruit DC and Stepper Motor HAT is soldered together it is time to get the Raspberry Pi ready for the Adafruit DC and Stepper Motor HAT to be installed.

To prevent a short between the Adafruit DC and Stepper Motor HAT and the HDMI port of the Raspberry Pi, some sort of protective measure needs to be taken. 2.5mm standoffs can be installed onto the Raspberry Pi if you have some; or some type of insulation can be installed on top of the HDMI port. This insulation should consist of several layers of non-electrically-conductive tape installed above the HDMI port. If you go the tape route over the standoff route, make sure to [flush trip the leads](http://www.instructables.com/id/Make-Beautiful-Solder-Joints/) of the terminal block so that they do not eventually make a hole in the tape and short out your bot.

## Build the Chassis

Use the [instructions](https://imgur.com/a/wJyC6Lf) that came with the chassis to construct it. Please skip step 5 as the battery compartment will need to be placed elsewhere. This will allow you to have room for the Raspberry Pi, camera, and speaker on top of the chassis.

Additionally there are two ways to configure the chassis. The first configuration is a taller robot with the motors below the lower chassis plate. This tall configuration is much better at getting over obstacles and offers more space between the two chassis plates for components. The second configuration is a shorter robot, with the motors placed between the two chassis plates. This shorter robot is much better suited to getting under low objects like beds and can be easily excluded from an area with a very mini barrier. See _Figure 4_ and _Figure 5_ below for how the chassis will look in each of the possible configurations.

![](https://lh3.googleusercontent.com/VkhTFwsR346JNaq_rbFu5MJoFVBz0QB0ukZ2Wd4w-OhBPLGYKgKJgIdisePjjcD0yPgJy2jVjBgZQb9abZLFxHRK83H4TWl02F5BB-ffNw)

_Figure 4: Tall configuration_

![](https://lh6.googleusercontent.com/qKQr6s6mEoX4os5dSyWWGvsQK0gz27VIcdRk-dXLU1TxwiBzEwnO7wbx0qmIndmFQdc5X8YiBBA8umKuMzWgmhp7jET2HcBQaWk2x5_y3g)

_Figure 5: Short configuration_

To install the AA battery holder (which was not installed in step 5) add a loop of tape to the bottom of the AA battery holder. Then press the AA battery holder down on top of the lower place at the back of the robot. Position the AA battery holder in such a way that it can be easily accessed and removed to allow you to easily change out the batteries. It is recommended to put the battery holder on the back of the robot, as close to the back edge as possible.

_Optional:_ Use 3M Command Picture Handing Strips on the AA battery holder and on top of the lower place to make the battery holder easy to remove and reinstall.

_Optional:_ Apply a small amount of E6000 to the end of the motor axle where the wheel is going to be pressed on, before attaching the wheel to the axle.

### Arranging Hardware on the Chassis

As there could be some variability in the configuration of the chassis, we are going to put all the parts we can on the robot's top plate. The four things to make sure of while arranging the components of your bot are:

1. Don't short the Raspberry Pi out on any of the screws.
2. Make sure that the charge port of the battery is still exposed.
3. Use a removable method for affixing the components to the robot like tape or Velcro straps.
4. Make sure none of the USB cables overhang the front or the back or rub against the tires.

This is where some creativity in arranging the parts comes into play. Use whatever tie down method works best for your bot, be it tape, zip ties, or hair bands. Feel free to arrange the parts in a way that best fits your functional needs and aesthetic wants for your bot.

### Connecting the wires

Now it's time to start wiring the robot so that the motors work and the Pi gets power. We will also connect up the webcam and speaker, if installed, so that we can get the software installed next.

![](https://lh6.googleusercontent.com/zyknhEpFuKV-HMArO5d-hsd9vNwUcKVgQBdh0I_30kU0D8eREgTeE7H8wZk3j8KzLOM0-z4he6eK6vOstNZQ5VuPhvr36lGWc2iSc-mk6n0IR21rejNsQYiDSIrUjb1Qihdq6OYN)

_Figure 8_

Let's wire the 4 motors using the Adafruit DC and Stepper Motor HAT so that the bot can start moving around. Using a small Phillips screwdriver loosen/open all the terminal screws on the Adafruit DC and Stepper Motor HAT. If necessary strip the insulation off the ends of the wire so that you have about 2 to 3 mm of wire exposed. Next, take each wire from each motor hat and insert it into the long row of screw terminals on the Adafruit DC and Stepper Motor HAT, making sure to skip each GND terminal, see _Figure 8_. Connect each motor's pair of wires to each of the two M[number] terminals. Follow the table below for information on which motor gets connected where. Once the wire is in place, tighten the screw terminal down to hold it into place. Again, we don't need to worry about which color of wire goes into which hole, as we will correct polarity of the motors later in the instructions.

| Motor Location (while looking from the back of the robot towards the front) | Motor Hat M Number |
| --------------------------------------------------------------------------- | ------------------ |
| Front Left                                                                  | M1                 |
| Front Right                                                                 | M2                 |
| Rear Left                                                                   | M3                 |
| Rear Right                                                                  | M4                 |

To power the motors, the Adafruit DC and Stepper Motor HAT needs to be attached to the AA battery holder. The power terminals are the two closest to the Ethernet port, and should be loosened/opened using a small Phillips screwdriver> If necessary, strip the insulation off the ends of the two wires coming from the AA battery holder. For best results make sure that you have about 2-3 mm of wire exposed. Next, take the red wire coming from the AA battery holder and insert it into the (+) terminal, and once the wire is in place tighten it down to hold it into place. Finally take the black wire coming from the AA battery holder and insert it into the (-) terminal, and once the wire is in place tighten it down to hold it in place. This will allow the AA batteries to power the motors through the Adafruit DC and Stepper Motor HAT.

Finally it's time to connect the USB cables to the Raspberry Pi. First, connect the C270 Web Camera and USB speaker (if you have one) to the female USB ports on the Raspberry Pi. Order does not matter, but take this time to make sure that the wires are bundled up and managed in some way so that the cables are bundled up and do not rub on the tires or extend beyond the frame. The last USB cable to be installed is the one that runs the USB battery to the Raspberry Pi. Install the USB A end of the cable into the output port of the USB battery but do not plug the micro end into the raspberry pi yet. Next run the USB cable from the battery back to near the micro USB port on the raspberry pi. I recommend going between two places of the chassis. Again, take this time to make sure that the wire is bundled up and manged in some way so that the cable does not rub on the tires or extend beyond the frame.

### Install the controller

Just follow the [instructions](https://github.com/remotv/controller).

Change the following settings in `~/remotv/controller.conf`

```python
[robot]
type=motor_hat
```

If the script is running, restart it to give it the new settings.

### Connecting the Motor Hat and Setting up motors

Now install the Adafruit DC and Stepper Motor HAT to the GPIO headers of the Raspberry Pi. Install Adafruit DC and Stepper Motor HAT so that GPIO headers fill each of the pin sockets on the Adafruit DC and Stepper Motor HAT and so that the Adafruit DC and Stepper Motor HAT is directly above the Raspberry Pi. Next power on your robot.

To power on your robot for the first time, just connect the USB battery up to the Raspberry Pi and put the AA rechargeable batteries into the AA battery holder. Your bot should boot up and then say "OK". When it does the bot is drivable. Navigate to your robot on remo.tv and you should be able to see and control it. 

You will want to next test the motors, but as you may have polarity issues with some of the motors, you may not want the robot to actually try to move itself. Start by picking up the robot and holding it in such a way that the wheels are not making contact with anything. You can use a small object like a cup or small box to support the robot if you do not wish to hold it. Next, use the on screen controls or your keyboard to see if all the motors move when you press one of the directions.

If one or more of the motors do not move when you press any of the buttons/keys, then you need to visually check to see if the wires are well soldered to the motor and make sure the wires are secure in the terminal of the Adafruit DC and Stepper Motor HAT. Correct any issue you find, until all the motors are moving. For reference below is the table that shows which motor corresponds to which terminals.

| Motor Location (while looking from the back of the robot toward the front) | Motor Hat M Number |
| --- | --- |
| Front Left | M1 |
| Front Right | M2 |
| Rear Left | M3 |
| Rear Right | M4 |


Once you have all the motors working, it is time to correct any polarity issues that you may be experiencing. Start by repetitively clicking on the forward button or the forward key on your keyboard. While doing this, you want to make sure that the Left front and Left back wheels are spinning counter clockwise. If either left front or left back wheels are spinning clockwise, stop and then use the small screwdriver to swap the position of the black and red wires from the motor in question, within the terminal block. Then test the right side; the motors should move clockwise.

Once all the wheels are spinning in the correct direction, you should take it for a test drive around the area you intend to let it explore. This is to test for any obstacles or encumbrances that may interfere with the robots operation.

Congratulations, you are now a Remocaster on remo.tv. Grab your self some Pepsi and a plate of sketti with John Madden, as you are now live on the internet with a telepresence robot controlled by people from all over the globe.

_Written by S.A. Youngblood (Chad (@BigScot#5715)), adapted for remo by Brooke Morrison (@(she)eter\_mcbee#0420)._