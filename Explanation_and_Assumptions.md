# Trivia Game - Explanation and Assumptions

## 1. Running the Application

### Prerequisites
- **Java JDK**: The project was built and tested using **Java JDK 23.0.1** (though any Java 8+ compatible JDK should work). 
- **Terminal**: Ensure PowerShell or your preferred terminal is open in the project root directory (`TriviaGame`).

### Build Instructions
To compile all source files into the `out` directory, run the following commands from the project root:

```powershell
# Create the output directory
mkdir out -ErrorAction SilentlyContinue | Out-Null

# Create a source list and compile
Get-ChildItem -Recurse -Filter *.java | ForEach-Object { $_.FullName } | Set-Content -Encoding ASCII .\sources.txt
javac --% -d out -sourcepath . @sources.txt
```

### Running the Server
The server handles multiple clients using multithreading and loads its configuration from the `data/` folder (`config.txt`, `users.txt`, `questions.txt`, `scores.txt`).
```powershell
# Run with default port 5555 and data directory "data"
java -cp out server.TriviaServer

# Optionally specify custom port and data directory
# java -cp out server.TriviaServer 5555 data
```

### Running the Client
Open a new terminal session for each player. You can run multiple instances to test multiplayer and team features.
```powershell
# Connect to default host (localhost) on port 5555
java -cp out client.TriviaClient

# Optionally specify custom host and port
# java -cp out client.TriviaClient localhost 5555
```

---

## 2. Decisions and Assumptions

1. **Concurrency and Multithreading**: 
   - We used a **thread-per-client model** on the server side implemented via `ExecutorService.newCachedThreadPool()`. This ensures the server can scale to handle multiple concurrent players seamlessly without blocking the main connection acceptor thread.
   - The client side also utilizes multithreading (a daemon thread) to separate "keyboard-to-server" operations from "server-to-stdout" operations, allowing real-time asynchronous message receiving during gameplay.

2. **Communication Protocol**: 
   - Client-server communication is implemented using the standard Java Sockets API (`java.net.Socket`). 
   - All communication is plain-text (`BufferedReader` and `PrintWriter`), simplifying the client logic. The client primarily acts as an I/O tunnel, while all complex game logic, timer events, and validations are securely handled on the server.

3. **Data Storage & Persistence**: 
   - We chose to implement a lightweight **flat-file storage system** instead of a full SQL database. All persistence happens via plain `.txt` files in the `data/` directory. 
   - This assumption was made to keep the system portable, easy to set up, and straightforward to review, while still fulfilling the requirements for loading state (user credentials, question banks, score histories) on startup.

4. **Game State Management**: 
   - Managers like `GameManager`, `ScoreManager`, `TeamManager`, and `UserManager` are tightly centralized on the server.
   - We assume thread synchronization mechanisms are applied inside these managers to handle concurrent scoring, team joining, and state modifications across multiple players without race conditions.

5. **Graceful Exits**: 
   - We assumed users might need a standardized way to disconnect. Typing `-` at any prompt allows the user to break out of the client-side input loop and neatly disconnect from the server.

6. **Authentication and Session**:
   - Accounts and passwords are loaded into server memory during startup. Operations involving points, password verification, and user details fetch directly from the server's actively managed cache to grant immediate read/write access and reduce disk I/O bottlenecks during round execution.
