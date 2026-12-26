# Chat Commands

A guide to the `!` commands you can use in chat.

## The basics

- A command is a chat message starting with `!`, e.g. `!bonk`.
- Anything after the command name is input. To keep text with spaces together,
  put quotes around it, e.g. `!counter mk "deaths today"`. Apostrophes inside
  words, like `don't`, are just text.
- Capitalisation of command names doesn't matter: `!Bonk` works like `!bonk`.
- Some commands are **mods only**. If you're not a moderator, RustBucket ignores
  them: no reply, no error.

| Command | Who can use it | What it does |
|---------|----------------|--------------|
| `!bonk` | Everyone | Bonk yourself or someone else |
| `!bonks` | Everyone | Show how many times someone's been bonked |
| `!pronunciation` | Everyone | Choose how RustBucket says your name out loud |
| `!coffee`, `!tea` | Everyone | Pour a drink and see whether coffee or tea is winning |
| `!counter` | Mods | Manage the on-screen counters |
| `!task` | Mods | Manage the on-screen task list |
| `!cmd` | Mods | Add, remove, or list custom commands |
| `!help` | Everyone | Link to this command list |
| `!lurk` | Everyone | Tell chat you're lurking |
| `!discord` | Everyone | Link to the Squad Discord |
| `!youtube`, `!yt` | Everyone | Commander Emily's YouTube channel |
| `!ytleo` | Everyone | Leo's YouTube channel |
| `!ads` | Everyone | Explain the ad-break policy |
| `!greed` | Everyone | Play the "greed" sound |
| `!hello` | Everyone | Play the "hello Commander Emily" sound |
| `!golfclap` | Everyone | Play a golf clap |
| `!nice` | Everyone | Play the "nice" sound |
| `!f` | Everyone | Play the "F" (pay respects) sound |
| `!fail` | Everyone | Play an epic-fail sting |
| `!rimshot` | Everyone | Play a rimshot |
| `!murder` | Everyone | Play the "there she goes killing again" sound |
| `!burn` | Everyone | Play the "watch the world burn" sound |
| `!boo` | Everyone | Play a boo |
| `!crickets` | Everyone | Play crickets chirping |
| `!clap` | Everyone | Play a round of applause |
| *custom* | Varies | Extra commands the mods have added |

---

## Everyone

### `!bonk` — bonk a user

```
!bonk            Bonk yourself.
!bonk <user>     Bonk someone else.
```

Plays the bonk sound and posts how many times that person has been bonked. If the
name isn't recognised, RustBucket says so.

### `!bonks` — show a bonk count

```
!bonks           Show your own count.
!bonks <user>    Show someone else's count.
```

If the name isn't recognised, RustBucket says so.

### `!pronunciation` — how RustBucket says your name

```
!pronunciation <name>
```

Sets how your name is spoken by RustBucket's voice. Spell it the way it should
sound to an English speaker. Can include spaces.

It has to be a way to say your username, or RustBucket refuses it. You can:

- Change capitalisation and spacing, e.g. `tigersden` to "Tigers Den".
- Use another spelling with the same sound, e.g. `ota` to "Ohta".
- Write out a title, e.g. `drpepper` to "Doctor Pepper".
- Replace digits with the letters they stand for, e.g. `m4rsh4ll` to "Marshall".
- Leave out extra digits or letters at the end, e.g. `coolguy69` to "Cool Guy" or
  `darkknight_dk` to "Dark Knight".

### `!coffee`, `!tea` — pour a drink

```
!coffee            Pour a random coffee.
!coffee <drink>    Pour a coffee from the menu, e.g. !coffee flat white.
!tea               Pour a random tea.
!tea <drink>       Pour a tea from the menu, e.g. !tea earl grey.
```

RustBucket posts the drink, worded at random, then how many cups of that kind
have been poured and which kind is ahead, e.g. "Sam pours a cup of Earl Grey.
It has been tested. Mostly. Tea: 12 cups this stream, 340 all-time. Coffee leads
this stream 15–12; tea leads all-time 340–298."

- The name doesn't have to be exact. Capitalisation, accents and punctuation
  don't matter, and small typos are fine. Part of the name will do if it fits
  only one drink, e.g. `!tea jasmine` or `!tea earl`.
- If RustBucket can't tell which drink you mean, it says so and lists the coffee
  or tea menu. Each menu is posted at most once every 10 minutes. The cup isn't
  counted and you can try again straight away.
- You can pour one drink an hour, coffee or tea. Try sooner and RustBucket tells
  you how many minutes are left.
- Stream counts go back to zero each time RustBucket starts. All-time counts
  keep going.

### Links and sounds

Type the command and RustBucket posts a link or plays a sound.

| Command | What it does |
|---------|--------------|
| `!help` | Posts a link to this command list |
| `!lurk` | Posts that you're lurking, worded at random |
| `!discord` | Posts the Squad Discord invite |
| `!youtube`, `!yt` | Posts Commander Emily's YouTube channel |
| `!ytleo` | Posts Leo's YouTube channel |
| `!ads` | Explains the ad-break policy |
| `!greed` | Plays the "greed" sound |
| `!hello` | Plays the "hello Commander Emily" sound |
| `!golfclap` | Plays a golf clap |
| `!nice` | Plays the "nice" sound |
| `!f` | Plays the "F" (pay respects) sound |
| `!fail` | Plays an epic-fail sting |
| `!rimshot` | Plays a rimshot |
| `!murder` | Plays the "there she goes killing again" sound |
| `!burn` | Plays the "watch the world burn" sound |
| `!boo` | Plays a boo |
| `!crickets` | Plays crickets chirping |
| `!clap` | Plays a round of applause |

Each has a short cooldown, so repeating one does nothing until the cooldown passes.
`!lurk`'s cooldown is per person, so several people can lurk at once.

---

## Moderators

### `!counter` — on-screen counters

```
!counter mk <name>          Create a counter (or: add).
!counter rm <name>          Delete a counter (or: delete).
!counter inc [name]         Add one to a counter.
!counter set <value> <name> Set a counter to an exact number.
```

- Counter names can have spaces, and capitalisation doesn't matter.
- With `!counter inc`, you can leave the name out if there's only one counter.
- If something's wrong (no such counter, missing name), RustBucket tells you.

### `!task` — on-screen task list

```
!task add <text>        Add a task.
!task rm <n>            Remove task number n.
!task check <n>         Tick task n off.
!task uncheck <n>       Un-tick task n.
!task edit <n> <text>   Rewrite task n.
!task clear             Remove every task.
```

Task numbers match the order shown on screen, starting at 1. `rm`, `check`, and
`uncheck` need a valid number.

### `!cmd` — custom commands

```
!cmd add text <name> <reply...>   Create a command that posts a reply.
!cmd rm <name>                    Remove a custom command.
!cmd list                         List the custom commands.
```

- `!cmd add` creates simple text-reply commands. Afterwards, anyone can trigger
  one by typing `!<name>`.
- The reply is saved exactly as you type it, quotes and spacing included. If you
  wrap the whole reply in quotes, e.g. `!cmd add text hello "hi there"`, those
  outer quotes are dropped.
- A name that's already taken is rejected, and built-in commands can't be removed.

#### Placeholders in replies

A reply can contain placeholders, which RustBucket fills in each time the command
is used.

| Placeholder | Becomes |
|-------------|---------|
| `${user}` | The name of the person who used the command |
| `${1}`, `${2}`, ... | The 1st, 2nd, ... word typed after the command |
| `${1:}`, `${2:}`, ... | Everything from the 1st, 2nd, ... word onwards |
| `${random.pick a b c}` | One of the choices, picked at random |

Examples:

```
!cmd add text lurk ${user} is now lurking
!cmd add text raidfrom Thanks for the raid, ${1}!
!cmd add text hug ${user} hugs ${1:}
!cmd add text coin ${random.pick heads tails}
!cmd add text vibe ${user} is ${random.pick 'very happy' 'a bit sleepy'}
```

If Sam types `!lurk`, RustBucket posts "Sam is now lurking". `!hug the whole chat`
posts "Sam hugs the whole chat".

- For choices with spaces, put quotes around each one.
- A `$` without a `{` after it, as in `$5`, shows as typed.
- If someone leaves out a word the reply needs, RustBucket posts how to use the
  command instead, e.g. `Usage: !raidfrom <arg1>`.
- If a reply has a mistake, such as a missing `}` or an unknown placeholder,
  RustBucket says `Template error: ...` and doesn't save the command.
- Replies longer than 500 characters are cut short.

---

## Custom commands

Mods can add extra commands with `!cmd` (see above). Once added, anyone triggers
one by typing `!<name>` and RustBucket posts its set reply. Like the links and
sounds above, custom commands have a short cooldown.
