# TODO #
## ugen ##
### control transfers ###
1. use usbd_open_pipe to send bulk transfers
2. close the opened pipe when the control endpoint is closed
2. add regression tests
2. transfer error handling
5. test gphoto
6. gphoto --summary doesn't work (didn't work with libusb1.0.9 either)

## usb ##
1. add setconfig and altsetting ioctls
2. use usbd_open_pipe to send bulk transfers
3. use usbd_close_pipe to close the pipe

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
August 2 - add bulk and interrupt support to ugen and usb, prepare diffs for submission to tech  
August 9 - clean up code, write regression tests, add FIOASYNC support  
August 16 - Write documentation for new IOCTLs  