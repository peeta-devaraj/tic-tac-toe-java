> [!NOTE]
> **Archived.** An early course project, kept for reference.

# Tic-Tac-Toe (Java Swing)

A two-player desktop game on one machine, with win and draw detection and a restart button. The starting player alternates between rounds.

## Run it

Needs a JDK.

```bash
git clone https://github.com/peeta-devaraj/tic-tac-toe-java.git
cd tic-tac-toe-java/TicTacToe
javac *.java
java TicTacToe
```

## Code

| File | What it holds |
| --- | --- |
| [`Game.java`](TicTacToe/Game.java) | Board, turn switching and win checks |
| [`TicTacToe.java`](TicTacToe/TicTacToe.java) | Swing window and input, extending `Game` |
