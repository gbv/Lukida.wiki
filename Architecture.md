#Architecture of Lukida
  
There are multiple architecural concepts inside Lukida

##Multiple Libraries / Clients
By using one Lukida installation multiple clients can be served concurrently. Therefore Lukida consists of two main directories
* kernel
    Here is the software kernel located.
+ libraries
    Here alr the libraries / clients located. Multiple libraries are possible. They all use the same core.
  
Example
  
    Directory Lukida:
    |-kernal/
    |-libraries/library_berlin
    |-libraries/library_hamburg
    |-libraries/library_munich
  
    So in this example 3 libraries (Berlin, Hamburg and Munich) are attached to one kernel.
  
    Inside each directory is a version.ini giving the version number of the kernel and each library.
  
    Directory Lukida:             version.ini
    |-kernal/                        40
    |-libraries/library_berlin        2
    |-libraries/library_hamburg      11
    |-libraries/library_munich       32
