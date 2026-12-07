# Designing a Pattern Searching Algorithm From Scratch: Logic, Flowcharts, and Pseudocode

When you are staring down thousands of lines of system logs trying to track down a single `"ERROR"` message, reading line by line is not an option. That real-world problem is the exact scenario behind Codecademy’s **Software Development Concepts** project: designing a pattern searching algorithm before writing a single line of production code.

Instead of jumping straight into a programming language, breaking a problem down into plain-English steps, an ANSI flowchart, and structured pseudocode forces you to catch edge cases early—like what happens when a log line contains a partial match before the actual target word.

---

## 1. Planning the Algorithm

The core goal is straightforward: take two strings—`text` (the log message) and `pattern` (the target word)—and report whether `pattern` appears anywhere inside `text`. To handle partial matches cleanly without skipping characters, the algorithm tracks two index positions (`text_index` and `pattern_index`) alongside a boolean flag (`pattern_found`).

1. **Get Inputs:** Accept two string values: `text` and `pattern`.
2. **Initialize Tracking Variables:** Set `text_index = 0`, `pattern_index = 0`, and `pattern_found = False`.
3. **Check Text Boundary:** Check if `text_index` has reached the end of `text` or if `pattern_found` is already `True`. If yes, jump to Step 9; otherwise, continue to Step 4.
4. **Compare Current Characters:** Compare `text[text_index + pattern_index]` with `pattern[pattern_index]`. If they match, continue to Step 5; if not, jump to Step 7.
5. **Advance Pattern Position:** Increment `pattern_index` by `1` to check the next character in `pattern`.
6. **Check Full Match:** If `pattern_index` equals the length of `pattern`, set `pattern_found = True` and jump to Step 9. Otherwise, loop back to Step 4.
7. **Reset Pattern Progress:** On a mismatch, reset `pattern_index` back to `0`.
8. **Advance Text Position:** Increment `text_index` by `1` to shift the starting position in `text` forward by one character, then loop back to Step 3.
9. **Notify the User:** If `pattern_found` is `True`, output `"Pattern found"`; otherwise, output `"Pattern not found"`.

---

## 2. Visualizing the Logic with an ANSI Flowchart

Translating written steps into standard ANSI flowchart symbols makes loops and decision branches immediately visible:

* **Ovals (Terminals)** mark `Start` and `End`.
* **Parallelograms (Data)** handle reading the input strings and displaying the final result.
* **Rectangles (Processes)** initialize and update `text_index`, `pattern_index`, and `pattern_found`.
* **Diamonds (Decisions)** control the outer boundary check, the character-by-character comparison, and the final output branch.

![Pattern Searching Algorithm Flowchart](./pattern-search-flowchart.png)

---

## 3. Dry-Running the Flowchart Against Test Cases

Before translating the diagram into pseudocode, I traced three test cases through every branch of the flowchart to verify that the loops exited properly:

| Test Case | `text` | `pattern` | Expected Output | Flowchart Trace & Result |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `"ERROR: Invalid function arguments"` | `"ERROR"` | Pattern found | **Pass:** Matches all 5 characters starting at `text_index = 0`. Once `pattern_index` reaches `5`, `pattern_found` flips to `True` and outputs `"Pattern found"`. |
| **2** | `"ERROR: Out of memory"` | `"network"` | Pattern not found | **Pass:** Fails on the first character (`"n"`) at every index, resetting `pattern_index = 0` and advancing `text_index` to `20`. Exits cleanly and outputs `"Pattern not found"`. |
| **3** | `"ERROR: The file is write-protected"` | `"protected"` | Pattern found | **Pass:** Advances `text_index` across `"ERROR: The file is write-"` (`0`–`24`), then matches all 9 characters of `"protected"` starting at index `25` and outputs `"Pattern found"`. |

---

## 4. Translating the Chart into Pseudocode

With a verified flowchart in hand, converting the visual branches into language-agnostic pseudocode becomes a direct one-to-one translation:

```text
define text
define pattern

create a text_index variable and set it to 0
create a pattern_index variable and set it to 0
create a pattern_found variable and set it to False

while text_index is less than the length of text and pattern_found is False:
  if the character at text[text_index + pattern_index] is equal to the character at pattern[pattern_index]:
    increment pattern_index by 1
    if pattern_index is equal to the length of pattern:
      set pattern_found to True
  otherwise:
    set pattern_index to 0
    increment text_index by 1

if pattern_found is equal to True:
  output "Pattern found"
otherwise:
  output "Pattern not found"
```

---

## Conclusion

Stepping back to plan an algorithm before opening an IDE pays off immediately. Laying out the logic in plain text, mapping the loops in an ANSI flowchart, and testing edge cases by hand caught potential off-by-one and partial-match issues before any syntax entered the picture. From here, the pseudocode above can be implemented cleanly in Python, JavaScript, or any other language in minutes.