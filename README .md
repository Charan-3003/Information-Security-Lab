# Python Socket Programming – Client Server Communication

## 📌 Project Description

This project demonstrates client-server communication using Python socket programming. It uses TCP (Transmission Control Protocol) to establish communication between a server and a client.

The project contains three Python programs:
1. `serverhello.py` – Server-side program.
2. `clienthello.py` – Client-side program.
3. `Thread-hello.py` – Server and client communication using multithreading.

## 🎯 Objectives

- To understand socket programming in Python.
- To establish TCP communication between client and server.
- To send and receive messages between two systems.
- To understand multithreading in client-server communication.

## 🛠️ Technologies Used

- Python 3
- Socket Programming
- TCP Protocol
- Threading Module

## 📂 Project Structure

```text
Python-Socket-Programming/
│
├── serverhello.py
├── clienthello.py
├── Thread-hello.py
└── README.md
```

## 📄 File Description

### 1. serverhello.py

- Creates a TCP socket.
- Binds the server to IP address `127.0.0.1` and port `12345`.
- Listens for incoming client connections.
- Receives messages from the client.
- Sends `"Hello from Server"` as a response.

### 2. clienthello.py

- Creates a TCP client socket.
- Connects to the server.
- Sends `"Hello from Client"` to the server.
- Receives and displays the server response.

### 3. Thread-hello.py

- Uses Python's `threading` module.
- Runs the server in a separate thread.
- Runs the client in the main thread.
- Demonstrates communication between server and client within a single program.

## ⚙️ Requirements

- Python 3 installed on your system.
- VS Code or any Python-supported editor.
- Windows PowerShell or Command Prompt.

No external libraries are required because `socket` and `threading` are built-in Python modules.

## ▶️ How to Execute

### Method 1: Separate Server and Client

**Step 1: Run the Server**

Open the first terminal and execute:

```bash
python3 serverhello.py
```

**Step 2: Run the Client**

Open another terminal and execute:

```bash
python3 clienthello.py
```

### Method 2: Using Threading

Run the following command in a single terminal:

```bash
python3 Thread-hello.py
```

The program automatically starts the server in a separate thread and executes the client in the main thread.

## 📤 Expected Output

### Server Side

```text
Server started. Listening on 127.0.0.1:12345
Connection established with ('127.0.0.1', ...)
Received from client: Hello from Client
```

### Client Side

```text
Received from server: Hello from Server
```

### Threading Program

```text
Server started. Listening...
Connection established with ('127.0.0.1', ...)
Received from client: Hello from Client
Received from server: Hello from Server
```

## 📚 Concepts Learned

- Socket creation
- TCP communication
- Client-server architecture
- IP address and port number
- Sending and receiving data
- Multithreading in Python
- Connection handling

## 🚀 Conclusion

This project helps understand the basic concepts of Python socket programming and TCP client-server communication. It also demonstrates how multithreading allows the server and client to run concurrently within a single Python program.

## 👨‍💻 Author

**Charan**
