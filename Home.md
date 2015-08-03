# TODO #
## ugen ##
### control transfers ###
2. add regression tests
3. passing USBD_NO_COPY flag with null buffer causes adb to stop working, passing USBD_NO_COPY flag with a buffer pointer causes kernel panic 
4. xfer->actlen vs ur->ucr_actlen
2. transfer error handling
5. test gphoto
6. gphoto --summary doesn't work (didn't work with libusb1.0.9 either)
7. use USBD_NO_COPY in ugen_do_read and ugen_do_write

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

# Weeks # 
August 2 - simplify code, merge with current branch, implement poll for usb, make asynchronous, add bulk and interrupt support to ugen  
August 9 - clean up code, write regression tests, add FIOASYNC support  
August 16 - Write documentation for new IOCTLs  