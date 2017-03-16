---
# class `tcp_read_sink` 






## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  tcp_read_sink()` | 
`public virtual  ~tcp_read_sink() = default` | 
`public uint64_t write(const char * data,uint64_t size)` | 
`public uint64_t write(std::vector< char > const & buffer,uint64_t amount)` | 
`public uint64_t get_total_bytes_written() const` | 
`protected uint64_t written_bytes_` | 

## Members

---
#### `public  tcp_read_sink()` 



#### Parameters
* `max_bytes` The parameter configures the maximum amount of bytes that this sink accepts. If this number is exceeded,

---
#### `public virtual  ~tcp_read_sink() = default` 





---
#### `public uint64_t write(const char * data,uint64_t size)` 



#### Parameters
* `data` The data to write to the sink 


* `size` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

---
#### `public uint64_t write(std::vector< char > const & buffer,uint64_t amount)` 



#### Parameters
* `buffer` The data to write to the sink. 


* `amount` The amount of bytes to write to the sink.





#### Returns
Returns the actual amount of bytes written to the sink.

---
#### `public uint64_t get_total_bytes_written() const` 



#### Returns
Returns the total amount of bytes that were written using this particular sink instance.

---
#### `protected uint64_t written_bytes_` 





