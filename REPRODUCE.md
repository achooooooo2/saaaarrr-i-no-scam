# Reproduce every frame and check, from scratch

The point of this file: you do not have to trust the annotated images in `analysis/`. You can
regenerate the underlying frames yourself from the seller's own video and confirm the claims.

## 0. Get the seller's video

The seller uploaded it to YouTube: https://www.youtube.com/watch?v=e_0rQR3_jCw (channel
"baren"). Download it with any tool (e.g. `yt-dlp`):

```
yt-dlp -o seller_video.mp4 "https://www.youtube.com/watch?v=e_0rQR3_jCw"
```

A copy is also in this repo at `evidence/originals/seller_video_youtube_copy.mp4`
(SHA-256 in `HASHES.txt`).

## 1. The timezone mismatch (claim 6a)

Extract the frame where the "Thank you for reporting" mail is open and the bottom-left
session line is visible:

```
ffmpeg -ss 56.0 -i seller_video.mp4 -frames:v 1 frame_56.png
```

On that single frame, read:
- the mail body line: `TIME: 6/6/26, 7:28 PM (UTC+02:00)`
- the bottom-left line: `UID: 1484843877 | 3575214 | 2606081429+0300`

`(UTC+02:00)` vs `+0300` on the same frame = two different timezones from one client, which is
impossible. (Egypt observes DST and is UTC+3 in June, so `+0300` is the correct live offset
and the mail's `+02:00` is not a live render.)

## 2. The cross-dissolve (claim 6b)

Step through the transition frame-by-frame around 51.5–52.0 s:

```
ffmpeg -ss 51.3 -to 52.4 -i seller_video.mp4 -vf fps=60 t_%03d.png
```

You will see, in order:
- the account's mailbox showing the centered **"No Mail"** empty state (~51.6 s);
- a gradual ~0.18 s blend in which the **"No Mail" logo and the fully populated mailbox**
  (6-mail list + open "reporting" mail) are visible **at the same time** (~51.78–51.88 s);
- the populated mailbox (~51.9 s onward).

A game cannot render the empty and populated mailbox simultaneously — they are mutually
exclusive screens. A gradual opacity blend of two complete layouts is a video-editor
cross-dissolve.

## 3. The screenshot timestamp removal (claim 5)

Compare the in-game mail header format (`date, clock time (UTC±offset)`) — visible in any
genuine mail, including in the video — against the seller's still
`evidence/originals/seller_screenshot_mailbox.png`, which shows only `TIME: 6/6/26`. The area
to the right of the date is blank panel, not a crop.

## 4. Integrity

Verify nothing in this repo was changed after the fact:

```
sha256sum -c <(grep -E '  (evidence|analysis)/' HASHES.txt)
```

(or `Get-FileHash <file> -Algorithm SHA256` on Windows, compared against `HASHES.txt`).
