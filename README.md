# Sungorus

A Go port of **Sungorus 1.4** by Pablo Vazquez.

Sungorus is a chess engine written by Pablo Vazquez in 2009. The original is written in C and is known for being compact, readable, and strong for its size.

The search, evaluation, and overall structure follow the original as closely as possible. Nothing here attempts to redesign or extend the engine. It is simply a translation to Go.

---

## What's inside

- Precomputed sliding attack tables (rank, file, diagonal, anti-diagonal): O(1) lookups
- Iterative deepening with Principal Variation Search
- Null move pruning
- Quiescence search with Static Exchange Evaluation
- 4-bucket transposition table with aging
- Killer and history heuristics
- Pawn structure, mobility, and king safety evaluation
- Full UCI support:
  - time controls
  - `go depth`
  - `go movetime`
  - `go infinite`
  - pondering
  - `stop`

---

## Build

```
go build -o sungorus .
```

Requires **Go 1.21 or newer**.

---

## Run

The engine works with any **UCI GUI** such as:

- Arena
- CuteChess
- Banksia

Or you can run it directly from the terminal:

```
./sungorus
uci
isready
position startpos
go depth 10
```

---

## Options

| Name | Default | Description |
|-----|-----|-----|
| Hash | 16 | Hash table size in MB |
| Clear Hash | - | Clears the hash table |

---

## Perft

```
position startpos
perft 5
```

Expected output:

```
Nodes: 4865609
```

---

## Files

| File | Description |
|-----|-----|
| `tables.go` | Global tables and `initTables()` |
| `pos.go` | Position structure and FEN parsing |
| `moves.go` | Make/unmake move and null move |
| `gen.go` | Move generation |
| `attacks.go` | Attack detection |
| `legal.go` | Move legality checks |
| `swap.go` | Static Exchange Evaluation |
| `eval.go` | Position evaluation |
| `next.go` | Move ordering |
| `trans.go` | Transposition table |
| `search.go` | Search implementation |
| `main.go` | UCI loop and utilities |

---

## Credit

**Sungorus 1.4** was originally written by **Pablo Vazquez**.

This is a Go port of that engine.
