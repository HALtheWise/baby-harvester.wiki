Building your own baby harvester is quite feasible. 

# Mechanical
CAD for the Baby Harvester can be found in [this document](https://cad.onshape.com/documents/4cfcb294e8214cc977f0f2b7/v/54e7f524d59e9c9454816bf7/e/5b812ce851550144778e64c0). 

## BOM
| Part                     	| Cost 	| Source                                        	|
|--------------------------	|------	|-----------------------------------------------	|
| Hardboard 1' x 1' x 1/8" 	| ~$5  	| Brick and Mortar Hardware                     	|
| Power Supply             	| $15  	| [linked](https://www.adafruit.com/product/1466) 	|
| Screen                   	| $25  	| [linked](https://www.adafruit.com/product/2455) 	|
| Thermal Printer          	| $50  	| [linked](https://www.adafruit.com/product/2751)  	|
| Button                   	| $1   	| [linked](https://www.adafruit.com/product/1445) 	|
| Power Jack               	| $3   	| [linked](https://www.adafruit.com/product/610)  	|
| Raspberry Pi 3           	| $35  	| [linked](https://www.adafruit.com/product/3055) 	|
| 4x #4 - 3/4" Screws      	| <$1  	| Brick and Mortar Hardware                     	|
| 4x #4 Nuts               	| <$1  	| Brick and Mortar Hardware                     	|
| 4x 1/4" ID 1/4" L Spacer 	| <$1  	| Brick and Mortar Hardware                     	|
| Mini USB cable           	| $3   	| [linked](https://www.adafruit.com/product/899)  	|
| Male/Female Wires        	| $2   	| [linked](https://www.adafruit.com/product/1954) 	|
| Small Power Bus          	| $1   	| [linked](https://www.adafruit.com/product/2463) 	|

For a total cost of >$150 per individual harvester.

## Carapace
The frame is laser cut from ⅛” MDF. The cut sheet is available [here](https://cad.onshape.com/documents/4cfcb294e8214cc977f0f2b7/v/54e7f524d59e9c9454816bf7/e/bfe12fc46a49e1a55255f7a8). We recommend laser engraving the name of the harvester somewhere on the backplane. 

# Electrical

## Power
The Baby Harvester is powered off a 5V 4A DC supply. Internally, this needs to connect to pin 2 and pin 6 on the raspberry pi, as well as the thermal printer. We recommend making a power and ground bus on a small piece of protoboard. 

## Printer
A miniUSB cable provides serial connection from the printer to the raspberry pi.

## Screen
To connect the screen, connect pins 2, 12, 17, 19, and 21 - 28. [pinout.xyz](https://pinout.xyz/) is a useful reference for pin locations.

**Note:** This setup currently leaves touchscreen functionality disconnected.

## Button
Connect the button to pins 3 and 9.

