## Blynk Regulator monitoring. 

### Version without buying Blynk 'energy' points ([source code](https://github.com/jandrassy/Regulator/blob/18e1a95cd54cb7f3627672cb64ceb1cf26f2d2ea/Regulator/Blynk.ino)):

<img src="img/Blynk1.png" width="320">
<img src="img/Blynk2.png" width="320">
<img src="img/Blynk3.png" width="320">

<img src="img/BlynkDT.jpg" width="320">

### The updated version

<img src="img/RLK-Blynk-Main.png" width="320">
<img src="img/RLK-Blynk-Charts.png" width="320">


Blynk SupertChart widget allows 4 data streams. Every stream can by displayed as line or filled area. Line has a light fill with high opacity the solid fill has some opacity too. This can be used to create overlaps with mixed color. The first datastream is drawn first so it is in the background.

The goal was to create a similar chart as on Fronius SolarWeb, but to combine production and consumption and show the optional consumption of the heater controlled by the Regulator sketch.

First dataset plotted as a green line shows the photovoltaics production, the electricity produced be the panels.

Second dataset plotted as yellow filled area is the production without the part fed to grid. 

Third dataset plotted as dark blue filled area is the amount of power inverted to AC without the part fed to grid.

The light green area between yellow and green line visualizes the amount of power fed to grid. The area where yellow and blue fill overlap is the direct consumption of power produced by PV panels. The area where the yellow fill is clear, visualizes the amount of power charging the battery. The area where the blue fill is clear, visualizes the power supplied from battery.

Fourth dataset plotted as black line is household consumption without the power consumed by regulated heater. The blue area over the black line then visualizes the surplus consumed with Regulator. Black line above blue area visualizes power supplied for household consumption from grid.

QR code to clone the Blynk app project:

<img src="img/RLK-Blynk-Clone-QR.png">

