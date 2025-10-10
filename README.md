# EcoColeta: Selective Waste Collection Management System

## Project Overview

EcoColeta is a robust client-server application developed in Java, designed to streamline the management and querying of selective waste collection points. This system serves as a practical solution to the pressing environmental challenge of improper solid waste disposal, by enhancing public access to information regarding recycling facilities and empowering administrators with efficient management tools.

## Motivation & Purpose

The proliferation of solid waste and its improper disposal pose significant environmental threats to urban areas. A key barrier to effective selective waste collection is the lack of public awareness regarding the location and specific material acceptance criteria of nearby collection points. EcoColeta was conceived to bridge this gap.

Its primary purpose is to:
*   **Facilitate Access:** Enable citizens to easily locate suitable collection points based on the type of recyclable waste they possess.
*   **Empower Administration:** Provide administrators with a user-friendly interface to register, update, and manage collection point information.
*   **Promote Sustainability:** Contribute to environmental sustainability by encouraging and simplifying selective waste collection practices.
*   **Educational Application:** Serve as a practical demonstration of client-server architecture, requirements engineering, and Java development principles.

## Demo


https://github.com/user-attachments/assets/30e1faad-f438-4434-a11c-73157e72c1b0



## Challenges & Solutions

Developing EcoColeta presented several key challenges, particularly in establishing reliable client-server communication and ensuring data integrity without persistent storage.

*   **Client-Server Communication:** Implementing a robust communication protocol between the client and server was crucial. This was addressed by utilizing Java's `Socket` and `ObjectInputStream`/`ObjectOutputStream` classes, allowing for the serialization and deserialization of custom `PontoColeta` objects and command strings.
*   **Data Management (In-Memory):** The project specification explicitly excluded database or file persistence. This required careful management of collection point data entirely in server memory. A `List<PontoColeta>` was used to store data, and `AtomicLong` was employed for generating unique IDs for `PontoColeta` objects, ensuring data integrity during runtime without external storage.
*   **Requirement Implementation:** Translating functional and non-functional requirements (such as user roles for administrative tasks) into code required careful design of the server's request handling logic and the client's user interface flow.

## Tech Stack

*   **Language:** Java (JDK 17)
*   **Architecture:** Client-Server
*   **Communication:** Java Sockets, Object Serialization
*   **Build Tool:** `javac` (Java Compiler)

## Features

EcoColeta offers a set of core functionalities designed for both citizens and administrators:

*   **RF1: Register Collection Points (Admin Only):** Administrators can add new collection points, specifying their name, address, and a list of accepted recyclable materials.
*   **RF2: List All Collection Points:** Users can view a comprehensive list of all registered collection points, including their details.
*   **RF3: Search by Waste Type:** Citizens can search for collection points that accept a specific type of recyclable material.
*   **RF4: Update Collection Point Information (Admin Only):** Administrators can modify the details of existing collection points using their unique ID.
*   **RF5: Delete Collection Points (Admin Only):** Administrators can remove outdated or incorrect collection points from the system.
*   **RNF3: Role-Based Access Control:** Basic security is implemented, restricting administrative operations (add, update, delete) to users with an 'ADMIN' role.
*   **User-Friendly Interface (RNF2):** The client application provides an intuitive command-line interface for easy interaction.

## Installation & Usage

To run the EcoColeta system locally, follow these steps:

1.  **Prerequisites:**
    *   Ensure you have a Java Development Kit (JDK) installed (version 17 or higher is recommended). You can download it from [Oracle's website](https://www.oracle.com/java/technologies/downloads/).

2.  **Clone the Repository:**
    ```bash
    git clone <repository_url> # Replace with your repository URL
    cd EcoColeta
    ```
    *(Note: If you received a `.zip` file, extract it and navigate into the `EcoColeta_updated` directory.)*

3.  **Compile the Java Files:**
    Navigate to the root directory of the project (where `server` and `client` folders are located) and compile the source code:
    ```bash
    javac -d . server\PontoColeta.java server\EcoColetaServer.java client\EcoColetaClient.java
    ```
    *(On Linux/macOS, use `javac -d . server/PontoColeta.java server/EcoColetaServer.java client/EcoColetaClient.java`)*

4.  **Start the Server:**
    Open your first terminal, navigate to the project root directory, and run the server:
    ```bash
    java -cp . server.EcoColetaServer
    ```
    The server will start and listen for client connections on port `12345`.

5.  **Start the Client:**
    Open a **second terminal window**, navigate to the project root directory, and run the client:
    ```bash
    java -cp . client.EcoColetaClient
    ```
    The client application will display a menu, allowing you to interact with the system.

### Client Interaction Examples:

*   **List Points (as CIDADAO):** Choose option `2`.
*   **Change Role to ADMIN:** Choose option `6`, then type `ADMIN`.
*   **Add a Point (as ADMIN):** Choose option `1`, then provide the requested details (Name, Address, Waste Types separated by commas).
*   **Search by Waste Type (as CIDADAO):** Choose option `3`, then type a waste type (e.g., `Papel`).

## Development Process

The EcoColeta project followed a structured development approach, beginning with a detailed requirements engineering phase. Functional and non-functional requirements were meticulously documented to guide the implementation. The system was designed with a clear client-server architecture, emphasizing modularity and separation of concerns. Iterative testing was performed throughout the development cycle to ensure each feature functioned as expected and to address any communication or data handling issues. The use of in-memory data storage simplified the initial development, allowing focus on core logic and communication protocols.

## Future Improvements

Several enhancements could further improve the EcoColeta system:

*   **Data Persistence:** Implement a database (e.g., SQLite, PostgreSQL) or file-based storage to ensure collection point data is not lost when the server restarts.
*   **Graphical User Interface (GUI):** Develop a more intuitive and visually appealing GUI for both client and administrator applications using frameworks like JavaFX or Swing.
*   **Location-Based Services:** Integrate with mapping APIs (e.g., Google Maps API) to display collection points on a map and provide proximity-based search functionalities.
*   **User Authentication System:** Implement a more robust user authentication and authorization system, potentially with different levels of administrative access.
*   **Error Handling & Logging:** Enhance error handling mechanisms and introduce comprehensive logging for better debugging and system monitoring.
*   **Scalability:** Explore technologies like RMI (Remote Method Invocation) or message queues for more scalable and distributed client-server interactions.
