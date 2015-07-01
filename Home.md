# Roadmap #
## async control transfers - working ##
issues: needs to support transfer cancellation, more fine-grained handle errors
## async bulk transfers ##
### modify ugen to support submitting transfers to bulk endpoints asynchronously ###
3. add_pollfd in libusb for endpoints that are accessed
4. modify handle events to poll endpoint handles
5. signal completion when all continuations are completed

### modify obsd_backend to do synchronous transfers using asynchronous ioctl ###
### modify obsd_handle_events to poll bulk endpoints for completed transfers ###

## async interrupt transfers ##
## async isochronous transfers ##
## optimizations ##
1. FIOASYNC support

## miscilaneous ##
1. add TIMEOUT field to urb to make SETTIMEOUT ioctl redundant

# Weeks
June 28 - support async bulk transfer reads and make test program  
July 5 - finish async bulk transfers  
July 12 - finish support for interrupt transfers  
July 19 - finish support for isochronous transfers in ugen device  
July 26 - finish support for isochronous transfers in libusb  
August 2 - optimize code and handle error conditions  
August 9 -   
August 16 -   
August 23 -   
