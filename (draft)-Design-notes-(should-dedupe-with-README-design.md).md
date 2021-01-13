Module connections over the project:
Simplified idealistic graph with transitive edges removed:
![hnix-nontransitive-deps](https://user-images.githubusercontent.com/20933385/103022798-5bd2a400-4555-11eb-9deb-9cf51eb20f66.png)
Real graph of imports:
![hnix-modules](https://user-images.githubusercontent.com/20933385/103022528-cf27e600-4554-11eb-8cb2-2779016b63eb.png)
_(2020-12-23)_

---

`*F` types used around `Fix`, for example in parsers - are so called "unfixed" types for/from recursion schemes (common recursive operations), these types are a generalization of the recursive data types into open (non-explicitly recursive, but allowed through polymorphism) form. So `Fix`ed data type versions - are (equivalent to/are) regular data types to work with (aka list), and the `*F` - are their generalizations (one layer open for possible recursion (through self-application) - but without explicit recursion). `*F` is a type that both can become recursive structure by applying `Fix` to it, and as a single layer of the structure - internal value/data can be extracted from it in the initial form. For example - from the list cell the value extracts in the initial form, and it is impossible to extract initial data from the list (recursive structure) without referring to list cells (without referring to building blocks - the recursive structure can transform only into the recursive structure - which never terminates into receiving initial data), so addressing the cell in a list - is a `unFix` of a list to the outermost cell, and from the cell the data can be extracted.

In theoretical terms: `*F` "unfixed" type - is a the `F (A)` (initial object) in particular F-algebra that uses `Fix` (direct recursion) on functor. All basic recursion schemes are F-algebras with direct recursion.

Fixed types - are the actual presentation of the data types.