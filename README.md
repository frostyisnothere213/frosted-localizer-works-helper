# Frosted Localization Works Helper
"A tool I have built and added onto as time went on." - Frosty

A tool that can (presumably) cut down the time spent on preparing localization entries for the technical side of things.
Requires Python.

-- TO DO: ADD PICTURES!!

## Features

### Convert / Fix
Replaces the newlines in the input text to the newline tag (`\n`). This tab can also help wrap your input in quotes or convert quotes to escape quotes (`\"`) with the options below the tab menu.

### Half Fix
Deletes (collapses) the newlines in the input text. Has an option to put a single space character in the place of the newline.

### Reverse
Replaces the newline tags in the input text to actual newlines. Has an option to remove quotes at the start and end of the input text.

### Increment
Option to repeat the input text while incrementing numbers at the count of the configurable step amount. Has placeholders for numbers that should not be changed in the input text.

### Find / Replace
Finds and replaces certain strings in the input text. Has options for RegEx and case-sensitivity.

### Clean
Helps tidy up the input text. Can do a number of things on the input text for final checking.

### YAML Format
Produces a YAML format with the input text as the key's value. Can configure the namespace of the key and the version.

### QOL Additions
A handful of things like using the output as input, exporting the output to a new file, auto-copy, live conversion etc.

## Installation

Simply download the source code, export the archive, and open a terminal. Install the required packages in `requirements.txt` and run the Python script.
