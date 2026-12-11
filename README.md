# R8 nitrogen hover

An animated playback of a mid-engine sports car lifted by four cold nitrogen jets.
Switch between a hover and a full-thrust hop, play or scrub the timeline, and watch
tank pressure, temperature, jet speed and thrust against weight.

Open `index.html` in a browser, or view it on GitHub Pages.

## Where the numbers come from

The time histories come from a 1D real-gas system model of the base case:

- 1,650 kg car, 1 m³ carbon tank of N2 at 300 bar (302 kg of gas), 20 bar regulator
- four nozzles, 60.8 mm throat and 103 mm exit (area ratio 2.87)
- hover: thrust throttled to weight for 4.9 s
- hop: full thrust from rest to a 34.7 m peak

An Ansys Fluent run of one nozzle came out 2.6 % below the model's thrust. The playback
uses the model's thrust as is.

## What is illustration

The car body (R8-style, unbadged), the nozzle positions, the vapour and the ground
cloud are drawn, not modelled. Jet length follows thrust, and the shock-cell spacing
(about 0.27 m) follows the Fluent nozzle run. In hover mode the car is drawn 0.5 m up so
the hover is visible; the model holds a constant height.
