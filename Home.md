P2P File Sharing System
Overview
This project implements a Peer-to-Peer (P2P) file-sharing system using REST APIs, gRPC, and Message-Oriented Middleware (MOM) as communication protocols. It facilitates file sharing in a decentralized network, supporting file listing, upload, and download functionalities.

Architecture
PServidor (Server Module): Hosts multiple microservices for file management and peer discovery.
PCliente (Client Module): A console-based client interface for interacting with the network.
![](https://github.com/npellegrib/st0263-npellegrib/blob/main/Arquitectura.png)

Features
Implemented a P2P file sharing system with microservices architecture supporting file listing, upload, download, and dummy services for distributed file sharing.
Utilized Flask for REST API development to manage file operations and peer interactions within the network.
Integrated gRPC for efficient, inter-peer communication, enabling file search and download functionalities across the P2P network.
Deployed RabbitMQ for message-oriented middleware functionalities, enhancing the system's scalability and reliability in message passing and event notification.
Developed a dynamic peer discovery mechanism, leveraging both REST and gRPC, facilitating peers to discover each other and share files without a centralized directory.
Conducted tests in both localhost and AWS environments to ensure system functionality and performance under distributed conditions.