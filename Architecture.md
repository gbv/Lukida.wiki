#Architecture of Lukida
  
There are multiple architecural concepts inside Lukida

##Multiple Libraries / Clients
By using one Lukida installation multiple clients can be served concurrently. Therefore Lukida consists of two main directories
* kernal
    Here is the software core located.
+ libraries
    Here alr the libraries / clients located. Multiple libraries are possible. They all use the same core.
  
Example
  

    Directory Lukida:
    |-kernal/
    |-libraries/library_berlin
    |-libraries/library_hamburg
    |-libraries/library_munich


