A utility to generate multiple word files with random words in them.

## Usage
`./Generator <WORDS> [params]`

## Parameters:
| Switch |  | Description | Optional | 
|--|--|--|--|
| WORDS |  | Number of words in file (separated by space)| NO|
| \-\-range MIN MAX | -r |Word size range |YES *(default "1 5")* |
| \-\-help | -h |Show this help message |YES |
| \-\-alphabet ALPHABET | -a |Alphabet used to generate words | YES *(default "abcdefghijklmnopqrstuvwxyz")*|
|\-\-output_dir DIRECTORY|-od|Save output files into this directory| YES *(default ".")*|