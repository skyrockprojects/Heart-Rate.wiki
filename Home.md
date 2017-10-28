Welcome to the Heart-Rate wiki!
### Table of contents
--------
Normal steps you will need to build a full heart rate app with sensor:    
1. [Download](https://github.com/skyrockprojects/Heart-Rate/archive/master.zip) all Heart-Rate files which include .ino, .aia
2. Build [heart rate sensor](https://github.com/skyrockprojects/Heart-Rate/wiki/Introduction-to-Heart-Rate-Sensor) on Arduino with [wifi sensor](https://github.com/skyrockprojects/IOToThingSpeak/wiki/Arduino-to-Thingspeak)
3. Open heartToSpeak.ino in Arduino and upload the code to port    
4. Upload heartToApp2.aia to [MIT APPInventor2](http://ai2.appinventor.mit.edu/)  
5. Emulate
6. Practice 

--------
//(Teacher will upload different datas to Thingspeak.)    
 
## 1. [Download](https://github.com/skyrockprojects/Heart-Rate/archive/master.zip) all Heart-Rate files    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image01.png)    

## 2. Build [heart rate sensor](https://github.com/skyrockprojects/Heart-Rate/wiki/Introduction-to-Heart-Rate-Sensor) on Arduino with [wifi sensor](https://github.com/skyrockprojects/IOToThingSpeak/wiki/Arduino-to-Thingspeak)
![](https://camo.githubusercontent.com/0ed0f688aeed93f1765dbb17dbaefde511b3cdad/687474703a2f2f7777772e6765656b73746970732e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031362f31322f455350383236362d576946692d4553502d30312d61616e736c756974656e2d7669612d41726475696e6f2e6a7067)    

## 3. Open heartToSpeak.ino in Arduino and upload the code to port    
You will need to install [Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) library to let ESP8266 work.    
After you downloading the zip, you can follow Sketch> Include Library> Add .ZIP Library... to install.    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/add%20library.png)    
The things you should learn from it's note are where you can change:     
[heartToSpeak.ino](https://github.com/skyrockprojects/Heart-Rate/blob/master/heartToSpeak/heartToSpeak.ino)    
[ESP8266.cpp](https://github.com/skyrockprojects/Heart-Rate/blob/master/heartToSpeak/ESP8266.cpp)

## 4. Upload heartToApp2.aia to [MIT APPInventor2](http://ai2.appinventor.mit.edu/)    
If you are looking for API KEY, here is the previous lesson information([Introduction to APIs](https://github.com/skyrockprojects/IOToThingSpeak/wiki/Introduction-to-APIs)).    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image02.png)    
We want to use APP to get data from Thingspeak, so we use GET from "[Get a Channel Feed](https://raw.githubusercontent.com/skyrockprojects/IOToThingSpeak/master/images/ts_3.png)".    
Also, you can use [https://www.hurl.it/](https://www.hurl.it/) to test API.

![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image03.png)    
We see response codes is 200 means success, and the other number represent different situation.    
More detail on [3.6 Response Codes](http://www.jsonrpc.org/historical/json-rpc-over-http.html)    

And using variable to get data from list index 3.

Download [this](https://github.com/skyrockprojects/AppInventor2/blob/master/Asset/myParsing/myParsing.aia)

## 5. Emulate    
[How to install emulate](http://appinventor.mit.edu/explore/ai2/setup-emulator.html)

## 6. Practice    
Use DHT sensor's data to make a temperature or humidity APP.
