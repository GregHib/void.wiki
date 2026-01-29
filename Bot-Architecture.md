Player Bots

Bots operate by executing [Activities](#activities) using [Actions](#actions), requiring [Facts](#facts) and a [Navigation](#navigation) system.

# Activities

Activities are high-level goals for bots.
- Capacity - Number of bots that can do this activity at any given time
- Requirements - Facts required to be considered for this activity
- Resolvables - Facts which can be resolved prior to starting an activity
- Actions - How to complete the activity
- Products - Facts that become true after successfully completing an activity

# Resolvers
Resolvers are special kinds of activities which are automatically executed when a resolve-able requirement is unmet.

E.g. acquiring items from banks or shops, moving to a location, preparing equipment and load outs.

# Facts

Facts are piece of state represented in the game world about a bot. They are used either as conditionals e.g. requires 15 woodcutting, or outcomes of an activity or resolver e.g. produces oak_logs

Facts are reuse across activities, resolvers and navigation to avoid duplication.

# Instructions

Instructions are how player entities are controlled by player's clients and is also the base way that bots control their players too.

# Actions

Actions are small behaviours which the bot can perform. 

- Wait(ticks)
- Fight(target)
- GoTo(area)
- GoToNearest(areaTag)
- InteractNPC(option, npc)
- InteractObject(option, object)
- InteractPlayer(option, player)
- InteractFloorItem(option, item)
- InterfaceOption(option, npc)

# Manager

The BotManager is responsible for:
- Maintaining bot state
- Selecting activities to run
- Scheduling actions required by activities
- Tracking failures


# Navigation Graph
The Navigation Graph is a simplified representation of the world which bots can use to efficiently plan how to walk between locations like cities.

<img width="1280" height="796" alt="image" src="https://github.com/user-attachments/assets/6bd47cb9-28db-4f3a-bfb4-e45106ee8c31" />

## Edges

## Virtual (teleport) edges


