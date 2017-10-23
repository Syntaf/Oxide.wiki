Dialogs and Layouts are the core UI components of Oxide. Every time you're constructing a window or displaying data, you'll likely be using a Dialog with a Layout. We can define each as the following:

* **Dialog**: A container for aggregating buttons, layouts, and labels into a single object. Simplifies event logic and avoids users having to keeping track of every individual widget created.
* **Layout**: A basic way of collecting a group of buttons and labels into a single object. Internally aligns owned widgets using a specified margin and can be passed into a dialog for displaying.

If this sounds any bit confusing to you, hopefully an example will clear things right up. Using the project we setup in [[getting starting]], lets create our initial rustty loop:

```rust
extern crate rustty;
extern crate rustty_oxide as oxide;

use std::time::Duration;
use rustty::{Terminal, Event};

fn main() {
    
```

Upon running this, rustty will render an empty screen and await the 'q' key to be pressed before quitting. There isn't any oxide widgets in here yet though, so lets start by adding the simplest widget possible: `oxide::Label`

```rust
extern crate rustty;
extern crate rustty_oxide as oxide;

use std::time::Duration;
use rustty::{Terminal,Event};
use oxide::core::{HorizontalAlign, VerticalAlign, Widget};
use oxide::{Label};

fn main() {
    let mut term = Terminal::new().unwrap();

    // create a label 30 columns wide, 1 row long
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

When you run this now, you'll 

To visualize these components, consider the following Oxide program:

![img](https://imgur.com/wuLiOaE.png)
![img](https://imgur.com/TwIwx0f.png)  |


Breaking it down, 