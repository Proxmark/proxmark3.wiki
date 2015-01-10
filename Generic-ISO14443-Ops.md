[Introduction](https://github.com/Proxmark/proxmark3/wiki/Generic ISO14443 Ops#Introduction)   
[Details](https://github.com/Proxmark/proxmark3/wiki/Generic ISO14443 Ops#Details)   


***

### Introduction
Commands related to generic ISO 14443 cards can be invoked from the "hf 14a" command subtree.  
<pre>
'''javascript
proxmark3>  hf 14a
help             This help
hf list 14a      List ISO 14443a history 
reader           Act like an ISO14443 Type A reader
cuids            <n> Collect n>0 ISO14443 Type A UIDs in one go
sim              <UID> -- Fake ISO 14443a tag
snoop            Eavesdrop ISO 14443 Type A
raw              Send raw hex data to tag
'''javascript
</pre>

### Details
##### hf list 14a
This command lists all logged ISO 14443 Type A messages from either a previous communication between the Proxmark and a card or from a previous **hf 14a snoop** operation.
<pre>
proxmark3> hf list 14a 
Recorded Activity          
Start = Start of Start Bit, End = End of last modulation. Src = Source of Transfer          
iso14443a - All times are in carrier periods (1/13.56Mhz)          
iClass    - Timings are not as accurate          
     Start |       End | Src | Data (! denotes parity error)                                   | CRC | Annotation         |          
-----------|-----------|-----|-----------------------------------------------------------------|-----|--------------------|          
         0 |       992 | Rdr | 52                                                              |     | WUPA          
      2228 |      4596 | Tag | 04  00                                                          |     |           
      7040 |      9504 | Rdr | 93  20                                                          |     | ANTICOLL          
     10676 |     16500 | Tag | 9e  f5  69  0b  09                                              |     |           
     18560 |     29088 | Rdr | 93  70  9e  f5  69  0b  09  77  7f                              |     | ANTICOLL          
     30260 |     33780 | Tag | 08  b6  dd                                                      |     |           
    419456 |    424224 | Rdr | e0  80  31  73                                                  |     | RATS          
    425396 |    426036 | Tag | 04                                                              |     |           
</pre>
##### hf 14a reader

##### hf 14a cuids

##### hf 14a sim

##### hf 14a snoop

##### hf 14a raw