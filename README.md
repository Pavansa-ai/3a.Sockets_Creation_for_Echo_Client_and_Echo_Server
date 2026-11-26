# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
## NAME: S.PAVAN
## REGISTER NUMBER: 212225040296
## AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
SERVER PROGRAM:
```
import socket
s=socket.socket()
s.bind(('localhost',8001))
s.listen(5)
c,addr=s.accept()
while True:
    Client_msg=c.recv(1024).decode()
    c.send(Client_msg.encode())
```

CLIENT PROGRAM:
```
import socket
s=socket.socket()
s.connect(('localhost',8001))
while True:
    msg=input('Client>')
    s.send(msg.encode())
    print('Server>',s.recv(1024).decode())
```
## OUPUT
<img width="1862" height="1078" alt="image" src="https://github.com/user-attachments/assets/e071ed58-9590-416c-a90a-2fe2fc7fe372" />


## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
