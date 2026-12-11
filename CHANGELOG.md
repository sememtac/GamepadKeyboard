# Gamepad Keyboard

## 1.2.1

- Fixed: a Lua error ("attempt to perform boolean test on a secret boolean value") on choosing Chat after a
  whisper the game keeps secret (one in combat or an instance). The game now hides some players' names from
  addons, and a chat box holding one answers addons only in secrets. The keyboard now leaves that chat to a
  real keyboard and says why, once; a /reload brings it back if it stays that way. Whoever whispered last
  isn't offered as a reply while their name is secret.

## 1.2.0

- The Auction House's search box works with the keyboard. Enter (or holding A) presses its Search button,
  the same as pressing it yourself.
- The chat key opens a list of every chat - Say, Party, Raid, Instance, Guild, Officer, Yell, then
  whispers - with the cursor on the one you're in: D-pad up / down, A picks, B goes back. Every chat is
  there whether you're in a group or guild or not; one you aren't in gets the game's own message.
- The line shows its chat in front of it - "Guild:", "To Bob:" - in the chat's colour.
- More of the game's text boxes work with the keyboard: the searches in Mounts, Pets, Appearances, the
  transmogrifier, Professions (and its crafting orders) and the AddOns list; Who; the Guild and Community
  Finder; a crafting order's recipient and tip; a currency transfer's amount; the alarm's message; a guild
  charter's name; the Black Market's bid; an Auction House item's bid. Where the game's own Enter would
  get the addon blocked (Who, the Finders, crafting orders' search, the guild charter), Enter presses the
  window's button instead - Search, Purchase - as you would.
- Fixed: after the keyboard sent a whisper, the chat box went back to whispering without the name - the next
  chat could whisper someone else, or the keyboard stopped opening on chat. It now keeps who (or which
  channel) the line went to, as the game's own Enter does. A line left unsent stays in its chat unless a
  whisper is started after it.
- Fixed: if combat started just as the keyboard closed and the game held on to it, the keyboard could pop
  back up after combat without the controller working on it. And if it stays up into combat, buttons the
  controller UI took over then are the keyboard's again afterwards.
- Fixed: holding A, then LT / RT to another window, left the hold ring filling and Enter lit.
- The keyboard is a little wider (an even margin round the keys) and the bottom row no longer touches the
  footer.
- Under the hood: the addon is several files now, each part on its own, and its tests check far more
  (combat, the Enter key itself, every file's names). Nothing else changes in how it behaves.
- The Auction House's buy quantity (a stack) says why it doesn't open, and what to do instead: A on a row
  of the price list buys up to it. So does the Filter list's level range: tick Usable Only instead.

## 1.1.0

- Boxes of numbers - a price, a quantity, an amount of gold - open on a numpad (7 8 9 / 4 5 6 / 1 2 3 /
  Del 0 Enter). Letters and Space don't go in.
- The mail's money (gold, silver, copper) and the Auction House's sell form (quantity and price) work with
  the keyboard. Enter in the mail's gold moves on to silver, then copper, and the keyboard follows.
- A link already in the chat box (shift-clicked with the chat box open, or put there by a "link in chat")
  shows in the keyboard's preview. The chat key switches its chat too - Say, Guild, Party... - and Enter
  takes you back to the chat box, where A sends it.

## 1.0.0

First release: an on-screen keyboard for World of Warcraft: Forever's controller UI.

- Opens when you go to a text box with the controller (A on it, or Chat on the main menu dial), as part of
  the game's controller UI. A real keyboard or the mouse never brings it up.
- D-pad between keys, A types, hold A for Enter, X deletes, Y is Space, LB / RB move the cursor, B goes
  back.
- Chat: Enter sends and closes the chat. The chat key steps through Say, Party, Raid, Instance, Guild, the
  whisper you started and a reply to your last whisperer. Slash commands and numbered channels work, and
  shift-clicked item links go into the line. A line closed without sending waits for next time.
- Mail: To:, Subject: and the letter. Names come up as you type in To:. In the letter, Enter starts a new
  line.
- Other addons' text boxes work too. The game's own (the bag search, the Options search, confirmation
  pop-ups) are left to a real keyboard: typing into them from an addon gets the addon blocked.
- Options: open with the controller, QWERTY or Dvorak, close after Enter, a capital to start a chat line,
  name suggestions, hold time for Enter, and size. Place it in Edit Mode.
