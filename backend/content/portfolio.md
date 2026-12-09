# Varun Sani Portfolio
Source: https://varunsani.vercel.app

[Skills](#skills) Languages: Python, C++, C
[Skills](#skills) Backend & APIs: FastAPI, REST, JWT Auth, WebSockets
[Skills](#skills) Databases & ORMs: PostgreSQL, Redis, MongoDB, SQLModel, Alembic
[Skills](#skills) ML & Data: scikit-learn, PyTorch, NumPy, Pandas, Matplotlib
[Skills](#skills) Tools & Platforms: Docker, Git, GitHub, Postman, Ubuntu, Jupyter
[Skills](#skills) Certifications: Introduction to Machine Learning (NPTEL), Machine Learning A-Z: AI, Python (Udemy)

## [About] Varun Sani

[About](#about) GAP BEHIND 0.3 · STRAT 6 · MODE: RACING
[About](#about) Hey, I'm a Computer Science engineer who somehow ended up loving both queueing theory and qualifying laps. I've been building things since I first got my hands on a keyboard and these days that means API backends, async architectures and machine learning pipelines that actually survive contact with real, messy data. Off the clock, I'm probably reading a paper, chasing a proof, or watching a race, sometimes all three, badly, at once.
[About](#about) Buckle up · see the work →
[About](#about) Box box box · say hi →

## [About] Radio check. Loud and clear.

[About](#about) A live feed from the cockpit. Straight from the driver to the pit wall.

## [About] Building race pace

[About](#about) Systems design, machine learning and a Computer Science degree that pointed me at both.
[About](#about) I'm a Computer Science engineer interested in building intelligent software systems, from backend infrastructure and distributed applications to machine learning and AI.
[About](#about) I graduated with a B.Tech in Computer Science & Engineering from IIT Palakkad and somewhere in the middle of coursework I realised the parts I actually looked forward to were the ones that felt like puzzles: proving a bound, tracing a race condition, figuring out why a model was confidently wrong. That has become the throughline of everything since. I work across software development and machine learning , building async APIs, real-time pub/sub architectures and ML pipelines designed to hold up once they meet data that hasn't been cleaned up for them.
[About](#about) My interests span machine learning, AI and software engineering , with a particular fascination for systems design and the architectural decisions that make software reliable, scalable and useful in the real world. Alongside coursework, I spent a year chasing an open question in combinatorics, which eventually turned into a research paper and taught me more about patience than anything in a classroom did.
[About](#about) Off the clock, I race through problems the way I'd race through Eau Rouge, flat out, but never blind. If something looks like it should have a clean, elegant answer, I will not let it go until I've found one.
[About](#about) Hyderabad, India · reachable anywhere, working async.
[About](#about) Teamwork: I believe the best results happens when the "pit wall" (whole team) and the "driver" (team individual's) are in perfect sync, communicating openly, trusting each other's instincts and knowing that every great result comes from a united effort.
[About](#about) Strategy: I plan like a race strategist . I map out the long game, anticipate disruptions and know exactly when to commit to the undercut or wait for the overcut.
[About](#about) Determination: I approach every challenge like a wet qualifying session . Adaptable, relentless and always pushing for the gap, even when the conditions are unpredictable.

## [Skills] Everything under the hood

[Skills](#skills) Languages, frameworks, databases and the toolkit that makes the engineering possible.

## [Experience] Time on track so far

[Experience](#experience) A research stint that became a published paper, an internship, and a healthy respect for messy data.

## [Research] Researcher | IIT Palakkad

[Research](#research) Aug 2024 – Present | Co-author · ICTCS 2025 · Graph Theory · Combinatorics · Probabilistic Methods
[Research](#research) Started as my B.Tech thesis and turned into a published paper and a second, bigger one. The question: where do you place transmitters, sensors or facilities so an entire network is covered at minimum cost, and how close can a cheap lower bound get to the true answer?
[Research](#research) Two quantities sit on opposite sides of this problem: the broadcast domination number γ b , the cheapest way to cover every node, and the multipacking number mp , its dual lower bound. It is known that mp ( G ) ≤ γ b ( G ) ≤ 2 mp ( G ) + 3, and a 2019 conjecture says the 2 is the true constant. That constant can only be tight if some infinite family of connected graphs actually reaches a ratio of 2, and nobody had found one. The brief we set ourselves was to find it.
[Research](#research) Hypercubes (published, ICTCS 2025, Pescara, Italy). Pinned down the multipacking number of the n -dimensional hypercube Q n between ⌊ n /2⌋ and n /2 + 6√(2 n ), using a recursive construction for the lower bound and Spencer's discrepancy theorem for the upper bound. Since γ b ( Q n ) / mp ( Q n ) → 2, hypercubes became the first known infinite family of connected graphs to approach the conjectured ratio, a search open since 2019.
[Research](#research) Hamming graphs (extended paper, in preparation for journal submission). Generalised the recursive construction from hypercubes to every Hamming graph H ( n , q ), the Cartesian product of n copies of K q , and proved ⌊ n ( q −1)/ q ⌋ ≤ mp ( H ( n , q )) < n ( q −1)/ q + √( n ln( n +1)/2). The upper bound comes from a probabilistic argument using Hoeffding's inequality, and together with the known value of γ b it verifies the conjecture across the entire family.
[Research](#research) Settled the small cases exactly ( mp ( H ( n , q )) = n −1 for n ≤ q +1) and showed that, for connected graphs, the limsup of γ b / mp is exactly 2.
[Research](#research) Getting there meant a year of constructions that looked promising, only to break when we tried to extend them to the next dimension. Proof, like a good qualifying lap, mostly happens in the small corrections you make after you've already committed to the line. Co-authored with faculty at IIT Palakkad and SRM Institute of Science and Technology.
[Research](#research) Read the paper · DRS wide open →
[Research](#research) ORCID · fast lap ↗

## [Internship] Machine Learning Engineer Intern | Technocolabs Softwares Inc.

[Internship](#internship) Jun to Jul 2024 · Remote | Python · Scikit-learn  · XGBoost  · Feature Engineering · Ensemble Stacking
[Internship](#internship) Two parallel briefs, same toolkit: work out who's about to leave, and price the risk of who might default. I ran both end to end, from a spreadsheet of raw numbers to a model I'd actually trust.
[Internship](#internship) The first brief was employee attrition. HR loses real money every time someone leaves unexpectedly, in recruiting costs, lost productivity, and institutional knowledge walking out the door, so the question was whether the signals already sitting in HR data, tenure, satisfaction scores, overtime, promotions, could actually flag who's at risk before they hand in notice. The second was loan default risk in peer-to-peer lending, where individual lenders fund individual borrowers directly with no bank absorbing the risk in between, so the platform needed to price that risk accurately from a borrower's profile alone, not guess at it after the fact.
[Internship](#internship) Built classification pipelines across Logistic Regression, Decision Tree, Random Forest, XGBoost and a 3-layer Neural Network to predict employee attrition on a 15,000-row, 40-feature HR dataset. None of the five were the obvious winner going in, so I benchmarked all of them, then pushed the best performer's F1 from 0.35 to ~0.62 through hyperparameter tuning and threshold optimization.
[Internship](#internship) Developed regression ensembles for loan default risk in the online P2P lending market on a 10,000-row, 60-feature dataset, cutting RMSE by ~18% via feature selection, stacking and weighted averaging, validated through 5-fold cross-validation across RMSE, MAE and R², so the number wasn't just a lucky split.
[Internship](#internship) Ran end-to-end preprocessing: median/mode imputation for 12% missing values, SMOTE for a 15% minority class and StandardScaler normalization, then engineered 8 interaction features for the attrition model that alone contributed a 5% lift in F1 score, the kind of gain that only shows up once you stop trusting the raw columns.
[Internship](#internship) View certificate · purple sector →

## [Projects] Fresh off the lift

[Projects](#projects) From a self-updating RAG pipeline to horizontally scalable async backends, every system is built around real edge cases. GitHub links are at the bottom of each write-up.

## [Projects] Self-Updating RAG Portfolio Assistant

[Projects](#projects) A portfolio chatbot that keeps itself up to date. It scrapes my live site, pulls my resume from Google Drive, and updates its own knowledge base automatically — so it always knows what I'm working on.
[Projects](#projects) Most portfolio bots are hardcoded or require manual database updates. I built this one to be completely self-sufficient: GitHub Actions workflows re-scrape the live site every 6 hours (and right after every portfolio deploy), fetch the resume from Drive, re-embed the content, and swap the knowledge base atomically in Postgres. The result is a RAG system that stays current without me touching a line of code.
[Projects](#projects) Combined dense vector search with BM25 keyword scoring (weighted 75/25) and Maximum Marginal Relevance (MMR, λ = 0.65) re-ranking to handle both semantic questions and exact-match details like numbers and names, with a relevance gate (vector ≥ 0.28 or BM25 ≥ 0.35) that returns a fixed decline without calling the LLM when nothing qualifies, backed by a context-only system prompt.
[Projects](#projects) Designed a zero-downtime reindexing pipeline: GitHub Actions fetch fresh resume and portfolio content, embed it locally with Sentence-Transformers (all-MiniLM-L6-v2), and swap the active vectors inside a single Postgres transaction, so the chatbot never sees a half-written or empty index.
[Projects](#projects) Shipped anchor-linked citations so users can jump directly to the source on the site, backed by 10-turn Redis session memory (6h TTL) that resets only when the underlying content actually changes, and 30 req/min rate limiting to prevent quota abuse.
[Projects](#projects) Deployed as a fully Dockerized FastAPI service on Railway with automatic resume ingestion from Google Drive, handling the large-file "virus scan" interstitial that normally breaks automated Drive downloads.
[Projects](#projects) View on GitHub · overtake →

## [Projects] Real-Time Severe Weather Alerting Platform

[Projects](#projects) I built this to get rid of client-side polling entirely. The server should tell you when the weather turns, not the other way around. It's also where most of the async concepts I'd learned in isolation finally had to work together at once.
[Projects](#projects) Most weather apps make the client do all the work. The phone keeps asking the server "anything new?" every few minutes, which is slow, wasteful and doesn't scale once thousands of clients are polling independently. The brief I set myself was to invert that: one server-side poller checks each location every 5 minutes, and the moment a reading crosses a threshold, the alert is pushed to every subscribed client with nobody having to ask — and a client that was offline catches up on what it missed when it reconnects.
[Projects](#projects) Replaced client-side polling with server-pushed alerts: a dedicated poller container queries the free Open-Meteo API for each subscribed location once per 5-minute cycle and publishes classified conditions over Redis Pub/Sub, rounding coordinates to two decimal places (a ~1 km grid) so nearby subscriptions share a single polled point.
[Projects](#projects) Built live delivery to scale horizontally across a three-channel Redis Pub/Sub design: each API replica forwards alerts only to its own locally-connected clients, while a second channel propagates subscription changes to an already-open socket on a *different* replica with no reconnect needed, and a third delivers per-user personalized alerts for subscribers running custom thresholds.
[Projects](#projects) Designed a severity engine with hand-tunable thresholds across four condition categories at three escalating tiers, with per-subscription overrides — so two people watching the same city can have genuinely different alert sensitivity for the same reading.
[Projects](#projects) Added JWT-based auth (short-lived access tokens, Postgres-tracked refresh tokens, Redis-backed revocation blacklist) and server-side missed-alert catch-up, so a client that reconnects — or opens the UI fresh — recovers up to 48 hours (50 most recent) of alerts it missed while offline, plus per-user alert dismissal that persists across devices.
[Projects](#projects) Wrote a 69-test pytest suite covering severity classification, connection-manager filtering, geocoding, the two-replica pub/sub fan-out, auth flows and an end-to-end WebSocket test — running against SQLite and fakeredis, no live Postgres/Redis needed.

## [Projects] URL Shortener

[Projects](#projects) A deliberately over-engineered URL shortener, because the interesting part was never the redirect, it was everything protecting it. Rate limiting, caching and revocable auth all had to earn their place, not just exist for the resume line.
[Projects](#projects) On the surface, shortening a URL is a solved problem, just a lookup table from a short code to a long one. The brief I actually set for myself was what a URL shortener looks like once you take it seriously in production: who's allowed to create links, how you stop abuse, how you revoke access instantly and how you keep redirects fast under load, rather than a toy version that only ever does the insert and the redirect.
[Projects](#projects) Structured a fully asynchronous URL shortener into router, middleware, service and repository layers, generating unique 6-character base62 short codes with bcrypt-hashed credentials in an ACID-compliant PostgreSQL schema.
[Projects](#projects) Authenticated requests with 15-minute JWT access tokens and 7-day refresh tokens, blacklisting revoked tokens in Redis with matched TTLs and capping abuse at 10 creations and 60 redirects per minute per IP.
[Projects](#projects) Lowered database load by caching redirect lookups in Redis for 1 hour and tracked click analytics across daily, weekly and monthly windows via non-blocking asynchronous counters.
[Projects](#projects) Validated the whole flow manually in Postman before automating it, the full JWT lifecycle from login through access token, refresh and revocation, the rate limiter correctly returning a 429 on the 11th creation request within a minute and cache behavior staying consistent across repeated redirect calls to the same short code.

## [Beyond] Cool-down lap thoughts

[Beyond](#beyond) The interests that keep the engineering honest and occasionally sneak into it.

## [Beyond] Engineering

[Beyond](#beyond) I read papers the way some people read the news, a running habit, not an assignment. Attention Is All You Need is the one I go back to most, mostly because it's rare to watch a single idea unseat an entire field's default architecture this cleanly. More recently, LoRA: Low-Rank Adaptation of Large Language Models stuck with me for the opposite reason. Not a new architecture, just a sharp observation about how little actually needs to change during fine-tuning and a genuinely elegant way to exploit it.

## [Beyond] Mathematics

[Beyond](#beyond) Ramanujan, Newton and Euler are the three I keep coming back to, not for any one result, but for how differently each of them arrived at the same kind of certainty. Three problems in particular I can't leave alone. The honeycomb conjecture : the proof that a hexagonal grid is the most efficient way to divide a flat surface into equal-area cells using the least total perimeter, which is exactly why bees build their combs that way and it took until 1999 for Thomas Hales to actually prove what bees seem to have known instinctively all along. Then, on the more absurd end of the same instinct, there's the actual published mathematics behind tying shoelaces, working out through combinatorics and calculus exactly which lacing patterns are provably the strongest and which are the shortest, because apparently no everyday habit is too small to deserve a proof. And the one that still genuinely blows my mind, Fermat's Last Theorem , the claim that a^n + b^n = c^n has no whole-number solutions for n greater than 2, scribbled by Fermat in a margin in 1637 with a proof he said was too long to fit. It took over 350 years and the eventual proof pulled in elliptic curves, modular forms and ideas that echo through modern physics to finally settle it. I'm nowhere near being able to follow the proof itself, but the fact that a seventeenth-century margin note ends up wired into some of the deepest structures in physics is the kind of interconnectedness I can't stop thinking about.

## [Beyond] Writing

[Beyond](#beyond) Mine tends to be spontaneous, a line shows up uninvited, usually nothing to do with whatever I was actually doing and I write it down before it leaves. Poems mostly, the occasional stretch toward something longer. That same instinct is exactly why I'm drawn to people who write on the spot, no drafts, no second attempt, just a person, a blank page and whatever a stranger just told them. Olivia Dodd , who sits with a typewriter in public and turns a total stranger's story into a finished poem in minutes, is the one I keep coming back to for that. Robert Frost's Stopping by Woods on a Snowy Evening is the poem I return to most. That last quiet turn, "but I have promises to keep," is the entire tension between wanting to stay in the interesting problem and knowing there's a deadline attached to it. I've felt that exact pull more times than I can count.

## [Beyond] Art

[Beyond](#beyond) Rooms I could get lost in for a full day, the Uffizi in Florence, the Louvre and Amsterdam's Rijksmuseum . I haven't stood in any of them yet. Visiting even one is the actual dream, not just a line on a list.

## [Beyond] Books & Films

[Beyond](#beyond) I'll start with the book. Ian McEwan's Atonement , worth it alone for the final-act rewrite, where you have to decide how much of what you just read was ever true. (Its film adaptation goes out in France under the far more dramatic title Reviens-moi , "come back to me," which honestly might be the better title.) My favourite film, full stop, is Christopher Nolan's The Prestige : "Are you watching closely?" is doing all the work in that opening line and the rest of the film is just the trick. Right behind it, Eternal Sunshine of the Spotless Mind : memory, love and the beautiful futility of trying to erase either. And since we're on the subject of things I'll never shut up about, Rush : Hunt and Lauda, and the closest a film has come to making me feel what it's actually like to sit in one of those cars. For evergreens I'll rewatch on any given evening, The Godfather and 12 Angry Men never miss.

## [Beyond] Music

[Beyond](#beyond) Michael Jackson on one end, La La Land's jazz score on the other and Carnatic classical filling the quiet in between.

## [Beyond] Chess

[Beyond](#beyond) Two gold medals at my college championships and a repertoire split cleanly down the middle: the Sicilian with Black, the Ruy Lopez with White. Three games I'll replay any time someone asks why I love this. Kasparov vs. Karpov , 1985 World Championship, Kasparov's octopus knight sits on d3 for eighteen moves before forcing a queen sacrifice out of pure positional pressure, as close to poetry as chess gets. Fischer vs. Spassky , 1972 Game 6, the game Pawn Sacrifice builds its whole third act toward, Fischer playing the Queen's Gambit for the first time in a serious game and dismantling Spassky with an opening he'd never touched before. And for technique alone, Carlsen vs. Karjakin , 2016 World Championship tiebreak, a queen sacrifice on move 50 that forces mate, still one of the cleanest finishes any World Championship has ever produced.
[Beyond](#beyond) If you'd like to play a game, find me on Chess.com . Always up for a match, connect there as well.

## [Beyond] Racing

[Beyond](#beyond) What draws me to F1 isn't the speed, it's the systems thinking. An undercut is a strategic bet made long before you have proof it'll pay off. The pit wall lives or dies by that call. Recognizing that rhythm, the interplay of pressure, timing and precision, is exactly what makes me a better engineer. Three drives I'll rewatch anytime. Max Verstappen's P17-to-P1 at São Paulo 2024 , Ayrton Senna's 1988 Monaco qualifying lap , a lap so far ahead of the field it was never even fully captured on camera and Michael Schumacher's 1995 win at Spa from 16th on the grid in mixed wet-dry conditions, on the same circuit this whole page is modelled after.

## [Contact] Got something worth racing toward? Box box box — let's talk.

[Contact](#contact) varunsani625@gmail.com · Email ↗
[Contact](#contact) +91 99890 44369 · Phone ↗
[Contact](#contact) LinkedIn ↗
[Contact](#contact) GitHub Repo ↗
[Contact](#contact) Resume ↗
[Contact](#contact) ICTCS 2025 · Publication ↗
[Contact](#contact) ORCID ↗
[Contact](#contact) LeetCode ↗