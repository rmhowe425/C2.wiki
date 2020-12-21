## Additions to Implementation
* Adding the _Repeater_ method to the **Svr** class that will bind to a socket and listen for incoming data. The received data will be forwarded accordingly.

* Adding the _setUpHiddenSVC_ method to the **Route** class that will establish a hidden tor service.
   * Non-ephemeral services require read / write access to a specific directory on disk.
   * Same .onion link can persist between sessions and down time in the service. 

* Creating a .config file that will be read on startup to determine the mode of operation for the script. 

## Static Design 
![Relay UML Design ](https://github.com/rmhowe425/C2/blob/Relay/Images/Repeater%20Static%20Design.png)

## High level design of functionality
![Functionality Design](https://github.com/rmhowe425/C2/blob/Relay/Artifacts/Relay%20Design%20Draft.png)