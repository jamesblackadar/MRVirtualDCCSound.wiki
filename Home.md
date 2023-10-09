Welcome to the MRVirtualDCCSound wiki!

Using MRVirtualDCCSound with a DCC operated railway: Unless your DCC system has a serial output, you will need a hardware interface that will interpret the DCC packets on the rails into meaningful commands ('LOCO #003 FWD 255' etc) and emit as serial data.

Step 1 build a circuit with a handful of components using something like Dave Falkenburg’s DCC Isolator circuit as mentioned here: https://wakwak2popo.wordpress.com/2020/12/11/dcc-sniffer/

Step 2 connect the DCC Isolator circuit to the input pins of an Arduino running a sketch as detailed here: https://rudysmodelrailway.wordpress.com/2015/10/23/dcc-sniffer-packet-analyser-with-arduino/

Step 3 Compile and run the MRVirtualDCCSound webservice on a computer with a serial connection to the Arduino. DCC pulses on the rails are isolated and sent to the Arduino which decodes the pulses into human readable commands and are sent by serial connection to the computer. The MRVirtualDCCSound webservice listens to this serial connection and will play sounds for any trains configured in MRVirtualDCCSound.

