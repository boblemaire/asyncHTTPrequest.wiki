# onReadyStateChange(callback, arg)

Set a callback for ready state change.

The callback is defined as:

`typedef std::function<void(void*, asyncHTTPrequest*, int readyState)> readyStateChangeCB;`

The callback will be made for any subsequent change in readyState except the implicit change when opening a new request.