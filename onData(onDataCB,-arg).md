# onData(onDataCB, arg)

Set a callback to be issued whenever new data is received.

the callback is defined as:

`typedef std::function<void(void*, asyncHTTPrequest*, size_t available)> onDataCB;`

arg is <void*>

