---
title: Privacy Policy
---

# Privacy Policy — Side Caddie

**Last updated: December 17, 2026**

This Privacy Policy explains how **Side Caddie** (the "App") handles information. The App is provided by **Michael Elges** ("we," "us"). If you have questions, contact us at **support@sidecaddie.com**.

In short: the App has **no account system**. Your rounds, players, and scores stay **on your device**. Two things can leave your device: a **course search or course lookup**, which passes through a small server of ours that does not store who you are, and an **event link**, which goes only where you choose to send it (see below). We do not sell or share your personal information.

## Information stored on your device

The App stores the following locally on your device so your rounds and setup survive between launches. This data is **not transmitted to us**, and stays on the device unless you share an event link:

- **Courses** you find, import, or create (including names, tees, yardages, and ratings).
- **Players** in your group, including the **names and handicaps** you enter.
- **Scores** and per-hole details you record (strokes, putts, and shot facts such as fairways, greens, bunkers, and the like).
- **Games and settings** you select, including per-game handicap options.
- **Events** you create, join or keep, including the cards other groups send you and the buy-in and payouts.

You can remove all of this at any time by deleting the App, which clears its on-device storage.

> **A note on other people's information:** If you enter the names or handicaps of your playing partners, that information is stored on your device, under your control, and is shared only if you send an event link that includes it. Please only enter other people's information with their knowledge.

## Event links you share

An **event** lets several groups play the same games, each scoring on its own phone. The phones exchange information only through links that you choose to send, by text, AirDrop, QR code or any other way. **The information is inside the link itself:**

- an **invite** holds the event's name, date, course, games and buy-in;
- a **group's card** holds each player's **name, handicap, tee and scores**, including putts if One-Putt Poker is played;
- **results** hold the invite's details, every group's card, who made the results final, and when.

Links also hold random ID numbers for the event, groups and players, so the App can match them up.

Anyone who has a link can read what is in it, so send it only to people who should see it. The App does not send these links to us. The service you use to send a link, such as Messages, handles it under its own privacy policy.

The links begin with sidecaddie.com so that they open in the App. If one opens in a web browser instead, the event information comes after a "#" in the link. Browsers do not send that part to a website, and our page does not read it. The website is hosted on **GitHub Pages**, which, like any web host, sees the visitor's IP address.

## Information sent to third parties

### Golf course data (api.sidecaddie.com and golfcourseapi.com)

Course search and import are powered by **golfcourseapi.com**, a third-party service. The App reaches it through **our own server at api.sidecaddie.com**, which is hosted on **Cloudflare**. These requests happen **only when you actively search for or import a course**. When they do:

- the App sends our server the **search text** you type, **or**, when you use **"Find courses near me," your approximate location, rounded to about 1 km (roughly half a mile)** (see "Location" below), or the **ID of the course** you chose to import;
- our server forwards that request to golfcourseapi.com using **our** API key, and returns the course information to the App.

Our server does **not** store your searches with your identity, and it receives **no account, name, player, score, or precise location information**. Like any web server, it necessarily sees your device's **IP address** to respond. We use the IP address only, briefly, to limit excessive requests, and Cloudflare may keep standard short-term operational logs under **Cloudflare's privacy policy**. Course results are cached on our server so the same course is not fetched repeatedly; that cache contains only public course data. golfcourseapi.com receives the search text, rounded location, or course ID from our server, not from your device, and does not receive your IP address.

### Location (optional)

If you choose **"Find courses near me"** and grant location permission, the App uses your device location to:

1. find golf courses **within a few miles** of you. For this, the App sends our server your location **rounded to about 1 km (roughly half a mile)**, never your precise coordinates; our server passes that rounded location to golfcourseapi.com to look up nearby courses; and
2. **sort course results by distance**, calculated **on your device** using your precise location, which never leaves your device.

Location is used only at the moment you tap "Find courses near me"; the App does not track your location in the background, and neither we nor golfcourseapi.com store it with your identity. Location access is entirely optional — you can search by course name instead, and you can turn location off at any time in your device Settings.

### Apple (App Store / TestFlight)

If you install the App through the **App Store** or **TestFlight**, Apple processes that distribution and any beta feedback you submit under **Apple's privacy policy**. We receive only the standard, aggregated information Apple provides to developers; we do not receive your identity from Apple.

## What we do **not** do

- We do **not** run analytics, advertising, or tracking SDKs.
- We do **not** build profiles, and we do **not** sell or rent any data.
- We have **no server** that stores your rounds, scores, players, or location. Our only server forwards course searches and lookups, as described above.

## Data retention and deletion

Because your data lives on your device, **you control retention and deletion**. To delete everything the App has stored, delete the App from your device. Uninstalling removes its on-device files and settings. Deleting an event or the App does not remove links you have already sent, or copies other people have kept.

## Children

The App is not directed to children under 13 (or the equivalent minimum age in your region), and we do not knowingly collect information from children.

## Changes to this policy

We may update this Privacy Policy as the App evolves. Material changes will be reflected by updating the "Last updated" date above and posting the revised policy at the same location.

## Contact

Questions about this Privacy Policy? Contact **support@sidecaddie.com**.

---

*This document is a general template tailored to how Side Caddie works and is not legal advice. Consider having it reviewed by a qualified professional before publishing, especially before a public App Store release.*
