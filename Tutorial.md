Foam is an esoteric programming language based on Forth. The name arises because *foam* is a synonym of *froth*, which is a misspelling of *forth*.

    [. .'|: ~|]: ~

Foam code is made up of tokens. In the following program:

    .' |Hello, World!|

`.'` represents the token `.'`, and `|Hello, World!|` represents the token `Hello, World!` The only purpose of the bars (`||`) is to allow characters that would normally not be possible to write in tokens (e.g. spaces and newlines).

Foam is a concatenative programming language, like Forth, so most tokens modify a stack.

"Wait," you might be thinking. "If the `|Hello, World!|` is just another token, and tokens are executed, does that mean that Foam has a token named `Hello, World`!"

This is good thinking. What you must realize is that not all tokens are executed, because Foam programs have the ability to modify themselves at run-time. Certain tokens have the ability to modify other ones. In particular, the token `.'` will read the next token and then output it. The same program could have been written as:

    ' |Hello, World!| ."

In this case, the `'` takes the next token and pushes it to the stack, and then the `."` is executed, which pops a string off of the stack and outputs it.