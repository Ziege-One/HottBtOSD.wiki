### Info Software

Informationen zur Software  
  
Es ist nur der GAM und GPS Sensor getestet.  
  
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

                                  osd_lat = ui32HottGetGpsDegree(GPSData.LatitudeMin,GPSData.LatitudeSec) / 10000000.0;
                                  osd_lon = ui32HottGetGpsDegree(GPSData.longitudeMin,GPSData.longitudeSec) / 10000000.0;
                                  osd_satellites_visible = GPSData.GPSNumSat;
                                  osd_heading = GPSData.flightDirection * 2;
                                  osd_home_direction = GPSData.HomeDirection / 12;
                                  osd_home_distance = GPSData.distance;
                                  osd_alt = GPSData.altitude - 500;
                                  osd_airspeed = GPSData.GPSSpeed;

Die ander Sensoren (GPS, EAM, Vario, ESC, Reciver) folgen. Infos an dieser Stelle 
