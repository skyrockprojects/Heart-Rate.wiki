### Table of contents
--------
Normal steps you will need to add more input from sensors:     
1. Change Thingspeak with more input
2. Change coding files
3. Change APP inventor parsing part with more inputs
4. Practices    

--------


## 1. Change Thingspeak with more input    
Enable field2 or more fields to get more input.    
![](https://github.com/skyrockprojects/IOToThingSpeak/blob/master/images/ts_2.png)    

## 2. Change coding files     
### 2.1 .ino    
In the loop(){}    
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
In the "int ESP8266::httpGet"
```C++
// one variable
int ESP8266::httpGet(char* temp)
{
  char* head = "GET /update?api_key=SK197NMLSHUNN6YL&field1=";
  char* tail = "\r\n";
  char* request = (char *) malloc(1+strlen(head)+strlen(temp)+strlen(tail));
  strcpy(request, head);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=
  strcat(request, temp);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp  
  strcat(request, tail);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp\r\n
  Serial.println(request);
```
```C++
// two variables
int ESP8266::httpGet(char* temp, char* humi)
{
  char* head = "GET /update?api_key=86G0K2C75FOKUHVL&field1=";
  char* value_sec = "&field2=";
  char* tail = "\r\n";
  char* request = (char *) malloc(1+strlen(head)+strlen(temp)+strlen(value_sec)+strlen(humi)+strlen(tail));
  strcpy(request, head);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=
  strcat(request, temp);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp
  strcat(request, value_sec);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp&field2=
  strcat(request, humi);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp&field2=humi
  strcat(request, tail);
  //GET /update?api_key=SK197NMLSHUNN6YL&field1=temp&field2=humi\r\n
  Serial.println(request);
```

### 2.3 ESP8266.h    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image04.png)    
End of public, above private
```C++ 
// one variable
    int httpGet(char* temp);

// two variables
    int httpGet(char* temp, char* humi);
```

## 3. Change APP inventor parsing part with more inputs    
### 3.1 Improve it from "add items to list"     
One variable    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image11.png)    
Two variables    
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image08.png)    

![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image10.png)

### 3.2 Get data from the list
![](https://github.com/skyrockprojects/Heart-Rate/blob/master/asset/image09.png)


## 4. Practices    
### 4.1  