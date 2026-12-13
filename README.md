# Instagram Unfollower

A small JavaScript script that finds the Instagram accounts you follow that don't follow you back, then unfollows them for you. It runs in your browser's developer console while you're logged in to instagram.com. There's nothing to install and no password to hand over.

Accounts with a lot of followers (10,000 by default) are skipped, so you keep following creators, brands and celebrities even though they don't follow you back.

## Features

- Compares your followers and following lists to find who doesn't follow you back
- Skips big accounts above a follower count you choose
- Paces itself to stay under Instagram's rate limits: it pauses 12 minutes after every 15 unfollows
- If Instagram rate limits it during unfollowing, it waits 20 minutes and picks up where it left off
- Logs every unfollow in the console so you can watch progress
- Uses your existing browser session, so your login never leaves your browser

## How to use it

1. **Log in to Instagram on a computer.** Open [instagram.com](https://www.instagram.com) in Chrome (Edge, Brave or any Chromium browser also works) and sign in.

2. **Open the developer console.**
   - Mac: `Cmd + Option + J`
   - Windows / Linux: `Ctrl + Shift + J`

3. **(Optional) Set the follower cutoff.** At the top of [`Instagram_Unfollow.js`](Instagram_Unfollow.js), change this line to the number you want:

   ```js
   var FollowerCount = 10000;
   ```

   Accounts with more followers than this are never unfollowed. Set it lower to keep fewer accounts, or set it very high to unfollow everyone who doesn't follow back.

4. **Paste and run.** Copy the entire contents of `Instagram_Unfollow.js`, paste it into the console and press Enter.
   Chrome may block the paste the first time and ask you to type `allow pasting`. Type that, press Enter, then paste again.

5. **Leave the tab open.** The script runs in that tab. You'll see lines like:

   ```
   Unfollowed some_username. 3/57 left
   ```

   When it's done it prints `Ran through the whole list. There's no more wannabe-celebs!`

**To stop it at any time,** refresh or close the tab.

## How long it takes

The script goes slowly on purpose so Instagram doesn't block your account:

- It loads your followers, waits 4 minutes, then loads who you follow
- It unfollows in batches of 15 with a 12 minute break between batches

So 60 unfollows takes a bit under an hour. Let it run in the background.

## How it works

1. Reads your user ID and CSRF token from your Instagram cookies
2. Pages through your followers and following lists using Instagram's web API
3. Builds the list of accounts you follow that aren't in your followers
4. For each of those accounts, checks its follower count and skips it if it's above `FollowerCount`
5. Sends an unfollow request for everyone else, pacing the requests as described above

## Things to know

- **Unfollows are real and can't be undone in bulk.** There's no preview mode. Once the script runs, it starts unfollowing.
- **Only paste code you've read.** Pasting scripts into the console of a site you're logged in to gives that script full access to your account. This script is short, so read through it before you run it.
- **Instagram changes its internal API.** This was written in November 2021 against Instagram's web endpoints. If Instagram has changed them since, the script may stop with `Error detected. Haulting script.` and need updating.
- **Rate limits.** If Instagram rate limits you while the script is loading your lists, it stops and tells you to try again in 24 hours.
- **Use at your own risk.** Automating actions on Instagram goes against its Terms of Use, and heavy use can get your account temporarily action-blocked. This project isn't affiliated with Instagram or Meta.

## License

Copyright (c) 2021 Jawad Dergham. Released under the [MIT License](LICENSE).
