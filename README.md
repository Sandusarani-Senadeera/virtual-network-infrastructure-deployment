# 🌐 Virtual Network Infrastructure Deployment & Service Configuration

## 📌 Project Overview

This project demonstrates the design and implementation of a **virtualized network infrastructure** using **CentOS 9 (Server)** and **Fedora (Client)**. It includes configuration of core network services such as DNS, Mail Server, and a TCP-based client-server application.

This project was developed as part of the **Network Design & Management (IT3010)** module.

---

## 🧱 System Architecture

* **Server OS:** CentOS 9 Stream
* **Client OS:** Fedora
* **Network Range:** 23.54.67.0/24
* **Server IP:** 23.54.67.2
* **Client IP:** 23.54.67.3

---

## ⚙️ Features Implemented

### 🔹 1. Network Configuration

* Static IP addressing using `nmcli`
* Hostname configuration for server and client
* Successful connectivity verification using `ping`

---

### 🔹 2. DNS Server (BIND)

* Configured **forward & reverse lookup zones**
* Domain: `it23546752.lk`
* Tested using:

  * `nslookup`
  * `ping` with domain names

---

### 🔹 3. Mail Server

* **Postfix** (Mail Transfer Agent)
* **Dovecot** (IMAP/POP3 server)
* **s-nail** used as mail client
* Verified internal email communication between users

---

### 🔹 4. Client-Server Application (C Programming)

* TCP-based socket programming
* Server sends **current date & time** to client
* Logs stored in:

  ```
  /tmp/datetime.log
  ```

---

## 🛠️ Technologies Used

* Linux (CentOS 9, Fedora)
* BIND DNS Server
* Postfix Mail Server
* Dovecot IMAP/POP3
* C Programming (Sockets)
* GCC Compiler
* VMware (Virtualization)

---

## 📂 Project Structure

```
virtual-network-infrastructure-deployment/
│
├── report/
│   └── IT23546752_Senadeera_KGLS.pdf
│
├── src/
│   ├── datetime_server.c
│   └── client.c
│
├── screenshots/
│   └── (network, DNS, mail, execution images)
│
└── README.md
```

---

## 🚀 How to Run the Client-Server Application

### ▶️ Server (CentOS)

```bash
gcc datetime_server.c -o server
./server
```

### ▶️ Client (Fedora)

```bash
gcc client.c -o client
./client
```

---

## ✅ Verification Steps

* Ping between client and server successful (0% packet loss)
* DNS resolution working correctly
* Emails successfully sent & received internally
* Client successfully receives date/time from server

---

## 📸 Screenshots

Screenshots of configuration and outputs are available in the `/screenshots` folder.

---

## 📘 Report

The full project report is available in the `report/` directory.

---

## 🎯 Learning Outcomes

* Practical experience with Linux networking
* DNS and Mail server configuration
* Socket programming using C
* Troubleshooting real-world network issues

---

## 👩‍💻 Author

**K.G.L.S Senadeera**
Undergraduate | Information Technology

---

## ⭐ Note

This project is for academic and educational purposes.
