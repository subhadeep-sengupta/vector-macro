## Vector macro

This is a implementation of Standard libraries vec![] macro. In this implementation we can use avec![] declarative macro to create a sized array and unsized array.

### Example:

```rust
avec![]
// Output: []
avec![1,2,3,4,5,6]
// Output: [1,2,3,4,5,6]
avec![Some(1), Some(2), Some(3)]
// Output: [Some(1), Some(2), Some(3)]
avec![2; 5]
// Output: [2,2,2,2,2]
avec![();2]
// Output: [(), ()]
```

### Usage

1. clone the repo `https://github.com/subhadeep-sengupta/vector-macro.git`
2. cd into vector-macro
3. run the command `cargo build`
4. run the tests `cargo test`

For development feel free to raise a PR!
