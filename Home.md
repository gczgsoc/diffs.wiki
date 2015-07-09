# Roadmap #
## ugen ##
### async control transfers ###
1. make sure added pollfds are removed
1. pass USB_SHORT_XFER_OK flag if libusb has not set LIBUSB_TRANSFER_SHORT_NOT_OK
2. set timeout passed from ctl_urb
2. add regression tests
3. support transfer cancellation

### async bulk transfers ###
1. do not set USBD_SHORT_XFER_OK
2. if LIBUSB_TRANSFER_ADD_ZERO_PACKET is set then add USBD_FORCE_SHORT_XFER to last xfer submitted
3. merge USB_ASYNC_SUBMIT with USB_DO_REQUEST and rename USB_URB_SUBMIT
4. merge USB_ASYNC_COMPLETE with USB_GET_COMPLETE and rename USB_URB_COMPLETE

### async interrupt transfers ###
### misc ###
1. transfer cancellation
2. transfer error handling
3. regession tests
4. adb doesn't work
5. test gphoto

## usb ##
### async control transfers ###
1. copy USB_DO_REQUEST code from ugen
2. copy USB_GET_COMPLETED code from ugen with capability to sleep for urbs
3. test lsusb -v

## other ##
1. FIOASYNC support
1. add TIMEOUT field to urb to make SETTIMEOUT ioctl redundant

# Weeks   
July 5 - consolidate and polish asynchronous control code and add regression tests  
July 12 - add asynchronous control submission to usb(4) and get adb working  
July 19 - finish bulk and interrupt support for ugen(4) and add regression tests  
July 26 - update rtl_sdr port  
August 2 -   
August 9 -   
August 16 -   
August 23 -   