# Working with results

These keys work in the results pane. Run the query about totals from [the chapter before](queries.md), and press `Tab` to go there.

## Sort and search

`s` sorts by the selected column. Press it again to turn the order around, and a third time to have the old order back.

`/` shows only the rows that contain a text. `Esc` shows all again.

If not all rows have been read yet, the server does the sorting and searching. So you always get the right answer, not only one about the rows on your screen.

## Copy

Press `c`, and then a letter for what you want:

| Letter | What is copied |
|---|---|
| `c` | the cell |
| `r` | the row, with tabs between the values |
| `j` | the row as JSON |
| `i` | the row as an `INSERT` statement |

If pasting gives nothing, install `wl-clipboard` or `xclip`. Not every terminal lets a program use the clipboard directly.

## Draw a chart

Select the column `total` and press `p`:

```text
 total by name                                            4 rows
 Ada   █████████████████████████████████████████████  64.00
 Linus █████████████████▏                             24.50
 Alan  ██████████▎                                    14.70
 Grace ████████▊                                      12.50
```

`←` and `→` choose another column of numbers, and `p` changes between bars and a line.

## Look into JSON

Run `select name, info from products`, go to a value in the column `info`, and press `v`:

```text
 info
 ▾ 2 fields
     color: blue
   ▾ sizes: 2 items
       0: S
       1: L
```

`←` folds a part, and `→` unfolds it.

## Export to a file

Press `x`. The end of the file name decides what kind of file it becomes, and `Tab` goes through the kinds: CSV, JSON, Excel and Markdown.

```text
 Export to CSV file: query.csv
```

All rows are written, also those you have not scrolled to yet.

About Excel: numbers and dates are real numbers and dates there. Numbers with more than 15 digits become text, because Excel would change their last digits. An Excel sheet holds about a million rows, so for more than that use CSV.

## Import a CSV file

In the table list, press `i` on a table. The first line of the file must name the columns. If one line is wrong, nothing at all is added.

Next: [Changing data](changing-data.md)
