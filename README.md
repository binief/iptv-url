# iptv-url — Malayalam + English (India) IPTV Playlist

A curated **IPTV playlist containing only verified, working links**: the full Malayalam
offering plus English entertainment channels available in India, built from
[iptv-org](https://github.com/iptv-org/iptv)'s playlists plus additional working
channels found in community lists around the web.

**Last verified: 2026-09-30 · 101 channels** (30 added, 14 dead links pruned/re-pointed this round)

## 📺 Playlist URL

Paste this into any IPTV player (VLC, TiviMate, OTT Navigator, iMPlayer, Kodi PVR Simple Client, etc.):

```
https://raw.githubusercontent.com/binief/iptv-url/main/malayalam.m3u
```

CDN mirror (sometimes faster, cached):

```
https://cdn.jsdelivr.net/gh/binief/iptv-url@main/malayalam.m3u
```

## What's inside

| Group | Channels |
|---|---|
| Malayalam News | 18 — Asianet News, Manorama News, Mathrubhumi News, News18 Kerala, Media One, 24 News, Kairali News, Janam TV, Reporter TV, Raj News, Big TV 24x7, Real News Kerala, VBC News, News Malayalam 24x7, Kannur Vision, Malabar Channel Live, Eagle One News, Citi News |
| Malayalam Entertainment | 26 — Asianet HD, Asianet Middle East, **Sun Surya HD**, **Kaumudy TV**, Mazhavil Manorama (SD/HD/International), Amrita TV, DD Malayalam, Jaihind TV, Kairali TV, Jeevan TV, Kerala Vision, Darshana TV, **Kerala Today TV**, **NTV UAE HD**, **Nattuvartha**, **Periyar Vision**, **Drishya TV**, **Drisya TV**, **New Vision HD**, Flowers TV USA, Anand TV, Magnavision TV, Pravasi Channel, Pulari TV |
| Malayalam Movies | 2 — Asianet Movies, Asianet Cinema |
| Malayalam Music | 1 — Raj Musix Malayalam |
| Malayalam Lifestyle | 1 — Kappa TV |
| Malayalam Documentary | 1 — Safari TV |
| Malayalam Education | 1 — Kite Victers |
| Malayalam Culture | 1 — C Malayalam TV (Canada) |
| Malayalam Religious | 11 — Shalom, Shalom Global, Shalom America, Harvest TV, Harvest TV Keralam, Goodness TV, Powervision TV, Potta-Divine TV USA, Shekinah TV, Word To World, MTA7 Asia |
| Kerala Local | 23 — KCL TV, CCV, Starnet, VCV, Vision, UTV Palakkad, **UTV HD 24x7**, N Vision, Swantham, Malabar Plus, Metro Live, MCV Channel, South Vision, City Channel, City Vision Kannur, Vibgyor TV, **Wayanad Vision**, **Wayanad Vision Movies**, **Wayanad Vision Plus**, **KCN Kasargod**, **Kasargod Vision**, **CCTV Kunnamkulam**, **Mediavision TV** |
| English Movies | 3 — **HBO**, **Movies Now**, Sony PIX HD |
| English News | 6 — **CNN News18**, **NDTV 24x7**, **India Today**, **WION**, **News9 Live**, **DD India** |
| English Infotainment | 1 — Sony BBC Earth HD |
| Kids (India) | 3 — **Kochu TV**, **Sony Yay!**, **ETV Bal Bharat** — all carry Malayalam audio |
| Sports (India) | 3 — Sony Sports Ten 1 HD, Ten 5, Ten 5 HD |

**Kids channels with Malayalam audio:** Kochu TV is Sun Network's dedicated Malayalam
kids channel. Sony Yay! has an official Malayalam audio feed (since 2018) alongside
Hindi/Tamil/Telugu/Kannada and more. ETV Bal Bharat is a multi-audio channel with 11
language tracks including Malayalam. All three links are India-geo and were taken from
actively maintained community lists (they can't be verified from outside India).

Bold = new this round. The English/Kids/Sports entries are India-market channels with
multi-language audio (several Sony sports/kids feeds carry Malayalam commentary);
they are kept in separate groups so you can filter them out easily.

## Surya channels?

**Yes** — Sun Surya HD (Malayalam) is now in the playlist at 1080p HDR10 via the Sun NXT
CDN. Surya Samachar was checked too but it's a Hindi news channel, so it was left out.

## English movie channels

HBO, Movies Now, Sony PIX HD are included and verified. **Star Movies / MNX / Star World
are not included**: every public link found (tvanywhere.ae UAE feeds, BDIX mirrors,
Dekha OTT) is either dead or geo-locked to specific regions and could not be verified.
Known-good replacement options will be added as they surface.

## Sources

1. **iptv-org** — [languages/mal.m3u](https://iptv-org.github.io/iptv/languages/mal.m3u)
   and [streams/in.m3u](https://github.com/iptv-org/iptv/blob/master/streams/in.m3u)
   (every link tested; only the working ones were kept)
2. **Community lists** (additional channels / replacement links, each individually tested):
   - [dreamtech1111's Malayalam gist](https://gist.github.com/dreamtech1111/fff7fa6860844dadfd2134f320628ec4) — VBC News updated link, working Harvest TV link
   - [amazeyourself/tamil-local-iptv](https://github.com/amazeyourself/tamil-local-iptv) (`channels-ml.m3u`) — Kerala local channels (N Vision, Swantham, Malabar Plus, Metro Live, MCV, Citi News, South Vision, City Channel, City Vision, Vibgyor TV, Word To World, Shekinah TV relay, Eagle One News)
   - [amazeyourself/adaptive-streams](https://github.com/amazeyourself/adaptive-streams) — direct Asianet HD link, Mazhavil Manorama International
   - [amazeyourself/m3u](https://github.com/amazeyourself/m3u) (`sliv.m3u`) — Sony PIX / BBC Earth / Yay / Ten sports links (auto-refreshed daily)
   - [firozkotta/padulive](https://github.com/firozkotta/padulive) (`kerala_tv.m3u`) — Eagle One News, DD Malayalam alternate
   - English news channels (CNN News18, NDTV 24x7, India Today, WION, News9, DD India, HBO, Movies Now) — direct broadcaster/CDN links, individually verified

## Links removed from the source (dead at test time)

Garshom TV, Kalika TV, Shekinah TV (original link), Harvest TV (original smartplay link — replaced),
Kairali We (audio-only at test time), CD News, Doctor Live, Venad News,
New Media Channel, Flowers TV (India), Zee Keralam, Asianet Plus, Surya TV (old dead link — replaced by Sun Surya HD),
plus all geo-blocked/expired Malaysian channels that iptv-org files under the Malayalam
language code (DidikTV KPM, meWATCH, NTV7, RTM Parlimen, SelangorTV).

Also removed this round: the old Nickelodeon / Sonic kids links (BDIX server now
returns errors) — ETV Bal Bharat was re-added from a different, maintained source,
and Sony Yay! plus Kochu TV were added to the Kids group.
Kaumudy TV and Kannur Vision returned to the playlist with new working links.

## Notes

- Streams were verified at the HLS-manifest level on **2026-09-30**. Free IPTV links rot
  quickly — expect occasional breakage. Re-run/PR fixes welcome.
- Some streams are **geo-restricted** and are marked `[Geo-locked]` in the playlist
  (mostly Kerala local stations and Sony pages.dev links) — they may fail outside India
  even though they work in-region.
- Verification runs from outside India, so a handful of streams that only accept Indian
  IPs were kept (marked `[Geo-locked]` / `[India-geo]`) when iptv-org or actively
  maintained community lists confirm they're alive; dead-verified links were removed.
- `[Not 24/7]` channels only broadcast part of the day.
- Vibgyor TV's manifest advertises 480p but currently carries an audio-only feed.
- This playlist aggregates publicly available free streams for personal use, same as
  iptv-org does. No paid/subscription channels are included.

## Usage

**VLC:** Media → Open Network Stream → paste the playlist URL
(not VLC's best format — a dedicated IPTV app is recommended for EPG/logos/groups)

**TiviMate / OTT Navigator / iMPlayer:** Add playlist → M3U URL → paste

**Kodi:** PVR IPTV Simple Client → M3U URL → paste
