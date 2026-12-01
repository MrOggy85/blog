---
title: Your Kid's App, Your CLI
description: Record the app, hand the traffic to an agent, get a tool you own
slug: your-kids-app-your-cli
date: 01/12/2026
img: img/your-kids-app-your-cli.webp
alt: 'A worn-out dad kneeling among toys, holding a tablet, wired into a glowing tangle of cables, screens and app icons'
width: 1280
height: 720
---

tl;dr: **Record the app's traffic, give it to an agent, and you get a CLI for it. Build whatever you actually wanted on top.**

# At the mercy of an app

As a parent, you don't choose your apps. The nursery picks one, the school picks another, the pharmacy and the city pick a third and a fourth. Each comes with its own login, its own notifications, its own idea of what's important. Most of them are web views wrapped in a native shell, and security is at best an afterthought.

That last part is annoying, but it's also an opening. An app that's a thin layer over a plain JSON API is an app you can talk to yourself.

# Step 1: Record

Turn on a proxy, or your favorite MITM tool, on the phone and start recording. Then use the app like you normally do. Open every tab. Read a letter, check the calendar, download a PDF. Do the typical things you need it for, and a few you don't.

Export the whole session as a HAR file.

# Step 2: Hand it over

Give the HAR file to your favorite agent, together with what you actually use the app for, and ask it to build a CLI.

I did this with our nursery's app. One afternoon later I had a CLI that lists the letters, downloads their PDFs, shows the daily notebook and the attendance times. Python standard library, nothing to install. The same afternoon I did the pharmacy app too.

# Step 3: Build what you wanted

The CLI isn't the point. It's the layer that makes the point possible. On top of it you can build whatever floats your boat: your own frontend, a skill or an MCP server for your agent, a scheduled job that emails you a summary.

Mine is a watcher that runs every 30 minutes and posts what's new to my own chat app. New letters come with their PDF pages as pictures. Attendance only shows up when a day breaks the pattern. I haven't opened the nursery app since.

# What doesn't work

This would probably (and hopefully) not work on your bank. Certificate pinning stops the proxy from seeing anything. Apps with 2FA are harder too, though not impossible.

But this isn't about automating everything. It's about automating the painful parts of your life, and making them yours.

# With great power comes great responsibility

You now maintain a vibe-coded thing you birthed into the world. When the app changes, your CLI breaks, and nobody's going to fix it but you.

You also have one more place where your credentials live and fester. The HAR file alone holds live tokens. Mine had a refresh token that never expires. Treat the capture like a password, keep it out of git, and delete it when you're done.

So keep it boring:

- Read-only first. Mine can't send anything, on purpose.
- Its own account, if the service lets you have one. Opening a letter marked it read for everyone else on the account too.
- No stored passwords. Log in by hand, keep the session in a 0600 file.

> A recipe for freedom and independence. Power to the people, with vibes.
