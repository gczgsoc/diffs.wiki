# Roadmap #
## async control transfers - working ##
issues: slow, needs to support transfer cancellation, more fine-grained handle errors
## async bulk transfers ##
1. modify ugen to support submitting transfers to bulk endpoints asynchronously  
2. modify obsd_backend to do synchronous transfers using asynchronous ioctl  
3. modify obsd_handle_events to poll bulk endpoints for completed transfers

## async interrupt transfers ##
## async isochronous transfers ##
## optimizations ##
1. FIOASYNC support

# Weeks
June 28 - start support for bulk transfers and make test program  
July 5 - finish async bulk transfers  
July 12 - finish support for interrupt transfers  
July 19 - finish support for isochronous transfers in ugen device  
July 26 - finish support for isochronous transfers in libusb  
August 2 - optimize code and handle error conditions  
August 9 -   
August 16 -   
August 23 -   
