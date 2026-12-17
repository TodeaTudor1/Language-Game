# Guess the language

A two-player listening game. A voice reads a short sentence in a foreign language and you race your friend to name it: 10 rounds, 60 seconds and 3 guesses per round. Your opponent sees your wrong guesses live.

## Play

1. Open the site. You are the host.
2. Copy the invite link and send it to your friend.
3. When they open it, press **Start match**.

Keep the host tab open during the match: the room lives in the host's browser. Anyone who opens the link after the first two players watches.

## How it works

- One static `index.html`, no build step and no backend.
- Players connect browser to browser with [PeerJS](https://peerjs.com/) (WebRTC), using PeerJS's free public signalling server.
- Sentences are read by the browser's built-in voices (Web Speech API). Chrome, Edge and Safari have the widest set of languages.

## Deploy on Netlify

Connect this repository in Netlify. `netlify.toml` publishes the repo root as is, so there is nothing to configure.
