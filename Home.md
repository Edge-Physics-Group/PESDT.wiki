PESDT is a plasma emission synthetic-diagnostic toolbox, which is able to simulate real spectroscopic devices, to produce *synthetic* equivalents of measurements of the plasma in tokamak devices. The plasma-raytracing tool Cherab is wrapped into to the PESDT workflow, which allows for easy access to synthetic measurements with reflections off the surfaces of the device. PESDT is also able to calculate the equivalents of continuum emission derived electron temperature, and Stark-broadening derived electron density, which is a novelty.

Currently, PESDT supports **ADAS** and **AMJUEL** as atomic and molecular (AMJUEL only) data sources. Cherab does not natively support molecules, but PESDT has an included add-on to pass molecular data to Cherab.

The background plasma can be imported from either EDGE2D-EIRENE, or SOLPS. There are plans to make the background plasma loading more generic, that is, in the future you may implement a new format for your BG-plasma code, drawing from a PESDT supplied abstract class definition.

In the code, there are definitions for JET and some DIIID instruments. 