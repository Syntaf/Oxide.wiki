Thanks to Cargo, setting up an oxide project is stupid-simple! Firstly, you'll need to create a cargo project:

```
> cargo new myprogram --bin
    Created binary (application) `myprogram` project
```

we're specifying `--bin` here in order to create a binary project (something that compiles into an executable). Next, go head into the _myprogram_ directory and open up the cargo.toml to add the oxide and rustty dependency:

```toml
[package]
name = "myprogram"
version = "0.1.0"
authors = ["You <you@gmail.com>"]

[dependencies]
rustty = "*"
rustty-oxide = "*"
```

Remember that Oxide is an **extension** on rustty, not a standalone terminal graphics library. Rustty will be responsible for event handling and low level screen rendering, while Oxide will provide high level UI components for building beautiful GUI's.

Lastly, we'll need to include the two crates in our _main.rs_ file. The project should now compile and run.

```rust
// main.rs
extern crate rustty;
extern crate rustty_oxide as oxide;

fn main() {
    println!("Wow it worked!");
}
```

Check out the next section **Oxide Widgets** for a walk-through on the default UI components and how to use them.