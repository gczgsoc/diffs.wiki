# TODO #
## ugen ##
### control transfers ###
2. add regression tests
2. transfer error handling
5. test gphoto
6. gphoto --summary doesn't work (didn't work with libusb1.0.9 either)

## usb ##
1. add setconfig and altsetting ioctls
2. use usbd_open_pipe to send bulk transfers
3. use usbd_close_pipe to close the pipe
4. support canceling transfers
5. make libusb interact only with usb.c

## other ##
1. FIOASYNC support
2. support debug descriptors and device qualifiers

## regression tests ##
for usb and ugen
need to test control, bulk, and interrupt ioctls and get completed methods
could send control transfers to get descriptors and print them
for bulk transfers, need a device to talk to.  if it's the tuner dongle, we could copy the code from rtl-sdr and see if things play right  

## rtl-sdr ##
1. try the 2013 version in tree and see if threads okay
1. try to get my patched version of 2013 to work
1. test rtl_tcp etc in latest version
3. send to maintainer latest version

# Weeks #
August 9 - support control cancelation in usb, clean up code, write regression tests  
August 16 - Write documentation for new IOCTLs, submit diffs to tech, submit port diffs to maintainers  