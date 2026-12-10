# Kitchen Plus: making money from Family Kitchen

The meal plan stays **free for everyone**. That keeps people sharing the app on WhatsApp, and sharing is how you get new users.
**Kitchen Plus** is a subscription that adds tools families use every day:

| Plus feature | Why people pay |
|---|---|
| ⏱ One-tap timers: tap any "10 min" in a step | Useful at the stove every night |
| 👩‍🍳 Cook mode: one big step at a time, screen stays on | Hands-free cooking |
| 🎙️ Hands-free voice: steps read out loud; say “next”, “repeat”, “timer 10 minutes”, “what’s for dinner”, “add milk to the list” | The feature people show their friends. Set `VOICE_FREE: true` to give it to everyone |
| ✨ AI helper: ask anything while cooking (“Kitchen, can I use thighs instead?”), in English, Hindi or Urdu, and fetch a recipe from an Instagram or YouTube link in one tap | The strongest reason to pay. Each question costs you about 1.3 cents (Opus) or 0.03 cents (Haiku), and each fetched recipe about 4 cents (Opus), so it stays Plus-only. Setup and costs: `AI_SETUP.md` |
| 🛒 Grocery list: tick items off, share on WhatsApp | Used every week, so people keep paying. Set `GROCERIES_FREE: true` to give it to everyone |
| 🗓️ The week's shopping in one tap: pick what you need from everything Saturday's prep, the dinners, breakfasts and juices need, or add it all | Saves writing the list every week. Anyone can see the list; adding it is part of the grocery list |
| ✏️ Your version of any step: change a step's words to how you cook it, and it shows in the day, cook mode and the voice | Their own cooking, so they don't want to leave |
| 🏷️ Print box labels for the week (part of printing) | Saves writing 20+ labels every Saturday |
| ❤️ Favourites and 📝 notes | Their own data, so they don't want to leave |
| 🎨 Five extra colour themes | Fun and personal |
| 🖨 Print the week | For the fridge |

**The 🎮 Game tab** is free: it trains you to cook the week from memory. Each level is a day's real steps, including your own versions, played in a full-screen animated kitchen. You pick the station, measure with real spoons, cups, a scale and a jug, drag things in, turn the knob, put the lid on, set the oven or the Instant Pot, cook it to the right point, fill the right boxes and put them away. A 📖 recipe book lets you cook any recipe in the plan the same way: every dinner (as it is, or from scratch), every quick pick and every breakfast. You see the step the first time; after that it's hidden and you can peek. Slips bring a step back, quick cooks pick the steps you know least, there's a warm-up before each cooking night, and a 🧠 count shows how many steps you know by heart. Around that sit a level map, stars, combos, ranks, trophies and a daily streak. People who come back every day to keep a streak keep using the app, and keep paying. Its pictures are in `game/README.md`.

**🔗 Your recipes** are free: paste an Instagram or YouTube link and the caption, and the app reads the recipe on the phone, checks it's halal and adds it to the menu, Saturday's prep, the shopping list, the recipe book and the game. On Android, people can share a post straight to the installed app. Plus adds the AI's one-tap fetch.

**My menu** (the questions, the suggested menu and changing meals) is free. It is the reason people come back every week, and that is what sells Plus.
If you'd rather make *changing meals* a Plus feature, set `PICK_MEALS: true` in the `KITCHEN PLUS` settings. The questions and the suggested menu stay free.

Free users still see the Plus buttons, marked with 👑. Tapping one opens the upgrade screen with that feature at the top.
Everyone gets a **7-day free trial** once.

## Suggested prices

These are already in `index.html`, and you can change them:

- **Yearly $19.99**, shown first as "Save 44%". Steady, predictable income.
- **Monthly $2.99**. Easy to say yes to.
- **Lifetime $39**. Some people hate subscriptions; this catches them.

Rough guide: 300 yearly subscribers ≈ $6,000 a year, before fees of about 5% + 50¢ per sale.

## Setup (about 30 minutes)

The app has no server, so it uses **Lemon Squeezy** for payments. It handles cards, Apple Pay and PayPal, and works in most countries.
It also handles worldwide sales tax/VAT for you, and it sends each buyer a **licence key** that the app checks.

1. Sign up at lemonsqueezy.com and create a store. Connect your bank or PayPal for payouts.
2. Create a product called **Kitchen Plus** with three variants:
   - Monthly: subscription, $2.99 every month
   - Yearly: subscription, $19.99 every year
   - Lifetime: single payment, $39
3. On the product, turn on **"Generate license keys"**.
   - Set the **activation limit** to about **5**, so a family can use it on several phones.
   - For subscriptions, keys stop working when someone cancels. The app checks this every few days.
4. For each variant, copy its **checkout link** ("Share" → checkout URL).
5. Find your **Store ID** under Settings → Stores. It's the number.
6. Open `index.html` and fill in the `KITCHEN PLUS` settings near the top of the script:

   ```js
   var PLUS = {
     STORE_ID: '12345',
     TRIAL_DAYS: 7,
     PLANS: [
       { id: 'yearly',   ..., link: 'https://yourstore.lemonsqueezy.com/buy/...' },
       { id: 'monthly',  ..., link: 'https://yourstore.lemonsqueezy.com/buy/...' },
       { id: 'lifetime', ..., link: 'https://yourstore.lemonsqueezy.com/buy/...' }
     ]
   };
   ```
   A plan with an empty `link` is hidden. While no links are set, buyers see "Payments are not set up yet".
7. Commit and push. That's it.

**How buyers unlock:** they pay, get an email with their key, then tap **✨ Get Plus → I already have a licence key**, paste it and tap **Unlock**.
You can also send people a link like `https://<your-site>/?license=THEIR-KEY`. It opens the app with the key already filled in.

## Testing it yourself, and tester keys

- **Tester key:** you have a tester key (shared with you privately, not stored anywhere in this repo). It unlocks every Plus feature.
  Testers enter it in **✨ Get Plus → I already have a licence key**. Capital letters, spaces and dashes don't matter.
- **How it stays secret:** the code keeps only the key's *fingerprint* (a SHA-256 hash) in `TESTER_KEYS`. Nobody can work the key out from the fingerprint.
- **Ending tester access:** set `TESTER_UNTIL` to a date, e.g. `'2027-03-31'`. To stop one key straight away, delete its fingerprint line.
  Phones notice the next time the app opens.
- **More keys:** ask Claude to generate another tester key. It adds only the new fingerprint to `TESTER_KEYS`.
- Add `?date=2027-01-18` to pretend it's a different day.
- In Lemon Squeezy, use **test mode** to buy with a test card and get a real test key.

## Ideas to grow income

- Post a short screen recording of the timers and cook mode in your WhatsApp channel. Showing works better than telling.
- Run an offer before Ramadan, e.g. "Yearly 30% off" using a Lemon Squeezy discount code.
- Later, sell **new 8-week plans** (e.g. "Summer plan", "Kids' lunchbox plan") as a Plus extra.

## Honest limits

- Licence checks run on the phone. Someone technical could edit the app in their own browser to get around them, but they can't find the tester key. That's normal for web apps at this size, and it isn't worth worrying about.
- Your data and your users' data stay on their phones. Nothing is sent anywhere, except the licence key when checking it with Lemon Squeezy.
