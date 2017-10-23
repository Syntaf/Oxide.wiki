Dialogs and Layouts are the core UI components of Oxide. Every time you're constructing a window or displaying data, you'll likely be using a Dialog with a Layout. We can define each as the following:

* **Dialog**: A container for aggregating buttons, layouts, and labels into a single object. Simplifies event logic and avoids users having to keeping track of every individual widget created.
* **Layout**: A basic way of collecting a group of buttons and labels into a single object. Internally aligns owned widgets using a specified margin and can be passed into a dialog for displaying.

To visualize these components, consider the following Oxide program:

| Fig. 1 Program output | Fig. 2 Visualized  | 
|---|---|
| ![img](https://imgur.com/wuLiOaE.png)  | ![img](https://imgur.com/TwIwx0f.png)  |


Breaking it down, 