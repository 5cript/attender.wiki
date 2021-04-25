# class `upload_source` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::size_t fetch(char * buffer,std::size_t amount)` | This function gets called when the upload requests more data.
`public std::size_t size()` | Returns the size of the entirety to upload.
`public virtual  ~upload_source() = default` | 

## Members


---
#### `public std::size_t fetch(char * buffer,std::size_t amount)` 

This function gets called when the upload requests more data.

Read data from whatever source and write at maximum "amount" to "buffer". Return the amount of bytes that were actually written.

---
#### `public std::size_t size()` 

Returns the size of the entirety to upload.



---
#### `public virtual  ~upload_source() = default` 




