# WebSocket
This is a client to server web sockets that uses the network card not the http card this is for in game only
## open(address,port)
### success:Boolean <br>
### socket:Table <br>
Opens a client side web socket
## server(address,port)
### server:Table <br>
Hostes a web socket server
## plug(client,port)
### success:Boolean <br>
### com:Table <br>
opens a client to client connection that acts like a WebSocket
# WebSocket object
## read()
reads next line in buffer
## write(data)
pushes data to WebSocket server
# WebSocket server object
## connect(address)
### success:Boolean <br>
Subscribes a client address to the server send method
## disconnect(address)
Unsubscribes a client
## send(message)
### success: Boolean <br>
Sends a message to all clients
## setInvoke(callback)
Sets the method that gets called whenever a message is sent to the server streams