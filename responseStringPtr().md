# responseStringPtr()

Return the current contents of the response buffer as a String pointer. If called while readyStateLoading, may return partial data. After readyStateDone it will return all of the data, or all of the remaining data if not the first time called.

This is more efficient than using responseText() because the data does not need to be copied to a new String.  The downside is that the caller is responsible for deleting the String when finished with it.

See the discussion on response data retrieval for details.

return is type String*