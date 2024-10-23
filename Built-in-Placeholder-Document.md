# Description
This is a document explaining the use of built-in placeholders in plugin,
They can be used in plugin language settings, custom command configuration files, and support **placeholder nesting** (i.e., placeholders are included in the placeholder)
You can view the format and functional description of each placeholder here.

# Compass
- [**Player Attributes Placeholder Document**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/Player-Attributes-Placeholder-Document)
- [**World Attributes Placeholder Document**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/World-Attributes-Placeholder-Document)
- [**Server Attributes Placeholder Document**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/Server-Attributes-Placeholder-Document)

**Special placeholders**
- [**Arithmetic Placeholder**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/Built-in-Placeholder-Document#Arithmetic-Placeholder)
- [**Colourless Placeholder**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/Built-in-Placeholder-Document#Colourless-Placeholder)

### Arithmetic Placeholder
- **Format**: `{calculate:[Expression]}`
- **Action**: Used to calculate the specified expression and replace the placeholder. (Supports parenthesis operation, it is recommended to nest it with other placeholders)
- **Note**: If there is an error in the arithmetic expression, the placeholder will not be replaced.
- **Example**:
```
Command-Executor:
    'Example1':
        Conditions:
        - '{length} >= 1'
        Break: true
        Functions:
            'Example1':
                Conditions:
                - 'number:isDouble:{calculate:[1]}' #Check if the calculation result is a number
                Break: true
                Messages:
                - 'The calculation result of the expression you entered is: {calculate:[1]}'
                - 'If this is the radius of a circle, then the area of the circle is: {calculate:{calculate:[1]} * {calculate:[1]} * 3.14}'
            'Example2':
                Messages:
                - 'The arithmetic expression you entered is incorrect!'
    'Example2':
        Messages:
        - 'Please enter an arithmetic expression!'
```

### Colourless Placeholder
- **Format**: `{colourless:[Text]}`
- **Action**: If the content in `[Text]` contains color symbols or hexadecimal color expressions, they will not undergo staining.
- **Example**:
```
Command-Executor:
    'Example1':
        Messages:
        - '{colourless:&aThis is an colourless article}'
        - '&aThis is an colored article'
```

## Player Attributes Placeholder Example
```
Command-Executor:
    'Example1':
        Conditions:
        - '{sender_type} == Player'
        Break: true
        Messages:
        - 'Hello {player:{sender}:display_name} !'
        - 'Your IP address: {player:{sender}:address}'
        - 'Your ping: {player:{sender}:ping}'
        - 'Your location: {player:{sender}:location_x}, {player:{sender}:location_y}, {player:{sender}:location_z}'
    'Example2':
        Messages:
        - 'This command can only be used by player!'
```

## World Attributes Placeholder Example
```
Command-Executor:
    'Example1':
        Conditions:
        - '{length} >= 1'
        - 'world:[1]' #Check if the name specified in the first subcommand is a valid world name
        Break: true
        Functions:
            'Example1':
                Conditions:
                - '{world:[1]:game_rule_value_keepInventory}'
                Break: true
                Messages:
                - 'You are viewing information for world {world:[1]:name}:'
                - 'Spawn location: {world:[1]:spawn_location_x}, {world:[1]:spawn_location_y}, {world:[1]:spawn_location_z}'
                - 'Keep inventory: Yes'
            'Example2':
                Messages:
                - 'You are viewing information for world {world:[1]:name}:'
                - 'Spawn location: {world:[1]:spawn_location_x}, {world:[1]:spawn_location_y}, {world:[1]:spawn_location_z}'
                - 'Keep inventory: No'
    'Example2':
        Messages:
        - 'You need to enter a valid world name!'
```

## Server Attributes Placeholder Example
```
Command-Executor:
    'Example':
        Messages:
        - 'Bukkit version: {server:bukkit_version}'
        - 'Server address: {server:ip}:{server:port}'
        - 'Online players: {server:online_players}/{server:max_players}'
```