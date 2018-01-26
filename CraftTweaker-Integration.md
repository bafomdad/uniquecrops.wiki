# CraftTweaker Support

Recently (as of version 0.1.52 on Minecraft 1.12.2), the mod now has crafttweaker support for its seed crafting recipes. See [Artisia](https://github.com/bafomdad/uniquecrops/wiki/Crops#artisia) link for some info on what that involves.

Example script file: [<click>](https://gist.github.com/bafomdad/ac25408a6ab121b5782c9a8babe2df0f)

In that link, what the first recipe script does is add a new entry to the seed crafting recipe, so one can craft using Artisia crops. For instance, here it will add a way to craft Stone using Gravel, Sand and any type of Logs (Oredictionary support is included). The center parameter means one type of ingredient will be added to the center, and the edges and corner recipes means that four of one kind of ingredient will be added to the corners and edges, respectively.

The second recipe script will simply just remove any currently existing seed crafting recipes. In this instance, it will make crafting the Collis seeds impossible here.