# @kutty_kawaii reel lessons (read before every reel, add to it after every reel)

## PUBLISH WITH COMPOSIO, NOT VIDIQ (Ali, 28 December 2026; replaces the vidIQ steps b and c under "STEP 3 - Host and publish" of the scheduled reel task)
The MP4 is already public on our own site, so no vidIQ upload is needed. Instagram has no "schedule" here: prepare it early, then publish at 4:00 PM IST yourself (wait in the foreground, never end the turn before).
1. ALWAYS name account `instagram_undate-seance`. First INSTAGRAM_GET_USER_INFO with ig_user_id "me": username must be `kutty_kawaii`. The default Instagram account is now gizmo__cart: a call without an account would post on the wrong page.
2. List the newest reels (INSTAGRAM_GET_IG_USER_MEDIA, limit 5). If today's reel is already there, stop: never post twice.
3. About 15:45 IST, once https://insta-mall.pages.dev/reels/<YYYY-MM-DD>.mp4 loads: INSTAGRAM_POST_IG_USER_MEDIA with ig_user_id "29514208708189336", media_type REELS, video_url = that address, caption (Malayalam, NO URLs, see CAPTION RULE), share_to_feed true, is_ai_generated true (always). Check INSTAGRAM_GET_POST_STATUS about once a minute until FINISHED. On ERROR make a new container once.
4. At 16:00 IST: INSTAGRAM_POST_IG_USER_MEDIA_PUBLISH with ig_user_id, creation_id, max_wait_seconds 120.
5. After an error or unclear answer list the reels again first. Only if today's reel is NOT there: try once more, then use the old vidIQ step of the task ONCE as the backup. If Instagram reports a block, spam or action limit: stop, use no backup, tell Ali.
6. Read back with INSTAGRAM_GET_IG_MEDIA (permalink, caption, is_ai_generated). Tell Ali: posted with Composio or with the vidIQ backup, the link, AI label on or not.

## CAPTION RULE (Ali, 28 December 2026; wins over "5-8 hashtags" in the task)
- First line = the comment-reply hook, as strong as always. The reel itself, its script and its hook do NOT change because of this.
- Within the next 3 lines, one natural Malayalam sentence with ONE search phrase that is true for the reel: malayalam comedy reels, malayalam game, 3D game malayalam, or today's topic (barber shop, school, food ...). Not a list of keywords.
- AT MOST 5 hashtags, never more (Instagram announced a limit of 5 in December 2025): #instamall, #malayalamreels or #mallureels, #3dgame, and 1-2 about today's topic. Change the topic tags every day.
- @mentions, the follow + comment rule and the AI label stay. No vidIQ and no extra Composio calls for this.
- Write the phrase used in the day's check below. Never claim that it caused views: the hook does most of the work.

## Numbers so far (lifetime, checked 2026-12-15)
| Posted | Topic / hook | Views | Avg watch | Likes | Comments | Shares | Saves |
|---|---|---|---|---|---|---|---|
| 17 Nov | Mall construction starts + "is your name on the Founders Wall? pause and look" | 3,858 | **26.1 s** | 83 | 109 | 21 | 10 |
| 23 Nov | 20 new stores + birthday wall + "name our city" vote | 2,377 | 17.7 s | 38 | 122 | 20 | 5 |
| 24 Nov | "On 30 Nov our city gets its name!" (vote) | 3,735 | 12.5 s | 71 | **172** | **25** | 8 |
| 25 Nov | "One comment = a place named after you" | 1,379 | 16.8 s | 24 | 36 | 6 | 3 |
| 1 Dec | City name revealed: ARVENCIA | **4,338** | 18.9 s | 71 | 105 | 5 | 10 |
| 3 Dec | Resort + 11 stores + riddle/villa puzzle | 1,883 | **9.0 s (worst)** | 20 | 39 | 8 | 0 |
| 15 Dec | "One comment = a store in your name" + 424 stores + rule (stills with zoom) | 918 (lowest) | | 9 | 25 | 0 | |
| 16 Dec | Comment-reply hook (@shiva___yamini___ "pookie store") + real drone + all 25 new stores + Little Star School, jokes (gym "six pack", dance, "aura tuition") | 1,905 (17 Dec) | | 27 | 88 | | |
| 17 Dec | No new stores live (store job left 37 requests pending). "449 stores - is yours here? pause and look" + funny city stats (3 chaya kadas, ice creams, 2 mandi, 2 gyms, 4 dance classes) + "only ~31 free shops left" urgency, 37.6 s | 1,423 (18 Dec, ~1 day) | | 23 | 50 | | |
| 18 Dec | Still no new stores live (49 requests pending in pending/2026-12-17 + 2026-12-18). ARVENCIA city tour of followers' places (X Blind Airport, Nouh Police Station, Dr. Ameena Hospital, Nazmin 5 Star Hotel) with jokes + 449 stores + "your requests are on the list" + "what should ARVENCIA build next?" question, ~39 s | (check tomorrow) | | | | | |

## What works
- A **story moment** beats a list: construction start, a vote with a date, a big reveal. These get the most views and the longest watch time.
- **"Find your name"** (pause and look for your name) gives the longest watch time (26 s).
- A **vote with a deadline** gets the most comments and shares. People comment to win and share to get likes on their comment.

## What doesn't
- **Too many things in one reel** (stores + resort + riddle + villa) gave the shortest watch time (9 s) and no saves.
- **Lists of names** with no story or joke make people leave.
- **12-day gap** between 3 Dec and 15 Dec: keep posting daily.

## Drawbacks of the 15 Dec reel (fix next time)
- Made from still frames with slow zooms, not moving gameplay. Next time capture short real motion (walk or drive past signs, 8-12 fps, then smooth to 30).
- Narration was a plain list with no jokes. Next time add 2-3 funny lines about the real facts.
- The hook ("one comment = one store") is decent but it's not a story. Next time open with a surprise, a question or a challenge ("Did your store open today? Pause and look 👀").
- The game's HUD buttons cluttered some shots. Hide the HUD in drone/sign shots.
- No vote or reason to comment beyond the rule. Next time add one simple question that gets comments (e.g. "what should ARVENCIA build next?").

## 16 Dec check (views from Instagram insights)
- City-name reveal (4,339) and the dated vote (3,735) still lead. The plain list reel of 15 Dec got the fewest views (918) and 0 shares.
- Used today: comment-reply hook, real moving drone, jokes on the funniest stores, no HUD. Long reel (88 s) because all 25 stores are shown; watch whether retention drops in the silent last third of the store list.

## Ideas to try
- "Pause and find your store" grid of 9-12 new signs (Founders Wall style), since that format kept people watching longest.
- A mini vote with a date ("most-liked idea gets built on <date>").
- Kunju doing something funny in the city (missing the bus, running from a rain shower) while she shows the new stores.

## 17 Dec check
- 16 Dec comment-reply reel: 1,905 views, 88 comments in a day - about 2x the 15 Dec list reel (973). Comment-reply hook + jokes works; keep it whenever stores are added.
- No stores went live today, so used the 'find your store' (pause and look) hook + scarcity (few free shops left) instead. Short (37.6 s) to protect watch time.

## 18 Dec check
- Last 5 reels (views): 16 Dec comment-reply + drone 2,049 / 95 comments (best of the daily reels); 17 Dec find-your-store + city stats 1,423 / 50 comments; 15 Dec plain list 991 / 25 (worst). Older leaders: city-name reveal 4,363, dated vote 3,753.
- The comment-reply hook needs a store that went live; on days with no new stores the reel loses its best hook. Today used a story-style city tour of places named after followers (closest to the "story moment" that works) plus a "what next?" question to pull comments.
- Store requests were promised "next update" in comment replies on 17 Dec but did not go live on 17 or 18 Dec: getting them live is the best fix for reel reach too.

## 19 Dec check
- 18 Dec city tour (followers' places, no new stores): 1,357 views, 15 comments, 11.8 s avg watch - fewest comments of the daily reels. 17 Dec find-your-store: 1,459 / 51. 16 Dec comment-reply + drone: 2,073 / 101 (still best daily reel). City-name reveal 4,365 and dated vote 3,753 still lead overall.
- Lesson: on no-new-store days a "tour" with no reason to reply gets few comments; the best daily reel had a real person's comment + their store going live.
- Still no new stores live (pending/2026-12-17, -18, -19 = ~27 stores waiting; store job has no KAWAI-MALL access). Today: a funny "full day in the mall" story through real stores (Brown Coffee -> Dragon Mandi's -> Burger Mallu -> Mahin Ambulance Service -> Ameya's Gym -> Flicker Nest Cinema) + an easy comment question ("which shop would you visit?"), 38.8 s, drone opening, no promises about pending stores.

## 20 Dec check
- Last 5 reels (views / comments): 16 Dec comment-reply + drone 2,099 / 103 (best daily reel); 19 Dec full-day-in-the-mall story 1,591 / 29; 17 Dec find-your-store 1,483 / 51; 18 Dec city tour 1,409 / 17; 15 Dec plain list 1,001 / 25 (worst).
- Funny story beats a tour or list on no-new-store days (19 Dec > 18 Dec), but comments come from a clear, easy reason to reply.
- Still no new stores live (KAWAI-MALL insta-mall-data unchanged since 16 Dec; pending/2026-12-17..20 waiting). No comment-reply hook possible.
- Today: "ARVENCIA funny awards" from real stores (Best copy: 3 Leeny Shoes + 1 Lenny Shoes; Attitude: Ego Shop; Hunger: Mandi Venoo; Mystery: Devil Fruit Shop; Speed: Godzilla Go) + easy comment question "which award does your shop want?", drone opening, 15 fast store flashes under the rule, 49.6 s. No promises about pending stores.

## 21 Dec check
- Last 5 reels (views / comments): 16 Dec comment-reply + drone 2,114 / 103 (best daily reel); 19 Dec full-day story 1,619 / 30; 20 Dec funny awards 1,507 / 24; 17 Dec find-your-store 1,489 / 52; 18 Dec city tour 1,419 / 17. Older leaders: city-name reveal 4,379 / 186, dated vote 3,758 / 176.
- Funny stories from real stores hold ~1.5k views, but comments keep falling when the question is about the page itself. Best comments came from a real person + a reason to reply (vote, their store).
- Still no new stores live (6th day; pending/2026-12-17..21 waiting). No comment-reply hook possible.
- Today: seasonal + tag-a-friend angle: "What gift for your Christmas Friend?" gift guide through real stores (BTSS Korean Shop for the BTS fan, Merziha Frame Shop for the selfie addict, Mandi Venoo for the hungry one, Ego Shop for the attitude one, Anagha's Dark Chocolate for "diet from tomorrow") + 13 fast gift-shop flashes + "tag your Christmas friend and comment which shop". Tagging should bring new viewers; check shares/comments tomorrow. 43.2 s, drone opening, real camera pushes and a tracking shot.

## 22 Dec check
- Last 5 reels (views / comments): 16 Dec comment-reply + drone 2,120 / 103 (best daily reel); 19 Dec full-day story 1,639 / 30; 20 Dec funny awards 1,547 / 26; 17 Dec find-your-store 1,494 / 52; 18 Dec city tour 1,430 / 17; 21 Dec Christmas-friend tag reel 1,371 / 21 after 1 day (weakest start). Older leaders: city-name reveal 4,383 / 186, dated vote 3,758 / 176.
- Tag-a-friend did not lift reach. The find-your-store reel (17 Dec) still has the 2nd-most comments of the daily reels: "pause and look" + a simple reply reason works on no-new-store days.
- Still no new stores live (7th day; pending/2026-12-17..22 waiting). No comment-reply hook possible.
- Today: "449 shops - is yours here? pause and look" + Christmas-in-3-days angle with jokes on real stores (Cake Kada -> Mineral Water shop -> Taxi Albina "check the meter" -> Zayan Iphone for Christmas photos) + 25 fast store flashes (0.55 s each) + easy reply reason "found your shop? comment its name + 🎄". 43 s, drone opening (one pass, coins hidden, always day).

## 23 Dec check
- Last reels (views / comments / avg watch): 16 Dec comment-reply + drone 2,127 / 141 / 14.8 s (still best daily reel); 19 Dec full-day story 1,645 / 37 / 10.6 s; 20 Dec funny awards 1,565 / 31 / 11.3 s; 17 Dec find-your-store 1,496 / 67 / 10.6 s; 21 Dec Christmas friend 1,475 / 23 / 10.2 s; 22 Dec find-your-store + Christmas 494 / 9 / 7.0 s after 1 day (weakest); 22 Dec evening teddy-fit game teaser 580 / 5 / 4.5 s.
- Repeating the find-your-store hook with the same 449 stores did not work. A real person's comment + their store going live is the best hook: use it whenever stores are added.
- Today: comment-reply hook (@_sinshad_shizz_ "Sinshad's barber shop please", joke: got a PC game shop yesterday, now needs a haircut), drone from his store, jokes on Football Shop, 5 Star vs 7 Star Hotel, Thattukada, Motivation Kada, Comedy Centre. 77 new stores since the 22 Dec evening update (75 + 2 today), all shown; silent ones as 3 signs per 0.75 s on the beat + "pause and find your store". 49.6 s, one voice take (337 credits), one cut in a real silence.

## 24 Dec check
- Last reels (views / comments / avg watch): 16 Dec comment-reply + drone 2,140 / 141 / 14.8 s (still best daily reel); 19 Dec full-day story 1,659 / 37 / 10.6 s; 20 Dec funny awards 1,577 / 31 / 11.3 s; 17 Dec find-your-store 1,510 / 67 / 10.6 s; 21 Dec Christmas friend 1,503 / 23 / 10.1 s; 23 Dec comment-reply (77 stores) 1,397 / 46 / 12.2 s in under a day (7 shares, best of the daily reels); 22 Dec find-your-store + Christmas 539 / 9 / 7.1 s (weakest).
- Comment-reply hook with a real store going live wins again on watch time and shares. The weak ones repeated an old hook or had no real person in them.
- Today: comment-reply hook (@abhe_x_s "Chechi oru kfc shop🥲😭" -> "wipe your tears, it's ready!") told as one funny chain: chicken -> ice cream shop straight opposite -> gym -> another gym opposite -> water park -> PS5 shop ("won't hear mom calling") -> winter shop for Christmas -> party shop -> Justina's Hospital for the dancer's back. All 11 new stores + hospital + renamed cricket shop shown, 4 silent ones at 0.6 s, easy question "which shop would you visit first?". 47.6 s, one voice take (384 credits), uncut; first 20 s is one continuous drone pass.

## 25 Dec check
- Last reels (views / comments / avg watch): 24 Dec comment-reply + one funny chain (chicken shop -> ice cream -> gym) 6,908 / 303 / 17.2 s, 48 shares in under a day = BEST REEL EVER on the page (beats the city-name reveal); 23 Dec comment-reply (77 stores) 1,646 / 48 / 12.3 s; 22 Dec find-your-store + Christmas 609 / 9 / 7.1 s (weakest); 21 Dec Christmas friend 1,555 / 25 / 10.1 s; 20 Dec awards 1,616 / 31 / 11.2 s; 16 Dec comment-reply 2,191 / 142 / 14.7 s.
- Lesson: a real funny comment + ONE connected joke chain (each shop leads to the next) + an easy "which shop first?" question wins. Repeat this recipe.
- Today: comment-reply hook (@___bil__al____ "Chechi oru bar😂 xmas okke alle aara adikathe" -> "ready, but mocktails only!") -> Asif Toilet -> 115 new stores -> 8 mandhi shops -> Hidhaya's Swimming Pool -> Shayaan's Padakkam Shop ("don't burst it inside the mall") -> Remin's Football Stadium -> all other new stores as 4 signs per 0.7 s on the beat -> question "mandhi shop or toilet first?" -> rule. 56.5 s, one voice take (378 credits), one cut in a real silence. New pastel game look; first 13 s is one continuous drone pass.
- Tech: game has no window.__CAM any more; a local copy of KAWAI-MALL index.html was patched (camera hook, sharper boards) and served at /insta-mall/. Descend straight down in front of the shop, or the camera goes through the back wall of the next lane. Keep the MP4 under 25 MB (Cloudflare Pages limit).

## 26 Dec check
- Last reels (views / comments / avg watch): 24 Dec comment-reply + one funny chain 7,746 / 410 / 17.4 s, 48 shares (still BEST EVER); 25 Dec comment-reply (Xmas bar, 115 stores) 3,446 / 136 / 16.0 s, 62 shares (most shares ever) in under a day; 23 Dec comment-reply (77 stores) 1,761 / 49 / 12.5 s; 22 Dec find-your-store + Christmas 661 / 11 (weakest).
- Lesson: one connected joke chain under ~50 s holds best; the 25 Dec reel jumped between more topics and was 56 s.
- Today: comment-reply hook (@haizam_abdulla8 "2 divsam kayinal school pokanm athukond oru stationary shop") -> got a Hot Wheelz shop yesterday, books today -> no money? Alan's ATM -> forgets the book, sign laban (4 shops) -> Sharo's Gym -> Ziddu's Massage -> 4 car showrooms -> no licence, take Hisan's cycle -> 66 new stores, all shown as 4 signs per 0.6 s -> "laban shop or gym first?" -> rule. 52 s, one voice take (398 credits), uncut, no gaps. First 15.7 s is one continuous drone pass (Haizam -> ATM -> laban) with one still-shop insert.
- Tech: whole-mall drone works by rising straight up in front of a shop, turning while high, and dropping straight down; hide the hanging lane banners (x = +-150) or they block shops near x 148.

## 27 Dec check
- Last reels (views / comments / avg watch): 24 Dec comment-reply + one funny chain 7,915 / 429 / 17.4 s, 48 shares (still BEST EVER); 25 Dec (Xmas bar, 115 stores) 3,765 / 195 / 16.2 s, 63 shares; 26 Dec (stationery shop, 66 stores) 2,819 / 102 / 16.0 s, 39 shares in under a day; 23 Dec 1,825 / 51 / 12.4 s; 22 Dec find-your-store 692 / 11 / 7.2 s (weakest).
- Lesson: fewer shops in the joke chain and each one leading to the next holds best; end with one easy A-or-B question.
- Today: comment-reply hook (@_eshxn_._ "mobile vangitt karyamilla networkum venam...") -> SIM shop + tower ready -> range is here, so Amithab's gaming cafe -> hair grew while playing, Faizan's PS5 Saloon ("if the barber plays too, your ear is gone") -> Ihsan's BMW -> can't drive? Neelambari's Driving School -> Sreethika's Water Theme Park ("her comment tears are enough to fill it") -> 28 other new stores as 4 signs per 0.74 s -> "saloon or water park first?" -> rule. 49.2 s, one voice take (399 credits), uncut. First 23 s is one continuous drone pass over 5 shops.
- Tech: camera keyframes as position + yaw/pitch with monotone (PCHIP) easing fly smoothly between lanes at height 12-15 and never overshoot; lane shops: f=-1 stores face -z, stand at z = laneZ - 4.4 (f=1: +4.4), y 5.7, fov 74. About 0.5 s per 1080x1920 frame.

## 28 Dec check
- Last reels (views / comments / avg watch): 24 Dec comment-reply + one funny chain 8,100 / 432 / 17.4 s, 48 shares (still BEST EVER); 25 Dec 3,852 / 197 / 16.2 s, 63 shares; 26 Dec 3,036 / 119 / 16.2 s, 40 shares; 27 Dec (SIM shop, 33 stores) 1,780 / 49 / 11.3 s, 9 shares in under a day (weaker start); 23 Dec 1,850 / 52 / 12.4 s.
- Lesson: keep ONE theme for the whole joke chain; 27 Dec jumped SIM -> gaming -> saloon -> BMW -> water park and held people less.
- No new stores had been pushed by 15:40 IST, so no comment-reply hook (rule). Today: seasonal question hook "New Year diet? Not in this mall!" -> Tosy's Gym -> Shan's Halal Mandi -> Kathu's Juice Shop -> Devu owns a gym AND a pizza shop -> Motivation Kada "from tomorrow, promise" -> 751 stores -> "gym or mandi first?" -> rule. 46.6 s, one voice take (383 credits), uncut. No promises about pending stores.
- Search phrase in the caption: "malayalam comedy reels". Topic tags: #newyear #diet.
- Tech: patched copy of KAWAI-MALL index.html rendered frame by frame (fake performance.now, own loop calls, all boards at 640 px preloaded) = 0.25 s per 1080x1920 frame; run ~60 unseen frames before each cut so shelves and sky are loaded.
- IMPORTANT for the 29 Dec reel: the 28 Dec store update (18 new stores, 751 -> 769, + 1 special place) was pushed at 15:50 IST, after the 28 Dec reel was already made and loaded. They are NOT in any reel yet. On 29 Dec show them too: compare stores.json and fan_places.json with commit 6b84151, not only with "before today". Their request comments can be used for the comment-reply hook.
- Posted with Composio at 16:00 IST, AI label on: https://www.instagram.com/reel/DhfQiIJhtQk/

## 29 Dec check
- Last reels (views / comments / avg watch): 24 Dec 8,209 / 461 / 17.5 s (still BEST EVER); 25 Dec 3,885 / 204 / 16.2 s; 26 Dec 3,092 / 146 / 16.3 s; 27 Dec 1,858 / 66 / 11.4 s; 28 Dec (no new stores, New Year diet) 1,798 / 58 / 11.2 s after 1 day.
- Lesson used: a real funny comment + one connected joke chain + an easy A-or-B question.
- Today: comment-reply hook (@sarathy_yy, broken slipper) -> new dress -> makeup -> used car -> mandhi + laban -> theatre -> pharmacy -> Liza's Amusement Park. 32 new stores (18 from 28 Dec + 14 from 29 Dec), 24 silent ones as 4 boards per 0.6 s. 50.5 s, one voice take (379 credits), uncut.
- Search phrase in the caption: "malayalam comedy reels". Topic tags: #newyear #shopping.
- Tech: the game's STORES order differs from stores.json (grouped by category, several lanes), so look stores up by u + n. Hide the lane banners (x = +-150, per laneX) or they block the camera.
- Posted with Composio at 16:00 IST, AI label on: https://www.instagram.com/reel/Dhh1uyoxztF/

## 30 Dec check
- Last reels (views / comments / avg watch): 24 Dec 8,360 / 463 / 17.6 s (still BEST EVER); 25 Dec 3,900 / 204 / 16.2 s; 26 Dec 3,122 / 149 / 16.3 s; 27 Dec 1,889 / 66 / 11.4 s; 28 Dec 1,882 / 60 / 11.4 s; 29 Dec 1,713 / 59 / 14.0 s, 8 shares after 1 day.
- Lesson used: real funny comment + one connected joke chain on one theme + an easy A-or-B question, under 50 s.
- Today: comment-reply hook (@ariyatha_kadhaka "no business in my shop, so a new branch here") -> audience for the new cartoon (Fathi's School) -> ice cream -> arawana (mandhi yesterday) -> beauty parlour -> massage -> sofa -> Misiriya Store. 8 updates, all narrated, 47.3 s, one voice take (389 credits), uncut.
- Search phrase in the caption: "malayalam comedy reels". Topic tags: #animation #school.
- Tech: open the local game with ?city, or the Sale Rush front door keeps rendering and loading takes over 10 minutes (with ?city: 4 s). One daemon page + fake performance.now renders 0.27 s per 1080x1920 frame.
- Posted with Composio at 16:00 IST, AI label on, designed cover: https://www.instagram.com/reel/DhkafSdows4/

## 31 Dec check
- Last reels (views / avg watch / shares): 30 Dec 1,413 / 10.4 s / 7; 29 Dec 1,795 / 14.1 s / 8; 28 Dec 1,906 / 11.4 s / 4; 27 Dec 1,907 / 11.4 s / 9; 26 Dec 3,151 / 16.3 s / 40.
- Lesson used: real funny comment + one connected joke chain on one theme + an easy A-or-B question, under 50 s.
- Today: comment-reply hook (@2026shahu "please" x7 for a squishy shop) -> New Year's Eve chain through all 8 new stores -> "thattu kada or gaming club tonight?" -> rule. 46.6 s, one voice take (343 credits), uncut.
- Search phrase in the caption: "malayalam comedy reels". Topic tags: #newyear #squishy.
- Tech: patched copy of KAWAI-MALL index.html (camera hook in loop(), sky copied to camera, shoppers and blob shadow hidden, coins and lane banners hidden, hi(k) preloads 640 px boards) served at /insta-mall/?city; fake performance.now; ~1,400 frames in 7 min. Malayalam font: npm @fontsource/baloo-chettan-2, embedded.
- Posted with Composio at 16:00 IST, AI label on, designed cover: https://www.instagram.com/reel/Dhm_V7Lia4-/

## 1 Jan check
- Last reels (views / avg watch / shares): 31 Dec 1,614 / 14.0 s / 27; 30 Dec 1,492 / 11.0 s / 7; 29 Dec 1,868 / 13.9 s / 8; 28 Dec 1,935 / 11.4 s / 4; 26 Dec 3,174 / 16.3 s / 40.
- Lesson used: real funny comment + one connected chain on one theme + an easy A-or-B question, under 50 s.
- Today: comment-reply hook (@jyothilekshmi114, cake shop, a full stop after every word) -> New Year day chain: cake -> mandhi, pizza -> makeup, shoes, tattoo, aura -> K-Pop concert -> 5 star hotel. 14 new stores + concert + capsicum rename. 43.4 s, one voice take (641 credits), one cut in a real silence for the silent stores.
- Search phrase in the caption: "malayalam comedy reels". Topic tags: #newyear #cake.
- Tech: the game already has its own window.__g, so name a camera/debug hook something else (__r). Serve a patched KAWAI-MALL index.html at /insta-mall/?city with npm three@0.160.0 and @fontsource fonts, fake performance.now + own rAF pump; ~0.4 s per 1080x1920 frame. The followers' street signs are about 17 wide: camera at z+30, fov 72.
- Posted with Composio at 16:00 IST, AI label on, designed cover: https://www.instagram.com/reel/DhpjqH9JjXf/

## 2 Jan check
- Last reels (views / avg watch / shares): 1 Jan 469 / 15.6 s / 2 (under a day, weak start); 31 Dec 1,676 / 14.2 s / 29; 30 Dec 1,511 / 10.9 s / 7; 29 Dec 1,883 / 13.9 s / 8; 28 Dec 1,936 / 11.4 s / 4.
- Lesson used: real funny comment + few shops in one connected chain + an easy A-or-B question.
- Today: comment-reply hook (@zenu_mol_, "valiyoru car showroom" + pls x7) -> chocolate shop -> diet shop right opposite -> cosmetics -> Sali's second shop. 5 stores, 42.5 s, one voice take (676 credits), uncut, no cut in audio.
- Search phrase: "malayalam comedy reels". Topic tags: #chocolate #carshowroom.
- Tech: kawai-mall index.html patched (window.__CAM after updateCamera, banners off, shoppers hidden, own 720 px boards for today's stores via nlStoreBoard/nlBoardMesh), fake performance.now + rAF queue, served at /insta-mall/?city. In a lane: camera at zc + f*4.8, y 5.7, fov 75 fits a whole board. ~0.36 s per frame.
- Posted with Composio at 16:00 IST, AI label on, designed cover: https://www.instagram.com/reel/DhsIzKHt9lL/
