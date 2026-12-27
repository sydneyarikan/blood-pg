# All keys

These are the same lists that `F1` shows. The bottom line of the screen has those that work right now.

## Anywhere

| Key | What it does |
|---|---|
| F1 | this list |
| F2 | search the queries you ran before |
| F3 | queries you kept under a name |
| F7 | what the server is doing: queries, locks and table sizes |
| F8 | a map of the tables and their foreign keys |
| F9 | the list of connections, to switch to another database |
| Tab, Shift-Tab | next or previous pane |
| Ctrl-T, Ctrl-G, Ctrl-X | new tab, next tab, close tab |
| Ctrl-L | messages that programs send with NOTIFY |
| Ctrl-C | cancel the running query |
| Ctrl-Q | quit |
| blood-pg docs | typed in the shell: a tutorial, in your browser |

## Editor

| Key | What it does |
|---|---|
| F5 or Ctrl-R | run the statement at the cursor |
| F6 | run everything in the editor |
| F4 | show the plan of the statement and where its time goes |
| Tab | accept a suggestion |
| Ctrl-Space | ask for suggestions |
| Ctrl-F | format: lay out the SQL |
| Ctrl-S | keep the query under a name; {{word}} is a blank to fill in |
| Ctrl-P, Ctrl-N | older or newer query |
| Ctrl-Z, Ctrl-Y | undo, redo |

## Tables

| Key | What it does |
|---|---|
| Enter | show the rows, or fold a schema |
| d | everything about the table: indexes, constraints, triggers and more |
| s | search all tables for a value |
| i | import a CSV file |
| a | add a row |
| g | write an INSERT that makes test data |
| / | filter the list |
| r | read the list again |

## Results

| Key | What it does |
|---|---|
| Arrows | move; more rows are read as you reach the end |
| Enter | the whole row |
| f | follow the foreign key in this cell |
| b | back to the result before |
| s | sort by this column: up, down, not at all |
| / | show only rows with some text; Esc shows all again |
| c | copy the cell or the row |
| e | change this cell |
| a | add a row |
| d | delete this row; on a row marked for deletion, keep it |
| w | look at the collected changes, and make them all |
| v | look into a JSON value |
| p | draw a chart |
| x | export to CSV, JSON, Excel or Markdown; Tab changes which |
| s, before a change runs | collect it, to run it together with others |

## In a chart

| Key | What it does |
|---|---|
| Left, Right | another column of numbers |
| p | bars or a line |

## In a JSON value

| Key | What it does |
|---|---|
| Left, Right, Enter | fold, unfold, either |
| c | copy the value |

## In the details of a table

| Key | What it does |
|---|---|
| Enter, b | go to the table that a line names, and back |
| e | put the CREATE statements into the editor |
| o | show its rows |

## In messages

| Key | What it does |
|---|---|
| l | choose the channels to listen to; none to stop |
| n | send a message |
| x | clear the list |
| c | copy the message |

## On the server screen

| Key | What it does |
|---|---|
| 1, 2, 3 or Tab | queries, locks, table sizes |
| c | cancel the selected query |

## On the map

| Key | What it does |
|---|---|
| Arrows | choose a table |
| Enter | put it in the middle |
| b | back to the one before |
| d | everything about it |
| o | show its rows |
| Esc or q | close, here and in every other panel |

## In a Redis database

| Key | What it does |
|---|---|
| : | type any Redis command; ↑ and ↓ bring back earlier ones |
| / | search for keys: text, or a pattern with * and ? |
| Tab | from the keys to the value, and back |
| Enter | show one element in full |
| Esc | back to the value |
| e | change: puts the command in the line, for you to edit |
| d | delete the key, or on the right the element |
| t | how long the key lives |
| c | copy the name or the value |
| i | facts about the server |
| r | read the keys again |
| Ctrl-C | end a command that waits |
| F9 | the list of connections |
| Ctrl-Q | quit |

Next: [When something goes wrong](problems.md)
