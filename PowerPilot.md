This is the main feature of the Regulator. It needs to map the required power to PWM signal and the relationship is not linear - it is a curve. The solution is simple, the curve is divided into parts with key points, two end points and some key points on the curve and the values between points are calculated with map function. Before that I tested an approximate function with sin() and a full 200 bytes big mapping table.

To get the power to pwm mapping of your regulator, you should make a table of pwm to power relation with a sketch, which in 30 second intervals changes pwm by 10 and you measure the power with some Watt-meter. Then put the values in Excel or Calc, draw a graph and choose the key points off the curve to put them into the power-to-pwm key points array. 

<img src="img/pwm2powerChart.png" width="600">

