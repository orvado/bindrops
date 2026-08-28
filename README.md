# BinDrops Decision Maker

BinDrops is a browser-based physics decision game. Drop a puck onto a peg board and let its path determine the result. It works as a quick decision-making tool, a carnival-style attraction, or a simple fundraiser game.

## How the Game Works

1. Choose a drop position by moving across the top of the board or clicking where you want the puck to enter.
2. Drop a puck with **Drop puck**, the board, the `Space` key, or the `Enter` key.
3. The puck falls under gravity, bounces off the pins and side walls, and settles into one of the slots.
4. The slot value or label is added to the results list.
5. Continue until the configured number of turns is complete, or finish early to view the final results.

The board is drawn on an HTML canvas. Its layout adjusts to the selected number of slots, and the puck uses simulated gravity, velocity, collision, rebound, and randomized movement. Because the path includes physics and small variations, each drop is unpredictable while remaining visually understandable.

## Configuration

The **Configuration** panel controls the board:

- **Slots:** Choose between 3 and 15 result slots.
- **Turns:** Choose between 1 and 50 drops in a session.
- **Puck weight:** Set the drop speed from `0.5x` to `5x`. Lower values create a floatier, slower drop; higher values make the puck fall faster.
- **Slot values:** Enter exactly one comma-separated value for each slot. Values can be numbers or text labels.

Examples:

```text
Yes,No,Maybe,Ask someone else,Wait
```

```text
5,10,25,50,100,50,25,10,5
```

Use **Apply & reset** to apply a new setup and clear the current results. **Restore defaults** returns the board to its original nine-slot configuration.

## Results and Saved Setups

The Results panel shows:

- Completed turns
- The value or label landed on for each turn
- The slot number
- Total and average for numeric results

At the end of a session, BinDrops displays a summary with the completed turns and a distribution of results. Text-only results are supported, but totals and averages are calculated only for numeric values.

Setups can be saved by entering a name and selecting **Save**. Saved configurations include the slot count, turn count, slot values, and puck weight. They are stored in the browser's local storage, so they remain available in the same browser on the same device. Selecting **Load** applies a saved setup; **Delete** removes it.

## Useful Controls

- **Drop puck:** Start a drop at the current aim position.
- **Auto drop:** Run the configured turns automatically with a short pause between drops.
- **Reset:** Clear the current game and start the same configuration again.
- **Play again:** Restart from the final results dialog.
- **Sound button:** Turn landing and bounce sounds on or off.
- **Space** or **Enter:** Drop a puck when the focus is not inside a form field.
- **Click or tap:** Aim and drop directly on the board.

## Use as a Decision Maker

BinDrops can turn an open-ended choice into a playful, visible process. Put choices in the slots as text labels, then use one drop for a fast answer or several turns for a small sample of outcomes.

Good examples include:

- Choosing a restaurant, movie, or weekend activity
- Picking which task to do next
- Assigning presentation topics or team roles
- Breaking a tie between several options
- Creating a randomized yes/no/maybe decision

For decisions where fairness matters, agree on the slot labels and rules before dropping. The board is a playful randomizer, not a source of guaranteed statistical randomness or a replacement for important judgment.

## Carnival-Style Game

For an event, configure the slots with prizes, points, or challenge outcomes. A player chooses or is assigned a drop position, then watches the puck travel through the pins before collecting the result.

Sample carnival setups:

```text
10 points,25 points,50 points,Try again,100 points,Try again,50 points,25 points,10 points
```

```text
Small prize,Sticker,Bonus turn,No prize,Large prize,No prize,Bonus turn,Sticker,Small prize
```

Helpful presentation ideas:

- Use a short turn count, usually one to three drops per player.
- Keep labels brief so they fit neatly inside the slots.
- Display the board on a shared screen or tablet.
- Use **Auto drop** for demonstrations or group activities.
- Explain the rules and prize conditions before play begins.
- Test the configuration on the event device before opening the game to players.

## Fundraisers and Paid Play

BinDrops can support a simple fundraiser format where participants pay a fixed entry amount for a drop and receive a prize, points, or ticket allocation based on the slot reached. It can also be used for donation-tier bonuses, sponsor promotions, or a raffle-style side activity.

Before using it for paid participation or prizes, check the rules that apply to your location and organization. Games involving payment, chance, prizes, raffles, or gambling may be regulated differently depending on local law and event policy. Define the entry price, prize rules, eligibility, and handling of ties or bonus turns in advance.

For a transparent fundraiser setup:

- Publish the slot outcomes and prize rules before players participate.
- Use the same configuration for everyone during a play period.
- Record entries and payouts separately from the browser's saved setups.
- Avoid changing slot values after a player has paid.
- Have an event volunteer supervise play and resolve disputes.
- Treat the app as an entertainment and randomization aid, not as a certified gaming or auditing system.

## Running the App

BinDrops is a self-contained static web page with no build step or server-side dependency.

Open [index.html](index.html) in a modern web browser. An internet connection is only needed to load the optional Google Fonts used by the interface; the game itself runs in the browser.

For local hosting, any static web server can serve the project directory. The app uses browser APIs including Canvas, local storage, audio, animation frames, and responsive layout features.

## Browser Data and Privacy

Saved setups are kept in `localStorage` under the key `bindrops_configs`. They are not sent to a server by the app. Clearing browser site data removes saved configurations. Sound is initialized through the browser audio APIs and may require a user interaction before playback is allowed.
