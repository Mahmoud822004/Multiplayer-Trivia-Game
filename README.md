# Multiplayer Trivia Game

A client–server trivia game written in pure Java using **TCP sockets** and **multithreading**. Many players can connect at once, play solo or in teams, and compete in timed rounds with live countdowns, all from the terminal.

## Features

- **Concurrent multiplayer.** The server handles every client on its own thread from a thread pool.
- **Authentication.** Register and log in, with validation and clear error messages.
- **Two game modes**
  - **Solo:** choose a category, difficulty and number of questions.
  - **Team:** create or join a team, then compete against other teams in synchronized rounds.
- **Real-time game engine**
  - Questions are broadcast to every player in a room at the same time.
  - Timed answers with countdown warnings (e.g. 10s, 5s, 3s left).
  - A round closes early when someone answers correctly or (in team mode) everyone has answered.
  - Speed bonus for fast correct answers.
  - End-of-game summary with per-question results, final standings and the winning team.
- **Score history.** Every finished game is saved and can be viewed from the main menu.
- **File-based persistence and configuration.** Users, questions, scores and game settings live in plain-text files under `data/`.
- **45 questions** across 5 categories (Geography, History, Math, Science, Technology) and 3 difficulty levels.

## Architecture

```
client/   TriviaClient        terminal client: one thread reads server messages, one sends input
server/   TriviaServer        accepts connections, spawns a ClientHandler per client
          ClientHandler       per-client session: login → menu → game loop
          GameManager         runs game rooms: question broadcast, timing, scoring
          TeamManager         team creation, joining and matchmaking
          TimerManager        per-question countdowns and warnings
          UserManager         registration and login (users.txt)
          QuestionManager     loads and filters questions (questions.txt)
          ScoreManager        saves and reads score history (scores.txt)
          GameConfig          settings loaded from config.txt
model/    User, Team, Question, GameRoom, ScoreRecord
data/     config.txt, questions.txt, users.txt, scores.txt
```

Shared state (rooms, teams, scores) is protected with thread-safe collections and synchronization, so many clients can act at the same time.

## Getting Started

**Requirements:** Java 8 or newer.

```bash
# Compile
javac -d out client/*.java model/*.java server/*.java

# Start the server (default port 5555, data directory "data")
java -cp out server.TriviaServer
# or: java -cp out server.TriviaServer <port> <dataDir>

# In a new terminal for each player, start a client
java -cp out client.TriviaClient
# or: java -cp out client.TriviaClient <host> <port>
```

Demo accounts: `alice` / `alice123`, `bob` / `bob123`, `charlie` / `charlie123`, `diana` / `diana123`. You can also register a new user from the client.

## Configuration

Edit `data/config.txt` to tune the game:

| Key | Default | Meaning |
|---|---|---|
| `questionDurationSeconds` | 15 | Time allowed per question |
| `timerWarnings` | 10,5,3 | Seconds-left warnings sent to players |
| `minPlayersPerTeam` / `maxPlayersPerTeam` | 1 / 4 | Team size limits |
| `maxConcurrentRooms` | 10 | Games that can run at once |
| `defaultQuestionCount` | 5 | Questions per game |
| `scorePerCorrectAnswer` | 10 | Points for a correct answer |
| `bonusScore` / `bonusThresholdSeconds` | 5 / 5 | Bonus for answering within N seconds |

To add questions, append lines to `data/questions.txt` in the format
`id|category|difficulty|question|A|B|C|D|answer`.

See [Explanation_and_Assumptions.md](Explanation_and_Assumptions.md) for design decisions and assumptions.
