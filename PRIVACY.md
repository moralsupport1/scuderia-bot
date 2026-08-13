# Privacy Policy — Scuderia Bot

Last updated: 13 August 2026

Scuderia Bot ("the app") is a Reddit Developer Platform app that posts and manages
race-weekend discussion threads on a subreddit. This policy explains what the app stores
and what it sends elsewhere.

## Short version

The app does not collect, store or transmit any personal information about Reddit users.
It stores only its own schedule of threads, and it contacts three public motorsport and
weather APIs that receive no user data.

## What the app stores

The app keeps a small amount of operational data in the Redis storage provided by Reddit
to the app's installation on your subreddit:

- the schedule of planned threads: race name, round, session times, thread titles and
  their status,
- identifiers of the posts and comments the app itself created, along with the times it
  created or closed them,
- a cached copy of the public Formula 1 season calendar,
- a short activity log of the app's own actions, and any error text Reddit returned when a
  post failed,
- the currently selected data source (live or sample data).

None of this contains information about Reddit users. The app does not store usernames,
account identifiers, comment contents, votes, IP addresses, or any other personal data.

## What the app reads

The app reads only:

- the public Formula 1 calendar, session data and classifications from the APIs listed
  below,
- its own posts and comments, in order to close, edit or delete them,
- the subreddit's post flair templates, in order to apply the correct flair.

It does not read, analyse or store other users' posts, comments or messages, and it takes
no moderation action against any user or their content.

## Messages the app sends

The app sends Modmail notifications to the moderators of the subreddit it is installed on,
in two situations only: when Reddit refused to accept a post after three attempts, and when
a scheduled thread was not posted because the app was not running at the time. These
messages name the thread and the reason. They contain no information about any user, and
they are sent to the subreddit's own moderators, not to the developer.

Threads the app posts carry a **Send feedback** link. That link opens a Reddit private
message addressed to the developer, which the reader may choose to write and send. The app
does not send it, does not see it, and stores nothing about it - it is an ordinary Reddit
message, sent by the reader, under Reddit's own terms.

## What the app sends to third parties

To build a thread the app makes requests to three public APIs:

- **Jolpica** (`api.jolpi.ca`) — the Formula 1 calendar and classifications
- **OpenF1** (`api.openf1.org`) — session status, tyre strategy and race control messages
- **Open-Meteo** (`api.open-meteo.com`) — weather forecasts for the circuit's location

These requests contain only what is needed to identify a race session or a circuit
location. **No user data, subreddit data or Reddit identifier is ever included.** These
services are operated by third parties and have their own privacy policies.

Weather data from Open-Meteo is used under the CC BY 4.0 licence, and is credited in the
threads the app posts.

## How long data is kept

- Finished threads are removed from the schedule after three days.
- The calendar cache is refreshed regularly and overwritten.
- The activity log holds only the most recent entries.

Removing the app from a subreddit stops it storing anything further; the storage belonging
to that installation is handled by Reddit's Developer Platform. Posts and comments the app
already made remain on Reddit and are managed by the subreddit's moderators, exactly like
any other post.

## Analytics, advertising and sharing

The app contains no analytics, no tracking and no advertising. No data is sold, shared or
transferred to anyone, and nothing is sent to the developer.

## Children

The app is a moderation tool operated by subreddit moderators and is not directed at
children. It collects no data from anyone, of any age.

## Changes

If this policy changes, the updated version will be published at this address and the date
above will be updated.

## Contact

Questions about this policy: contact the developer at u/moraIsupport.
