Labels and Buttons are the simplest form of widgets offered by Oxide, and the easiest to start out with. To define each:

* A **Label** is a container which holds text and renders that text to the terminal screen
* A **Button** is a label that watches for a specified key press to move from the neutral state to the pressed state

Lets take a look at what a label is first, using the project created in [[setting up your first project]] lets create a simple rustty loop first:

```rust
extern crate rustty;
extern crate rustty_oxide as oxide;

use std::time::Duration;
use rustty::{Terminal, Event};

fn main() {
    
```

Upon running this, rustty will render an empty screen and await the 'q' key to be pressed before quitting. There isn't any oxide widgets in here yet though, so now lets add a _Label_ to start:

```rust
extern crate rustty;
extern crate rustty_oxide as oxide;

use std::time::Duration;
use rustty::{Terminal,Event};
use oxide::core::{HorizontalAlign, VerticalAlign, Widget};
use oxide::{Label};

fn main() {
    let mut term = Terminal::new().unwrap();

    // 30 columns wide, 1 row high
    let mut my_label = Label::new(30, 1);
    my_label.set_text("Heya, I'm a centered label!");
    my_label.pack(&term, HorizontalAlign::Middle, VerticalAlign::Middle, (0,0));

    'main: loop {
        while let Some(Event::Key(ch)) = term.get_event(Duration::from_secs(0)).unwrap() {
            match ch {
                'q' => break 'main,
                _   => {}
            }
        }

        my_label.draw(&mut term);
        term.swap_buffers().unwrap();
    }
}
```

When you run the project this time, you'll get a lovely label in the center of your screen. Here's what each new block of code does:

```rust 
use oxide::core::{HorizontalAlign, VerticalAlign, Widget};
use oxide::{Label};
```
Since we're using Label, HorizontalAlign, and VerticalAlign in the code those includes are pretty straight forward, but what about Widget? 

If you read the Oxide manifesto, you'll know that all UI components inherit from the central Widget trait, which provides basic functionality like packing, resizing, and drawing. Since we're using this functionality in our code (draw and pack), we have to include Widget.

```rust 
let mut my_label = Label::new(30, 1);
my_label.set_text("Heya, I'm a centered label!");
```
Here is where the label initialization is done with `Label::new`. The label constructor accepts two arguments: a column width and column height. If text ends up extending beyond this defined size, oxide will simply truncate that text. 