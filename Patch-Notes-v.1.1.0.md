# Changelog

## 1.1.0 (November 11, 2024)

**Initial Release**

This is the first release of the Artifacts MMO API wrapper. It includes the following features:

* **Core API Classes:**
    * `ArtifactsAPI`: Main class for interacting with the API.
    * `Account`: Provides access to account functions.
    * `Character`:  Provides access to character data (stats, inventory, skills, etc.).
    * `Actions`:  Provides methods for performing actions in the game (move, gather, craft, bank, etc.).
    * `Maps_Functions`: Provides methods for interacting with the map (get map details, etc.).
    * `Items`: Provides methods for interacting with items (get item details, etc.).
    * `Monsters`: Provides methods for interacting with monsters (get monster details, etc.).
    * `Resources`: Provides methods for interacting with resources (get resource details, etc.).
    * `Events`: Provides methods for interacting with events (get event details, etc.).
    * `GE`: Provides methods for interacting with the Grand Exchange (create buy/sell orders, view offers, etc.).
    * `Tasks`: Provides methods for interacting with tasks (get task details, accept tasks, etc.).
    * `Achievements`: Provides methods for interacting with achievements (get achievement details, etc.).
    * `Leaderboard`: Provides methods for interacting with the leaderboard (get leaderboard, etc.).
    * `Accounts`: Provides methods for interacting with accounts (get account details, etc.).
* **Data Classes:**
    * `Position`: Represents a position on the game map.
    * `Drop`: Represents an item dropped by a resource or monster.
    * `ContentMap`: Represents a map location with associated content (resource, monster, etc.).
    * `ContentMaps`: A collection of all `ContentMap` objects in the game.
    * `InventoryItem`: Represents an item in a character's inventory.
    * `PlayerData`:  Represents all data associated with a player character.
* **Error Handling:**
    * Catches and handles API exceptions with informative error messages.
* **Automatic Cooldown Handling:**
    * Automatically waits for cooldown periods before making subsequent API requests.
