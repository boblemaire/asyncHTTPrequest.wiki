# onReadyStateChange(callback, arg)

Set a callback for ready state change.  The format of the callback function is:

`readyStateChangeCB(void* arg, asyncHTTPrequest*, int readyState)`

The callback will be made for any subsequent change in readyState except the implicit change when opening a new request.