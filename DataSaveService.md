# DataSaveService

A server-side service that manages player data persistence using ProfileService. Handles loading, saving, and releasing player profiles automatically.

## Overview

DataSaveService provides a simple interface for accessing player data profiles. It automatically loads profiles when players join and releases them when players leave, ensuring data integrity and preventing data loss.

## Dependencies

- **ProfileService**: Third-party data management library (located in `ServerStorage.Services.ProfileService`)
- **Players**: Roblox service for managing players
- **ServerStorage**: Roblox service for server-side storage

## Configuration

### Profile Store Settings

```lua
local PROFILE_STORE_NAME = "PlayerData"
local PROFILE_TEMPLATE = {
    -- Template will be expanded later
}
```

- **PROFILE_STORE_NAME**: The name of the DataStore used to save player profiles
- **PROFILE_TEMPLATE**: Default data structure for new player profiles (currently empty)

## API Reference

### Methods

#### `DataSaveService:Get(player: Player) -> Profile?`

Retrieves a player's profile if it's loaded.

**Parameters:**
- `player` (Player): The player whose profile to retrieve

**Returns:**
- `Profile | nil`: The player's profile, or `nil` if not loaded

**Example:**
```lua
local profile = DataSaveService:Get(player)
if profile then
    print("Profile loaded:", profile.Data)
else
    print("Profile not yet loaded")
end
```

---

#### `DataSaveService:Wait(player: Player) -> Profile`

Waits for a player's profile to load, then returns it. **This method yields.**

**Parameters:**
- `player` (Player): The player whose profile to wait for

**Returns:**
- `Profile`: The player's profile once loaded

**Example:**
```lua
local profile = DataSaveService:Wait(player)
print("Profile loaded:", profile.Data)
```

**Note:** Use this method when you need to ensure the profile is loaded before proceeding. Avoid using in time-sensitive loops.

---

## Internal Behavior

### Player Join Flow

1. When a player joins, attempts to load their profile using `ProfileStore:LoadProfileAsync()`
2. Profile key format: `"Player_" .. player.UserId`
3. If profile loads successfully:
   - Associates the profile with the player's UserId
   - Reconciles profile data with template (fills in missing fields)
   - Sets up release listener to handle unexpected disconnections
   - Stores profile in `Profiles` table
4. If profile fails to load:
   - Player is kicked with message: `"Failed to load data"`

### Player Leave Flow

1. When a player leaves, retrieves their profile from `Profiles` table
2. Releases the profile back to ProfileService
3. Removes profile from `Profiles` table

### Profile Release Handling

If a profile is released unexpectedly (e.g., another server claims it):
- Profile is removed from `Profiles` table
- Player is kicked with message: `"Profile released"`

## Data Structure

### Profile Object

Profiles are managed by ProfileService and contain:

- **Data**: The actual player data (structure defined by `PROFILE_TEMPLATE`)
- **Methods**: ProfileService methods like `:Release()`, `:AddUserId()`, etc.

Access player data through:
```lua
local profile = DataSaveService:Get(player)
if profile then
    local data = profile.Data
    -- Read/modify data here
end
```

## Usage Examples

### Reading Player Data

```lua
local DataSaveService = require(ServerStorage.Services.DataSaveService)

-- Option 1: Check if profile exists
local profile = DataSaveService:Get(player)
if profile then
    print("Player level:", profile.Data.Level)
end

-- Option 2: Wait for profile to load
local profile = DataSaveService:Wait(player)
print("Player level:", profile.Data.Level)
```

### Modifying Player Data

```lua
local profile = DataSaveService:Get(player)
if profile then
    profile.Data.Coins = profile.Data.Coins + 100
    -- Data is automatically saved by ProfileService
end
```

### Safe Data Access Pattern

```lua
local function giveCoins(player, amount)
    local profile = DataSaveService:Get(player)
    if not profile then
        warn("Profile not loaded for", player.Name)
        return false
    end
    
    profile.Data.Coins = (profile.Data.Coins or 0) + amount
    return true
end
```

## Best Practices

1. **Always check if profile exists** when using `:Get()` - profiles may not be loaded yet
2. **Use `:Wait()` sparingly** - it yields and can cause performance issues in loops
3. **Don't store profile references** - always fetch fresh using `:Get()` or `:Wait()`
4. **Handle nil cases gracefully** - profiles can fail to load or be released unexpectedly
5. **Don't modify profile structure directly** - only modify `profile.Data` contents

## Error Handling

The service automatically handles common error cases:

- **Profile fails to load**: Player is kicked immediately
- **Profile is released**: Player is kicked to prevent data corruption
- **Player leaves before profile loads**: Profile is released properly

## Thread Safety

ProfileService handles session locking automatically, preventing data duplication across servers. The service is designed to be thread-safe when accessed from multiple scripts.

## Limitations

- Profile template must be defined before any players join
- No built-in data migration system (must be handled manually)
- Kicked players cannot rejoin until their profile is fully released
- No support for global (non-player) data stores in this service
