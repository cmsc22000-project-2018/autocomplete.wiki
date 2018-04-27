## Purpose
A tool which will either automatically complete a word entered by a user or, if prompted, will suggest all possible completions for a given prefix.

## Modes
1. **Interactive Mode** 

     Given a prefix typed by the user, the tool will automatically complete the word if the prefix only has one possible completion. If the user presses the Tab key, the tool will display a list of all possible completions of the prefix (or, if there are over ten possibilities, will indicate that there are too many options) from which the user can either select, or continue to type. 

1. **Batch Mode**

     Given a file containing a list of prefixes, provides the total number of completions available for each prefix. If prompted, will also produce all the possible completions for each prefix, up to a configurable maximum. 