### Bluetooth Module

![](https://github.com/Ziege-One/HottBtOSD/blob/master/Docu/HottBtOSD_ftdi.png?raw=true)

## Slave HC-06

Serieller Montior öffnen (in Arduino)  
ComPort wählen, _kein CR, kein LF (Kein Zeilenende)_, Baud 9600 (default)  
1. Eingabe AT (Enter) Antwort OK (Wenn nicht Baudrate testen oder Verkabelung prüfen)  
Für Internes Bluetooth  
2. Eingabe AT+BAUD8 (Enter) Antwort OK115200 (Jetzt ist die Baudrate auf 115200 eingestellt)  
Für externes Bluetooth (DATA Port)  
2. Eingabe AT+BAUD5 (Enter) Antwort OK19200 (Jetzt ist die Baudrate auf 19200 eingestellt)  
3. Jetzt die Baudrate entsprechend änder 115200 oder 19200 Baud  
4. Eingabe AT (Enter) Antwort OK (Baudrate ok! wenn nicht von vorne)  
5. Eingabe AT+NAMExxx (Enter) Antwort OKsetname (xxx steht für den Namen zB. MX-16)  
6. Eingbe AT+PINxxxx (Enter) Antwort OKsetPIN (xxxx steht für den Pin zB. 1234)  
Fertig das Modul kann jetzt unter dem eingebenen Name gefunden werden (Smartphone)  

## Master HC-05  
Serieller Montior öffnen (in Arduino)  
ComPort wählen, _CR und LF (Sowohl NL als auch CR)_ , Baud 34800 (default)  
Taste am Modul drücken und Spannung einschalten (nach ca 5s loslassen) (Modul blink langsam)  
1. Eingabe AT (Enter) Antwort OK (Wenn nicht Baudrate testen oder Verkabelung prüfen)  
2. Eingabe AT+ORGL (Enter) Antwort OK (Reset to default)  
3. Eingabe AT+RMAAD (Enter) Antwort OK (Reset Pair)  
Für Internes Bluetooth  
4. Eingabe AT+UART=115200,1,0 (Enter) Antwort OK (Jetzt ist die Baudrate auf 115200 eingestellt) (AT+UART? testen)  
Für externes Bluetooth (DATA Port)  
4. Eingabe AT+UART=19200,1,0 (Enter) Antwort OK (Jetzt ist die Baudrate auf 19200 eingestellt) (AT+UART? testen)  
5. Eingabe AT+PSWD=xxxx (Enter) Antwort OK (xxxx steht für den Pin zB. 1234)(**gleiche wie Slave Modul**)  
6. Eingabe AT+ROLE=1 (Enter) Antwort OK (Master Mode)  
7. Eingabe AT+CMODE=1 (Enter) Antwort OK (Ermöglicht den Anschluss an jede Adresse)  
8. Slave Modul einschalten (blinkt schnell)  
9. Eingabe AT+INIT (Enter) Antwort keine (Led Blink 2mal schnell dann Pause)(Slave Modul leuchtet dauerhaft)  
Fertig gekoppelt  

**Achtung es wird nur über die Pin gekoppelt.**
**Bedeutet der Master verbindet sich mit allen Slaves die die gleiche Pin haben**
