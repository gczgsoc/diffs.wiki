# TODO #
## ugen ##
### control transfers ###
2. add regression tests
3. passing USBD_NO_COPY flag with null buffer causes adb to stop working, passing USBD_NO_COPY flag with a buffer pointer causes kernel panic 

### bulk transfers ###
1. test with gphoto and adb
2. add regression tests

### interrupt transfers ###
1. support submission
2. support completion
1. add regression tests

### misc ###
2. transfer error handling
3. regession tests
4. adb doesn't work
5. test gphoto
6. gphoto --summary doesn't work (didn't work with libusb1.0.9 either)

## usb ##
### control transfers ###
1. copy USB_DO_REQUEST and USB_GET_COMPLETED code from ugen
2. implement poll(2) (list for all submitted transfers on the bus, multiple devices per bus)
3. test lsusb -v

## other ##
1. FIOASYNC support
2. support debug descriptors and device qualifiers

## regression tests ##
for usb and ugen
need to test control, bulk, and interrupt ioctls and get completed methods
could send control transfers to get descriptors and print them
for bulk transfers, need a device to talk to.  if it's the tuner dongle, we could copy the code from rtl-sdr and see if things play right  



## rtl-sdr ##
1. test rtl_tcp etc
2. test with libusb1.0.9
3. send to maintainer

## adb ##
1. test with just async control and see if still broken

# Weeks # 
July 26 - add regression tests and implement poll for usb(4), add async control support to usb(4) and test with lsusb  
August 2 - add bulk and interrupt support and regression tests for usb(4)  
August 9 - clean up code, add FIOASYNC support  
August 16 - Write documentation for new IOCTLs  