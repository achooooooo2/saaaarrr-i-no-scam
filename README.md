# I was sold a Marvel Rivals account that had already been banned for cheating — and the seller fabricated "proof" to blame me

This repository contains the unaltered evidence for an Eldorado.gg dispute. Everything here
is verifiable independently — from the seller's own files, from in-game, and from public
sources. **Nothing relies on trusting my annotations:** the seller's own video and
screenshots are included untouched, and the most important checks can be done against the
**seller's own YouTube upload** of the video (see *Verify it yourself*).

- **Marketplace:** Eldorado.gg
- **Order ID:** `d52c845d-b83c-4ee1-8c1f-1bedd2e72fde` — Marvel Rivals account, **$70.00 USD**
- **Account sold:** in-game name `i trying oaa`, **UID `688903549`**
- **Delivered to me:** **Sat, June 6, 2026, 4:03 PM ET**

---

## The core problem: the ban is time-stamped *hours before* I received the account

All times below are US-Eastern (the timezone shown on my own penalty screen, `UTC-04:00`),
June 6, 2026:

| Time (ET) | Event | Evidence |
|---|---|---|
| **10:15 AM** | `i trying oaa` is playing a live Competitive match | `evidence/originals/buyer_ingame_scoreboard_jun6.png` (replay `10698399320`) |
| **1:28:20 PM** | The time stamped on the ban itself — the penalty reads *"…until May 13, 2126, **1:28:20 PM (UTC-04:00)**"*; the seller's own "reporting" mail bears the same early-afternoon June-6 time | `buyer_ingame_penalty_screen.png`, `seller_screenshot_penalty.png` |
| **4:03 PM** | **Eldorado delivers the account to me** | `evidence/originals/eldorado_delivery_email.png` |
| **4:03 PM+** | My first and only login → "Login Suspended" wall | `buyer_ingame_penalty_screen.png` |

**The account was being played ~6 hours before I got it, and the ban's own timestamp
(1:28:20 PM) is ~2.5 hours before it was delivered to me (4:03 PM).** I did not own the
account when it was played or when it was banned — it was handed to me already dead. Nothing
I did could have caused a ban that was issued before I had access.

---

## The facts (each backed by a file in this repo)

**1. The account is permanently banned for *Cheating*.**
The in-game penalty screen on first login reads: *"Violation detected. Your character
(UID: 688903549) faces a penalty until May 13, 2126, 1:28:20 PM (UTC-04:00). Details: Login
Suspended. Reason: Cheating."*
→ `evidence/originals/buyer_ingame_penalty_screen.png`
The seller's **own** screenshot shows the identical penalty, so this is not in dispute:
→ `evidence/originals/seller_screenshot_penalty.png`

**2. It was delivered to me at 4:03 PM ET on June 6, already banned.**
→ `evidence/originals/eldorado_delivery_email.png` (Eldorado "order delivered", order
`d52c845d-…`, $70). The **same order ID** appears on screen in the seller's own video.

**3. The account was being played at ~10:15 AM ET on June 6 — hours *before* it was
delivered to me.**
→ `evidence/originals/buyer_ingame_scoreboard_jun6.png` (in-game scoreboard, `i trying oaa`
in a Competitive match dated 6/6/26, 10:15 AM). This game is public; its replay ID is
`10698399320` (anyone can watch it in-client). I did not receive the account until 4:03 PM,
so whoever was playing it that morning was on the **seller's** side — not me.

**4. I never had a single playable session.** My first and only login hit the "Login
Suspended" wall above; the account never created a local game profile on my PC. I could not
have done anything on an account I could never enter.

**5. The seller's "Thank you for reporting" screenshot was edited — the timestamp was
removed.** The in-game mail header always renders `date, clock time (UTC±offset)`. The
seller's screenshot shows only a bare date (`TIME: 6/6/26`), with the clock and timezone
deleted (the area is blank, not cropped).
→ original: `evidence/originals/seller_screenshot_mailbox.png` · annotated:
`analysis/A_screenshot_timestamp_removed.png`

**6. The seller's "proof" video is edited.** Two independent indicators, both visible in the
seller's own video:
- **Timezone mismatch on a single frame.** The mail body reads `TIME: 6/6/26, 7:28 PM
  (UTC+02:00)` while the bottom-left session line on the *same frame* reads `…+0300`
  (UTC+03:00). One game client renders every timestamp in one local timezone, so these
  cannot disagree. (Egypt is on DST = UTC+3 in June, so the session's `+0300` is correct for
  the date and the mail's `+02:00` is wrong — i.e. the mail's timestamp was not rendered live
  by this session.)
  → `analysis/F2_video_timezone_mismatch.png` · raw frame:
  `evidence/video_frames/frame_56.0s_mail_and_corner.png`
- **Cross-dissolve.** The mail appears via a ~0.18-second cross-dissolve in which the empty
  "No Mail" mailbox **and** the populated mailbox are visible at the same time. The game
  cannot display both screens simultaneously; a gradual blend of two complete layouts is a
  video-editor transition.
  → `analysis/F1_video_crossdissolve.png` · raw frames:
  `evidence/video_frames/frame_51.62s_nomail.png` and `frame_51.80s_crossdissolve.png`
- The mailbox in the video is the seller's **own reporter account** (UID `1484843877`,
  rendered in an Egypt timezone), not mine (US Eastern).
  → `analysis/E_video_is_sellers_reporter_account.png`

**7. A single player report cannot, by itself, cause a "Cheating" ban.** Cheating penalties
come from anti-cheat detection of cheat software during gameplay. So even taking the seller's
video at face value, it only shows the seller *reported* the account — not that I caused the
ban.

---

## What this adds up to

The account was banned for cheating that happened **while the seller controlled it**, before
I received it. It was delivered to me already dead, I could never play it, and when I asked
for an explanation the seller sent an **edited screenshot** and an **edited video** to make
it look like I caused the ban. I am asking for a **refund**.

---

## Verify it yourself (don't take my word for any of it)

- **The seller uploaded the "proof" video to YouTube themselves:**
  **https://www.youtube.com/watch?v=e_0rQR3_jCw** (channel "baren"). Watch ~0:51–0:56 and
  check the timezone mismatch and the cross-dissolve directly in the seller's own upload.
- **`evidence/originals/`** are unmodified. SHA-256 checksums for every file are in
  `HASHES.txt`. The seller's raw video (114 MB, too large for GitHub) is checksummed there
  too; the in-repo `seller_video_youtube_copy.mp4` is a download of the same YouTube upload.
- **`analysis/`** images are annotations drawn on top of the originals. They are clearly
  marked as derived; you can reproduce the underlying frames yourself with the commands in
  `REPRODUCE.md`.
- **In-game:** the ban is visible to anyone who can load the account (it is login-suspended);
  the June-6 match (replay `10698399320`) is watchable in-client.

If anything here were altered, the seller's own YouTube video and own screenshots would
contradict it. They don't.
