# Explanation of Key Concepts in Poker Arena

## Poker Game Structure

`Sets`

A Set represents a gaming session at a poker table. It's a series of hands (games) played by the same players at the same table. In the code, the Set class is defined as follows:

```rb
class Set
  attr_reader :games, :showdown, :players
  attr_accessor :button_position

  def initialize(players:)
    @games = []
    @players = players
    @showdown = nil
    @button_position = 0
  end
  
  # ...
end
```

Important characteristics:

A set contains multiple games (poker hands)
It keeps track of the button (dealer) position, which rotates after each hand
It maintains a reference to the players participating in the session



---

## Project Structure

```
lib/
├── application/
│   └── use_cases/         # Application-specific logic
├── domain/
│   ├── entities/          # Core business objects
│   │   └── combos/        # Poker hand combinations
│   └── services/          # Domain logic and business rules
├── infrastructure/
│   ├── persistence/       # Database-related code
│   └── repositories/      # Data persistence and retrieval
└── interfaces/
    ├── presenters/        # Formatting data for presentation
    ├── serializers/       # Converting objects to JSON
    └── controllers/       # HTTP request handling
```

## Architecture

Poker Arena follows a clean architecture approach with domain-driven design principles. The codebase is organized into the following layers:

### Domain Layer
- **Entities**: Core business objects like `Card`, `Game`, `Player`, `Table`, etc.
- **Services**: Domain logic and business rules

### Application Layer
- **Use Cases**: Application-specific logic that orchestrates the flow of data to and from entities

### Infrastructure Layer
- **Repositories**: Data persistence and retrieval
- **Persistence**: Database-related code

### Interfaces Layer
- **Controllers**: HTTP request handling
- **Presenters**: Formatting data for presentation
- **Serializers**: Converting objects to JSON/other formats


# Data Storage

Poker Arena uses a simple JSON-based storage system for persistence:

### JSON Storage

The application stores data in JSON files located in the `data` directory:

- `data/players.json`: Stores player information including tokens, pseudos, and bankrolls
- `data/hand_histories.json`: Stores complete hand histories including actions, cards, and results

This lightweight approach provides:

1. **Simplicity**: Easy to understand and maintain without complex database setup
2. **Persistence**: Data survives application restarts
3. **Human-readable**: JSON files can be easily inspected and modified if needed
4. **Portability**: No external database dependencies required

### Implementation Details

The storage system consists of:

- `JsonStore`: A generic JSON file-based storage class
- `PlayerSerializer`: Converts Player objects to/from JSON
- `HandHistorySerializer`: Converts HandHistory objects to/from JSON
- Updated repositories that use these components

To access hand history data, use the following endpoints:

```
GET /api/hand_histories/:id
```

```
GET /api/tables/:name/hand_histories
```

This provides a complete record of all poker hands played on the platform.


## Data Storage

Poker Arena uses a simple JSON-based NoSQL storage system for persistence:

### JSON Storage

The application stores data in JSON files located in the `data` directory:

- `data/players.json`: Stores player information including tokens, pseudos, and bankrolls
- `data/hand_histories.json`: Stores complete hand histories including actions, cards, and results

This lightweight NoSQL approach provides:

1. **Simplicity**: Easy to understand and maintain without complex database setup
2. **Persistence**: Data survives application restarts
3. **Human-readable**: JSON files can be easily inspected and modified if needed
4. **Portability**: No external database dependencies required

### Implementation Details

The storage system consists of:

- `JsonStore`: A generic JSON file-based storage class
- `PlayerSerializer`: Converts Player objects to/from JSON
- `HandHistorySerializer`: Converts HandHistory objects to/from JSON
- Updated repositories that use these components

To access hand history data, use the following endpoints:

```
GET /api/hand_histories/:id
```

```
GET /api/tables/:name/hand_histories
```

This provides a complete record of all poker hands played on the platform.


Hand history goal : 

```json
{
  "sets": [
    {
      "positions": {
        "0": "Vilain",
        "1": "Hero"
      },
      "games": [
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 99.5,
              "action": "bet",
              "value": 0.5, 
              "cards": [],
              "pot": 0.5
            },
            { 
              "pseudo": "Hero", 
              "stack": 99, 
              "action": "bet",
              "value": 1, 
              "cards": [],
              "pot": 1.5
            }
          ],
          "board": [],
          "round": "blind"
        },
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 99,
              "action": "call",
              "value": 0.5, 
              "cards": ["xX", "xX"],
              "pot": 2
            },
            { 
              "pseudo": "Hero", 
              "stack": 99, 
              "action": "check",
              "value": 0, 
              "cards": ["xX", "xX"],
              "pot": 2
            }
          ],
          "board": [],
          "round": "preflop"
        },
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 97.5,
              "action": "bet",
              "value": 1.5, 
              "cards": ["xX", "xX"],
              "pot": 3.5
            },
            { 
              "pseudo": "Hero", 
              "stack": 97.5, 
              "action": "call",
              "value": 1.5, 
              "cards": ["xX", "xX"],
              "pot": 5
            }
          ],
          "board": ["♥A", "♦K", "♣7"],
          "round": "flop"
        },
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 94,
              "action": "bet",
              "value": 3.5, 
              "cards": ["xX", "xX"],
              "pot": 8.5
            },
            { 
              "pseudo": "Hero", 
              "stack": 94, 
              "action": "call",
              "value": 3.5, 
              "cards": ["xX", "xX"],
              "pot": 12
            }
          ],
          "board": ["♥A", "♦K", "♣7", "♦Q"],
          "round": "turn"
        },
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 84,
              "action": "bet",
              "value": 10, 
              "cards": ["xX", "xX"],
              "pot": 22
            },
            { 
              "pseudo": "Hero", 
              "stack": 84, 
              "action": "call",
              "value": 10, 
              "cards": ["xX", "xX"],
              "pot": 32
            }
          ],
          "board": ["♥A", "♦K", "♣7", "♦Q", "♦10"],
          "round": "river"
        },
        {
          "actions": [
            { 
              "pseudo": "Vilain", 
              "stack": 84,
              "action": "bet",
              "value": 10, 
              "cards": ["♥J", "♦8"],
              "pot": 22
            },
            { 
              "pseudo": "Hero", 
              "stack": 84, 
              "action": "call",
              "value": 10, 
              "cards": ["♦7", "♦9"],
              "pot": 32
            }
          ],
          "board": ["♥A", "♦K", "♣7", "♦Q", "♦10"],
          "round": "showdown"
        }
      ]
    }
  ]
}
```
