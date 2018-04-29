To parse a file with `hnix` and pretty print the result:

    hnix FILE.nix

To do the same with C++ Nix (as well as for any of the following commands):

    nix-instantiate FILE.nix

Evaluate a raw expression with C++ Nix:

    nix-instantiate --eval -E '1 + 2'

To parse just an expression:

    hnix --expr '1'

To evaluate a file and print the resulting value:

    hnix --eval FILE.nix

To evaluate just a string:

    hnix --eval --expr 'import <nixpkgs> {}'

To see much more stack trace information:

    hnix -v2 --eval --expr 'import <nixpkgs> {}'

## Options supported only by hnix

To see value provenance and thunk context:

    hnix -v2 --values --thunk --eval --expr 'import <nixpkgs> {}'

To see tracing as the evaluator runs (note that building with `cabal configure --flags=tracing` will produce much more output than this):

    hnix --trace --eval --expr 'import <nixpkgs> {}'

To attempt to generate a reduced test case demonstrating an error:

    hnix --reduce bug.nix --eval --expr 'import <nixpkgs> {}'