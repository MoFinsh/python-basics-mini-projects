# Mini Chatbot (Python CLI)

A simple rule‑based command-line chatbot built in Python to practice working with dictionaries, functions, loops, and the `random` module.

---

## Problem

Practice Python basics by building an interactive chatbot that:

- Responds to user input based on predefined keywords.
- Provides slightly different replies by choosing randomly from a list.
- Keeps the conversation running in a loop until the user decides to exit.

---

## Tools

- Python 3 (standard library only)

Key concepts:
- Dictionaries
- Functions
- Loops (`while`)
- Conditional checks (`if` / `in`)
- Using the `random` module

---

## Main Features

- Greets the user and starts a simple chat in the terminal.
- Uses a `responses` dictionary that maps keywords (e.g. `"hello"`, `"how are you"`, `"goodbye"`) to multiple possible replies.
- Checks if any keyword exists in the user’s message and returns a matching response.
- Selects a random reply from the list using `random.choice` to avoid repetitive answers.
- Falls back to a default response when the message is not understood.
- Ends the conversation gracefully when the user types `"goodbye"`.

---

## What I Learned

- How to use **dictionaries** to map patterns (keywords) to lists of responses.
- Organizing logic into **functions** (`get_response`, `chatbot`) for cleaner code.
- Working with the **`random`** module to introduce variation in program output.
- Building an interactive **CLI loop** that runs until a specific exit condition is met.
- Understanding the basic idea of **rule‑based chatbots**, as a first step before moving to NLP or ML‑based chatbots.