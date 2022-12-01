# I want to download Stockfish, where can I find the links?

### Official  
* [Stockfish 15](https://stockfishchess.org/download/)  

Latest development builds:  

1. Navigate our [Actions](https://github.com/official-stockfish/Stockfish/actions?query=branch%3Amaster+event%3Apush+is%3Asuccess)
2. Click on the first workflow run
3. Scroll to the bottom of the page
4. Select the corresponding binary.

### Unofficial
* [Get the latest development build](https://abrok.eu/stockfish/)

# I want to contribute to Stockfish, where do I start?

New commits to stockfish can mostly be categorised in 2 categories.
* Non functional changes
* Functional changes

### Non functional changes

Are changes that dont change the search behaviour, for example:
1. Code cleanups
2. Comments
3. New commands

### Functional changes

These change the search behaviour and lead to a different search tree.  
Every functional patch (commit) has to be verified by [fishtest](https://tests.stockfishchess.org/tests), our testing framework.

You can follow the steps described in our fishtest wiki, to create your first test.  
https://github.com/glinscott/fishtest/wiki/Creating-my-first-test


