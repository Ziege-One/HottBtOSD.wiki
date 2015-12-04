### Info Software

Informationen zur Software  
  
Es ist nur der GAM Sensor getestet.  
  
Folgende Daten sind mit dem OSD ausgaben verschaltet:  
1. GAM Spannung 1    -> Battery A    
2. GAM Strom         -> Current  
3. GAM verbraucht ma -> Battery Percent (auf mA setzen)  

Die Verschaltung kann im Code HottBtUsb.cpp bzw HottDATA.cpp (Welche Verbindung/Protokolle verwendetwerden) geändert werden.  
Unter "static void vUpdateGlobalData(void)"

                                  osd_vbat_A = GamData.Battery1;  
                                  osd_vbat_A = osd_vbat_A / 10;  
                                  osd_curr_A = GamData.current;  
                                  osd_curr_A *= 10;  
                                  mah_used = GamData.batt_cap;  
                                  mah_used *= 10;    

Die ander Sensoren (GPS, EAM, Vario, ESC, Reciver) folgen. Infos an dieser Stelle 
