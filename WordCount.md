Creates dictionary of words (or n-grams) contained in input files and counts their frequency.

## Usage
`./WordCount <FILES> [params]`

## Parameters:
| Switch |  | Description | Optional | 
|--|--|--|--|
| FILES |  | Source files (separated by space)| NO|
| \-\-ngram COUNT | -n |How much words is one word |YES *(default 1)* |
| \-\-help | -h |Show this help message |YES |
| \-\-divider CHAR | -d |What will be considered as word divider | YES *(default " ")*|
|\-\-new_line_divider|-nld|New line in file is also divider| YES|
|\-\-multi_threaded|-mt|Run each file in different thread| YES|
|\-\-output_file FILENAME|-of|Print output into file| YES|