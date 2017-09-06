# nRF2401

nRF2401 is a radio module that belongs to the channel spacing within the 2.4 GHz band. 

## Range
It has a range of about 50-200 feet (the use indoor will decrease the range due to walls, etc).  

**Tips to increase the radio range:**   
Set the amplifier level of the RF to MAX.  
`this:radio.setPALevel(RF24_PA_MAX);`  
To increase the data rate speed:  
`radio.setDataRate(RF24_250KBPS);`  
To change the radio channel to one that is above most of the Wi-Fi channels:  
`Set radio.setChannel(108); 2.508 Ghz`  

If the radio unit has an antenna preamplifier the tips above won't work, it'll make the connection worse, it's better to use them with `this:radio.setPALevel(RF24_PA_LOW);` for both radios. It's important to test which kind of module you have before trying to enhance them.  

## Libraries  

There are a few different libraries that were considered to this project, each one of them have a different set of connection that are shown in the table:  


| Signals | RFModule PIN | RF24 Library | Mirf PIN |
| ------- | ------------ |------------- | -------- |
| GND |                1 |          GND | GND |
| VCC |                2 |        3.3 V | 3.3 V |
| CE |                 3 |            9 | 8 |
| CSN |                4 |           10 | 7 |
| CSK |                5 |           13 | 13 |
| MOSI |               6 |           11 | 11 |
| MISO |               7 |           12 | 12 |
| IRQ |                8 |            2 |  - |

## Links
Data sheet: http://www.nordicsemi.com/eng/content/download/2726/34069/file/nRF24L01P_Product_Specification_1_0.pdf  
(atualizado):https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf  
Bibliotecas:  
  Rádio: https://github.com/UFMG-Autobotz/Modulos/tree/master/Radio  
  RF24:  
  Mirf: https://github.com/stanleyseow/arduino-nrf24l01/blob/master/Mirf/  