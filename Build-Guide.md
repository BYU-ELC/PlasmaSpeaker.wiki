# PCB
The [EAGLE files](https://github.com/BYU-ELC/PlasmaSpeaker/tree/main/PCB%20Files) for the PCB are included on the GitHub page. These files include the schematic, the board layout, the gerber files, and a library of components. 

The original PCB was manufactured by JLCPCB with the default settings.

If you need to re-design the PCB, here are some points to keep in mind:
* A library of components is included with the PCB files.
* The dimensions of the board should be 3x3 inches (to match the heatsink that it will be mounted on).
* The mounting holes have a diameter of 0.125 in. They are inset from the corners of the PCB by 0.2 in (edge of board to center of hole). If you are using new heatsinks as well, then you can change these specs. If this is the case, you will need to drill and tap mounting holes in the new heatsinks.
* Make a hole in the PCB around the power MOSFET (Q2) screw hole. The MOSFET will be soldered in so that is underneath the PCB and in contact with the heatsink. After the PCB is mounted, you will need to screw the MOSFET to the heatsink. You will want a hole in the PCB so you can do that. (Note: it may actually be easier to mount the MOSFET before mounting the PCB. Once both are screwed down, you can solder the MOSFET leads to the PCB.)
* The primary coil of the flyback transformer will, in short bursts, sink a ton of current. This will be sourced from the 24V supply and the capacitor bank (C9-14) and will also pass through the power MOSFET (Q2) and high-voltage capacitors (C15-17). The traces between these components (as well as the ground plane) need to be short and very thick (I recommend doing pours instead of actual traces).
* For the rest of the PCB design, you can do whatever you like. The world is your oyster. 


# Flyback Transformer
The flyback transformer is a complicated beast. This is because you must wind your own primary coil, and since the secondary coil has internal diodes, you must wind the primary coil in the right direction and connect it to the driver with the correct polarity. 

What you will need:
* [LENGTH] feet of stranded [GUAGE] AWG wire.

The flyback transformer has an exposed ferrite core. You will wind the wire around this core. With the transformer pins facing down and the exposed core facing you, wind the wire from top to bottom in the clockwise direction. The wire coming off of the top of the coil will connect to the positive output terminal on the PCB, and the wire coming off of the bottom will connect to the negative terminal. 

Now you need to find the cathode of the flyback transformer. It is one of the pins on the base. With the base of the transformer facing upward, and the ferrite core facing you, it will be the [PIN]. This is where you will connect the cathode wire. The anode wire is the thick red wire coming out of the top of the transformer. When in operation, the arcs will form between the anode and cathode. 

The remainder of the pins will need to be coated in paraffin wax to prevent arcing between them. Arcs between the pins can cause damage to the transformer. 

# Enclosure