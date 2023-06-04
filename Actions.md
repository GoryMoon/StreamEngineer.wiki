# Actions

|           Type           | Comments                                                                                       |                                                                                                                                                         Additional parameters                                                                                                                                                         |
|:------------------------:|------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|       `"meteors"`        | Spawns `amount` of meteor storms, `radius` of `1.0` is like vanilla, lower is closer to player |                                                                                                                                            `"radius": 1.0, "amount": "number" or "event"`                                                                                                                                             |
|     `"toggle_power"`     | Turns on the power of the current vehicle                                                      |                                                                                                                                                                                                                                                                                                                                       |
|    `"disable_power"`     | Turns off the power of the current vehicle                                                     |                                                                                                                                                                                                                                                                                                                                       |
|     `"toggle_power"`     | Toggles the power of the current vehicle                                                       |                                                                                                                                                                                                                                                                                                                                       |
|        `"refill"`        | Refills health, O2, H2 and energy                                                              |                                                                                                                                                                                                                                                                                                                                       |
|       `"power_up"`       | Refills the batteries in the current vehicle and player                                        |                                                                                                                                                                                                                                                                                                                                       |
|      `"power_down"`      | Empties the batteries in the current vehicle and player                                        |                                                                                                                                         `"amount": -1` empties, other values removes, in MWh                                                                                                                                          |
|   `"toggle_dampeners"`   | Toggles the dampeners                                                                          |                                                                                                                                                                                                                                                                                                                                       |
|   `"enable_dampeners"`   | Turns the dampeners on                                                                         |                                                                                                                                                                                                                                                                                                                                       |
|  `"disable_dampeners"`   | Turns the dampeners off                                                                        |                                                                                                                                                                                                                                                                                                                                       |
|   `"toggle_thrusters"`   | Toggles the thrusters                                                                          |                                                                                                                                                                                                                                                                                                                                       |
|   `"enable_thrusters"`   | Turns the thrusters on                                                                         |                                                                                                                                                                                                                                                                                                                                       |
|  `"disable_thrusters"`   | Turns the thrusters off                                                                        |                                                                                                                                                                                                                                                                                                                                       |
|    `"toggle_helmet"`     | Toggles the helmet                                                                             |                                                                                                                                                                                                                                                                                                                                       |
|    `"enable_helmet"`     | Turns opens the helmet                                                                         |                                                                                                                                                                                                                                                                                                                                       |
|    `"disable_helmet"`    | Turns closes the helmet                                                                        |                                                                                                                                                                                                                                                                                                                                       |
| `"fulfill_buildplanner"` | Gives the player all items that fit from the current build planner                             |                                                                                                                                                                                                                                                                                                                                       |
|        `"random"`        | Runs a random provided action                                                                  |                                                                                                                                                 `"actions": []"`, example down below                                                                                                                                                  |
|        `"multi"`         | Runs multiple actions                                                                          |                                                                                                                                      `"actions": []"`, same as random ignoring the weight param                                                                                                                                       |
|       `"warhead"`        | Spawns a warhead above the player at a given range, speed and countdown                        |                                                                                         `"speed, distance, countdown": "number" or "event", "space_speed, space_distance, space_countdown": "number" or "event",  "hostile": true or false, `                                                                                         |
|      `"give_item"`       | Gives the defined item/items to the player, IDs are below                                      |                                                                                                                                       `"items": [{"id": "ID", "amount": "number" or " event"}]`                                                                                                                                       |
|    `"inventory_bomb"`    | Drops all item in the players inventory                                                        |                                                                                                                                                                                                                                                                                                                                       |
|     `"spawn_drone"`      | Spawns a random drone or a specified one                                                       |                                                                                                                                           `"drone": "id of drone"`, optional, find id below                                                                                                                                           |
|         `"snap"`         | Does the Thanos Snap, WARNING! Can be very destructive, can set snap check percentage          |                                                                                                             `"vehicle": true or false`, does a snap on all cubes, `"vehicle_percentage": 0.5`, `"player_percentage": 0.5`                                                                                                             |
|  `"charge_jump_drive"`   | Fully charges all jump drives in the current vehicle                                           |                                                                                                                                                                                                                                                                                                                                       |
|    `"change_weather"`    | Changed the weather where the player is on a planet                                            |                                              `"weather": []`, a list of weather to randomize from (uses all available if empty), `"radius": 0`, the radius of the weather even (0 is normal weather), `"length": 0`, the length of the the weather event (0 is until next normal event)                                               |
|        `"smite"`         | Spawns lightning, either at the player location or a random one                                | `"random": false`, if it's random or targets the player (random requires running weather), `"hit_player": true`, allow random targeting the player, `"hit_grid": true`, allow random targeting a grid, `"do_damage": false`, if targeted strike should do damage, `"damage": -1`, the damage to deal (-1 is using the weather damage) |

`event` can be used on supported parameters to use the amount data from the event.
For example the amount of months a user have subscribed.
For `twitch_subscription` you can use `tier` as a parameter to calculate amount, the `tier` value can be `1`, `2` or `3`, prime sub is also `1`

The warhead have different settings for space or a planet, if only planet settings are set those are used for both.
By default the warhead is owned by the player.

# Conditions

You can put conditions on events to only run when those are met, you can have multiple conditions and only one of them needs to be met.

All parameters in a condition is optional except the `type` parameter.
Not setting one of `to` or `from` will match up to or from to everything depending on which one.

You can leave the condition array empty to always run the action.

> Example conditions
```json
{
  "type": "twitch_bits",
  "from": 100,
  "to": 500
}
```

Only affect tier 3 twitch subscriptions
```json
{
  "type": "twitch_subscription_tier",
  "from": 3
}
```

Only affect when a specific channel point reward is run, get the id from https://smapi.gorymoon.se/dashboard/channel_points
```json
{
  "type": "twitch_channel_points",
  "channel_point_id": "e6149787-6bcc-4bbc-bdd9-c360de68c956"
}
```

The available types are:

|            Type             |            `event`            |
|:---------------------------:|:-----------------------------:|
|         `donation`          |        Donation amount        |
|    `twitch_subscription`    |       Months subscribed       |
| `twitch_subscription_tier`  |   The tier, `1`,`2` or `3`    |
|        `twitch_bits`        |      The amount of bits       |
|       `twitch_follow`       |                               |
|        `twitch_host`        | The amount of viewers hosted  |
|        `twitch_raid`        | The amount of viewers raiding |
|   `twitch_channel_points`   |                               |
|   `youtube_subscription`    |                               |
|      `youtube_sponsor`      |       Months sponsored        |
|     `youtube_superchat`     |    The amount superchatted    |

# Example

You can have multiple of the same event with different conditions

```json
[
  {
    "type": "meteors",
    "action": {
      "conditions": [
        {
          "type": "twitch_bits",
          "from": 100,
          "to": 500
        }
      ],
      "message": "Let it RAIN!",
      "radius": 1.0,
      "amount": "1"
    }
  },
  {
    "type": "meteors",
    "action": {
      "conditions": [
        {
          "type": "twitch_subscription",
          "from": 6
        }
      ],
      "message": "Let it RAIN!",
      "radius": 0.2,
      "amount": "event / 5"
    }
  }
]
```

# Extra info

## Give Item Action

A list of items can be found [here](https://github.com/GoryMoon/StreamEngineer/wiki/Items)
Some items support amounts with decimals and some others don't, it's listed on that page

Example of a items definition
```json
{
  "items": [
    {
      "id": "Ore/Iron",
      "amount": "0.5"
    },
    {
      "id": "Component/SteelPlate",
      "amount": "50"
    }
  ]
}
```

## Spawn Drone ids

The action can take a specific drone to spawn or use a random one from the config file.
If the drone id isn't correct it won't spawn anything.

The drones must be of the type `SpawnGroupDefinition`, for custom drones you need to find the ids of those

| Id                         | Type         |
|----------------------------|--------------|
| Blue Drone MK1             | Space        |
| Blue Drone MK2             | Space        |
| Red Drone MK1              | Space        |
| Light patrol drone         | Space        |
| Escord Drone               | Space        |
| Vulture Drone              | Space/Planet |
| ProtectoBot                | Space        |
| Raider Drone               | Space        |
| Salvage Drone              | Space        |
| Seeker Mine                | Space        |
| Snub Fighter               | Space        |
| Stash-satellite            | Space        |
| V2-Gunboat                 | Space        |
| Hostile Miner              | Space        |
| Old Mining Drone           | Space        |
| Tusk                       | Space        |
| DroneS 1GG_1               | Space        |
| DroneS 1GG_2               | Space        |
| DroneS 1GG_3               | Space        |
| DroneS Drill.Warhead       | Space        |
| DroneS 2GG.1GT             | Space        |
| DroneS 1MT.2GG             | Space        |
| DroneS 2GG.1GT.1RL         | Space        |
| DroneS 2GG.2GT             | Space        |
| DroneL 1RL.1GG.2IT         | Space        |
| BossDroneL 1RL.2GT.1MT.2IT | Space        |

## Weather events

A list of the vanilla weather events that are available to run

| Id                     | Name           |
|------------------------|----------------|
| Dust                   | Dust           |
| SnowLight              | Snow Storm     |
| SnowHeavy              | Snow Storm     |
| MarsSnow               | Dry Ice Snow   |
| FogLight               | Fog            |
| FogHeavy               | Fog            |
| AlienFogLight          | Fog            |
| AlienFogHeavy          | Fog            |
| MarsStormLight         | Dust Storm     |
| MarsStormHeavy         | Dust Storm     |
| RainLight              | Rain           |
| RainHeavy              | Rain           |
| AlienRainLight         | Rain           |
| AlienRainHeavy         | Rain           |
| SandStormLight         | Sandstorm      |
| SandStormHeavy         | Sandstorm      |
| ElectricStorm          | Electric Storm |
| ThunderstormLight      | Thunderstorm   |
| ThunderstormHeavy      | Thunderstorm   |
| AlienThunderstormLight | Thunderstorm   |
| AlienThunderstormHeavy | Thunderstorm   |

## Random action

`action` contains a list of actions to pick from.

You can set the `weight` on each item to make on more probable, setting the to the same will make it pick equally.
Setting no weight value will default it to `1`.
```json
[
  {
    "type": "random",
    "action": {
      "conditions": [
        {
          "type": "twitch_bits",
          "from": 100
        }
      ],
      "actions": [
        {
          "type": "meteors",
          "weight": 1,
          "action": {
            "message": "Close call!",
            "amount": 1,
            "radius": 0.0
          }
        },
        {
          "type": "power_toggle",
          "weight": 4,
          "action": {}
        },
        {
          "type": "meteors",
          "weight": 3,
          "action": {
            "message": "Let it RAIN!",
            "amount": 2,
            "radius": 1.0
          }
        }
      ]
    }
  }
]
```