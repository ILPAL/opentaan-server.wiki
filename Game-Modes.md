The rules of each kind of match, as this server plays them, and what each pays.
Every number on this page is a default, which your host may change. The codes
in parentheses are the numbers the client sends; the game server's README has
[the same codes for developers](https://github.com/ILPAL/opentaan-server/blob/main/game-server/README.md#in-a-room).

## Two kinds of room

| Room | Code | Who plays |
|---|---|---|
| Team game | `TeamGame` (type 0) | Two teams of up to four characters each. |
| Mission | `Mission` (type 1) | Up to four characters on one side, against the mission's enemies. |

## The four game modes

| Mode | Name | Items | Captains |
|---|---|---|---|
| 0 | `Items` | Yes | No |
| 1 | `NoItems` | No: a team gauge instead | No |
| 2 | `CaptainItems` | Yes | Yes |
| 3 | `CaptainNoItems` | No: a team gauge instead | Yes |

A team game may use any of the four; a mission plays `Items` (mode 0) only. The
host changes the mode in the room's options.

## Items and the team gauge

Item boxes drop in every mode. A shot may drop one, and in a team game the
server places up to three more before each turn, with at most 28 on the field at
once. Ghosts catch boxes too.

- **With items,** in `Items` (mode 0) and `CaptainItems` (mode 2), a box caught,
  or a bonus at the end of a turn, gives the character an item.
- **Without items,** in `NoItems` (mode 1) and `CaptainNoItems` (mode 3), it
  fills the team's gauge instead, as hitting well does. The higher the gauge's
  grade, the more bonuses the team's shots get.

## Captains

In `CaptainItems` (mode 2) and `CaptainNoItems` (mode 3), each team has a
captain.

- **Choosing:** the host's Start first opens a five-second choice. Each player
  can volunteer any of their own characters, or withdraw them.
- **The draw:** as the match starts, each team's captain is drawn evenly from
  its volunteers, or from all its characters when none volunteered. Both teams
  always have one.
- **In the match:** every shot a captain fires is fired twice, and on the
  captain's turn its teammates can give it their items. If the captain's player
  leaves, the team plays on without one.

## Chances

The room screen shows the room's chances, and the client chooses them from the
mode: `Bonus` (chance 2), a bonus item at the end of a turn, with items, and
`Basic` (chance 0) without. The client never asks for `Card` (chance 1), so card
chances are not played.

## Maps

In a team game, the host picks a map from the client's list for the channel, or
a random pick, which draws a map from its group at every start. Every channel is
an ordinary one (channel mode 6); arena channels are not served yet.

## Missions

- The host picks the mission and its difficulty, from 0, the easiest, to 2.
- Each match lays the mission out from a new seed, the same on every client.
- The mission's enemies never attack, but take a turn of their own after every
  shot.
- A mission is won when it is cleared, and lost when every player has died,
  given up or left.
- **Pay:** every player alike, and no medals. Mission 0, the only one offered
  by default, pays 40, 50 or 60 experience by difficulty, and 1.5 gold for each
  point of experience. A lost mission pays a quarter of that.

## How a team game ends

- A team with nobody left in play loses. When one shot takes out the last of
  both teams, the shooter's team wins: there are no draws.
- After two minutes a player may give up. They see the match to its end, and
  their team's result counts, but they earn no pay and no medals.
- A player who leaves earns no pay and no medals, and the match counts as lost
  for them.

## What a team game pays

Every character whose player saw the match to its end is paid, alive or a
ghost:

| | Experience | Gold |
|---|---|---|
| For finishing | 40 | 120 |
| For each kill | 25 | 60 |
| For each 1,000 damage dealt | 10 | 25 |

A win multiplies both totals by 1.5, and the gold is capped at 1,000.

**Medals.** A character earns at most one of each in a match:

| Medal | Earned for |
|---|---|
| Force | 3,000 damage dealt |
| Kill | 3 kills |
| Support | 500 support points: 100 for each assist, 50 for each item given by a ghost or to the captain |

When a character kills an opponent, each teammate still in the match who
damaged that opponent earns an assist.

**MVP.** The player who dealt the most damage, with ties broken by kills and
then by assists, earns 100 more experience and 100 more gold. A full tie for
first gives no MVP.

## Result cards

After every match, team game or mission, each character still in the room turns
over one card. It pays gold two times in three and experience otherwise, between
40% and 120% of that character's own match pay, and at least 50 gold or 20
experience. A card one character has turned over is no one else's.

## Soul points

When both soulmates finish a match on the same team, the pair earns 100 soul
points for a win and 50 for a loss, and each of them gets the same in their own
balance.
