Welcome to the watermachinecontrol wiki!


Comandos cámaras de esta pagina( http://www.bahamassecurity.com/articles/dahua-rtsp-stream.asp#2 ) 
2. IP Camera RTSP Command
 

The RTSP command for Dahua IP Cameras sends the login as plain text.

This is the format of the RTSP command for Dahua IP Cameras ..
rtsp://LOGIN@IP:PORT/cam/realmonitor?channel=CHANNEL&subtype=ENCODING

Using the above format, here are sample RTSP connections to a Dahua IP camera ..

Main Stream Encoding:
rtsp://admin:admin@192.168.1.108:554/cam/realmonitor?channel=1&subtype=0

Extra Stream Encoding:
rtsp://admin:admin@192.168.1.108:554/cam/realmonitor?channel=1&subtype=1

Important
1) For remote access, forward the RTSP port in your router settings
2) Verify the user account actually exists and is not locked
3) If this fails to connect try adding &tcp at the end
