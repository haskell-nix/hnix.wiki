* Main word in function names is a verb.
  * Builders are functions - they start with `mk`
  * Unnamed local functions are named `fun`.
  * Unnamed *recursive* local functions are named `go`. If the function does not have recursion - please, do not mislead people with `go` name.
  * Functions that are a generalized/customizable/transformation allowing a version of some other simpler implementation function & shares a name with it - ends with `F`, as having a higher-order functor nature added to the main implementation. Examples would be `MonadThunk{,F}` type classes with functions accordingly named ending in `{,F}`, as `F` functions take in a Kleisli arrow they pass around.
    
    Quite frequently the code implementation is too generalized (for example the `Value` module methods) for "project as a library" purposes, while for `project as a working project" purposes the default implementation are created, in that case the generalized versions become renamed to have `F`.
    
* Main word in a variable/data type (kind `*`) - is (mainly) a noun.
  * Data & type constructors are considered variables - they are nouns.
  * Data type records start with a `get`.
  * `newtype`s go without record deconstructor & use `coerce` instead. If newtype is too hard to `coerce` - only then record starting in `unTypeName` can be added.
* Starting anything with `_` reserved to named bottom/typed holes. GHC & HLS specifically support this way. Those provide code readability, for example `otherwise` says nothing, `_NixStringOrStringLike` - is descriptive, so when bottom trap bug is found - contributor can tell for what case that bottom was created for. They also give a hint at the functionality to implement, or functionality/argument that can be reduced.