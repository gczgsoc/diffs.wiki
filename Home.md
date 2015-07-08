# Roadmap #
## async control transfers - working ##
issues: needs to support transfer cancellation, more fine-grained handle errors, add to usb(4), make regression tests, find adb error, test gphoto
## async bulk transfers ##
### support transfer cancellation ###
## async interrupt transfers ##
## optimizations ##
1. FIOASYNC support

## miscilaneous ##
1. add TIMEOUT field to urb to make SETTIMEOUT ioctl redundant

# Weeks 
July 5 - finish async bulk transfers  
July 12 - finish support for interrupt transfers  
July 19 - finish support for isochronous transfers in ugen device  
July 26 - finish support for isochronous transfers in libusb  
August 2 - optimize code and handle error conditions  
August 9 -   
August 16 -   
August 23 -   