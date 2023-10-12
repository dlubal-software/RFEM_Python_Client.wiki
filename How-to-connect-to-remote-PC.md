Much of our development involved testing on localhost i.e. RFEM and the Client side-by-side on one computer. Althought this is valid scenario, we aimed to enable Client to connect to remote PC. Now, it is possible. 

To make it easy here are some usefull tips:

* Be sure to use RFEM6 license with unrestricted WebServices only. At the moment only Enterprise meets the requirements.
* Check if ports on the server side (with RFEM) are not blocked for example by antivirus. Default port numbers are 8081-8090.
* Checks if open ports are included in the initialization routine.