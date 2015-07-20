# Roadmap #
## ugen ##
### async control transfers ###
2. add regression tests
3. support transfer cancellation

### async bulk transfers ###
1. test with gphoto and adb
2. add regression tests

### async interrupt transfers ###
1. look up what they are
1. support submission
2. support completion
1. add regression tests

### misc ###
1. transfer cancellation
2. transfer error handling
3. regession tests
4. adb doesn't work
5. test gphoto
6. gphoto --summary doesn't work (didn't work with libusb1.0.9 either)

## usb ##
### async control transfers ###
1. copy USB_DO_REQUEST and USB_GET_COMPLETED code from ugen
2. implement poll(2) (list for all submitted transfers on the bus, multiple devices per bus)
3. test lsusb -v

## other ##
1. FIOASYNC support
2. support debug descriptors and device qualifiers

## rtl-sdr ##
1. fix bus error on close
1. test rtl_tcp etc
2. test with libusb1.0.9
3. send to maintainer

# Weeks    
July 19 - add cancellation support for ugen(4) and retest rtl_sdr, fix whatever causes adb to fail and add interrupt support for ugen(4) and add regression tests and implement poll for usb(4)  
July 26 - add async control support to usb(4) and test with lsusb  
August 2 - add bulk and interrupt support and regression tests for usb(4)  
August 9 - clean up code, add FIOASYNC support  
August 16 - Write documentation for new IOCTLs  
August 23 -   