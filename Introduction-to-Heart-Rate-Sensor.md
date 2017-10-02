We will using a pulse sensor to measure pulse rate. After reading this wiki, you will:

* know how pulse sensor works
* be able to use PulseSensor (https://pulsesensor.com/) with Arduino

Before we start, here is how it looks like:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/pulse_sensor.jpg)

---

### How it works

* __Basic Principle__: PulseSensor contains a LED and an optical detector. When you place it on your skin, the light emitted by the LED is reflected off by blood cells under the skin. The reflected light is received by the optical detector.

So how is it related to heartbeat in any way?

The amount of light reflected by the blood changes with the amount of oxygen in the blood. The amount of oxygen in the blood increases and then decreases with every heartbeat. Hence, the amount of light reflected by the blood also increases and then decreases with every heartbeat. Thus you get a graph with peaks and troughs having the same frequency as your heartbeat.

---

### A Closer Look at PulseSensor

A PulseSensor as a LED and an optical detector. The circuit has three outlets which can be used to connect to an Arduino:

* Signal (S)
* Power (+)
* Ground (-)

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/three_signals.jpg)

---

### Connecting PulseSensor to Arduino

| PulseSensor Outlet | Connected to Arduino Pin    |
| :------------- | :------------- |
| S       | A0       |
| +       | 5V      |
| -       | GND      |

The below image shows connections close-up:

![](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/PulseSensor/connection_to_arduino.jpg)

---

### Reading values from PulseSensor

We read the analog value from pin A0 using the function `analogRead()` and store it in a variable called `Signal`:

```c++
int PulseSensorPurplePin = 0;        // Pulse Sensor PURPLE WIRE connected to ANALOG PIN 0
int Signal;                // holds the incoming raw data. Signal value can range from 0-1024

...
...

void loop() {

  Signal = analogRead(PulseSensorPurplePin);  // Read the PulseSensor's value.
                                              // Assign this value to the "Signal" variable.

  Serial.println(Signal);                    // Send the Signal value to Serial Plotter.

}

```

---

### Making an LED blink in rhythm with your pulse rate

Let's add an LED to Arduino and turn it on whenever you get a spike on pulse graph and turn it off otherwise.

We need a `THRESHOLD` values above which are considered HIGH and LOW otherwise.

In `setup` function, we need to tell what the `THRESHOLD` is and which output is being used to connect to LED. In this case, we are using output 13.

```c++
int LED13 = 13;   //  The on-board Arduion LED
int Threshold = 520;            // Determine which Signal to "count as a beat", and which to ingore.

void setup() {
  pinMode(LED13,OUTPUT);         // pin that will blink to your heartbeat!
   Serial.begin(9600);         // Set's up Serial Communication at certain speed.    
}

...

// The Main Loop Function
void loop() {  
  ...
  ...
   if(Signal > Threshold){                          // If the signal is above "550", then "turn-on" Arduino's on-Board LED.  
     digitalWrite(LED13,HIGH);          
   } else {
     digitalWrite(LED13,LOW);                //  Else, the sigal must be below "550", so "turn-off" this LED.
   }
   ...
   delay(10);
}
```

The entire code can be seen [here](https://github.com/skyrockprojects/AppInventor2/blob/master/PulseSensor_StarterProject_Arduino/PulseSensor_StarterProject_Arduino.ino).
