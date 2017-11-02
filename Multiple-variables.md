### Table of contents
--------
Normal steps you will need to add more input from sensors:     
1. Change Thingspeak with more input
2. Change Arduino .ino file
3. Change APP inventor parsing part with more inputs

--------


## 1. Change Thingspeak with more input    
Enable field2 or more fields to get more input.    
![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/ts_2.png)    

## 2. Change Arduino .ino file     
### 2.1 .ino    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image05.png)    
```C++
// one variable
    wifi.httpGet(dtostrf(temp, 3, 2, result_a));

// two variables 
    wifi.httpGet(dtostrf(temp, 3, 2, result_a),dtostrf(humi, 3, 2, result_b)); 

``` 
### 2.2 ESP8266.cpp    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image06.png)    

![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image07.png)    

### 2.3 ESP8266.h    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image04.png)    
```C++ 
// one variable
    int httpGet(char* temp);

// two variables
    int httpGet(char* temp, char* humi);
```

## 3. Change APP inventor parsing part with more inputs    