# Simplex Setup Tutorial thingy 

> [!WARNING]
> ## My server will have downtime sometimes
> It's selfhosted, so it will go down now and then. If messages or files won't send, wait a bit and try again later.

I'm deleting all my other socials , ill selfhost one instead. No number or email needed. Server is routed though Tor, so there's one extra app to install. Add my servers first and me second, otherwise your chat won't go through them.

## 1. Install two apps

**SimpleX Chat** and **Orbot**

Get it from App Store, Play Store or F-Droid.

Open Orbot, hit connect, and leave it running. (read below)

Orbot can route your whole phone through Tor, but you only need it for SimpleX. On Android you can scope it to only route on apps you choose, but im not quite sure about iPhone. if there is not one just turn it off while youre not using SimpleX (if Orbot is off messages wont send or arrive)

## 2. Profile making time yippee

Make your profile (very self explanatory 😎)

## 3. Add my servers

The message with the link to this page also has two long addresses in it. One starts with `smp://`(messages) and the other with `xftp://`(media). Dont share these.

1. Settings > Network & servers > Advanced network settings.
2. Turn on "Use SOCKS proxy". Open SOCKS proxy settings and enter `127.0.0.1`(host) and `9050`(port).
3. Set ".onion hosts" to "When available" or "Required".
4. Back in Network & servers, under message servers, tap Add server > Enter server manually. Paste the `smp://` one, tap Test server, save.
5. Same thing under Media & file servers with the `xftp://` one.
6. Switch off the servers that were already listed (SimpleX & Flux), so the app only uses mine.

Both tests have to pass. If one fails, check that Orbot says connected and try pasting again.

Your menus might not match mine exactly, look for the same words.

## 4. Add me

My link is the long .onion one i sent to you. Tap or copy and paste it with the + Button In SimpleX then wait for me to accept.

## 5. Set a passcode (recommended)

Settings > Privacy & security > turn on the passcode.

## Other stuff

- Orbot has to stay on. If it's off, nothing sends or arrives. On Android, turn off battery saving for it or the phone will kill it.
- Photos and files only stay on my server for 48 hours

Stuck? Message me on Telegram, expect a reply in 0-48 hours.

SimpleX app on GitHub: https://github.com/simplex-chat/simplex-chat
