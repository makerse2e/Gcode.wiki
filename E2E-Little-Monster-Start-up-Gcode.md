M280 PS10.6 ;Reset BL Alarm  
G28 ;Home  
M280 PS3 ;Deploy BLTouch Probe  
G1 Z10 F4000 ;Fast Travel to Z 10mm  
G30 ;Find Zero  
M280 S7 ;Lift BL Sensor  
G1 X0 Y0 Z10 ;Lift nozzle to Z 10mm  