# Rules

JRUCS Reconfigurable Universal Card System (JRUCS) is for playing trading card games.

## Packaging

Cards can be any size.  Many are Tarot size (2.75" x 4.75").  This gives a lot of room for art.  These cards are intended to be shuffled.

Decks can be other sizes and aspect ratios, for instance landscape.  Varied formats and backs are encouraged.  Different format decks can play one another.  Decks might even mix formats.  Rules are intended to be fluid and neogotiable.

## Rarity

Rarity exists solely to help with playability.  For instance, Alchemy Water comes with 90 unique cards and 10 Water Elementals.  This is because you need 10 elementals to build a JRUCS Alchemy deck.  In the case of Alchemy Water, the deck comes with a complete set for Water.

## Printing

Cards are open source.  You can print your own if you like.

## Creating

New cards can be created, either from scratch or by modifying an existing card.  Each card starts as a YAML description.  You can modify that or the output image.  We encourage you to share what you make so others can it too.

## The Mutability of Rules

Rules are fluid.  The game isn't a computer program.  It has elements of role playing and negotiation.  Everything that follows is a standard structure.  Particular games or cards can modify it.

## Deck Construction

A game is played with:

* 50 cards
* 10 card hand
* 1 card draw
* 10 life

## Point System

We'd like to introduce a point system to build deck.  It's still a work in progress.  The idea is each player has a maximum of 100 points.  Some cards have negative point values because they're terrible.  The point system is not printed on the cards but maintained online, so values can be changed for balacing.

This approach would help balance custom cards.  If a card simply says "win the game." It should probably cost a lot of points.  Otherwise the game won't be particularly interesting.

## Types

Card types are:

* **Object** - Remains in play unless destroyed.  Played only during your combat phase.
* **Event** - One time effect that is discarded once played.  May be played at any time.

## Elements

Cards may belong to one or more elements.  That is a property they have determined by the resources in their cost.  Different card sets may have different elements.

## Turn Structure

1. **Untap** - Untap your cards.
2. **Overhead** - Pay overhead costs.  Trade tokens with other players.
3. **Draw** - Draw a card from your deck.
4. **Combat** - Play objects and attack.
5. **End** - Damage done to creatures heals.  You discard down to maximum hand size.

## Combat

Some objects have "-X/Y" in the lower right.  X is their attack.  Y is their defense.  Tap an object to attack.

Many creatures may chose to block one creature.  If a creature is dealt damage equal to their defense, they are destroyed.  

Unblocked damage is subtracted from your opponent's life total.

## Resolution

You can only create an object on your turn.  Events can happen at any time.  Events can be cast in response to both objects and events.

Resolution can follow one of three models:

1. **Simultaneous** - Concurrent batch
2. **Queue** - Last in, First Out (LIFO)
3. **Stack** - First in, First Out (FIFO)

## Hand Size

Maximum hand size is 10.

## Tapping Objects

If an object with a countinous effect becomes tapped that effect ceases until it is untapped.

## Winning

Win conditions vary by game.  Some examples are:

* If any player ends a phase with no life they lose.
* If any player must draw a card but cannot:
  * That player loses.
  * The player with the most life then wins.
  * The player with the most cards in play wins.
* The first player to 100 life wins
* The fist player to have 20 cards in play wins.

## Loops

* Ko - If a player repeats the same step, the game is a draw.
