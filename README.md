# LED Gadget Guide

![Ping Pong Display](images/ping_pong_display.png)
_Ping Pong Ball Display_

![Arm Band](images/arm_band.png)
_LED matrix armband_

In this guide, you will learn how to make a portable LED gadget. This could be a bracelet, a pendant, a backpack, a costume or any other form factor you want!

## Tools

- A decent soldering iron
- Flux
- Brass sponge
- Pliers to strip and cut wires

## Components

- [_**Seeed XIAO ESP32C3**_](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/): This is the brain of our project. It controls the LEDs and charges the battery. It has WiFi and BLE, so you will be able to control it remotely.
- _**Battery**_: This could be a USB battery pack, a Li-Po pouch cell, an 18650, etc. This will power the whole project
- _**WS2812b LED strip**_: This is the actual star of the show.
- _**Wires**_: We'll use these to solder together the cut-up LED strip.
- _**Glue**_: Preferably hot glue, but you could also use Blu Tack. This will be used to keep our components in place.

## Start sketching!

The point of this step is for you to have a clear vision of what you want to make. Every good project begins with a good idea, so try to let loose and think of something out of the box!

The coolness of this project will majorly depend on your exterior design, since the electronics will be really simple.

One of the most important aspects when working with LEDs is how you diffuse them, because bare LEDs are pretty ugly. You could use ping pong balls, a transparent 3D print, plexiglass, fabric, etc. The possibilities are endless!!

## Choose your battery

This mostly comes down to the size of your gadget. If your project is on the larger side, you may want to choose a USB power bank, since it's easier to integrate into your project. On the other hand, if you want a small wearable, you probably want to choose a smaller Li-Po pouch battery, which takes up way less space than a power bank but requires you to solder the battery leads to the XIAO.

## Electronics

![wiring diagram](images/wiring_diagram.webp)

This is a really simple circuit: we have to solder the leads of the battery to the battery pads on the back of the XIAO, and solder the power outputs and a signal data pin of the XIAO to the LED strip. 

The XIAO steps down the voltage of the battery to 3.3V, which is technically way lower than the 5V that the LED strip is rated for, but it still works great!

For a USB power bank, you don't need to solder anything and just plug in the output of the power bank into the USB-C port of the XIAO.

## Let's get designing!!

You'll need some kind of CAD program for this step. I recommend FreeCAD, since it's open source and works well on all platforms. You could also use Onshape for an in-browser experience, or Fusion for a more polished but locked-down experience (get the student license for free). 

This guide will use FreeCAD for the reasons mentioned above, and I also like it.

This won't be a step-by-step guide on how to create your gadget, since there's no standard format for this kind of project. Instead, I'll share some tips and tricks on some of the common parts that all projects will need!

If you ever find yourself stuck or don't know how to get started, Google has the answer 99% of the time! And in the remaining 1% you should ask on Slack in one of the following channels: `#hardware`, `#uplink`. There is also a pretty good resource collection that can be found [here](https://codex.hackclub.com/design/).

## Mounting the XIAO

For this special task we'll use a magical substance called _**GLUE**_. Hot glue is a great choice here, since it's quite easy to remove from the XIAO and 3D prints. If you don't have a hot glue gun, you can use any other type of glue, but it will be harder to remove later. If you don't have any glue on hand, we'll send you some! Blu Tack is another good option. It's really easy to remove but doesn't keep stuff in place that well.

This is my general way of designing a place for a XIAO in a gadget: 
- The XIAO should be upside down, so we can access the battery charging pads on the bottom (the two rectangular ones). 
- The gadget should have a slightly oversized cutout for the USB port of the XIAO.
- Preferably there is a wall behind the XIAO, so when a USB cable is plugged in, the wall stops it from moving back.

Put a dab of glue below the XIAO just to keep it in place. You can also skip the glue by spacing the back wall so the XIAO just snaps in, but this is kinda hard to do right on the first try.

![XIAO mount general view](images/xiao_mount_general_view.png)
![XIAO mount side view](images/xiao_mount_side_view.png)
![XIAO mount front view](images/xiao_mount_front_view.png)

To design this, I first grabbed the `.step` model of the XIAO from the [Seeed website](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/#resources) and imported that into my FreeCAD project. Then, I created a new part in the `Part Design` workbench and created a `Sub-Shape Binder` of the XIAO inside my new part so I can reference it in my sketches.

I encourage you to come up with different mounting styles! For example, you could use a bunch of glue, and skip the back wall, but make the XIAO permanently attached (I don't recommend this!!).

## Mounting the LEDs

The LED strip has a sticky backing which allows you to easily mount it in grooves. Alternatively, you could cut up the strip into individual LEDs and make a custom pattern with them.

You can also remove the backing and expose the pads on the bottom of the LED strip. This way, you can reverse-mount them.

![LED groove example](images/led_groove_example.png)
_Here is an example of the grooves_

![LED cut up example](images/led_cut_up_example.png)
_Here is an example of the cut-up, reverse-mounted individual LEDs_

## Mounting the Battery

You should create a nice groove or pocket for your battery, so it doesn't float around in your design. In the picture below you can see a purple 18650 battery with a nice lil groove in which it can rest nicely.

![18650 in groove](images/18650_in_groove.png)

For a pouch cell, you can create something similar:

![lipo in groove](images/lipo_in_groove.png)

## Connecting the cut-up strips

You most likely want to have multiple LED strip segments connected together. You can do this by using some wires to solder the pads on one LED strip segment to another.

You will have to cut wires to the right length and then strip them to expose some copper that you can solder to.

You have to pay attention to the arrows on the strip, which indicate the direction of the data flowing through strip. The arrows always have to point in the same direction across segments and away from the XIAO.

![wires connecting segments](images/wires_connecting_segments.png)

As you can see, this can get quite messy. But don't worry, we will hide this with a pretty enclosure!

## Hiding your mess

You could design a snap-fit cover, which doesn't need any mounting hardware, or design a cover with some screws and heat-set inserts. The snap fit is a bit harder to design, but you will have 0 screws visible. On the other hand, screws and heat-set inserts are a bit more robust, but much more expensive.

I suggest you look into how to design both of types of covers, and choose based on what your gadget needs.

Don't let yourself be limited by the options I listed. You could use zip-ties, string, etc.

## Putting code on your gadget

We'll be using WLED, which is a really nice firmware for ESP32s that allows you to control your gadget with a nice web UI or a mobile app.

[Here](https://kno.wled.ge/basics/getting-started/#quick-start-guide) is a nice quick start guide to set up everything.
