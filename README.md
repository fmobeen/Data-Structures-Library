# Data Structures Library

Python implementations of common linear data structures: linked lists, a stack and a queue.

## Tech Stack

- Python 3
- pytest

## What's Included

| Structure | File | Operations |
|---|---|---|
| Singly linked list | `SLL.py` | insert and delete at head or tail, search |
| Doubly linked list | `DLL.py` | insert and delete at head or tail, search |
| Circular singly linked list | `CSLL.py` | add, remove by value |
| Circular doubly linked list | `CDLL.py` | add, remove by value |
| Stack | `Stack.py` | push, pop, peek, size, empty check |
| Queue | `Queue.py` | enqueue, dequeue, peek, size, empty check |

## Project Structure

```text
DATASTRUCTURES/
└── src/
    ├── main/python/mylib/datastructures/linear/   # implementations
    └── test/test_SLL.py                           # singly linked list tests
```

## Getting Started

From `DATASTRUCTURES/src`, run any structure except `SLL.py` as a demo:

```bash
python -m main.python.mylib.datastructures.linear.Stack
```

## Testing

Tests cover the singly linked list only.

```bash
cd DATASTRUCTURES/src
pip install pytest
python -m pytest test/test_SLL.py
```

## Known Issue

In `CSLL.py`, removing the first node of a list with two or more nodes does not repoint the tail to the new head.
