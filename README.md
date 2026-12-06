# Simulation-of-ARP-RARP-Protocols
# Name : ARUNACHALAM M
# Reg no : 212225230019
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
# server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 8001))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Client connected")

address = {
    "165.165.80.80": "6A:08:AA:C2",
    "165.165.79.1": "8A:BC:E3:FA"
}

while True:
    ip = c.recv(1024).decode()

    if not ip:
        break

    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())

c.close()
s.close()

```
# client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 8001))

while True:
    ip = input("Enter logical Address: ")

    s.send(ip.encode())

    print("MAC Address:", s.recv(1024).decode())
```
## OUPUT - ARP
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/9e5871cb-9a84-4850-980d-8010fbda49b8" />

## PROGRAM - RARP
# server.py
```

import socket

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

s.bind(('127.0.0.1', 8001))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Client connected:", addr)

address = {
    "6A:08:AA:C2": "192.168.1.100",
    "8A:BC:E3:FA": "192.168.1.99"
}

while True:
    data = c.recv(1024).decode()

    if not data:
        break

    print("Received MAC Address:", data)

    ip = address.get(data, "Address not found")

    c.send(ip.encode())

c.close()
s.close()

```
# client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 8001))

while True:
    ip = input("Enter logical Address: ")

    s.send(ip.encode())

    print("MAC Address:", s.recv(1024).decode())
```
## OUPUT -RARP


<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/d59eb8d2-9cc4-4e2c-90bd-359b2e050a1a" />


## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
