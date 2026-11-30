# Film script: documentary + sizzle reel

*Draft Nov 30. Narration is written in Ian's voice. It is read by an **AI voice (ElevenLabs)** from Ian's script, which
must be disclosed in the credits and the AI log. Every number below comes from the project repos. Visual numbers
(#06 etc.) refer to `docs/class/screenshot-list.md`. "Chart" = a simple graphic made from the real data, labeled as such.*

**ElevenLabs:** paste one scene at a time, same voice and settings for all, and download each as `scene-01.mp3` …
`scene-12.mp3` (sizzle: `sizzle.mp3`). Target pace ~150 words a minute.

---

## Documentary (~7 minutes)

### 1 · The opportunity and starting point

**Scene 01 · Cold open** (~0:25) · Visual: #02 Bitcoin 15-minute market moving, then title card *"Is there free money in prediction markets?"*
> In October I watched a Bitcoin market on Kalshi jump up and down every few seconds. I bought five dollars of it on my phone, and twenty seconds later it was worth five fifty-seven. That felt like free money. This is the story of me trying to prove that, and finding out it wasn't.

**Scene 02 · The idea** (~0:40) · Visual: #01 same game on Kalshi and Polymarket side by side · Chart: "YES 48¢ + NO 49¢ = 97¢ → $1 payout"
> Kalshi and Polymarket are both regulated prediction markets, and they often list the same games. If one site prices a team higher than the other, you can buy yes on one and no on the other. If both sides cost less than a dollar after fees, you get paid no matter who wins. People online say these gaps are everywhere. In late September I asked Claude what it would take to build a system to find them, and in October I started building it.

**Scene 03 · Rules first** (~0:35) · Visual: #04 concept brief, then #06 Decision A rules commit (Oct 13)
> I'm a supply chain student, not a trader, so I set one rule for myself. Before looking at any real data, write down what success looks like and what failure looks like, and don't move the line after. For my first project, Osprey, that meant at least five real gaps a week, before the game starts, worth twenty dollars or more. Fewer than one a week meant stop.

### 2 · Building and early evidence

**Scene 04 · Building Osprey** (~0:40) · Visual: #11 Claude Code session, #05 commit history, #10 server page (IP hidden)
> Claude Code wrote most of the code while I reviewed it and made the calls. In about a week Osprey could pull prices from both sites, match the same games, and price both sides after fees. On October 13 it moved to a cloud server and ran around the clock, checking hundreds of markets every few minutes.

**Scene 05 · First mistake** (~0:30) · Visual: #07 "41 fake gaps" commit
> The first results looked great. Forty-one opportunities. Then we found out the two prices were being pulled minutes apart, so the gaps weren't real. We fixed the scanner and threw all forty-one out. That was the first time the project told me something I didn't want to hear.

**Scene 06 · Three more ideas** (~0:45) · Visual: #12 S1 results, #08 Coin Toss journal, Bloodhound spec
> While Osprey collected data, I started three more projects. Coin Toss recorded the price around kickoff in NFL, NBA and NHL games to see if the noise could be traded. Slot Machine tested my phone trade idea on Kalshi's fifteen-minute Bitcoin markets. And Bloodhound tried to predict mention markets, like whether a politician will say a certain word, using old transcripts.

**Scene 07 · Slot Machine's backtest** (~0:35) · Visual: #12 S1 results · Chart: "12,690 windows · 61 strategies · 0 passed"
> Slot Machine got its answer first. I backtested sixty-one versions of four strategies on 12,690 past Bitcoin windows, including my own sell-at-plus-ten-cents rule. Every one of them lost money after fees. The twenty-second win on my phone was just luck.

### 3 · Tests, decisions and iteration

**Scene 08 · Osprey's verdict** (~0:40) · Visual: #13 Oct 28 journal entry · Chart: "1,040 gaps · 1,032 during games · 8 before · biggest $2.33 vs $20 bar"
> On October 28, after fifteen days and over 800,000 price checks, Osprey's test came back. 1,040 gaps showed up, but almost all of them were during games, when prices move too fast to catch. Only eight were before a game, and the biggest was worth two dollars and thirty-three cents. The bar was twenty. That's a stop.

**Scene 09 · Moving off my laptop** (~0:35) · Visual: #14 Nov 8 journal entry, #15 server decision
> The recorders were running on my laptop, and every time it went to sleep I lost data. 168 of Coin Toss's 365 games weren't clean. On November 8 I upgraded the cloud server to twelve dollars a month and moved everything onto it. It was a small decision, but it's the one that made the rest of the results trustworthy.

**Scene 10 · The risk that came true** (~0:35) · Visual: #16 Kentucky vs Western Kentucky decision
> The biggest risk I wrote down on day one was two markets that look the same but aren't. When I re-ran Osprey's report on all the data, the only two winning trades came from exactly that. The system had matched Kentucky with Western Kentucky. Those weren't real profits. They were a mistake that would have cost money.

### 4 · Actual outcome

**Scene 11 · Four verdicts** (~0:50) · Visual: #17 Coin Toss S2, #19 Slot Machine maker test, #18 Bloodhound score, #20 portfolio · Chart: four-row scoreboard
> The other three finished the same way. Coin Toss's typical game had zero price reversals I could trade. Slot Machine's second test, posting my own orders instead of taking prices, earned the spread but lost more to traders who knew more than me. Bloodhound came the closest. Its predictions were slightly better than the market's across 2,043 markets, but not by enough to be sure it wasn't luck. Four projects, four honest no's. No bot ever risked real money.

### 5 · Reflection and future

**Scene 12 · What I learned** (~0:55) · Visual: #22 AI log, #23 the override, then end card
> AI made this possible. I couldn't have written this much code in two months by myself. But the most important calls were mine. I kept my own strategies in the test even when Claude's math said they'd lose. I started the Bitcoin recorder early when it suggested waiting. And the wrong-game mistake came from letting an automated check approve pairs without me reading them. The biggest lesson is that a clear no is still a result. If I did this again, I'd spend less time building and more time on the one idea that came closest, Bloodhound.

**Credits** (on screen, no narration): *Built and directed by Ian Downham · Code written with Claude Code (Anthropic), reviewed by Ian · Narration: AI voice generated with ElevenLabs from Ian's script · Charts made from project data · Market pages: Kalshi, Polymarket (public pages) · All code and journals: github.com/idownham*

---

## Sizzle reel (~75 seconds, `sizzle.mp3`)

| Time | Visual | On-screen text | Narration |
|---|---|---|---|
| 0:00–0:07 | #02 Bitcoin market jumping, fast cuts | **"$5 → $5.57 in 20 seconds"** | "Twenty seconds. Fifty-seven cents. That looked like free money." |
| 0:07–0:18 | #01 Kalshi vs Polymarket | "Same game. Two prices." | "So I built four systems to find out if prediction markets really leave money on the table." |
| 0:18–0:32 | #11 Claude Code, #10 server, #05 commits | "4 projects · 2 months · 1 cloud server" | "Arbitrage. Kickoff scalping. Bitcoin bots. Even predicting what politicians will say." |
| 0:32–0:50 | #13, #12 charts | "813,062 price checks" · "12,690 Bitcoin windows" | "Rules first, data second. No moving the line." |
| 0:50–1:05 | #16 Kentucky vs Western Kentucky | "The only 'win' was a mistake" | "The only winning trades came from matching the wrong game." |
| 1:05–1:15 | #20 four-verdict scoreboard → title card | **"Free Money?"** · Ian Downham · Founder Documentary 2026 | "Four tests. Four honest answers." |

*End card adds: "Narration: AI voice (ElevenLabs). Charts from project data."*
