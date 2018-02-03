# Class `Game`

The `Game` class (located in `mafia/views/game.py`) houses most of the functionality provided by the backend game engine. There is no real sense of information hiding here, to allow as much flexibility as possible in action implementation (should probably revisit this later).

## Running a Game

### Day Phase

`game.start_day()`
- Prepares the game state for the day phase.

`game.do_day_action(player, targets)`
- player: An instance of the `Player` class.
- targets: A list of `Player`s.
- Execute's `player`'s day action on the given targets. If `player` does not have a usable day action, raises `ActionError`. If any of the action's targets are invalid, raises `InvalidTargetError`.
` Returns the result of the day action if there is one.

`game.lynch(player)`
- player: An instance of the `Player` class.
- Ends the day with a lynch. Lynches `player` and handles all consequences thereof (e.g. Fool winning the game, town winning if the last mafia was lynched, etc.).
- If this method is called, `game.end_day()` should _not_ be called to finish the day.

`game.end_day()`
- Ends the day without a lynch.

### Night Phase

`game.start_night()`
- Prepares the game state for the night phase.

`game.next_action()`
- Returns a tuple `(player, action)`, where `player` is an instance of the `Player` class and `action` is an instance of the `Action` class, representing the next action that should be performed this night. If no actions are remaining, returns `None`.
- This method should be called repeatedly, with its results used to call `do_night_action`, until it returns `None`.

`game.do_night_action(player, action, targets)`
- `player`: An instance of the `Player` class. The player to perform a night action.
- `action`: An instance of the `Action` class. The action to be performed.
- `targets`: A list of `Player`s. The targets of the action to be performed.
- Records `player`'s use of `action` on `targets`. If the action is one that needs to return an immediate result (e.g. inspection), returns that result.
- If any of the targets is invalid for the given action, raises `InvalidTargetError`.

`game.process_night_actions()`
- Should be called once all night actions have been submitted using `do_night_action`. Processes all submitted night actions and performs all applicable passive night actions.

`game.end_night()`
- Processes all deaths for the night, calls all night-end hooks (see `game.night_end_hooks`), and cleans up game state from this night phase.

## Helpers and Attributes

`game.turn()`
- Returns a string of the form "Day n" or "Night n" (where `n` is a positive integer) indicating the phase the game is in.

`game.killing_mafia()`
- Returns an instance of `Player` indicating the player that should currently be carrying out the mafia kill. The mafia hierarchy goes according to increasing role id, so plain Mafia roles carry out kills at the beginning of the game, and mafia members with other powers inherit the killing power when the vanilla mafia die.
- Returns None if all the mafia are dead.

`game.living_players()`
- Returns a list of the living `Player`s in this game. *Note*: currently this list is ordered by alignment, so it must be sorted before it is displayed to all players. Should make this return a list in alphabetical order instead.

`game.has_been_blocked(player)`
- `player`: An instance of the `Player` class.
- When called during the night phase, returns `True` if `player` has been roleblocked according to the night actions that have been submitted so far, `False` otherwise.

`game.calculate_winner()`
- If a win condition has been met, returns the name of the winning faction in string form. If at this point in the game everybody loses, returns "no one".
- If no win conditions have been met yet, returns `None`.

`game.players`
- A list of `Player` instances, representing the players in the game. Ordered according to alignment and secondarily by decreasing night action priority.

`game.winner`
- The name of the winning faction in string form if the game is over, or `None` if the game is still in progress.

`game.is_modless`
- `True` if the game is being run without a mod, `False` otherwise. Strictly for external use; does not have any actual effect within the `Game` class.

`game.message_queue`
- A list of messages (strings) to be displayed to all players (in modless mode) or the mod (in manual modding mode).

`game.pop_messages()`
- Pops all messages from the game's message queue (see above) and returns them in a list in the same order.

`game.action_queue`

`game.death_queue`

`game.action_log`

`game.night_end_hooks`

## Class `DeathQueue`

`dq.enqueue(x)`

`dq.dequeue()`

`dq.remove(x)`

`dq.remove_all(x)`