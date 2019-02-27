# Lab 4 - The Brain

# By: Brad Ballard & Christopher Sanders

# Summary
The purpose of this lab was to learn how to program an arduino board and hook it up into various circuits. The Arduino was used to accomplish small tasks like turn a light bulb on and off or to sense when a button is pressed. 

# Materials
The materials used in this lab were:

Arduino Board
Bread Board
LED Bulb
Resistors with Various Values 
2x Potentiometers
Push Button
Micro USB Cord
Various Wires


# Assembly Procedures
First part of the lab was just to get the arduino program up and running on our computer. The second part was to run a blinking light component. A small led bulb was attached to a resistor in series. The resistor was connected to the power supply and the bulb was grounded. The program used for this part is provided below.


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/1.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/2.png)
https://www.arduino.cc/en/Tutorial/Blink

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/101.png)

https://www.arduino.cc/en/Tutorial/Blink

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/3.jpg)

For the next part, a potentiometer was connected to the arduino board. The 5V DC power supply was connected to the potentiometer and the analog port is connected to the center prong of the potentiometer. The program uploaded onto the arduino board sensed the output through the potentiometer.


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/4.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/5.png)

https://www.arduino.cc/en/Tutorial/AnalogReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/102.png)

https://www.arduino.cc/en/Tutorial/AnalogReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/6.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/7.jpg)

We then changed the analog count reading from the 0-1024 values to voltage.  Since the voltage ranged all the way from zero to five, and the original range also included zero, all we had to do was divide 1024 by 5 to get a value of 204.8.  The code was then modified to divide the A0 reading by 204.8 and thus output the correct voltage.


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/8.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/9.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/10.jpg)

We then hooked up 2 potentiometers and hooked them up to 2 separate analog ports. These two potentiometer values were read simultaneously. The images of the circuit and the program are provided below.


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/103.png)

https://www.arduino.cc/en/Tutorial/AnalogReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/11.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/12.jpg)

The next 2 parts of this lab used push switches to activate the circuit and the analog ports monitored when the circuit was closed or not. A Digital Serial Read file was opened in the arduino program and downloaded to the board. The program represented an open circuit as a 0 and a closed circuit as a 1.

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/13.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/14.png)
https://www.arduino.cc/en/Tutorial/DigitalReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/104.png)

https://www.arduino.cc/en/Tutorial/DigitalReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/15.jpg)


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/16.jpg)

Now that the button was used with the arduino board, we hooked up an LED light to the arduino through a digital port and the button was connected to an analog port. The circuit and program are shown below.  The only part of the circuit that changed is that the LED is connected to pin 13 digital output and ground on the other appropriate side of the LED.  In the code, the new LED pin variable is added.  Also, there is an if-else statement added to the loop portion of the code.  This allows logic of when the LED is on and when it is off to be written.


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/17.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/18.png)
https://www.arduino.cc/en/Tutorial/DigitalReadSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/105.png)

https://www.arduino.cc/en/Tutorial/DigitalReadSerial


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/19.jpg)


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/20.png)



Finally, instead of a push button, a potentiometer was used to adjust the input into the light. The brightness changed as the potentiometer was adjusted. The values through the sensor and into the bulb were provided by the program. As the potentiometer is adjusted, the values fluctuate. 

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/21.png)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/22.png)
https://www.arduino.cc/en/Tutorial/AnalogInOutSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/106.png)

https://www.arduino.cc/en/Tutorial/AnalogInOutSerial

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/23.jpg)

![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/24.jpg)


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/25.jpg)

# Test Equipment
No test equipment was used in this lab other than the arduino board and program itself.  Data was recorded in the form of snapshots of the serial monitor.

# Test Procedures
See the Assembly Procedures above. All programs were provided by the Arduino system. Each program was downloaded and ran on the arduino chip. The appropriate circuits were set up for each part of this lab and the results were recorded.  Basically, the serial monitor was used to view all pertinent data.

# Test Results
Results of the tests are again included in the Assembly Procedures section above, as they were simultaneously used to assure that all systems were operating correctly.  The pictures with the serial monitor windows show appropriate values that indicate the programs are all working correctly.

# Discussion
It is very important to know the main sections of the arduino codes used and what they do.  The main sections are declarations, setup, and loop.  The declarations declare which variable name is assigned to which pin on the circuit board itself.  For example, int pushButton = 2; assigns the variable name of pushButton to digital pin 2.  The setup section of the code initializes serial communication at 9600 bits per second and then sets up the pin modes.  For example, pinMode(pushButton, INPUT); sets the pushButton variable that we previously set to digital pin 2 as an input variable.  That means the program will look for an input through this pin/variable.  Output pins/variables are set up in the same way.  The loop section of the program is the part that continuously runs over and over again.  digitalRead and digitalWrite commands are commonplace here as information is read and written to the proper ports.  Other code that is likely that we used here was an if-else statement, where if a certain input is sensed, then an action is taken; likewise a different action is taken upon a different input.  Other logic statements are often seen here as well.


For the Blink example code, we have a couple different things happening.  First, the built in LED is assigned naturally to digital pin 13, as described on the arduino website.  This allowed us to build an external circuit.  The built in LED is assigned as an output in the setup section of the code.  The loop here is quite simple and just writes the LED to turn on or off with the HIGH or LOW functions.


The AnalogReadSerial code is very simple as well.  The serial communication is first turned on with Serial.begin(9600);.  Then the sensor value is read with int sensorValue = analogRead(A0);.  The Serial.println(sensorValue); command is used to print the value into the serial output window.  We first modified the code to output the actual voltage values.  This is described in Assembly Procedures further.  Note that during this process we also used float instead of int for the values so that the decimals would be carried through to create a more accurate linearization of the values.  When we modified the code for the second potentiometer pictured in the Assembly Procedures section, we simply added another read line and another print line.  However, we went a step further with the printing and used 


Serial.print("x:");


Serial.print(x);


Serial.print(" y: ");


Serial.println(y);


Here's an example of the output:


x:41 y: 31


However, we used the appropriate volts units, etc.


For the DigitalReadSerial code, the same functions are performed as for the analog.  However, the read function is a bit different:  int buttonState = digitalRead(pushButton);.  We modified this code and the circuit (both pictured in Assembly Procedures).  Adding an if-else statement to the loop allowed us to tell the circuit/board to perform a different function based on the given inputs.


For the AnalogInOutSerial, we first give names to the pins used for the potentiometer and LED using the const int command, which makes the values not change.  After setting other variables and initializing serial communication, the last major difference from before is now that sensorValue is assigned to store the raw data from the potentiometer.  “Arduino has an analogRead range from 0 to 1023, and an analogWrite range only from 0 to 255,” as per the arduino website (https://www.arduino.cc/en/Tutorial/AnalogInOutSerial).  To fit the data to the smaller range and make the data dim the LED with the full range of values, the map() function is used: 


outputValue = map(sensorValue, 0, 1023, 0, 255);.


The rest of the AnalogInOutSerial code simply prints the appropriate values.


For a more detailed description of the if-else statement we used, we will insert the code here:


![](https://github.com/csandersc142/BAE305-Sp19-Lab5/blob/master/26.png)

The code follows the logic that if the digital pin equal to buttonState reads high, then the pin named led will be written to have a high output as well and the LED will turn on.  Then the else part of the code basically says that if the buttonState is not coming in as high, then the led pin will be written as low and the LED will turn off.


Basically the only problems we encountered in the lab were how to write the multiple voltages in our modified AnalogReadSerial code without having them just thrown together one after the other, making it very hard to tell each apart.  Obviously, this was solved by following the guideline described above in this section.  


The other major challenge we faced was that we had a very minor syntax error (missing or having an extra { or } in our code) in the modified DigitalReadSerial code.  The issue was remedied with the TA’s help.  This reminded us to study up on our programming skill and to remember that every very small detail matters when writing a program or it all may just not work.
