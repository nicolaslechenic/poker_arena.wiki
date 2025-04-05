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
    └── web/               # HTTP request handling
```
