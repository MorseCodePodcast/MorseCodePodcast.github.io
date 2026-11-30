# MorseCodePodcast

Automated podcast that releases daily episodes to help train Morse Code
recognition. `fortune` supplies the text, `espeak` the spoken intro/outro and
`ebook2cw` the Morse audio at six speeds; episodes are uploaded to archive.org
and published as six RSS feeds, one per speed, via GitHub Actions.

Feeds: `https://morsecodepodcast.github.io/rss/<NN>WPM.xml` for `NN` in
05, 10, 15, 20, 25, 30.

## Layout

| Path | Purpose |
| --- | --- |
| `episode_press.sh` | Generates and uploads episodes. Backfills up to 7 days, then repairs the archive gap. |
| `backfill_metadata.py` | Writes true episode size/duration into post front matter. |
| `verify_feeds.py` | Asserts the built feeds are consumable by podcast clients. |
| `test_episode_press.sh` | Offline tests for the episode_press decision logic. |
| `test_backfill_metadata.py` | Offline tests for the metadata rewrite and its outage tolerance. |
| `make_artwork.sh` | Regenerates `assets/itunes.png` cover art. |
| `_includes/feed.xml` | The one feed template; `rss/*.xml` are per-speed wrappers. |

## Local Development

```sh
bundle install
bundle exec jekyll serve
```

`just test` runs `test_episode_press.sh`, then builds the site and verifies
the feeds. It falls back to `nix-shell -p jekyll` when Ruby is not installed.
The press tests stub out the network and the audio toolchain, so they need
nothing but bash.

## Episode metadata

Each speed produces a different file from the same text, so posts carry
`length_<wpm>` and `duration_<wpm>` in front matter rather than one shared
value. These are filled in by `backfill_metadata.py`, which reads the true
sizes from archive.org's item metadata — six HTTP requests, no per-episode
crawling. The feed template omits any episode with no recorded size, so it
never advertises audio that was not uploaded.

A new episode appears in the feeds one run after it is uploaded. A 200 from
archive.org's S3 endpoint does not publish the file at `archive.org/download/`
-- that needs the item's derive task, which lags by minutes to hours. Until it
completes `backfill_metadata.py` cannot read the real size, and `feed.xml`
deliberately skips any item with no recorded size rather than emit an enclosure
that 404s. The next scheduled run fills the sizes in and the episode appears.
For the same reason `episode_press.sh` does not verify uploads by reading them
back: that would be asking about a refresh it has not requested yet. A missing
upload is caught instead by the following run's existence check, inside the
seven-day backfill window.

## The archive gap

419 dates had a published post but no audio on archive.org before the
2026-11-30 run. Those posts were listed in the feed with `length="0"` before
the enclosure fix, so a subscription older than that still holds items whose
enclosures 404 and retries them on every refresh.

Each daily run presses `REPAIR_PER_RUN` of them after the seven-day window,
**newest missing first**. Newest first because the feed only carries the newest
100 items that have audio, which reaches back about three months: filling a
2025 date is invisible to a new subscriber and exists purely to stop existing
clients retrying a dead URL. The repair is self-limiting — with no gap it
presses nothing — and a historical date that fails never fails the run or
blocks the deploy.

CI sets `REPAIR_PER_RUN: 20`, which is exactly `MAX_REPAIR_PER_RUN`; above that
`validate_repair_knobs` warns and disables the repair for the run. Run
46493165549 repaired 20 dates (2025-11-24 back to 2025-11-05) and left **399**
— 2025 is the bulk (~308), late 2024 83, 2021-2023 8, 2026 zero. That is ~20
more days of runs, against ~140 at the old rate of 3. It cost ~14.4 minutes in
the press step for the seven-day window plus the 20 repairs (~43s per date),
in a 15m36s run against `timeout-minutes: 90`.

`REPAIR_BUDGET_SECONDS` (default 2700) stops *starting* new repair dates once
the run has been going that long. It never touches the seven-day window or
today's episode. A trip is non-fatal, names the skipped dates, and reaches
`GITHUB_STEP_SUMMARY`. It bounds when a repair date may **start**, not when it
finishes, so it mitigates an overrun rather than eliminating one. Like its
sibling it is validated: a non-numeric or suffixed value warns loudly and falls
back to the default rather than killing the run.

Each run prints the remaining count to the job summary. A count that stops
falling means one date is permanently unpressable and is eating the budget
every run; there is no skip-list, so that flat number is the only signal.
Re-measuring immediately after a run still shows the pre-run number: a 200 from
`s3.us.archive.org` is the authoritative upload ack, but the files do not
appear in item metadata until archive.org's derive task runs, minutes to hours
later. This is also why no read-back poll belongs inline after an upload.

**A client already holding the gap stays broken.** An AntennaPod — or any
podcast client — install that already has the gapped episodes keeps erroring
until the gap closes or the user clears and re-subscribes the feed. No feed
change can correct an item the feed does not list, and the feeds deliberately
list only the newest 100 items that actually have audio. The sizeless-post skip
keeps every gapped date out of all six feeds, so nothing currently served
points at them; the repair exists only for clients still holding a stale entry
from before the `length="0"` fix.

`BACKFILL_DATES="2025-06-15 2025-06-16" ./episode_press.sh 05 10 15 20 25 30`
presses specific dates instead of the window. A date whose post exists reuses
that post's stored `message:` text and never calls `fortune`, so regenerated
audio still matches the published show note.

## Feed metadata

Every item carries `<itunes:episodeType>full</itunes:episodeType>`; every
channel carries a `<podcast:guid>`.

The `<podcast:guid>` values are **hardcoded UUIDv5 constants** of the feed URLs
— the Podcast Index spec: namespace `ead4c236-bf58-58c6-a2c6-a6b28d128cb6`,
name the feed URL with the scheme stripped. They live in the `guidmap` string
in `_includes/feed.xml`. **They must never be regenerated.** A value that moves
registers the feed as a new show in Podcast Index. `verify_feeds.py` recomputes
each expected GUID with `uuid.uuid5` and fails the build on a mismatch, so a
duplicated or cross-pasted entry in that hand-maintained six-entry map is
caught.

Deliberately absent:

- **No `<ttl>`.** It is cache expiry measured from the fetch, not a release
  cadence, so on a daily feed it can delay an episode by up to a day while
  saving nothing.
- **Transport caching is untouched because it is already optimal**: ETag → 304,
  gzip takes ~97KB to ~9.4KB, `cache-control: max-age=600`. There is no win
  available there.
- **No `<podcast:transcript>`** — no transcript files are hosted. An option if
  they ever are.
- `feed_item_limit: 100` and the item `<guid>` values are unchanged.

## Feed verification

`verify_feeds.py` checks **every** enclosure in all six feeds against
archive.org's item metadata — six HTTP requests total, no sampling. It replaced
a three-random-HEADs-per-feed spot check that a single bad item passed most of
the time. archive.org being unreachable, erroring, or returning the bare `{}` it
serves for an unreadable item is a warning, not a failure: an upstream blip must
not stop the site deploying. `backfill_metadata.py` tolerates the same
conditions by leaving that speed's existing values alone rather than stripping
them, which is how a blip would otherwise empty all six feeds.
