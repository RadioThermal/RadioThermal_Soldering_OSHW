## Winding Toroidal Inductors

coming soon

## Measuring Inductors

Being able to accurately measure inductors is critical to building the RadioThermal power supply. We generally recommend using a VNA (Vector Network Analyzer) or LCR meter (Inductance Capacitance Resistance) to accurately measure the self wound inductors used in this project, however if you do not have either of these tools, inductance can be measured with a function generator, oscilloscope, and resistor.

A function generator, oscilloscope, and resistor can be used to measure the phase shift of the inductor, which can be used to calculate the inductance. To measure the phase shift, set the function generator to output a sine wave at the desired test frequency, 475KHz in this case with a 5vpp amplitude. Connect a resistor of a known value to one side of the inductor, we recommend 50Ω. Connect the other side of the resistor to the return of the function generator and connect the unconnected side of the inductor to the output of the function generator. Connect oscilloscope probes to each side of the inductor.

![](./media/inductor_setup.png)

The waveform on the output of the inductor should be shifted to the right relative to the input.
![](./media/inductor_nomarkers.gif)

Measure the change in time between the peaks of the two waveforms in nanoseconds using the cursors of the oscilloscope. For best results, we recommend enabling averaging on your oscilloscope in order to reduce noise in the phase shift measurement.

![](./media/inductor_markers.gif)

It may be helpful to zoom in to accurately locate the peaks.

![](./media/inductor_dt.gif)

Once you have the measured values, plug them into the [inductance calculator on radiothemal.com](https://radiothermal.com/inductance.html) to determine the inductance.
