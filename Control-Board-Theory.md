# Generating an Arc

* 555 timer oscillation circuit tuned to generate high frequency (22.5KHz ultrasonic) square wave [variable with trimpot]
* Low-power square wave drives high-power switching MOSFET through a gate driver transistor
* High-power square wave from MOSFET drives LC resonator between primary coil (L) and on-board capacitor bank (C)
* Primary coil builds magnetic field in ferrite core of flyback transformer when on, and dumps the energy from that magnetic field into the transformer's secondary coil when off
* Secondary coil creates a high voltage across spark gap to maintain current flow, ionizing the air and producing a continuous plasma arc

# Modulating the Arc with an Audio Signal

* We want to trip the active-low reset of the 555 timer oscillator with a square wave at sound frequency to pulse the plasma arc at that frequency and produce a tone
* Putting 12V at the reset pin activates the arc oscillation, and 0V at the reset pin turns off the oscillation and the arc
* Comparator measures an audio signal relative to signal ground, and pulls the 555 reset pin low when the audio signal crosses a given threshold (just above signal ground), otherwise pulling it high [MAYBE WE SHOULD REVERSE?]
* Comparator essentially converts an audio signal of variable frequency and amplitude to a fixed-amplitude square wave matching the input frequency
* Filters on the input clean up signal noise