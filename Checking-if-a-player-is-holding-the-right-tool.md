# Checking if a player is holding the right tool
## Why would you ever need this?
Probably not surprisingly, this comes in useful in many cases. If you want to change the functionality of a tool, or run a function when a player is holding a tool, you need to check whether that player is holding the tool you want or not.
## How do you do that?
Glad you asked. For the sake of simplicity, let's make the appropriate tool any kind of hoe, since they don't have many more uses anyway and don't interact with most blocks in a special way in vanilla. Our final goal will be to write a private function, `__holding_right_tool(player, tool)`, which checks if player `player` is holding the right tool `tool` in their main hand. But first let's look at how we would do that: according to the [Scarpet API docs](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/Documentation.md), we can [retrieve information about what the player is holding](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/api/Entities.md#querye-holds-slot) by using the `query(entity, 'holds', slot?)` function.<br>
This function returns a list with 3 elements: `[id, Count, nbt]`. In this case we are not interested in how many hoes the player is holding (maximum is 1 anyway), nor about the nbt of the hoe; we just care that the player is using a hoe, so we are only interested in the first element of the list, `id`. To see whether player `player` is holding a diamond hoe in their main hand, for example, we can use<br>
`query(player, 'holds', 'mainhand'):0 == 'diamond_hoe'`<br>
So `query(player, 'holds', 'mainhand')` gives us the list with 3 elements and the `:0` returns the element in the list at index 0 (the first element), i.e. the id that we are interested in. We then use `== 'diamond_hoe'` to check if the id of the item is `'diamond_hoe'`.<br>
But we're not interested in diamond hoes, we want to know if the player is holding _any_ kind of hoe. We can do this in a few ways; the most obvious one is probably to check if the item is equal to any of the hoes:<br>
```
__holding_hoe(player) -> (
    item_in_main_hand = query(player, 'holds', 'mainhand'):0;
    return(
        item_in_main_hand == 'wooden_hoe'
     || item_in_main_hand == 'stone_hoe'
     || item_in_main_hand == 'iron_hoe'
     || item_in_main_hand == 'gold_hoe'
     || item_in_main_hand == 'diamond_hoe'
     || item_in_main_hand == 'netherite_hoe'
    )
)
```
This works, but it's quite bulky and ugly. Luckily scarpet supports regex comparisons (if you don't know what that is, there are many tutorials online explaining), allowing us to test simply if the id of the item contains a string. In this case, all hoes have `'_hoe'` in their id, so we can use the `~` [operator](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/language/Operators.md#matching-operator-) to check if that is found in our string:
```
__holding_hoe(player) -> (
    item_in_main_hand = query(player, 'holds', 'mainhand'):0;
    return(item_in_main_hand ~ '_hoe')
)
```
Much better. And it works, too. Now let's compact it even more. According to the [docs](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/api/Entities.md#entity-manipulation), `entity ~ feature` is an alias for `query(entity, feature)`. Since if `slot?` is not specified it defaults to `'mainhand'`, `query(player, 'holds', 'mainhand') <=> query(player, 'holds') <=> player ~ 'holds'`. To get the id of the item the player has in their main hand, therefore, we can just write `(player ~ 'holds'):0`, so in the end our function ends up looking like this:<br>
`__holding_hoe(player) -> (player ~ 'holds'):0 ~ '_hoe'`<br>
_Note that even though the `~` operator is used twice here, it has different functions. This is explained in greater detail in the documentation._<br>
<br>
Now the final step is to check if the player is simply holding the correct tool, not just whether they are holding a hoe. This means that if we want to check if a player is holding a pickaxe, we need to be able to check if `(player ~ 'holds'):0 ~ '_pickaxe'`, so we need to be able to change the regex string. The easiest way to do this is by allowing the regex to be passed to the function as an argument. So our function would finally look like this:<br>
`__holding_right_tool(player, tool) -> (player ~ 'holds'):0 ~ tool`<br>
<br>
Pretty cool stuff. Now if we want to check if gnembon is holding a shovel, we write `__holding_right_tool(player('gnembon'), '_shovel')`, and the function does the job for us.<br>
If you wanna use this in the game rather than inside a carpet script (.sc file), you will first need to use `/script run __holding_right_tool(player, tool) -> (player ~ 'holds'):0 ~ tool` to define the function, and then use it with `/script run __holding_right_tool(player('gnembon'), '_pickaxe')`.