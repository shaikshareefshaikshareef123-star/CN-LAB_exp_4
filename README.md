# TCP File Transfer Using Python

## 📌 Project Description
This project demonstrates file transfer between a client and a server using TCP (Transmission Control Protocol) in Python.

The client sends a file to the server over a TCP connection. The server receives the file and saves it inside the `received_files` folder.

## 🎯 Objectives
- Understand TCP socket programming.
- Establish communication between client and server.
- Transfer files using Python.
- Understand client-server architecture.

## 🛠️ Technologies Used
- Python 3
- Socket Programming
- TCP Protocol
- VS Code

## 📂 Project Structure

```text
TCP-File-Transfer/
│
├── TCP_server.py
├── TCP_client.py
├── student.txt
└── received_files/
```

## ⚙️ Requirements
- Python 3 installed.
- VS Code or any Python IDE.
- Two terminal windows.

## 🚀 How to Run the Project

### Step 1: Start the Server

Open the first terminal and execute:

```bash
python TCP_server.py
```

Server output:

```text
TCP File Server listening on port 5001...
```

### Step 2: Start the Client

Open another terminal and execute:

```bash
python TCP_client.py
```

Enter the file name:

```text
Enter the full path of the file to send: student.txt
```

### Step 3: File Transfer

The client connects to the server and transfers the selected file.

Client output:

```text
Connected to TCP server.
Server: File received successfully
File transfer completed.
```

Server output:

```text
Connected by: ('127.0.0.1', 54321)
Received student.txt
```

## 📖 Working Principle

1. The server creates a TCP socket.
2. The server listens on port 5001.
3. The client connects to the server.
4. The client sends the filename and file size.
5. The file is transferred in blocks of 4096 bytes.
6. The server receives and saves the file.
7. The server sends a confirmation message to the client.

## 📁 Output

The received file is automatically saved inside the `received_files` folder.

## ✅ Conclusion

This experiment successfully demonstrates TCP-based file transfer using Python socket programming. It helps understand reliable
