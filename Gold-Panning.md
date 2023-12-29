> _**DISCLAIMER**_: "_**Please no unattended crafting, fishing, panning, resource gathering or killing mobs afk for ANY reason. If you are caught afk macroing resources, you will lose all gains and gear, zero tolerance policy.**_" 

> _**I DO NOT SUPPORT NOR ENCOURAGE AFK MACROING. ALWAYS FOLLOW THE SHARD RULES.**_

This is a system that makes it possible to greatly assist in marking the locations of large gold nuggets and the complete automation of the gold mining activity, just as other activities are easily macroed, such as fishing and mining. However, as already warned, _**I DO NOT SUPPORT NOR ENCOURAGE AFK MACROING**_.

This system is divided into 2 activities. The '**Search for new spot**' activity and the '**panning Runebook Travel**' activity, and they both need to be executed separated.


# 1st activity - Search for new spot

To be accurate, this system reads the coordinates of the spot with Large Gold Nugget being paned written on each item of a runebook. So, if you've have any panning runebook before, you'll need to remark all your spots using this **1st activity - Search for new spot** before using the Runebook panning.

![image](https://github.com/guicampos/uo-scripts/assets/702055/98d66acc-a13b-4de1-90c6-03e7910bd47b)

(example of a runebook used for this system. Every spot has a X, Y, Z, Graphic coordinate to guide the system to pan the exact location of a Large Nugget spot)


## Prerequisites: 

1. You must have THIS pan storage (Graphic ID 0x09D7) with several Gold Pans stored inside it. 

![image](https://github.com/guicampos/uo-scripts/assets/702055/303e1c5d-ee54-4ab8-add7-d4024b6d71b7)

2. You must have a bank crystal inside your backpack.

3. You must have some loose recall runes inside your backpack

4. You must have a runebook (with empty spots) inside your backpack

5. You must have a treasure key inside your backpack.

6. You must have a dress agent called 'panning' in your dress agent. Set it up with fishing gear to have at least 200 fishing.

![image](https://github.com/guicampos/uo-scripts/assets/702055/bbc13a68-00d0-4b91-8f74-1d6605e6c64f)

**7. You must check and confirm every variable in the script, specially those at // YOU MUST CHANGE THOSE section.**

## Usage

The **1st activity - Search for new spot** is done by manually calling the function ```panning_search_new_spot```. You can create a shortcut button in your ingame screen by clicking on the 'Create fast call gump' button on the handling panel.

![image](https://github.com/guicampos/uo-scripts/assets/702055/6073362a-dc23-4776-b654-dc85161127f8)

When all the prerequisites are checked and passing, all you have to do is stand at the closest point of a valid panning spot (check UOEvo documetation) and use the ```panning_search_new_spot``` button to start searching the near spots for large nuggets.

The first (and only) thing you should provide the script is targeting a valid runebook, with at least one rune spot left.

![image](https://github.com/guicampos/uo-scripts/assets/702055/4c4d4ddb-7a8b-48c1-a835-d9dfd9b9b8e8)

And wait and follow the messages on the screen.

You will notice that no other action is required. The script will handle every action needed to:

- Mark with fake graphics all valid water spots reachable by you
- Take a gold pan from out of the pan key
- Dress your panning clothes set
- Use the gold pan and target a valid pan spot
- wait for the panning complete
- empty and processes the pan results
- Cast the mark spell, etching the coordinates on the rune and storing the rune on the selected runebook.

The script will stop so you can move to another location if: 
- A large nugget is found (because we're searching for larges, not panning all the nuggets)
- A medium nugget is found (becase when there is a medium will never have a large one)
- The spot is already marked on that book as a large spot
- There is nothing to pan anymore

Once the spot is fully searched, the script will automatically reorganize and store the findings and stop, so you can move to another spot to continue searching.

Once you have a runebook full of Large Nuggets spots, rename it **mandatorily **to '_**Large Nuggets X**_', where X is the number of Large Nuggets books you have.

![image](https://github.com/guicampos/uo-scripts/assets/702055/aaf46052-03f7-4f1e-97bf-0c397cd8b798)

**This is mandatory to the next activity.**

![image](https://github.com/guicampos/uo-scripts/assets/702055/98d66acc-a13b-4de1-90c6-03e7910bd47b)

(a full runebook with the coordinates annotated on the rune name)

## reset or change the current working runebook 

If you need to reset or change your current runebook being used to mark new spots, you can do: 

tab '**Lists**' > tab '**Objects**', search and remove the ```LargeSpotBook``` object variable from the list.

Doing so makes the system ask you again for the runebook to be used.

![image](https://github.com/guicampos/uo-scripts/assets/702055/d07c949b-84cd-48f6-8a93-dfe9fb7e79d1) ![image](https://github.com/guicampos/uo-scripts/assets/702055/50cda503-c448-439b-ba8b-5f4eac402653)



## API REFERENCE

### Function call

`panning_search_new_spot(waterTilesRange)`

### Description
This function searches for new pan spots in water tiles and marks them in a runebook. It is designed for use in Ultima Online (UO) scripting using the Orion UO client.

### Parameters
- `waterTilesRange` (number): The range (in tiles) for searching water tiles.

### Returns
- `boolean`: Returns `true` if successful, indicating that all spots have been analyzed and marked, or `false` otherwise.

### Function Flow
1. Initializes AFK check and world saves loop.
2. Checks the availability of pan spots in the runebook.
3. Validates the runebook.
4. Closes the runebook gump.
5. Removes duplicate water tiles within the specified range.
6. Marks all water tiles on the map.
7. Searches for large pan spots and marks them in the runebook.
8. Skips medium pan spots (since they won't have large spots nearby).
9. Performs additional actions after analyzing all spots:
    - Trashes loot.
    - Fills a gold key.
    - Clears MiBs
    - Prints a message indicating that all spots have been analyzed.

### Exceptions
- Throws an error if the runebook gump is not found.

### Example Usage
```javascript
panning_search_new_spot(10); // Example usage with a waterTilesRange of 10
```

---

# 2nd activity - panning Runebook Travel

Now that you have walked a lot to find your spots with large nuggets, it's time to harvest them. 

This activity uses the function `panning_runebook_travel()` to read runebook with the **default name Large Nuggets #** and recall (sacred journey actually) serially to the spot locations written marked in the book. Then it uses the written coordinates to pinpoint the large nugget spot.


## Prerequisites

1. You must have THIS pan storage (Graphic ID 0x09D7) with several Gold Pans stored inside it. 

2. You must have a bank crystal inside your backpack.

3. You must have at least one runebook with large spots found by the 1st activity.

4. You must have a treasure key inside your backpack.

5. You must setup a dress agent called 'panning' in your dress agent. Set it up with fishing gear to have at least 200 fishing.

6. You must have a recorded macro called 'gohome' that recalls to your house, or any safe place.

**7. You must check and confirm every variable in the script, specially those at // YOU MUST CHANGE THOSE section.**

## Usage

The usage is fairly simple. Just stand on a safe place and call the `panning_runebook_travel()` function and watch the system working for you.

"_**Please no unattended crafting, fishing, panning, resource gathering or killing mobs afk for ANY reason. If you are caught afk macroing resources, you will lose all gains and gear, zero tolerance policy.**_" 

> _**I DO NOT SUPPORT NOR ENCOURAGE AFK MACROING. ALWAYS FOLLOW THE SHARD RULES.**_


## API REFERENCE

### Function Call
`panning_runebook_travel()`

### Description
This function automates the process of panning for large nuggets in Ultima Online (UO) using runebooks. It performs the following steps:

1. Retrieves available runebooks.
2. Filters out runebooks containing large nugget spots.
3. Opens each valid runebook.
4. Reads the positions of pan spots from the runebook.
5. Recalls to each spot and pans for large nuggets.
6. Performs cleanup actions after analyzing all spots.
7. Returns home using a recall macro.

### Usage
```javascript
panning_runebook_travel();
```

### Details
1. Initializes AFK check and world saves loop.
2. Retrieves all runebooks.
3. Filters out runebooks containing large nugget spots.
4. For each valid runebook:
    - Opens the runebook.
    - Reads the positions of pan spots.
    - Recalls to each spot.
    - Pans for large nuggets.
5. After analyzing all spots:
    - Trashes loot.
    - Fills a gold key.
    - Clears MiBs
    - Prints a message indicating that all books have been panned.
    - Returns home using a recall macro.

### Exceptions
- Throws an error if no runebooks are available or if no valid panning books are found.


# Multiple Books

This system was made with the intention of allowing several rune books to be run serially, that is, when the system finishes recalling the series of 16 spots from one book, another book is automatically loaded and processed in its entirety.

For this to be possible, simply have several books marked by the first activity (so that they have the X, Y, Z and graphic coordinates registered) and that all books have the pattern Large Nuggets #, where # is a numeric sequential number as their name. for each book you have.
