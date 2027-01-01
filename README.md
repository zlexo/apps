# apps.zlex.me

Games and apps for general use, each on its own address. Every one installs from the browser on a phone, tablet or laptop, with no store and no download.
[apps.zlex.me](https://apps.zlex.me) lists them; this repo shows what each one does, how they're hosted and what's next.

![Strum on an iPad, playing Home on the Range: chord cards with finger diagrams along the top, the chorus line lit word by word as it's sung, the strumming pattern and the beat beside the cards](images/strum-player.jpg)

## Games

### [Puzzles](https://apps.zlex.me/puzzles/)

Six puzzles in one app: Codewords, Sudoku, Crosswords, Arrowwords, Wordsearch and Fill-ins. Each has a Daily, the same for everyone that day, and as many more as you want. It opens in deep navy with a colour for each puzzle; a cream look, like a page of newsprint, is in Settings (Look, Light). Free, no account, plays offline. **Play them at [play.zlex.me](https://play.zlex.me).**

- **With friends.** Host a room and up to eight friends play the same puzzle, each on their own phone: a race to finish first, one grid solved together, or a claim for every square and word.
- **One answer each.** Sudoku and Fill-ins are made ahead and proved to have exactly one answer by a solver of their own, and every Sudoku is graded by the hardest step it needs, so none needs a guess.

![Play's home on an iPad: Play with friends to host a room or join by code, the six puzzles with today's Dailies, and the party games below](images/puzzles-ipad.jpg)

<p align="center">
  <img src="images/puzzles-phone-crosswords.jpg" width="300" alt="Today's Mini crossword on a phone, half filled in: the grid, the clue for 7 Across and a keyboard below it">
  &nbsp;&nbsp;
  <img src="images/puzzles-phone-sudoku.jpg" width="300" alt="Today's Sudoku on a phone, part played: the printed numbers in white, the ones filled in since in rose, then Hint, Check and Reveal, the number keys and Notes">
</p>

### [Party games](https://apps.zlex.me/party/)

Six quick games for 2 to 8 players: Balloons, Swap, Sea battle, Pin, Hide and Flash, each a few short rounds of remembering, guessing or hunting. Everyone joins on their own phone with a four-letter code or a QR code, the host picks a game, and every phone counts 3, 2, 1 together. Two can share one iPad, a half each, and every game has a Practice to try alone first. Free, no account, nothing to download. **Play them at [play.zlex.me](https://play.zlex.me).**

![A room on an iPad: its four-letter code and a QR code to join by, Copy link and Share, four players in, four seats free, and Pin picked to play next](images/party-ipad-room.jpg)

<p align="center">
  <img src="images/party-phone-balloons.jpg" width="300" alt="Balloons in Practice on a phone: three balloons on their strings, shown for a moment, to remember before you throw">
  &nbsp;&nbsp;
  <img src="images/party-phone-seabattle.jpg" width="300" alt="Sea battle in Practice on a phone: hide your fleet of five ships on the grid, then Shuffle or Ready, start">
</p>

**An Install button in Play's Settings,** for the puzzles and the party games: one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

**How Play is built:** Vite, React and TypeScript, served by one Cloudflare Worker with static assets. Each room is a Durable Object found by its code, holding every phone's connection, so a quiet room sleeps and costs nothing. The room referees every move; the phones only draw.

### [Gemlight](https://gemlight.zlex.me)

A puzzle game: nine pieces with holes in them, a frame of 36 squares and ten gem marks. Fit every piece so each gem shows through a hole and lights up, with no two pieces of one colour touching. Every puzzle has exactly one solution: a Daily for everyone, a Journey from easy to hard, Endless, and a Race for two on one screen. Two more games use the same pieces: Brightboard, where full rows and columns burst, and Rainlight, where the pieces fall. Free, no account, plays offline. **Play it at [gemlight.zlex.me](https://gemlight.zlex.me)**; Google Play is next. Its Settings has an Install button: one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

![Gemlight on an iPad, today's Daily mid-game: six pieces in the frame with gem marks lit through their holes, three pieces left in the tray](images/gemlight-ipad.jpg)

<p align="center">
  <img src="images/gemlight-phone-game.jpg" width="300" alt="The Daily on a phone: pieces in the frame with their gems lit, the rest in the tray below">
  &nbsp;&nbsp;
  <img src="images/gemlight-phone-rainlight.jpg" width="300" alt="Rainlight on a phone: a gold piece falls towards its place on the pile, its hole over a mark, with Keep, Turn back, Flip and Drop below">
</p>

**How it's built:** a static TypeScript web app. Its generator makes the puzzles and its solver proves each one has a single solution; a service worker keeps it playable offline.

## Apps

### [Planner](https://planner.zlex.me)

A calendar you draw on, made for the iPad and its Pencil. Each month is a real sheet of boxes: write in them, draw across them, add stickers and washi tape, and give every page its own look. Free, no account, works offline. **Open it at [planner.zlex.me](https://planner.zlex.me).**

- **Ink first.** The Pencil always draws, with pressure, and never selects or opens anything. Your palm does nothing. A finger taps a box to open that day, pinches to zoom and swipes to the next month.
- **A look for every page.** 15 looks: it opens in navy, and pink gingham, lilac clouds and plain paper are a tap away. Change the paper, the boxes, the month name or the colour for one page, one month or every month. Ink and stickers take the page's colours, and the boxes never move.
- **Year, Month, Week and Day,** plus loose pages: blank, lined, dots, grid, lists and a habit tracker.
- **Stickers, tape, pictures and text,** with your own pictures as stickers or as the paper itself.
- **Events and reminders.** Times, repeats and birthdays, as real notifications once it's on the Home Screen.
- **Extras you switch on:** moods, habits, school deadlines, countdowns, moon phases, a sticker maker and more. A private one stays hidden until you ask, never shows on a saved page, and can be locked with a PIN.
- **Yours to keep.** Any page saves as a picture or a PDF, and one backup file holds everything.
- **An Install button in Settings:** one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

![Planner on an iPad: December in navy, with handwriting in the boxes, an arrow drawn across a week, washi tape over two days, stickers, and events such as Yoga 18:00 and Dentist 10:30](images/planner-ipad-month.jpg)

![The look panel over a month: ten pretty looks, the navy one and four plain ones, then the paper, the boxes, the month name and the colour, for this month or every month](images/planner-themes.jpg)

<p align="center">
  <img src="images/planner-phone-month.jpg" width="300" alt="Planner on a phone: the month in navy, marks under the days with something on them, and the coming events listed below">
  &nbsp;&nbsp;
  <img src="images/planner-phone-day.jpg" width="300" alt="A day opened on a phone: Friday, December 18 with a birthday, and buttons to add an event or open the day">
</p>

**How it's built:** a home-screen web app (React, TypeScript, Canvas 2D, IndexedDB). One renderer draws every page on screen, as a saved picture and as a PDF, so a saved page can't differ from what you see. A stroke is never edited, only added or erased, which is what lets two devices merge their ink once sync opens. A Cloudflare Worker with a small database sends the reminders.

### Strum

A guitar songbook, laid out for the iPad. **Private for now; a public version is planned.**

- **Chords with finger diagrams.** Every chord in the song is a card, in the order the song plays them. The one being played is lit, and the next one lights a beat before the change.
- **Every version of a song.** Each with its capo, the key it sounds in, how hard it is and its chords. A version that doesn't match the recording (usually a missing capo) is flagged, and any version can move to another key or to an easier capo with open shapes.
- **Words lit as they're sung.** The page scrolls with the song: the current line is bright and each word fills in as it's sung.
- **Backing parts, each with its own volume.** Vocals, guitar, drums, bass and the rest, plus a soft melody guide and a click. Slow the song down to half speed and it stays in the same key.
- **Strumming patterns lit in time.** The pattern for the part being played, each stroke lit on the beat.
- **Set lists and favourites.** Lists to fill and play in order, with the next song one tap away.

It also keeps the screen awake while a song is open, counts you in, loops a section, and opens without a connection. Its Settings has an Install button: one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

![The mixer over a playing song: presets (whole song, just vocals, melody guide, no vocals, no guitar, your mix), a volume for each part and the speed at 80%](images/strum-mixer.jpg)

![Strum's home on an iPad: a favourites shelf, set lists shown as the covers of their first four songs, and every song as a card with its album cover](images/strum-home.jpg)

<p align="center">
  <img src="images/strum-phone-songs.jpg" width="300" alt="Strum on a phone: search, set lists and songs in one column">
  &nbsp;&nbsp;
  <img src="images/strum-phone-set-list.jpg" width="300" alt="A set list called Campfire on a phone: five songs in order with Play, Add songs and Edit">
</p>

**How it's built:** a home-screen web app (React, TypeScript, Web Audio, IndexedDB) plus a helper on a Mac for the heavy work. Demucs splits a song into parts, Whisper times every word against the vocals, librosa finds the beat, and a pitch shifter (Signalsmith Stretch) keeps slowed-down parts in key. Songs, versions and backing parts are kept on the iPad, so a saved song plays while the Mac sleeps.

### Rounds

Daily tasks: a shift that says if the rest still fits, plus to-dos, routines and shared lists. **Private.**

- **A shift with a clock on each task.** As the shift goes, it shows how much spare time is left, so you can tell whether the rest still fits.
- **To-dos with reminders, and routines** that come back on their days.
- **Lists two people can share,** such as the groceries.

Made for a phone, and it works offline. Its Settings has an Install button: one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

<p align="center">
  <img src="images/rounds-phone-shift.jpg" width="250" alt="Rounds on a phone during a made-up Saturday shift at a café: 3 h 30 spare and on pace, 4 of 11 tasks done, the front of house finished and the kitchen started">
  &nbsp;
  <img src="images/rounds-phone-today.jpg" width="250" alt="Rounds' Today on a phone during the shift: an evening routine and the made-up to-dos still open">
  &nbsp;
  <img src="images/rounds-phone-lists.jpg" width="250" alt="Rounds' lists on a phone: today's to-dos, what got done this week, an evening routine and a groceries list with four things to get">
</p>

The pictures show a made-up shift and lists.

**How it's built:** a home-screen web app (React, TypeScript, Vite) with an offline copy in IndexedDB that syncs through a Cloudflare Worker with a D1 database, behind Cloudflare Access. A job that runs every minute sends the reminders as web push.

### Kickoff

A planner where a unit of work is one Claude Code chat: every project keeps its next chat written and waiting, and you book them onto days. **Private: it plans one person's own work.**

- **The next chat, always written.** Each project has one, a title and a brief: the goal, where to start, when it's done and the first step. The chat that last worked on the project writes it before it ends, so no chat starts from nothing.
- **Booked onto days.** Tap a project on the shelf to book its next chat for today, tomorrow or any day, with a time if you want a reminder then. There's no cap and no red: a chat you didn't get to turns grey and comes first on the shelf next time.
- **Start, then Enter.** On the Mac, Start opens the Claude desktop app on a new chat in the project's folder with the brief already in the box. On the phone, Copy prompt copies it for a chat that's already open.
- **Chats keep it up to date.** As a chat ends, it marks itself done with one line on what got done, writes its project's next chat and offers to book it, all through a small `kickoff` command.
- **The month fills in.** Year, Month, Week and Day show the chats in their projects' colours, and a done one keeps its line and a link that reopens the chat.
- **Does it still fit?** Each next chat names its model and about how much of a 5-hour window it will use, and the day says whether what is booked still fits. A done one shows what it really used.
- **Reminders, shifts and deadlines.** A booked time sends a notification. A weekly work shift and course deadlines from Canvas show on their days.
- **Quiet sound and motion.** A soft sound when a chat starts, lands on a day or turns done while the page is open. Sheets rise and settle, and pages slide the way you went.
- **An Install button in Settings:** one click in Chrome and Edge, the steps for your device in Safari, and gone once it's installed.

![Kickoff on a laptop on a Thursday: two chats done with their one-line results and what they used, one started at 14:10, one waiting for 16:30 with Start and Copy prompt, and the shelf of every project's next chat, with its model and about how much it will use, beside the day](images/kickoff-laptop-day.jpg)

![November in Kickoff: each day's chats in their projects' colours, done ones filled in, booked ones dashed, one not started in grey, and a midterm marked on the 26th](images/kickoff-laptop-month.jpg)

<p align="center">
  <img src="images/kickoff-phone-today.jpg" width="250" alt="Kickoff on a phone: the week on top with a dot per chat, then today's chats, two done and one started">
  &nbsp;
  <img src="images/kickoff-phone-brief.jpg" width="250" alt="A project's next chat open on a phone: its one-line title, its brief, with the goal, where to start and where it stands, and the plan for it">
  &nbsp;
  <img src="images/kickoff-phone-motion.gif" width="250" alt="On a phone: a chat booked from the shelf drops into today, a chat in progress turns done with its line, and Copy prompt starts the new one">
</p>

The pictures show a made-up plan.

**How it's built:** a home-screen web app (React, TypeScript, Vite) that keeps an offline copy of the plan and a queue of changes not yet sent, so it opens and books without a connection. A Cloudflare Worker with a D1 database keeps the plan behind Cloudflare Access, and a job that runs every minute sends the reminders as web push. Start is a `claude://code/new?q=` link, which the Claude desktop app opens as a new Code chat with the prompt typed in, not yet sent. The `kickoff` command has its own Access service token, and the Worker lets it do four things only: read the plan, write a next chat, book one and mark one done. The pages, the month tabs and the looks come from Planner.

### Chess

Finished chess.com games reviewed move by move, with openings, puzzles and a board to try ideas on. **Private.**

- **Every move marked, and why.** Each one gets a mark, from Brilliant to Blunder, and a line in plain words. Both sides get an accuracy, and a graph shows where the game turned.
- **The moves you missed, as puzzles.** They come back until you find them. Beside them are 500,000 puzzles from Lichess, a timed Rush and a Daily.
- **Openings and habits.** A tree of every position you've reached, where you leave the book, and a drill for the lines you meet. Insights looks across all your games at once.

Finished games come in by themselves, and the engine runs on your own device.

![Chess on a large screen, reviewing Morphy's famous game of 1858: the queen gives herself up on b8, marked Brilliant, beside both players' accuracy, the count of every mark and the moves](images/chess-ipad.jpg)

<p align="center">
  <img src="images/chess-phone.jpg" width="300" alt="The same review on a phone: a rook takes on d7, marked Brilliant, and a line under the board says why">
</p>

The pictures show a game from 1858, Morphy's Opera Game.

**How it's built:** a home-screen web app (React, TypeScript, Vite) that reads finished games from chess.com's public data. Stockfish 19 runs in the browser as WebAssembly, on several threads on a laptop, so no server does the thinking. Games and reviews are kept in IndexedDB on each device and sync through a Cloudflare Worker with a D1 database, behind Cloudflare Access.

### Aloud

A book read out loud in a natural voice, each sentence lit on its own page as it's said. **Private.**

- **The page stays the book's own.** The sentence being said is lit and its word marked on the printed page, so your eyes and ears keep to the same line.
- **Tap any sentence** to read on from there. Skip by sentence or by section, change the voice or the speed, and it remembers your place in every chapter.
- **Chapters to keep on your phone.** A saved chapter plays without a connection, its words still lit.

![Aloud on a large screen, reading Flatland: the sentence being said in yellow, its word in orange, the chapter's sections on the left and the player below](images/aloud-ipad.jpg)

<p align="center">
  <img src="images/aloud-phone.jpg" width="300" alt="The same page on a phone, the sentence being said in yellow, with back, pause and next below it">
</p>

The pictures show a book from 1884, Edwin Abbott's Flatland.

**How it's built:** a home-screen web app in plain JavaScript, with pdf.js drawing the pages and a small Node server on a Mac, reached through a Cloudflare Tunnel behind Cloudflare Access. Kokoro, an open voice model, says a sentence at a time and gives the time of every word. Each spoken letter knows the printed letter it came from, so the light sits on the right words even where the voice says "Figure" for "Fig." When the Mac can't be reached, a phone that has kept the voice reads on by itself.

### Corkboard

A board where a new idea starts: what you said, designs that run, questions to answer and a list of what works. **Private.**

- **Your words first.** You say what you want in your own words. A Claude chat puts beside it how it read that and the questions it still has, and it can't change or remove what you wrote.
- **Designs that run.** They sit side by side on the board as real pages, to try and to pick from.
- **Turn by turn.** You move things, pick, answer and press Send to Claude. The chat wakes with a list of what you changed, and it goes back and forth until the board says what you mean.
- **A list of what was really tried.** The chat can't tick a line without saying what it ran and what that showed.

On a phone the board is a list.

![Corkboard with a made-up idea for a plant app: the first words on a yellow note, two designs with the first one picked, two answered questions and a list with four of its five lines checked](images/corkboard-ipad.jpg)

<p align="center">
  <img src="images/corkboard-phone.jpg" width="300" alt="The same board on a phone, as a list: the picked design, a fern in a pot under the words The fern is thirsty">
</p>

The pictures show a board for a made-up plant app.

**How it's built:** a home-screen web app (React, TypeScript, Vite) on one Cloudflare Worker with a D1 database, behind Cloudflare Access. The page and the Worker run the same rules, so a change a chat isn't allowed to make is refused at the server too. A design runs in a closed frame that reaches neither the app nor the web. Chats read and fill a board through a small `corkboard` command with an Access service token of its own.

## The start page: [apps.zlex.me](https://apps.zlex.me)

One page for every game and app, ten of them now. It opens on a hand of ten cards, one per app, dealt in as the page loads; tap one to jump to its card below. Then come Games and Apps, in this order, each on a full-length card with its screenshots, its icon, its name and a line about it. Puzzles, Party games, Gemlight, Planner and Strum have a page of their own, with more pictures and an Install guide that opens on your device, and a small Play or Open beside See more opens the app itself. The others say what they do on the card. Every card has an icon of its own, Puzzles and Party games too, though both open Play. Each app keeps its own progress, so the start page is where you find the apps, not where you play them. It's open to everyone and shows every game and app. Signed in, the private apps you have come first, marked Yours. The other private apps show a padlock and lead to their own page or to a short form to ask for access, so nobody is sent to a sign-in they can't pass.

**How it's built:** plain HTML, CSS and JavaScript, no framework and no build step. One data file lists the apps. The hand is plain CSS, dealt once and held still for anyone who asks for less motion, and the pictures further down load as you scroll, so the page stays light on a phone. A small Cloudflare Worker answers who is signed in and takes the form's posts, behind a Turnstile check and a rate limit.

## How it's hosted

![How the apps are hosted: an iPad or phone opens public apps straight from static files on Cloudflare's free plan; private apps ask for a sign-in code from Cloudflare Access first, then reach a Mac at home through a tunnel, where the heavy work runs](images/hosting.svg)

- **Static apps on Cloudflare's free plan.** The start page and the games are plain files served from Cloudflare's edge (Workers with static assets). Requests for static files are free and unlimited, so a game costs nothing to serve, however many people play it.
- **A small server only where an app needs one.** Planner's reminders come from a Cloudflare Worker with a D1 database and a job that runs every minute. Without an account it keeps when to remind a device, never what about: the notification carries an id, and the device fills in the words when it arrives. Play's rooms are Durable Objects, one per room, that hold every phone's connection and sleep when the room goes quiet.
- **Heavy work on a Mac, through a tunnel.** Splitting a song into parts and timing its words needs a real machine, so it runs on a Mac at home, reached through a Cloudflare Tunnel. Aloud's voice runs there too. The Mac makes the connection outward, so no port is open at home.
- **Private apps behind Cloudflare Access.** A private app asks for a code sent to an email on its list, and one sign-in covers every private app. A program can get in too, with a service token of its own, as the commands of Kickoff and Corkboard do from the Mac. Public apps have no sign-in at all.
- **One subdomain per app.** Each app has its own address, so each keeps its own storage, its own home-screen icon and its own offline copy.

Hosting all of it costs nothing today.

## On any device

- **Install from the browser.** Every app installs the browser's own way: on an iPhone or iPad, Safari's Share, then Add to Home Screen; on Android, Chrome's Install app; on a Mac, Safari's File, then Add to Dock, or the install button in Chrome or Edge; on Windows and Linux, Chrome or Edge. It gets its own icon and window, full screen on a phone or tablet, and most work offline. Each app's page on apps.zlex.me has the steps for your device, and [apps.zlex.me/install](https://apps.zlex.me/install/) has them for any app. Home-screen web apps can also send notifications and badge their icon (iOS and iPadOS 16.4 and later).
- **Store apps, in steps.** Google Play first, for Gemlight, which can ship there as the same web app (a Trusted Web Activity). The App Store only for an app with real native parts: Apple turns down apps that are a web page in a wrapper.

## What's next

- **Gemlight on Google Play:** the same web app, packaged for Android.
- **A public Strum:** being planned, including what it takes to split songs for everyone instead of on one Mac.
- **No accounts to start:** progress stays on each device. Sign-in comes only when an app needs it, to sync between devices or to play together.
- **Each new game or app** starts as a written concept, gets its own subdomain and lands on the start page as one card.

The apps' code is private; this repo is their showcase.
