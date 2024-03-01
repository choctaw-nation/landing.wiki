The base Choctaw Navwalker is, essentially, a fork of the Bootstrap 5 navwalker, but it extends the `WP_Nav_Walker` class. The Mega-Menu is a sub-class of the Choctaw Navwalker, so it inherits all the previous properties and extends some of the methods.

## Wiring up the menu and ACF Options
The `end_lvl` method of the `Mega_Menu` grabs the "main-menu" nav-menu location and loops through the assigned menu, checking for all the IDs and setting up a new property `last_item_ids` that is an array of (you guessed it), last item ids. Each time the `end_lvl` method is called, it calls the `get_the_mega_menu_content` method, which does nothing if the passed `id` isn't a part of the `last_items_id` array. If it _does_ exist in the array, it wires up a new instance of the `Mega_Menu_Content` ACF class.

## Mega_Menu_Content
Tightly coupled to the Mega Menu Options page and fields, this provides a simple API: `get_the_content` and `get_the_featured_event`. Each method returns a string that visually is the same but does some work under the hood to surface the correct markup.

---

## A word on Polymorphism
These classes work because they all inherit methods and properties from the `WP_Nav_Walker` class. While there are lots of extra methods inside of the classes written, they all provide the same 4 public methods: start/end lvl, and start/end el. The WordPress app is expecting a class with these 4 methods, but doesn't _really_ care about how their implemented. Because of the commitment to backwards compatibility, the original class doesn't make use of newer language features and is generally vague about how it works.

Polymorphism allows our classes to keep the same basic API (4 public start/end methods), while changing the internal bits of how the class is _actually_ working.

With these new classes, it should be easy to identify:
1. What's going on in each major method
2. Where to look to add bootstrap utility classes
3. How to modify other bits of functionality.