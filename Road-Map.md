# Road Map

There's a lot of exciting stuff to test out in the world dependently-typed languages

We will put a list of our ideas and goals on this page

* Make a parser for Predep-like language i.e. has properties
* Parser can type-check the data types
* Parser can interpret basic inline arithmetic properties like `int i : >5`
* Parser can do simple Hoare-logic prooving `{P} C {Q}`
* Parser can interpret `prop` definitions and look them up in different functions
* Parser can verify simple arithmetic contracts, like this

```rust
fn foo(int i : >0, int j: >0) -> int : >i >j
  i * j
```