## @CommandInfo
Can be used in both function to create a simple command or in classes to make a maincommand like '/home' and inside you can declare function command `set` and the output will be `/home set`

int required : default 0
- Min of arguments to check / if not send no_arg msg

String name : default name of the function
- Name of the command

String[] alias : default []
- Aliases of the commands

## @CommandPermission
You can place it where @CommandInfo is for adding permission to the command 

String value 
- Permission to add

## @Msg
Used for 2 error if placed near @CommandInfo it will replace the error for not enough arguments, with a value
or it can be near a parameter if there is a error during parsing it will show the value of @Msg
```java
@CommandInfo
public void msg(Player player,@Msg("no_player_found")Player reciver,String[] args)
```

String value : String or Code of the msg

boolean isKey : default true
- Yes : it will use the value as a key for the Messanger
- No : it will use value as a string to send

## @Tab
Used near @CommandInfo will create an autocomplete of the command

String value
- It can be both fixed string like ("world,nether,end|tp,move")
   - Where the `,` is the tab delimiter and the `|` is used for multiple options of tab
- It can be used as a method and need to be the same a method like below for a simple warp tab complete
```java
    @CommandInfo(name = "warp")
    @Tab(value = "onWarpComplete", isMethod = true)
    public void warp(Player player, String warp) {
        if (warp == null) {
            messenger.sendMsg("warp_start", player);

            for (WarpNode value : nodes.values()) {
                messenger.sendMsg("warp_node", player, Map.of("name", value.getId(), "description", value.getDescription()));
            }
            messenger.sendMsg("warp_end", player);
            return;
        }
        String name = warp.toLowerCase(Locale.ROOT);
        WarpNode node = nodes.get(name);
        if (node == null) {
            messenger.sendMsg("warp_not_found", player);
            return;
        }
        teleportPlayer(player, node.getLocation(), node.getName());
    }

    public List<String> onWarpComplete(CommandSender sender, String[] args) {
        if (args.length == 1) {
            return nodeList.stream()
                    .map(WarpNode::getId)
                    .collect(Collectors.toList());
        }
        return List.of();
    }
```