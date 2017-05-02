There are a handful of helper functions that exist throughout yaaz to make other scripting easier.

# Inventory

### Have()

You can use `have(item)` to easily check if the player has something. This checks their current inventory and, if appropriate, their current equipment. It is often easier (and more readable) than checking `item_amount($item[baseball]) > 0`, though is functionally similar.

Example:

    if (have($item[bottle of goofballs]))
    {
        log("You have some goofballs!);
    }

# Printing

### Progress bars

To create a progress bar use:

`progress(current, max, message)`

Example:

    int desks = to_int(get_property("writingDesksDefeated"));
    progress(desks, 5, "Writing desks defeated");


### Logging

To log messages use:

* `log(string)` 
* `warning(string)`
* `error(string)`
* `info(string)`
* `debug(string)`

info() and debug() only will display if the player has set the appropriate log level, otherwise will be silent.

#### Logging support functions
`Wrap(...)` has a few forms, but will try to wrap objects for use with `log()` and related functions. For the most part you can send just about any sort of thing to `wrap()`, like items (`wrap($item[cast])`) or monsters (`wrap($monster[demoninja])`). This will create a wiki link and colorize the object for use with `log()` and related.

Example:

    log("Trying to get a " + wrap($item[hot wing]) + ".");

In addition, when it comes to items, you can have it pluralize things appropriately by using `wrap(item, qty)`:

    int wings = item_amount($item[hot wing]);
    log("You have " + wings + " " + wrap($item[hot wing], wings));