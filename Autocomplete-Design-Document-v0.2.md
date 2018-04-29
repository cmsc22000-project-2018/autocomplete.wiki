# Program Description
## Purpose
A tool which will either automatically complete a word entered by a user or, if prompted, will suggest all possible completions for a given prefix.

## Modes
1. **Interactive Mode** 

     Given a prefix typed by the user, the tool will automatically complete the word if the prefix only has one possible completion. If the user presses the Tab key, the tool will display a list of all possible completions of the prefix (or, if there are over ten possibilities, will indicate that there are too many options) from which the user can either select, or continue to type. 

1. **Batch Mode**

     Given a file containing a list of prefixes, provides the total number of completions available for each prefix. If prompted, will also produce all the possible completions for each prefix, up to a configurable maximum. 

## General Method
* Requires that a collection of words (typically "all" the words in the English language) are pre-loaded into the Redis server. 
* For testing purposes, the tool must also allow these words to be loaded from scratch when the tool starts running
* The collection of all words will be provided by a dictionary, stored as a trie

## Interface (ROUGH DRAFT)
### Interactive Mode
**To enter interactive mode, simply run ./autocomplete with no arguments or files attached.**

**Functionality occuring passively as the user types in the shell:**
* After any letter is typed or deleted, the current line in the shell will be pulled. Starting at the end of that line, ignoring special characters, the string after the most recent space character will be passed to get_valid_children and the resulting prefix struct will be stored.
* If the resulting prefix has only one valid child (including itself), the string mentioned above will be deleted from the end of the line and replaced by that valid child.

**Active functionality, requiring specific user request:**
* If a tab input is received, display **(!!! How this display works is still being determined by the shell team !!!)** the first 10 (by length, then alphabetization) children returned by get_valid_children above. If there were more than 10, also display a ... to indicate this. If there were none, display a message and allow the user to exit the 'selection' display with tab or esc.
* The user then either selects **(!!! Again, how this is done is still being determined !!!)** one of the displayed options, or exits the selection with tab or esc.

**Both of the preceding functionalities continue until the user exits the shell.

**Automatic completion (when prefix has only one completion):**

**_[TO DO]_**: Flesh out details. I am not sure this strategy will work? is it even possible using C? will it be too inefficient? Need help from team members who researched shells more extensively
* **Is there a way to keep track of each individual letter a user types and move down the tree in real-time?**
* Using a shell somehow, each individual letter/keystroke the user types will be tracked in order to move down the trie accordingly/in real-time.

     **_[Are we accounting for if a user deletes/changes their entry? Can we move back up the trie? Is this something we want to ask the trie team to incorporate in their trie struct?]_**
* Once a node is reached that has only one child, that child is automatically inserted

**When the Tab key is pressed:**
* When the tab key is pressed, the keystroke inputs and corresponding movement down the tree is halted
* All the qualifying descendants under the current position are listed (qualifies if the descendent is an actual complete word)

     **_[IF THE TREE CANNOT BE TRAVERSED IN REAL TIME AS THE USER TYPES LETTERS:]_**
* Given the prefix entered by the user, the trie will be searched (using trie functions provided by the trie team) in order to determine if the prefix exits within the trie
* If the prefix does not exist, return no result/error 

     **_[maybe we could have the option for the user to add the entry into the trie?]_**
* If the prefix exists, all of its qualifying descendants are listed
* **_Then, somehow, the user is allowed to choose from the list or continue typing_**

**_[NEED HELP WITH SHELL STUFF/USER INTERFACE/COMMAND LINE ARGUMENTS/AND HOW THEY ARE INCORPORATED INTO THIS]_**

### Batch Mode:

**To enter batch mode:**
* Run ./autocomplete with one (or optionally two) ints, and one (or optionally two) files.
* First flag indicates whether word options will additionally be displayed as opposed to just number of options. Mandatory, as the presence of this argument will also indicate that batch mode is desired.
* Second flag sets the number of words that will be displayed, assuming the flag above enables their display. Optional, as a default value is available.
* First file is the input file to be parsed by batch mode. **Not** an argument, piped in as usual via terminal. Mandatory.
* Second file is the output file to recieve the information returned. Likewise **not** an argument, but piped in as usual via terminal. Optional, as the output will default to stdout.

**Formatting of Input and Output**
* Input follows prefix\nprefix\nprefix style with a newline following each prefix. Non-letters will be ignored entirely, and _not_ end the prefix.
* Output will be formatted as prefix: num_completions [completion1, completion2, ... completionN]\n
* (With the bracketed words' presence determined by the first flag above, and N by the second)

# Implementation/Functions (Baseline)

**Refer to the [Trie Team's Design Document](https://github.com/cmsc22000-project-2018/redis-tries/wiki/Design-Document-v1) for the trie_t data structure and other baseline trie operations, as well as the [API Team's Design Document](https://github.com/cmsc22000-project-2018/api/wiki/Team-API:-Design-Document) for several more advanced functions such as get_valid_children etc.** 

### Class: Dictionary
**Data Types:**
* trie_t* dict

**Functions:**
* char** list_valid_children(char* pf, trie_t* dict, int tot_children)
* trie_t* define_new_word(char* pf, trie_t* dict)

### Class: Prefix_suggestions_t
**Data Types:**
* char* prefix
* char** possible_completions
* int* tot_completions

**Functions:** 
* int prefix_exists?(char* pf, trie_t* dict)

### Class: Shell
**Functions:**
* tab_pressed?
* next_entry
* mode?
* last_letter_typed

### Class: Batch
**Data Types:**
* file: file

**Functions:**
* void init_parser()
* void parse_next_prefix()
* void print_tot_completions(int max_words_shown)

### Class: Interactive
**Functions:**
* is_user_typing?



     