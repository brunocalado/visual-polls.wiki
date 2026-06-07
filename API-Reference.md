# Visual Polls — API Reference

The module exposes a small public API that lets you start, control, and compose polls entirely from macros, other modules, or the browser console. No UI required.

---

## Availability

The API is attached to the module after the `ready` hook fires. Two access paths are equivalent:

```js
// Short global (works in macros, console, other modules)
VisualPolls.openCreator();
VisualPolls.startPoll({ ... });

// Full module-namespaced form
const api = game.modules.get("visual-polls").api;
api.startPoll({ ... });
```

> **Note:** Do not call any API method before `ready` fires. Calling it from a hook that runs earlier (e.g. `init`) will throw because the module has not registered its settings yet.

---

## `openCreator()`

Opens the poll creation form for the GM. Equivalent to clicking the toolbar button.

```js
VisualPolls.openCreator();
```

If the form is already open it is brought to the front. Has no effect for players (the form is GM-only).

---

## `startPoll(config)`

Composes and immediately broadcasts a poll to all targeted players. Their voting window opens automatically.

### Parameters

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `question` | `string` | yes | — | The question shown at the top of the voting window. |
| `options` | `Array<{text, image?}>` | yes | — | Answer choices. At least 2. Each must have a `text` field; `image` is optional. |
| `allowMultiple` | `boolean` | no | `false` | When `true`, players may pick more than one option before confirming. |
| `resultsVisible` | `boolean` | no | `true` | When `true`, live result bars update on the player display while the poll is open. |
| `showVoters` | `string` | no | `"none"` | Controls who can see voter names per option. Accepted values: `"none"`, `"gm"`, `"all"`. |
| `targetUserIds` | `string[]` | no | `[]` | Player user IDs to send the poll to. An empty array (the default) targets every connected player. |
| `duration` | `number` | no | `0` | Countdown timer in **seconds** (integer, 1–3600). When set, a progress bar is shown to players and the poll closes automatically when time runs out. `0` (the default) means no timer. |

> **`showVoters` values:**
> - `"none"` — voter names are never shown to anyone.
> - `"gm"` — only the GM sees who voted for each option in the results monitor.
> - `"all"` — targeted players also see voter names alongside the result bars.

> **`duration` auto-close behaviour:**
> When the countdown reaches zero the module automatically closes the poll. Whether results are revealed follows the `resultsVisible` flag: if `true`, the final tally is pushed to players exactly as if the GM had clicked *End Poll*; if `false`, the poll closes silently.

---

### Examples

#### Minimal poll (two options, all defaults)

```js
await VisualPolls.startPoll({
  question: "Should we rest before continuing?",
  options: [
    { text: "Yes, let's rest" },
    { text: "No, push forward" }
  ]
});
```

#### Three options with custom images

```js
await VisualPolls.startPoll({
  question: "Which path do you take?",
  options: [
    { text: "The forest road",  image: "icons/environment/wilderness/tree-ash.webp" },
    { text: "The mountain pass", image: "icons/environment/wilderness/mountain.webp" },
    { text: "The coastal route", image: "icons/environment/wilderness/island.webp" }
  ]
});
```

#### Multiple-choice with hidden live results

```js
await VisualPolls.startPoll({
  question: "Pick your loadout (choose as many as you want)",
  options: [
    { text: "Healing potions" },
    { text: "Torches" },
    { text: "Rope" },
    { text: "Rations" }
  ],
  allowMultiple: true,
  resultsVisible: false   // players won't see who's picking what until the poll ends
});
```

#### Voter names visible to the GM only

```js
await VisualPolls.startPoll({
  question: "Who do you trust?",
  options: [
    { text: "Lord Aldric" },
    { text: "The Merchant" },
    { text: "Neither of them" }
  ],
  showVoters: "gm"   // only the GM sees names in the results monitor
});
```

#### Voter names visible to everyone

```js
await VisualPolls.startPoll({
  question: "Where should we set up camp?",
  options: [
    { text: "Inside the ruins" },
    { text: "By the river" }
  ],
  showVoters: "all"   // every targeted player sees who voted for what
});
```

#### Timed poll — auto-close after 30 seconds

```js
await VisualPolls.startPoll({
  question: "Last chance — which way?",
  options: [
    { text: "Go left" },
    { text: "Go right" }
  ],
  duration: 30,          // countdown bar shown; poll closes automatically
  resultsVisible: true   // final tally revealed when time runs out
});
```

#### Target specific players only

```js
// Find two players by name
const alice = game.users.find(u => u.name === "Alice");
const bob   = game.users.find(u => u.name === "Bob");

await VisualPolls.startPoll({
  question: "You two are the scouts — which way do you go?",
  options: [
    { text: "Left tunnel" },
    { text: "Right tunnel" }
  ],
  targetUserIds: [alice.id, bob.id]
});
```

#### Send to all non-GM players explicitly

```js
const playerIds = game.users.filter(u => !u.isGM).map(u => u.id);

await VisualPolls.startPoll({
  question: "Vote for initiative order method",
  options: [
    { text: "Standard (d20 + DEX)" },
    { text: "Popcorn initiative" },
    { text: "Side initiative" }
  ],
  targetUserIds: playerIds   // same effect as leaving it empty, but explicit
});
```

---

## `endPoll(shareResults?)`

Closes the active poll. Optionally reveals the final tally to players.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `shareResults` | `boolean` | `false` | When `true`, the final result bars are shown to targeted players after the poll closes. When `false`, the poll closes silently — players see no results. |

### Examples

#### End and reveal results to players

```js
await VisualPolls.endPoll(true);
```

#### End silently (players see nothing)

```js
await VisualPolls.endPoll();        // shareResults defaults to false
// or explicitly:
await VisualPolls.endPoll(false);
```

---

## `clearPoll()`

Dismisses the poll for everyone immediately. The voting window closes on every client. If the poll was still open, any votes cast are discarded.

```js
await VisualPolls.clearPoll();
```

Use this when you want to remove the poll display without showing any results.

---

## Complete macro examples

### Quick yes/no vote

```js
await VisualPolls.startPoll({
  question: "Do you accept the quest?",
  options: [
    { text: "Accept" },
    { text: "Decline" }
  ]
});
```

### Timed poll — close after 30 seconds

```js
// Native timer: the module closes the poll and reveals results automatically.
await VisualPolls.startPoll({
  question: "Last chance — which way?",
  options: [
    { text: "Go left" },
    { text: "Go right" }
  ],
  duration: 30,          // seconds; players see a countdown bar
  resultsVisible: true   // results revealed when the timer fires
});
```

### End current poll, start a new one immediately

```js
await VisualPolls.clearPoll();

await VisualPolls.startPoll({
  question: "Round 2 — same question, fresh votes",
  options: [
    { text: "Option A" },
    { text: "Option B" }
  ]
});
```

### Open the creator pre-wired (macro shortcut for GMs)

```js
VisualPolls.openCreator();
```

---

## Reading the current poll state

The active poll is stored in a world setting. You can read it at any time to inspect votes, status, or results.

```js
const poll = game.settings.get("visual-polls", "activePoll");

console.log(poll.status);       // "idle" | "open" | "closed"
console.log(poll.question);     // the poll question string
console.log(poll.totalVoters);  // number of players who have voted
console.log(poll.results);      // array of { text, count, percent, voters }
console.log(poll.hasVoted(game.user.id)); // boolean

// Timer fields (present when duration was set)
console.log(poll.hasTimer);     // true if a countdown was configured
console.log(poll.expiresAt);    // Unix timestamp (ms) when the poll auto-closes; 0 = no timer
```

### `poll.results` shape

Each entry in the `results` array corresponds to one answer option:

```js
// Example for a poll with two options and 3 total voters
[
  { index: 0, text: "Go left",  count: 2, percent: 67, voters: ["Alice", "Bob"],  hasVoters: true  },
  { index: 1, text: "Go right", count: 1, percent: 33, voters: ["Carol"],         hasVoters: true  }
]
```

> **Multi-choice note:** When `allowMultiple` is `true`, percentages represent the share of *voters* who chose each option, not a share of total selections. They can legitimately sum above 100%.

### Poll status constants

| Value | Meaning |
|---|---|
| `"idle"` | No poll is running. The display is closed on all clients. |
| `"open"` | A poll is active; players can still cast votes. |
| `"closed"` | The poll has been ended by the GM; voting is locked. |

---

## Error cases

| Situation | What happens |
|---|---|
| `startPoll` called with fewer than 2 valid options | The poll starts but the creator form normally catches this before calling the API. |
| A player votes twice | Their second attempt is silently rejected. They see a notification: "You have already voted." |
| A player votes after the poll is closed | The vote is rejected. They see a notification: "This poll is already closed." |
| `endPoll` / `clearPoll` called when no poll is running | Calls are safely ignored (no error thrown). |
| No active GM when a player tries to vote | The player sees a warning: "No GM is connected." The vote is not submitted. |
