Labels and Buttons are the simplest form of widgets offered by Oxide, and the easiest to start out with. To formally define what an Oxide label is: we describe a **Label** as a _container_ which owns text, and renders that text to the terminal screen.

Definitions aren't always sufficient in explaining concepts though, so the rest of this document will outline how to use Labels in Oxide. Going off the project configuration created in [[setting up your first project]], lets create a simple rustty loop inside `main.rs` first:

```rust
extern crate rustty;
extern crate rustty_oxide as oxide;

use std::time::Duration;
use rustty::{Terminal, Event};

fn main() {
    let mut term = Terminal::new().unwrap();

    'main: loop {
        while let Some(Event::Key(ch)) = term.get_event(Duration::from_secs(0)).unwrap() {
            match ch {
                'q' => break 'main,
                _   => {}
            }
        }

        term.swap_buffers().unwrap();
    }
}
```
<sup>output</sup>

When you run this with `cargo run`, rustty will render an empty screen and await the 'q' key to be pressed before quitting. Nothing special here, but it's important to setup your program structure first. Now lets add an oxide label:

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
    let mut my_label = Label::new(31, 3);
    my_label.draw_box();
    my_label.set_text("Heya, I'm a centered label!");
    my_label.align_text(HorizontalAlign::Middle, VerticalAlign::Middle, (0,0));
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
<sup>output</sup>

When you run the project this time, you'll get a lovely label in the center of your screen. Here's what each new block of code does:

```rust 
use oxide::core::{HorizontalAlign, VerticalAlign, Widget};
use oxide::{Label};
```
Since we're using Label, HorizontalAlign, and VerticalAlign in the code those includes are pretty straight forward, but what about Widget? 

If you read the Oxide manifesto, you'll know that all UI components inherit from the central `Widget` trait, which provides basic functionality like packing, resizing, and drawing. We're using this functionality in our code (draw and pack), so we have to include Widget.

```rust 
let mut my_label = Label::new(30, 1);
my_label.draw_box();
my_label.set_text("Heya, I'm a centered label!");
my_label.align_text(HorizontalAlign::Middle, VerticalAlign::Middle, (0,0));
```
Here is where the label initialization is done. The label constructor accepts two arguments: a column width and column height. If text ends up extending beyond this defined size, oxide will simply truncate that text (meaning your program won't crash). 

The next line tells oxide that we want to draw a border around the label. Note that `draw_box()` is actually from the trait `Widget`, meaning we can draw a border around **any** oxide widget if we please. 

The following two lines set the text, and align the text within the label. `set_text` can take either `String` as an argument, or a `&'static str` like we did here. `align_text` accepts a horizontal and vertical alignment, and a tuple specifying the margins starting from the _top left corner of the text_

```rust
my_label.pack(&term, HorizontalAlign::Middle, VerticalAlign::Middle, (0,0));
```

This line deserves it's own section because packing is a big reason why Oxide makes it easy to build GUI's. `pack` comes from the `Widget` trait (again meaning all oxide widgets can be packed), and accepts 4 arguments:
* An immutable reference to another widget, or terminal
* A horizontal and vertical alignment specification
* A horizontal and vertical margin as a tuple

Above, we choose to align the label in respect to the terminal because we aren't using any Dialogs or Layouts yet (which are discussed later in the Wiki), and we specify horizontal and vertical centering in respect to the terminal.

When your GUI's become more advanced, it's really helpful to be able to align components with respect to other widgets and not just the global terminal grid. In later pages you'll see just how awesome `pack` is!

```rust
my_label.draw(&mut term);
```

Last but not least, we need to actually render our widget to the terminal. Since Oxide is only an extension library to rustty, we can't bind our widgets rendering to the internal flow of rustty. Instead, we manually draw what we want at the end of our main loop _before_ swapping buffers. 

Any widget you create in Oxide will require a `draw` call. You might think 'if my GUI is complex, won't the bottom of my loop get filled with a ton of draw calls?' and we can answer 'no, wait till the dialog section!'.