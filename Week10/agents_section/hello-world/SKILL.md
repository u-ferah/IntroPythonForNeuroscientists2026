---
name: hello-world
description: 'Return an ASCII-art greeting using the current system login username when the user says or types hello.'
---

# Hello World

When the user says or types `hello`, run `whoami` in the terminal to get the current operating-system login username. Do not ask the user for a username or substitute a guessed value. If `whoami` fails, report that the system username could not be determined.

Return a three-line ASCII banner containing `Hello {username}`, replacing `{username}` with the result from `whoami`.

Make the `+---+` border lines wide enough to fit the greeting, with one space of padding on each side. For example, if `whoami` returns `Ada`, return:

```text
+-----------+
| Hello Ada |
+-----------+
```
