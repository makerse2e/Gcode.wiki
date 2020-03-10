M300 S440 P1000 ;Beep  
M420 Z2 ;Set fade leveling at 2mm for BLTouch  
G28 ;Home all  
G29 ;Probe bed  
G92 E0 ;Zero the extruded length  
G1 X0.0 Y50.0 Z10.0 F3600 ;Perform wipe and prime  
G1 Z0.0 F1000 ;Touch Glass  
G1 Z0.2 Y70.0 E9.0 F1000.0 ;Prime  
G1 Y100.0 E12.5 F1000.0 ;Prime  
G92 E0 ;Zero extruder again  
M220 S100 ;Reset Feedrate to 100%  
M117 Printing... ;Set LCD to "Printing..."  