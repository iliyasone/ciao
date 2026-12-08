# Ciao

**See what you say while you say it.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/demo-dark.gif" />
  <img src="assets/demo-light.gif" alt="The Ciao card showing words appear as they are spoken: Ciao! This is the easiest way to talk to your computer." width="608" />
</picture>

Ciao is a dictation app that shows your words live, as you speak, in a small
floating card at the bottom of the screen. When you let go of the key, the text
is pasted into the app you were typing in.

Other dictation tools show nothing until you stop talking. You only find out that
"don't" became "do" after the text has landed in your prompt. With Ciao you watch
the transcript form in real time and catch the one word that flips the meaning
while you are still talking. It is built for talking to coding agents (T3 Code,
Claude Code, Codex) in Russian and English mixed with technical terms.

## Features

- **Live preview.** New words fade in bright and settle to grey. On a real
  microphone they appear about 0.8 s after they are spoken (median), and that holds
  steady over multi-minute dictations. The final text arrives about 0.6 s after you
  release the key.
  - This is at the default recognizer delay of `low`. The level ranges from
    `minimal` to `xhigh`: lower shows words sooner, higher is more accurate, and the
    price is the same. It is hidden by default. To see and change it, go to
    *Settings → Legacy → Show delay*.
- **Push to talk.** Hold **Right Ctrl** (**Right Option** on a Mac), speak, release, and the text is pasted.
  - The **middle mouse button** works the same way by default: click to start
    hands-free, click again to finish, or hold it to talk.
  - Any key, key combo or mouse button (middle, side buttons) can be a trigger;
    see [Hotkeys](#hotkeys).
  - Or just say **"ciao"** ("чао") to start hands-free (*Settings → Dictation*, off by default).
    The word is spotted on your computer, so nothing is sent anywhere until you
    dictate: [Vosk](https://alphacephei.com/vosk/) hears it within ~0.2 s and
    [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) keyword spotting double-checks
    the last second of audio, which filters near words like "чаю" or "чекаут".
    It costs about 10% of one CPU core and ~280 MB of memory, adds ~170 MB to the app,
    and the mic stays open while it is on.
  - Tapping for less than 0.35 s switches to hands-free mode: tap again to finish,
    or say **"ciao ciao"** ("чао-чао"; the words themselves are not pasted; toggle in
    *Settings → Dictation*).
    Turn off *Settings → Keys → A short press starts hands-free mode* to dictate only
    while holding: a short tap then starts nothing (useful when a mouse or trackpad
    button is a trigger and gets clicked by accident). The short click still doesn't
    reach other apps, except on Linux, where trigger buttons are never held back.
  - **Esc** cancels, if *Settings → Keys → Esc cancels a dictation* is on (off by
    default; then Esc reaches the app in front as usual). Nothing is transcribed or
    pasted, but the recording stays in the history.
  - **Stop** on the card finishes a dictation however it started (a key, the pill,
    the wake word), the same as a second press.
  - The card's window also records the microphone. Should it crash or get stuck (no
    pill, dictations come out empty), Ciao loads it again by itself: at once after a
    crash or a hang, and when a dictation's stop gets no answer from it, so the next
    dictation records again.
- **A pill between dictations.** A small Ciao pill stays at the bottom of the
  screen; the card unfolds out of it when you start and folds back when the text
  is in. Click it to dictate hands-free (click **Stop** or the red dot on the card to
  finish), drag it anywhere. The card then opens where the pill is, on that
  screen, rather than on the screen under the pointer: upwards, or downwards
  when the pill is too close to the top for it.
  Turn it off in *Settings → Appearance → Pill on screen*; then the card simply
  appears and disappears.
- **Pick the microphone.** *Settings → Dictation → Record from* lists the connected ones; the
  system's default is used until you choose one, and while the chosen one isn't
  connected (Ciao goes back to it once it is). **Test** shows a level bar and the
  name of the microphone actually heard. If the microphone in use is unplugged in
  the middle of a dictation, the recording carries on from the one to use now
  (with none left, what was said until then is still transcribed and pasted);
  a microphone plugged in or out between dictations is picked up at once, even
  while the wake word keeps the mic open. The choice is kept by the microphone's
  name: Windows may rename a USB one plugged into another port ("2- USB Audio
  Device"), then choose it again. Desktop only: on Android the phone
  chooses (a headset when one is connected).
- **Sounds when it listens.** A soft rising two-note sound when Ciao starts
  listening, a falling one when it stops (*Settings → Dictation → Start and stop
  sounds*, on by default; desktop only: on Android the bubble buzzes instead). The
  start sound plays at once, except with a trigger like Right Ctrl (0.15 s later, so
  a Ctrl+C makes none) or when short presses are dropped (0.35 s); the mic audio for
  the next 0.28 s is silenced so the sound isn't in the recording, unless you are
  speaking already (after the wake word, or when you started before the sound).
- **Music pauses while you dictate**, if you turn on *Settings → Dictation → Pause
  music while you dictate* (off by default). Once a recording has gone on for
  0.35 s (1 s with a trigger like Right Ctrl, which a shortcut can still turn into
  Ctrl+C until then), the players that are playing pause, so a shortcut leaves the
  music alone. A short tap starts hands-free mode, so it pauses the music too,
  unless *A short press starts hands-free mode* is off: then the tap is dropped
  before the music pauses. When
  the recording ends, or Ciao quits, those of them still paused play on. A player
  you started or stopped yourself meanwhile is left as it is.
  - Windows: any player in the system media controls (Spotify, a video in a
    browser, the Media Player). Needs Windows 10 1809 or later; on older ones
    nothing pauses.
  - Linux: any MPRIS player (the same ones, on most desktops), through `dbus-send`.
  - macOS: only Music and Spotify, by AppleScript: macOS has no public way to
    pause other apps. macOS asks once whether Ciao may control each of them: as you
    turn the option on for the ones running then, otherwise at the first dictation.
- **T3 mode** for dictating prompts into [T3 Code](https://t3.codes) (and its
  Retivow desktop fork), in *Settings →
  T3 Code*. It is for hands-free dictations: a short press (unless *A short press
  starts hands-free mode* is off), the wake word, or a click on the pill. A hold
  works as without T3 mode: the text goes where your cursor is, with no T3 Code
  brought forward, no prefix and no check. So does a dictation started in an AI
  chat: ChatGPT, Claude, Gemini (and Google AI Studio), Perplexity, Grok, DeepSeek,
  Microsoft Copilot or Retivow open in the browser in front, or the ChatGPT or Claude
  desktop app. It stays there (T3 Code isn't brought forward, no prefix, no
  Enter) and the card shows that chat's icon instead of T3 Code's. Ciao knows the
  chat by the page's address, read through accessibility from the page that has
  focus (Windows: Chromium browsers and Firefox; macOS: Safari and Chromium
  browsers, with the Accessibility permission; Linux: only with desktop
  accessibility on), or else by the window title. A ChatGPT conversation is
  titled by its subject alone, so there only the address tells: with focus in the
  address bar, or on Linux without accessibility, only its start page is known.
  macOS and Wayland give no window titles, so there it is the address or nothing.
  The same goes for a dictation started while you are in a text field of any
  other web page in the browser (a site's form, or T3 Code's web app served
  under another title): it stays there, as without T3 mode, with no icon on
  the card. Ciao knows that by reading the page's address and the focused field
  through accessibility, as above; focus in the address bar doesn't count. A
  page with no field in focus gets T3 mode as anywhere else. For a
  hands-free dictation anywhere else:
  - the card shows T3 Code's logo by its clock, so you know where the text goes;
  - the text is pasted only into T3 Code, whichever chat is open there, wherever
    you went meanwhile: when it ends, Ciao brings T3 Code's window forward
    (switching to its virtual desktop; on Windows, if the system refuses, it starts
    T3 Code's exe again so T3 Code shows its own window) and pastes there, and you
    stay there. T3
    Code tells other apps nothing and has no way to fill its chat box from outside,
    so this needs its window in front. If T3 Code isn't running, or the system
    won't bring it forward, nothing is pasted and the text waits on the clipboard,
    never in the app in front (except on a Wayland desktop, where no app can tell
    or change which window is in front, so it pastes as usual). With *Bring T3 Code
    forward* off, nothing is brought forward: then the text goes in only if T3 Code
    is in front at the end;
  - Ciao reads T3 Code's focused field before and after pasting, also with *Suggest
    new words* off:
    - the text shows up in the box: done, the card folds away at once, even with
      the pointer on it (before *Send right away* sends it), and your clipboard comes
      back at once (any focused field counts: with the command palette open, the text
      lands there). `ciao.log` says how long each card stayed after its check.
      That includes a paste made after a click into the chat's timeline: T3 Code
      moves it into the box itself. When nothing editable has focus at all (say, an
      image in the chat stays focused after its preview closes, and T3 Code doesn't
      move a paste from there), Ciao first takes the focus from T3 Code's window for
      a moment and gives it back, as a click into another window and back would, so
      T3 Code puts focus back into its chat box (macOS: the Finder has it for that
      moment, so a Finder window may flash up; Linux: X11 only);
    - no box turns up at all (say, a dialog had focus): the card says to click into
      the box and paste, and the text stays on the clipboard;
    - the box had text and stays just as it was: the card says so, and the text
      stays on the clipboard;
    - anything else (the field can't be read, you switched away or sent it at once):
      the text stays on the clipboard, so it is never lost, and your old clipboard
      isn't put back;
  - *Bring T3 Code forward when dictating* (on by default): after a tap or the wake
    word, once your first words are transcribed or, if it ends before that, once its
    text is in (so a stray tap or a false wake word doesn't take the focus), or at
    once on a click on the pill, the T3 Code window comes forward on the chat it
    shows, so you can dictate from any app; and again when the dictation ends,
    wherever you went meanwhile (another app or virtual desktop). Not when T3 Code
    is in front already. With this off, T3 Code has to be in front when the
    dictation ends. T3 Code puts focus back into its chat box when its window is
    activated, unless a dialog or the command
    palette had it, or its terminal panel is open (then a paste still reaches the
    box, see above). Ciao waits up to 1 s at the end of the dictation for the
    switch. Not on a Wayland desktop, where no app may bring another forward;
  - *Send right away* (off by default): Ciao presses Enter once it has seen the
    text in the chat box, and never when it isn't sure, or while a trigger is still
    held (Right Ctrl would make it Ctrl+Enter). A prompt said in several dictations goes
    out in parts. T3 Code has to send on Enter (its *Settings → General → Send
    shortcut*; with *Ctrl+Enter for multi-line*, a prompt with paragraphs gets a new
    line instead). An open `@` or `/` menu, dialog or command palette takes the
    Enter, and a T3 Code window narrower than 640 px takes it as a new line (such a
    window doesn't put focus back into the chat box either). `ciao.log` says
    whether the box gave the text up (`sent`, `not-sent`, or `enter` when it couldn't
    tell). On Linux, Ciao sees T3 Code's chat box only with desktop accessibility on
    (see [Linux](#linux)); otherwise it never sends. It doesn't send there while you
    hold a modifier key either. Not on Wayland;
  - *Before the prompt* and *After the prompt* go around the text when the chat box
    is empty (or can't be read), so a prompt said in several dictations gets them once:
    the suffix then follows the first one's words, and the later ones start with
    a space. The box is judged by all its text, wherever the cursor is. For example
    "Клауди," when your agent answers by voice to that name.

  T3 Code doesn't tell other apps which chat is open (its window is always titled
  "T3 Code"), so Ciao goes by the window in front. On a Wayland desktop, where
  no app can tell which window is in front, it pastes without that check.
- **The card stays out of your way.**
  - Moving the pointer over it makes it see-through, so you can read what's
    underneath; scroll it or start dragging it and it turns solid again.
  - Drag it anywhere, also while you speak, and drag its corner (top-right, or
    bottom-right when it opens downwards) to change its width and how many lines
    it shows before it scrolls. Double-click the grip at its edge to send it back
    to the bottom centre.
  - Moving it has a little weight: held, the pill or the card lifts and trails
    the pointer slightly; let go, it glides to rest, and goes on a little if you
    throw it. Dropped near a screen edge it settles against that edge, near the
    bottom centre it goes home. A card stops at the screen edges; put down in the
    upper half of the screen, it folds into its top edge and opens downwards from
    there next time.
  - Windows: an app that moves a picture of the screen while you switch desktops
    (sending it the `Lanes.ScreenPicture` message) can keep the pill over that
    picture, live: the pill leaves itself out of screen capture until that app
    says it is done. Screenshots and screen sharing show it as usual, except
    while you switch desktops.
  - Windows: each card goes back on top of the other windows as it comes up. If
    it was not to be seen until then, `ciao.log` says why: the windows that lay
    over it, or that Windows was hiding it.
- **Pastes where you finish.** The text goes into the window that is active when
  you stop the dictation, so you can start talking, go to the window the text is
  for, and stop there. If that window loses focus while the text is being
  finished, nothing is typed anywhere and the text is left on the clipboard. After
  a successful paste, the clipboard is restored 1.5 s later, unless something else
  was copied meanwhile (in T3 mode, see above).
- **Text that didn't land stays in reach.** When the text went to the clipboard
  instead, when T3 mode couldn't see it reach the chat box, or when it was pasted
  while nothing editable had focus (a click had left focus on a page or a list),
  the card stays with the text in a text box instead of folding away: select any of
  it with the mouse (a double click selects all of it) and drag the selection into
  another app's field; *Copy* puts it on the clipboard. The box is read-only: the
  card never takes the keyboard, which stays with the app you dictate into. It
  stays until you close it, use it (*Copy*, or drop dragged text into a field:
  the card goes as soon as an app takes the drop), or start the next dictation
  (a click on its icon starts one, as the pill would; a dictation that comes to
  nothing, like a brushed trigger or a silent hold, gives the card back, while Esc
  lets it go). It doesn't turn see-through under the pointer. Not when *Paste text
  right away* is off: then the clipboard is where the text is meant to go.
  The "nothing editable" check counts only in windows where Ciao has read a field
  before (Chromium apps show theirs only after a first read; the first paste into a
  window makes that read) and not in terminals, which take a paste without showing
  a field.
- **Learns the words you correct.** When you fix a misheard word in the pasted
  text ("постхок" → "PostHog", "клод код" → "Claude Code"), Ciao offers to add it
  to the terms, in a small card under its own name; one click and recognition
  spells it right from then on (and on your other devices, with
  [sync](#sync)). For that it reads the focused field of the window it pasted
  into, for two minutes after the paste and only while that window is in front:
  after you type in it, and as you press Enter (a chat app
  sends and clears the field then). If the text went to the clipboard instead
  (the window changed, or *Paste text right away* is off), the field you paste
  it into yourself with Ctrl+V (⌘V) within a minute is watched the same way.
  Only words that sound like what was heard and look like a term (Latin letters
  in Russian speech, capitals, digits) are offered; rewrites, added sentences and
  typo fixes are not. The text is compared on your computer and never stored or
  sent. Fixing a dictation in the history (*Edit*) offers the corrected words too.
  Turn it off in *Settings → Vocabulary → Suggest new words*.
  - Reading a field makes a Chromium or Electron app (Chrome, VS Code, T3 Code,
    Slack) turn its accessibility support on, as a screen reader would; it costs
    that app some memory, and VS Code may ask once whether you use a screen
    reader (answer *No*).
  - Password fields are never read. Apps that don't expose their text to the
    system's accessibility interface (some terminals, games) simply get no
    suggestions; on Linux see [below](#linux).
- **Paste the last transcript again** with **Alt+Shift+Z** (**Option+Shift+Z** on a Mac).
- **Nothing is lost.**
  - Audio is written to disk while you speak.
  - If the live connection drops, recording continues, and when you stop, the
    file model transcribes the saved audio from where the live text left off. With
    Gemini that is usually only the last minute or two, so even a long dictation
    is ready in seconds. (With OpenAI and ChatGPT the whole recording goes to the
    file model; with Nemotron the live model hears all of it again, at its own speed.)
  - If that fails too (for example, you are still offline), nothing is pasted. The
    dictation is marked "not transcribed" in the history, where you can transcribe
    it later.
  - A dictation interrupted by a crash or restart is transcribed from its saved
    audio on the next start and shown on screen with a *Copy* button.
- **History.** Click the tray icon to see every dictation. You can play it, copy
  it, delete it, or transcribe it again:
  - **More accurate** re-runs the whole file through the file model
    (`gpt-transcribe`, `gemini-3.5-transcribe` or ChatGPT's; Nemotron has none,
    so there it is the live model again, as long as the recording lasts).
  - **Live** re-runs it through the streaming model.
  - With keys for both services, *Via OpenAI / Gemini* next to these buttons
    picks the service for this recording (the one in Settings by default), and
    when a retry fails, *Try with …* runs it through the other one.
- **Paragraphs and lists, live.** The card lays the text out while you speak, and
  the pasted text has the same layout:
  - a long pause (1.2 s) before a new sentence starts a paragraph;
  - a sentence starting with "первое", "во-вторых", "третий момент"… starts a
    numbered item (the word itself is dropped); inside a list "и ещё", "дальше",
    "также" do too (in English: "first"… "third", "next", "also"), and only a
    longer pause (2 s) ends the list.
  - These are fixed rules, no model, so it costs no time. Off by default; turn
    it on in *Settings → Legacy → Paragraphs and lists* (on Android too).
- **Context** (Settings tab). Describe what you usually talk about and list the
  terms that must be spelled exactly (`T3 Code`, `WebSocket`, …). This noticeably
  improves product names and identifiers.
- **Sync through Google** (*Settings → Sync → Sign in with Google*, on every
  platform and on Android). The terms, the context and the API keys become the
  same on every device you sign in on. See [Sync](#sync).
- **English or Russian interface** (*Settings → Appearance → Language*). The
  default is Russian if the system is in Russian and English otherwise (also for
  an existing install, the first time it starts with this setting); a change
  applies right away.
- **Light, dark or system theme** (*Settings → Appearance*). System is the
  default and follows the system live.
- **Cost meter.** Shows how many cents the current dictation costs. You can turn
  it off in Settings.
- **Usage** (the *Usage* tab of the history window, *Usage* on Android's history
  screen): what dictation cost and how much you said over the last 24 hours, 7,
  30 or 90 days or all time, after T3 Code's Usage page. Totals (cost since the
  period's first day, minutes, dictations, the average per day with dictation), a
  column per day (per hour for 24 hours) split into OpenAI, Gemini, Nemotron, ChatGPT and tinyasr
  (the last two free: they show in minutes, at no cost), switchable
  between cost and minutes, and each model's share. It is Ciao's estimate at list
  prices (minutes recorded, less the silence the live model wasn't sent, × the
  model's price, `src/core/cost.ts`), not the
  providers' bill, and counts the dictations of this device's history only.
- **Gemini or OpenAI** (*Settings → Recognition → Service* on the desktop and on
  Android). Except with tinyasr (below), Ciao doesn't recognize speech itself: it sends the audio to one of
  these services, on your own key and your bill, and the list gives each one's
  price per hour of speech. Gemini is the default for a new install.
  An Android install where no service was ever picked moves to Gemini with the
  update if it has a Gemini key (one with only an OpenAI key stays on OpenAI); the
  desktop keeps the service it had. With Google's Gemini
  (`gemini-3.5-transcribe-live` while you speak, `gemini-3.5-transcribe` for the
  file), live transcription costs about half as much. Gemini transcribes verbatim:
  its smart mode, which dropped "um" and applied spoken corrections, also dropped
  whole sentences now and then, and is gone since 0.9.16.
  - Gemini detects the language on its own and takes no free-form context, only
    the terms (*Settings → Vocabulary*), so the Languages and Context fields
    (shown with OpenAI only) are hidden with it, and so is the delay level.
  - A Gemini live connection lasts about 10 minutes, so a longer dictation moves
    to a new connection at a pause once the connection is 6 minutes old (at 8
    minutes without a pause, or right away when Google says it will close it).
    Nothing said in between is lost, and the text keeps coming. Google also
    closes a connection that hears no speech for about a minute, so a long
    pause to think moves to a new connection too, after 40 seconds without text.
  - Google's first paid tier takes about 6.5 minutes of audio a minute. *Live*
    in the history therefore sends a recording at 4× its speed with Gemini, one
    at a time, and *More accurate* waits and tries again when a long recording
    runs into the limit.
  - A Google Cloud key for Vertex AI works in the same field: Ciao tells it from
    an AI Studio key by itself and sends the audio to Vertex AI in the key's
    project. Vertex has no AI Studio tiers (Tier 1 allows the file model only 100
    requests a day) and bills the project's Cloud billing account.
- **NVIDIA Nemotron** (a third choice in *Settings → Recognition → Service*): NVIDIA's
  Nemotron 3.5 ASR Streaming, run by [.wave](https://dotwave.ai) (a `wk_…` key;
  new accounts get $10 of credit). It costs about $0.03 per hour of speech, a
  twentieth of Gemini, and the text is in 0.1–0.2 s after you stop, but it
  recognizes Russian noticeably worse than Gemini and writes English inside
  Russian speech in Cyrillic. It detects the language on its own and takes no
  context and no terms (the desktop's Settings keeps the terms for the other
  services behind *Show*).
  - .wave hears audio only at the speed of speech: a backlog (the wake word's
    pre-roll, audio from before the connection opened) goes out at that speed, so
    the text comes that much later. *Live* and *More accurate* in the history take
    as long as the recording.
- **ChatGPT** (a fourth choice in *Settings → Recognition → Service*): the dictation
  chatgpt.com has in its message box, where the text appears while you speak. It
  is free with a ChatGPT account, a free one included, and there is no key: *Sign
  in to ChatGPT* opens chatgpt.com in a window of Ciao's, and once you are in,
  Ciao keeps the account's access token (it lasts about 10 days and renews itself
  from that sign-in, which stays in that window's own storage; *Sign out* forgets
  both). The token syncs with the keys: sign in on one device and the others,
  Android too, use the same account; the device that signed in renews the token
  for all of them (one that only got it through sync can't), and *Sign out* on
  any of them signs all of them out.
  - This is chatgpt.com's private API, not a public one: OpenAI can change or
    close it at any time, and it is used on your account's behalf, so a separate
    account for it is wiser. ChatGPT keeps each dictation's audio on its side
    for 30 days (it says so in its answer; there is no way to turn it off).
  - It detects the language on its own, mixed Russian and English included, and
    takes no context, only the terms (on the desktop and on Android). Its
    dictation takes words in only one place, the phrase of chatgpt.com's speaking
    practice, so the terms go there, and recognition leans toward them. Measured on
    76 real dictations with 27 terms: 9 terms written right that were wrong
    without the list, 2 put where they weren't said ("по сокету" became
    "WebSocket"), the other words no better and no worse. So a term that sounds
    like everyday speech is better left out if you rarely say it. Up to 300 terms
    work; with 1,000 the list did nothing. Measured on synthetic speech: the first text
    about 0.65 s after the first word, the final about 0.55 s after the end, fewer
    errors than Gemini on Russian with English terms; a 9-minute dictation came
    through whole, its final 0.6 s after the end.
  - When the live text fails, the recording goes to ChatGPT's file transcription
    (the one chatgpt.com falls back to), which is also *More accurate* in the
    history; *Live* there sends a recording at 4× its speed.
  - The live text and the file go through the proxy below like the other
    services. Signing in and renewing the token go direct on the desktop; on
    Android the renewal goes through the proxy too.
  - On Android, *Sign in to ChatGPT* opens chatgpt.com inside Ciao. Google's
    sign-in may refuse to work there; then sign in with email and password, or
    on the desktop and let sync bring the account over.
- **tinyasr, on this device** (a fifth choice in *Settings → Recognition →
  Service*, on every platform and on Android): Telegram's own recognizer, the one
  behind its live voice-message transcription,
  [tinyasr](https://github.com/dkaraush/tinyasr) with its English-Russian-Ukrainian
  model (38 MB, shipped with the app). The audio never leaves the device: no key,
  no internet, no cost, no proxy. It streams the text as you speak and re-reads the
  open sentence at each pause, so words already shown may change; Ciao lets it
  choose between Russian and English sentence by sentence. It takes no context and
  no terms.
  - It makes more mistakes than the online services. On 43 real dictations
    (31 min of Russian with English terms) its text differed from Gemini's file
    model in 22% of the words, ChatGPT's in 14%. It loses most on English inside a
    Russian sentence and on names ("Parallel Pay" came out "параллел дефицит"),
    and now and then takes a Russian sentence for English.
  - Measured on a Ryzen 7 4700U laptop: it keeps up with speech (about half of
    real time), the final text comes about 0.2 s after you stop, and *More
    accurate* (the same model over the whole recording at once, on four threads)
    takes about 4 s for a minute.
  - On the desktop it runs as a helper process per dictation (`native/asr`), one
    started ahead so the model is loaded when you start. On Linux the helper needs
    glibc 2.34 or later (Ubuntu 22.04, Debian 12 and later); where it can't start,
    the status card in Settings says so.
- **Proxy** (*Settings → Recognition → Proxy*, on every platform and on
  Android). Requests to OpenAI, Gemini, Nemotron and ChatGPT, live and file, go through an HTTP proxy
  (`http://user:password@host:port`), for when Gemini isn't available in your
  country. Paste it, press *Save*, and *Check* (run on its own after a save) says
  whether Gemini answers through it, or that the proxy refused the login or can't be
  reached; *Remove* goes back to direct. The proxy in use shows without its
  password. Sync, updates and telemetry go direct. The proxy syncs through Google
  along with the API keys (and not while *Sync API keys* is off). A proxy that
  can't be reached fails a dictation as when offline ("Couldn't reach …"), and the
  audio is kept.

## Requirements

- Windows 10/11 (x64), macOS 13 or later (Apple Silicon or Intel; see
  [macOS](#macos)), Linux x64 (see [Linux](#linux)), or Android 8+ (see
  [Android](#android)). The macOS build is new: it has no wake word yet and
  updates by hand.
- An OpenAI API key with access to `gpt-live-transcribe` and `gpt-transcribe`, or a
  Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey) (a
  project with billing on; new accounts prepay at least $5), or a Vertex AI key:
  in a Google Cloud project with billing on, enable the Vertex AI API, give a
  service account the *Vertex AI User* role and create an API key bound to it and
  limited to the Vertex AI API (`gcloud services api-keys create
  --api-target=service=aiplatform.googleapis.com --service-account=…`). Vertex
  refuses a key not bound to a service account, and a key that may also call the
  Gemini API is taken for an AI Studio key. Or a [.wave](https://dotwave.ai) key
  for Nemotron, or a ChatGPT account for ChatGPT (no key). tinyasr needs nothing.
  - Instead of a Gemini key, the Gemini key field takes a link to a server in
    front of the Gemini API with a key of that server in it:
    `https://<host>/?key=<key>`. Live and file transcription then go to that
    host, with that key in place of a Google one (on every platform and on
    Android). Such a server serves the same paths as
    `generativelanguage.googleapis.com` (`/v1beta/models`, `/v1beta/interactions`
    and the Live API WebSocket) and checks the key itself.

Pricing is per minute of audio:

| | live | re-transcribing the file |
| --- | --- | --- |
| OpenAI (`gpt-live-transcribe`, `gpt-transcribe`) | $0.017/min, about $1 per hour of talking | $0.0045/min |
| Gemini (`gemini-3.5-transcribe-live`, `gemini-3.5-transcribe`) | about $0.009/min | about $0.005/min |
| Nemotron on .wave (`nemotron-asr-streaming`) | $0.00045/min | the same, the live model again |
| ChatGPT (`chatgpt-dictation`, `chatgpt-transcribe`) | free with a ChatGPT account | free |
| tinyasr on the device (`tinyasr-en-ru-uk`) | free | free |

Gemini bills per token; the per-minute figures are Google's own estimate for
speech. Idle time costs nothing.

Long silence isn't sent to OpenAI or Gemini while you dictate, so a pause to
think isn't billed (on every platform and on Android; Nemotron needs the whole
audio and bills the session's length anyway, and ChatGPT, which is free, gets
all of it too). A second of quiet after the last
sound and half a second before the next still go out, so the model hears a
pause of about 1.5 s in place of a longer one; the recording in the history
stays whole, and paragraphs still follow the real pauses. Quiet means below a
fixed low level and at least 18 dB below the loudest moment of the dictation so
far, so a soft voice or a weak microphone isn't taken for silence, and steady
noise such as music is sent whole (`src/core/silence.ts`). On 2,700 real
dictations (38 hours) that left out 14% of the audio, 20% in dictations longer
than three minutes.

## Install

### Windows

Download `Ciao-Setup-<version>.exe` from the
[latest release](https://github.com/iliyasone/ciao/releases/latest) and run it. It
installs for your user only (no admin prompt) into `%LOCALAPPDATA%\Programs\Ciao`
and starts Ciao. If you already run a copy you built yourself, quit it first
(tray → *Quit*); otherwise the new one hands over to it and exits.

1. The installer is unsigned, so SmartScreen may warn you: choose *More info → Run
   anyway*.
2. Ciao lives in the system tray. On first start the Settings tab opens: paste
   your API key there. The card at the top of Settings says *All set*, or what is
   still missing (the key, a microphone or access to it); a click on it goes to
   that setting.
3. If nothing is recorded, allow microphone access for desktop apps. It is in
   Windows Settings → Privacy & security → Microphone.

Ciao starts with Windows by default. The toggle is in Settings.

### Updates

Ciao checks GitHub Releases for a newer version 15 s after it starts and every
4 hours after that. When there is one, an **Update to X** button shows in the
window's title bar and in the tray menu. Click it: the new version downloads,
Ciao quits, installs it silently and starts again. Settings, the key and the
history in `%APPDATA%\Ciao` stay. Nothing is downloaded until you click, and a
failed check in the background shows nothing.

To check by hand, go to *Settings → About → Check*.

On Linux the AppImage updates itself the same way; the `.deb` asks for your
password to install the new package. On macOS the check works the same, but the
button opens the release page instead: see [macOS](#macos).

A portable copy (the `release/win-unpacked` folder from `npm run dist:win`) is
updated the same way. The update installs Ciao into `%LOCALAPPDATA%\Programs\Ciao`,
and from then on that copy runs and starts with Windows. You can delete the old
folder. A dev run (`electron .`) never updates.

### macOS

Download from the [latest release](https://github.com/iliyasone/ciao/releases/latest):
`Ciao-<version>-arm64.dmg` for Apple Silicon (M1 and later), `Ciao-<version>-x64.dmg`
for Intel. Open it and drag Ciao into Applications.

1. The app is not signed with an Apple Developer ID, so macOS blocks the first
   start ("Apple could not verify…"). Click *Done*, open System Settings →
   Privacy & Security, scroll down and click *Open Anyway*. Or run
   `xattr -dr com.apple.quarantine /Applications/Ciao.app` in Terminal once.
2. Ciao lives in the menu bar; there is no Dock icon. On first start the Settings
   tab opens: paste your API key there. The card at the top of Settings says what
   is still missing, Accessibility included.
3. Allow the microphone when asked, and turn Ciao on in System Settings → Privacy
   & Security → Accessibility. Without that, Ciao can't hear the dictation key or
   paste the text. *Settings → Permissions* shows whether it has it.
4. Hold **Right Option** to dictate (most Mac keyboards have no Right Control).
   The middle mouse button works too, and *Settings → Keys* takes any other key.

What is different on macOS for now:

- **No wake word.** Saying "ciao" to start isn't available yet.
- **Updates are by hand.** *Update to X* opens the release page. Quit Ciao (menu
  bar icon → *Quit*), download the new `.dmg` and drag Ciao into Applications over
  the old one. Because the app is unsigned, macOS then stops honouring the
  Accessibility permission even though the switch still shows on: remove Ciao from
  that list with **−**, press *Settings → Permissions → Open settings* to put it
  back, and turn it on again.
- **Paste goes to the app, not the window.** macOS tells Ciao which app is in front
  but not which of its windows, so switching to another window or tab of the same
  app still gets the text.
- **Keys that can't be heard.** While a password field (or a terminal with
  *Secure Keyboard Entry*) is focused, macOS hides keys from every app, Ciao too.

### Build it yourself

You need Node.js 22+, Rust (`cargo`, from [rustup](https://rustup.rs)) for
tinyasr's helper, and the .NET 8 SDK for the Windows app. The Windows build runs
on Windows, Linux or macOS, except tinyasr's helper, which `build:asr` builds for
the OS it runs on (without it, *tinyasr* in Settings says it can't start).

```sh
git clone https://github.com/iliyasone/ciao.git
cd ciao
npm install
npm run build:native        # the input helper → build/win-input/Ciao.Input.exe
npm run build:kws           # the wake-word detector and model (~50 MB) → build/kws
npm run build:asr           # tinyasr's helper and model (~40 MB) → build/tinyasr
npm run dist:win            # a portable folder → release/win-unpacked/Ciao.exe
npm run dist:win:installer  # the installer → release/Ciao-Setup-<version>.exe
```

`dist:win` needs nothing else. `dist:win:installer` needs Wine on Linux and macOS
(NSIS uses it for the uninstaller). On Windows it needs nothing extra.

The macOS app builds on a Mac only, with Xcode's command line tools
(`xcode-select --install`) instead of .NET:

```sh
npm run build:native:mac    # the input helper → build/mac-input/Ciao.Input
npm run build:asr           # tinyasr's helper (Apple Silicon and Intel) and model → build/tinyasr
npm run dist:mac            # disk images → release/Ciao-<version>-{arm64,x64}.dmg
```

The Linux app is built on Linux, without Wine or .NET:

```sh
npm run build:kws:linux     # the wake-word detector and FFI for Linux → build/kws
npm run build:asr           # tinyasr's helper and model → build/tinyasr
npm run dist:linux          # → release/Ciao-<version>.AppImage and .deb
```

There the input helper is [`src/linux-input`](src/linux-input), plain Node run by
Electron, which speaks the same protocol as the Windows one.

### Linux

Download `Ciao-<version>.AppImage` (any distribution) or `Ciao-<version>.deb`
(Debian, Ubuntu) from the
[latest release](https://github.com/iliyasone/ciao/releases/latest).

```sh
chmod +x Ciao-*.AppImage && ./Ciao-*.AppImage   # or: sudo apt install ./Ciao-*.deb
sudo usermod -aG input $USER                    # then sign out and back in
```

Ciao reads the keyboard and mouse from `/dev/input`, which works the same on X11
and Wayland, so you need to be in the `input` group. Without it Ciao says so
at start and only the wake word starts a dictation.

How it differs from Windows:

- **Keys are not hidden from other apps.** The app in front sees the trigger key
  too, so the default is Right Ctrl alone. A middle-click trigger is off by
  default, because the middle click would also paste the selection under the
  pointer. When Esc cancels a dictation, it is held back from the app in front on
  X11, but on Wayland it gets through.
- **X11** works fully: Ciao pastes with Ctrl+V (Ctrl+Shift+V in terminals) and
  only into the window that was in front when you finished.
- **Wayland** gives no app a way to see which window is active, so the text is
  pasted into whatever is in front when you finish, always with Ctrl+V. To type
  it, Ciao needs a virtual keyboard through `/dev/uinput`; allow that once:

  ```sh
  echo 'KERNEL=="uinput", GROUP="input", MODE="0660", OPTIONS+="static_node=uinput"' | sudo tee /etc/udev/rules.d/60-ciao-uinput.rules
  sudo udevadm control --reload && sudo udevadm trigger /dev/uinput
  ```

  Without it the text stays on the clipboard.
- The Ciao windows run through XWayland on Wayland, so the card can stay at the
  bottom of the screen above everything. On a Wayland desktop Ciao restarts
  itself once at launch with `--ozone-platform=x11`; pass `--ozone-platform=…`
  yourself to choose otherwise.
- **Learning corrected words** reads the field through AT-SPI, the desktop's
  accessibility bus. GTK and Qt apps answer it; Chromium, Electron and Firefox
  only once accessibility is switched on, for example with GNOME's
  `gsettings set org.gnome.desktop.interface toolkit-accessibility true` (or a
  screen reader running). Where nothing answers, Ciao just offers no words. On
  Wayland there is no window to go by, so Ciao stays with the app that was in
  front at its first look and doesn't read Enter.
- The tray icon needs AppIndicator support (on GNOME, the *AppIndicator and
  KStatusNotifierItem Support* extension). *Start when you sign in* writes
  `~/.config/autostart/ciao.desktop`.

### API key

Ciao takes the OpenAI key from the `OPENAI_API_KEY` environment variable, the
Gemini key from `GEMINI_API_KEY` and the .wave key from `DOTWAVE_API_KEY`. If that
is not set, it reads `openai-key.txt`, `gemini-key.txt` or `dotwave-key.txt` in the
[data folder](#where-things-are-stored). Saving a key in
Settings writes that file; the key field is under the service in
*Settings → Recognition*. Saving a key checks it right away (the service lists
its models; for .wave the live connection opens and closes): the line under the
field says whether it works or what the service answered. *Check* repeats that for
the saved key.

### Hotkeys

Set them in *Settings → Keys*.

- **Dictation triggers.** Click *Add* and press what you want: a key (Right
  Ctrl on its own works), a combo such as Ctrl+Alt+Space, or a mouse button
  (middle, side buttons, optionally with modifiers). You can have several.
  Esc, or a click on the button, cancels. If the window gets the key you press
  (Ciao's keyboard hooks did not hear it), Ciao cancels, restarts its input helper
  and says so: press *Add* again.
- **What other apps see.**
  - Keys and mouse buttons bound this way are hidden from other apps.
  - A lone modifier such as Right Ctrl is the exception, so Ctrl+C keeps working.
- **Paste last.** Click the shortcut and press a new combo.
- **If the keys stop working.** Windows quietly removes a keyboard or mouse hook
  that once answered too slowly (on a busy machine). Ciao notices input its hooks
  missed and hooks in again within seconds. A trigger whose release got lost works
  again on the next press. An input helper that stops answering on any system is
  restarted.

On macOS, Option is `Alt` and Command is `Win` in these names, and the Fn key is
`Fn`.

In `config.json` these are:

- `triggers` — `+`-separated modifiers (`Ctrl`, `Alt`, `Shift`, `Win`), then a
  [.NET `Keys`](https://learn.microsoft.com/dotnet/api/system.windows.forms.keys)
  name or `MButton` / `XButton1` / `XButton2`.
- `pasteLastHotkey` — an
  [Electron accelerator](https://www.electronjs.org/docs/latest/api/accelerator).

## Android

The Android app works like Wispr Flow: whenever the keyboard is open over a text
field, the Ciao icon floats above it. Tap it and speak. The card at the top of the
screen shows your words live, the same way as on the desktop (bright new words,
paragraphs and lists). Tap the icon again, or say **"ciao ciao"** ("чао-чао"), and
the text is typed into the field. It works with any keyboard; Ciao doesn't replace
yours.

- **Hold** the icon to talk while you hold it; let go to finish.
- **Drag** it to move it, or throw it. It glides to the nearer side and stays at
  that height above the keyboard.
- The icon appears once the keyboard has finished opening, and it rests above the
  keys, not on them. While the keyboard is still moving, taps go through the icon,
  so a tap aimed at a key never starts a dictation.
- **✕** on the card cancels; **✓** finishes.
- **Drag** the card to move it, also while you speak; it opens there from then
  on. Up and down over the text scroll it while there is more that way.
- In a long dictation the card keeps the last few dozen lines while you speak
  (when it is scrolled to the bottom), so it stays smooth after many minutes; the
  whole text shows once you finish.
- If the field won't take the text, it is copied to the clipboard instead.
- If you then correct a misheard word in the field, a small Ciao card at the top
  offers to add it to the terms, as on the desktop. For two minutes after the
  insert the accessibility service is told about text changes and reads that
  field (never a password field); the text is compared on the phone and dropped.
- If the live connection drops, recording continues, and when you finish, the
  file model (`gpt-transcribe`, or `gemini-3.5-transcribe`) transcribes the audio
  from where the live text left off (with Gemini; with OpenAI, all of it). A long
  Gemini dictation moves to a new connection before the old one runs out, as on
  the desktop.
  If that fails too (still offline), the card keeps the recording with a
  *Transcribe again* button until you dismiss it.
- **Gemini or OpenAI**: pick the service under *Recognition*, where each shows
  its price per hour; the key field below is for that service's key, and the
  proxy field below that works as on the desktop ([Features](#features)). A key
  is checked as soon as it is pasted (or after *Done*, or a pause in typing): the
  line under it says *Key saved and verified*, that the service refused it, that the
  service isn't available in your country (the proxy then opens on the setup
  screen), or that it is saved but couldn't be checked. *Paste* puts the
  clipboard in and checks it, and the keyboard goes away.
  With Gemini and ChatGPT the context and languages fields are hidden: they take
  no context, only the terms, and detect the language on its own.
- On some phones (Huawei among them) the system never tells an accessibility
  service where the keyboard is. There the icon shows whenever a text field has
  the focus, at the height a keyboard usually reaches.

### Install on Android

1. Download `Ciao-<version>.apk` from the
   [latest release](https://github.com/iliyasone/ciao/releases/latest) on the phone
   and open it. Allow installing apps from that source if Android asks.
2. Open Ciao. Until setup is finished (or skipped) it opens on **Set up Ciao**, a
   list of steps; the first one not done is open, and each says when it is done:
   - **Service and key**: pick Gemini or OpenAI and *Paste* its key; the step
     checks it. A saved key shows as its start and end (`AQ.Ab8R…-key`) until
     you tap the field. *Need a proxy?* opens the proxy field. With Google Play services
     on the phone, *Sign in with Google* brings the key from your other devices.
   - **Microphone**, then notifications (optional: they give *Done* and *Cancel*
     while the screen is off). Refused twice, Android stops asking; the buttons
     then open the app's settings.
   - **Ciao button**: turn on **Ciao dictation** in the accessibility settings.
     Ciao uses the accessibility service to see when a keyboard is open and to
     type into the field; it reads only the focused field and sends nothing but
     your audio to the service you picked. The step shows the way there for the
     phone's maker (Huawei and Honor, Xiaomi, Samsung, others), and once the
     service is on Ciao comes back to the front by itself. On Android 13+ the
     switch is greyed out for apps installed from a file: *Having trouble?*
     explains *Allow restricted settings* in App info. If the switch is on but
     the service isn't running (the phone stopped it), the step says to turn it
     off and on again.
   - **Running in the background**, on Huawei, Honor and Xiaomi only: these
     phones close apps on their own and the Ciao icon disappears. *Open settings*
     opens the maker's app launch screen (Huawei: Settings → Battery → App
     launch), whose state Ciao can't read, so you tap *Done*. *Having trouble?*
     holds the way by hand and offers to turn off battery saving for Ciao.
   - **Try it**: a field to dictate into, and a live check of what the service
     sees: whether it is on and running, sees the field and the keyboard, and
     shows the icon, with a sentence on what to do when a link is missing.
     *Done* appears once a dictation went into the field; *Finish without
     testing* below the list ends the setup without one. *Copy report* copies the phone model, Android version and these findings,
     with the size of each window the service sees and whether it hid the icon
     for the shade (no key, no text), for a bug report.
3. The settings open after that. The card at the top says *All set* or what is
   left, and opens the setup again.

Terms are one per line, as on the desktop, and *Sign in with Google* syncs them,
the context and the API keys (OpenAI and Gemini) with your other devices
([Sync](#sync)). Signing in needs Google Play services. The service picked stays
per device, as on the desktop.

*Open history* lists every dictation by day, newest first, with the minutes
dictated today and in total and a search, as the desktop's history window. Each
shows how it went (pasted, on the clipboard, not transcribed, cancelled) and
every text it has, labelled (live, with paragraphs, whole recording, live
again); tap a text to copy it. Its buttons: *Listen*, *Copy*, *More accurate*
(the file model), *Live* (the streaming model, at 4× with Gemini), *Via OpenAI /
Gemini* with keys for both, *Try with …* after a failed retry, and *Delete*. A
dictation that failed, or that you cancelled, stays there with its recording,
so a dictation lost to a dropped connection can be transcribed again. The
recordings of the newest 200 dictations are kept (about 3 MB a minute); older
ones keep only their text. Entries from Ciao 0.8.3 keep their text as the live
one. The history stays on the
phone: it isn't synced.

*Usage* (under *Your dictations* in the settings, and at the top of the history) is the desktop's Usage tab for the phone's
dictations: the same periods, totals, chart and models (`Usage.kt`, a port of
`src/core/usage.ts`, and `UsageActivity.kt`).

While you dictate, a *Ciao is listening* notification shows with *Done* and
*Cancel*: the dictation goes on with the screen off or locked, and you can finish
it from the shade or the lock screen. With the shade pulled down, the bubble and
the card step aside so they don't cover it. If Android kills Ciao mid-dictation
(out of memory, say), what was recorded is kept: when Ciao comes back it
transcribes it into the history and says so in a notification. Android 13+ asks
once to allow notifications; without them the dictation still goes on with the
screen off, just without the buttons.

The settings match the desktop's, in sections (*Recognition*, *Dictation*,
*Vocabulary*, *Sync*, *Your dictations*, *Appearance*, *About*, *Legacy*): *Languages*
(OpenAI), *Insert the text right away* (off: the clipboard only), *Restore the
clipboard*, *Pause music* (Ciao takes the audio focus while recording: players pause and play on by
themselves afterwards), *Anonymous usage counts*, the interface language and the theme (*As the system*, light, dark), and
under *Legacy* *Paragraphs and lists* (off by default) and the delay level. *Paste last* is a quick-settings tile:
add it once (on Android 13+ with *Add* under *Your dictations*; otherwise pull the
shade down twice, then the pencil); tapping it closes the
shade and puts the last dictation into the field you were typing in, or onto the
clipboard. What the desktop has and Android doesn't: the wake word, and what a
phone has no use for (hotkeys, the card going see-through under the pointer,
the pill between dictations, starting at sign-in: the service starts by itself).

### Updates on Android

The APK from GitHub updates itself from the same
[releases](https://github.com/iliyasone/ciao/releases) as the desktop app. Each
time you open the Ciao screen (at most every 4 hours) it checks for a newer
version; when there is one, a card at the top offers *Update to X* and *What's
new*. To check by hand, tap *Check* next to the version under *About*.

*Update* downloads the APK and hands it to Android, which asks you to confirm and
installs it over the old one; your settings stay. The first time, Android asks you
to let Ciao install apps (*Install unknown apps*); turn it on and come back, and
the update continues. Nothing is downloaded until you tap *Update*. Android only
accepts an update signed with the same key, so a tampered APK is refused.
Installing a newer APK by hand works too.

## Sync

Sign in with Google (*Settings → Sync* on the desktop, *Sync with Google* on
Android) and your terms, context and API keys are the same on every device signed
in with that account: on a new device, signing in is all the setup. There is no Ciao server: they're kept in one file,
`ciao-sync.json`, in the hidden app folder of your own Google Drive. Ciao asks
only for that folder (`drive.appdata`, which can't see any other file in your
Drive) and your email address, to show which account is signed in. Google's page
lists Drive access as a box to tick, unticked at first: tick it, or Ciao says it
has no access.

- What syncs: the terms, the context, the API keys (OpenAI and Gemini) and the
  proxy. Nothing else: not the other settings, not the history.
- *Sync API keys* is on by default. The keys sit in the file as they are, so
  anyone who can sign in to your Google account can read them. Turned off on any
  device, it turns off everywhere (the switch syncs too): every device keeps its
  own keys and proxy, and the next sync removes them from Drive. The proxy goes
  with the keys, since its password is a secret too. A key from
  `OPENAI_API_KEY` / `GEMINI_API_KEY` is never synced, only one saved in Settings.
- When: right after you change them, when you come back to the settings window
  (the app on Android), every 5 minutes on the desktop, and on Android when the
  keyboard shows up, at most every 10 minutes.
- Merging: each device remembers when every term was added or removed. A term
  added on one device survives a save on another, and a removed one doesn't come
  back. For the context, each key, the proxy and the switch, the later edit wins. Each device keeps that history in
  `sync-state.json` (desktop) or its preferences (Android).
- Signing out stops syncing on that device and keeps the terms there; the other
  devices stay signed in. To take Ciao's access away everywhere, remove it from
  [your Google account's third-party connections](https://myaccount.google.com/connections);
  to delete the file too, remove Ciao's data in
  [Google Drive → Settings → Manage apps](https://drive.google.com/drive/settings).

Privacy policy: [sayciao.vercel.app/privacy.html](https://sayciao.vercel.app/privacy.html).
The Google Cloud project is `ciao-510802`. The desktop app gets its OAuth client
at build time from `CIAO_GOOGLE_CLIENT_ID` and `CIAO_GOOGLE_CLIENT_SECRET`
(GitHub secrets in CI); built without them, it has no *Sync* card. The Android
app needs nothing: Google knows it by its package name and signing key, so a
build signed with another key can't sign in.

## Where things are stored

Everything is under `%APPDATA%\Ciao` on Windows, `~/Library/Application Support/Ciao`
on macOS and `~/.config/Ciao` on Linux:

- `state.json` — whether Ciao is recording right now, and hands-free:
  `{"recording": true, "handsFree": true, "pid": 1234}`, written whole whenever that
  changes and set to not recording when Ciao quits. Other apps may read it
  (TrackpadClicks makes a single click stop a hands-free dictation).
- `config.json` — settings. Most of them are edited in the app. An edit to the file
  while Ciao runs is picked up within 2 s, instead of being overwritten by Ciao's next save.
- `openai-key.txt`, `gemini-key.txt` — the API keys.
- `history\<id>\` — one folder per dictation, holding `audio.wav` and
  `entry.json` (transcripts, timings, cost, where it was pasted). The `<id>`
  starts with the UTC start time, `YYYYMMDD-HHMMSS`. The **Folder** button in the
  history window opens it.
- `ciao.log` — the app log, with the warnings and errors of its windows (a crash or hang of one too).
- `telemetry-id` — the random install id for [anonymous usage counts](#telemetry).
- `google-account.json` — the Google account for [sync](#sync): its email and
  refresh token, encrypted with the system keychain where there is one.
- `sync-state.json` — every term change this device knows, for merging.

Recordings and transcripts stay on your machine. Audio leaves it only to be
transcribed by OpenAI or Google, whichever you chose.

## Telemetry

Ciao sends anonymous usage counts to [PostHog](https://posthog.com) (EU cloud), so
we can see how many people use it. Two events (Android sends the same ones, with
`os` `android`, `trigger` `bubble` and no `target_app`; Android adds `device`, the
phone's maker and model, to each):

- `app_started`: app version, OS version, CPU architecture, the transcription
  service (`provider`: `openai`, `gemini`, `nemotron`, `chatgpt` or `local`), and whether its API key (for ChatGPT: a sign-in; tinyasr always has one) is set and the
  wake word and paragraph layout are on.
- `dictation`, once per dictation kept in the history:
  - how it ended: `outcome` (pasted, clipboard, empty, failed, cancelled) and
    `transcribed_by` (`live`; `file` when the live transcript failed and the saved
    audio was sent instead; `none` when nothing was transcribed, as on Esc);
  - how it was driven: `trigger` (the key or button that started it, such as
    `RControlKey` or `MButton`, `wake_word`, or `pill` for a click on it), `ended_by` (release, press,
    `stop_phrase`, escape, `mic_error`) and `hands_free`;
  - who transcribed it: `provider` (`openai`, `gemini`, `nemotron`, `chatgpt` or `local`);
  - time and money: `duration_s`, `silence_skipped_s` (of it, the long silence
    the provider wasn't sent), `voice_onset_ms` (not for wake-word starts, whose
    audio begins with speech), `first_text_ms`, `final_after_release_ms`,
    `ready_after_release_ms` (from the stop until the text was pasted or put on the
    clipboard, or Ciao gave up with none: how long you waited, including the saved
    audio sent again when the live transcript failed; not for cancelled dictations, nor
    on the desktop for a microphone failure before the stop) and `cost_usd`;
  - where the text went: `target_app`, the kind of app it was meant for, from a
    closed list in [`src/core/apps.ts`](src/core/apps.ts) (`t3code`, `vscode`,
    `terminal`, `browser`, `telegram`, …). Any program not on the list is sent as
    `other`, never by name. When the text could not be pasted,
    `paste_miss` says why: `focus-changed`, `no-target`, `auto-paste-off`,
    `no-permission` (macOS: Ciao has no Accessibility permission), `not-t3`,
    `no-field` and `not-in-field` (T3 mode: T3 Code wasn't in front, no chat box was
    focused, or the text didn't show up in it), or `no-helper` / `timeout` / `unknown` when the input helper
    failed. On `focus-changed` and `not-t3` there is also `switched_to_app` (the app
    in front instead, same list); on `focus-changed` also `target_closed` and
    `target_on_other_desktop` (true when you switched to another
    virtual desktop; absent when Windows can't tell). `target_moved` is true when
    the window in front at the end was another one than at the start (the text
    then goes to the one at the end), unless it is T3 Code that T3 mode brought
    forward.

Each event carries a random install id from `telemetry-id` in the [data folder](#where-things-are-stored). It is
not derived from your machine or accounts. No text, audio, window titles, prompts,
terms or API keys are ever sent. PostHog keeps no person profiles for these events, does
not look up a location from your IP address, and the project discards IP addresses.

To turn it off, use *Settings → About → Anonymous usage stats* (*Настройки → О приложении → Анонимная статистика* in Russian), or set
`CIAO_TELEMETRY=0`. An unpackaged dev run (`electron .`) sends nothing unless
`CIAO_TELEMETRY=1`. `CIAO_POSTHOG_KEY` and `CIAO_POSTHOG_HOST`
point it at your own PostHog project.

## Development

### Releasing

Every release ships all the apps under one version, the one in `package.json`
(the Android build reads it from there too):

1. Merge everything that goes in into `main` and wait for CI to pass.
2. On `main`, run `npm version 0.5.0 -m "Release %s" && git push --follow-tags`.
   `npm version` bumps `package.json` and `package-lock.json`, commits
   "Release 0.5.0" and tags `v0.5.0`; pushing the tag starts the release.
3. Watch the *Release* run. When it is green, the release is published. Its notes
   are generated from the merged PRs; edit them on GitHub if a platform needs a
   word of its own.

[`release.yml`](.github/workflows/release.yml) creates a draft GitHub release, then
four jobs upload into it at the same time:

| Job | Runner | Files |
| --- | --- | --- |
| `windows` | Windows | `Ciao-Setup-<version>.exe`, its `.blockmap`, `latest.yml` |
| `mac` | macOS | `Ciao-<version>-{arm64,x64}.dmg`, `.zip`s, their `.blockmap`s, `latest-mac.yml` |
| `linux` | Ubuntu | `Ciao-<version>.AppImage`, `Ciao-<version>.deb`, `latest-linux.yml` |
| `android` | Ubuntu | `Ciao-<version>.apk` |

Installed desktop copies check `latest.yml` / `latest-mac.yml` / `latest-linux.yml`
of the latest published release, so the draft is published only after all four jobs
succeed.
If one fails, rerun the failed jobs: they fill the same draft.

- The tag must equal `v` + the `package.json` version, or the workflow fails.
- The APK is signed with the release key from the repository secrets
  (`CIAO_KEYSTORE_BASE64`, `CIAO_KEYSTORE_PASSWORD`, `CIAO_KEY_ALIAS`,
  `CIAO_KEY_PASSWORD`). Every release must be signed with that key, or Android
  refuses to install it over the previous one.

[`ci.yml`](.github/workflows/ci.yml) builds the same installer, disk images,
AppImage, `.deb` and APK on every PR and attaches them to the run as artifacts. On
macOS it also checks that the input helper answers and that the packaged app is
signed and starts.

### Testing without speaking

While Ciao is running, run `Ciao.exe --replay=C:\path\to\clip.wav`. The clip plays
through the live pipeline in real time: it shows in the card and is saved to the
history, but nothing is pasted. Make a compatible clip with:

```sh
ffmpeg -i input.m4a -ar 24000 -ac 1 -sample_fmt s16 clip.wav
```

### How it works

```
mic ─► AudioWorklet (24 kHz PCM16, 40 ms chunks)            overlay renderer
          │
          ▼
       main process ──► history/<id>/audio.wav              written first, always
          │
          └──► OpenAI Realtime, gpt-live-transcribe, or Gemini Live,
               gemini-3.5-transcribe-live (WebSocket, opened in advance)
                  │ transcript deltas ──► overlay card (live text)
                  │ on key release: commit ──► final transcript
                  ▼
       Ciao.Input ──► Ctrl+V (⌘V) into the window that was active at the start
```

- A WebSocket session is kept open in reserve, because opening one takes up to a
  second and speech would otherwise start streaming late. An idle session costs
  nothing.
- Gemini sends a guess of the whole text so far, revised as you speak, rather than
  new words only; the card fades in whatever changed. Its voice detection is off,
  so a pause to think doesn't end the dictation: the key decides.
- If the final transcript does not arrive, the saved WAV is sent to
  `gpt-transcribe` (or `gemini-3.5-transcribe`) instead.
- `Ciao.Input` is a tiny native helper: .NET on Windows, Swift on macOS. It
  installs a low-level keyboard and mouse hook (an event tap on macOS), so it can
  see Right Ctrl being held and, when Esc cancels dictations, swallow Esc (the
  focused app never receives it).
  It also reports the foreground window and injects Ctrl+V. It talks to the
  Electron app over stdin/stdout, one JSON object per line; both helpers speak the
  same protocol (`src/main/input.ts`).

### Project layout

- `src/core/` — platform-neutral TypeScript with no Electron or Node imports: the
  live transcription sessions (`realtime.ts` for OpenAI, `gemini.ts` for Gemini,
  `nemotron.ts` for Nemotron on .wave, `chatgpt.ts` for ChatGPT and `local.ts` for tinyasr's helper,
  `providers.ts` for which models each uses, `proxy.ts` for reading a proxy address),
  PCM/WAV helpers, `silence.ts` (which silence isn't sent), prices, `usage.ts` (the Usage tab's sums), shared types,
  and `corrections.ts`, which finds the words worth learning in a corrected text. It is
  meant to be reused as-is by other shells (a T3 Code integration, mobile).
- `src/main/` — the Electron main process:
  - `dictation.ts` — the hotkey state machine and the pipeline;
  - `history.ts` — storage and crash recovery;
  - `transcribe.ts` — live and file transcription; `chatgpt.ts` — signing in to ChatGPT and renewing its token; `proxy.ts` — the proxy its
    requests go through; `local.ts` — starts tinyasr's helper;
  - `paste.ts` — clipboard-preserving paste;
  - `input.ts` — talks to the keyboard and paste helper of the system;
  - `corrections.ts` — watches the field a dictation went into for corrections;
  - `overlayWindow.ts` — the window of the pill and the card;
  - `updater.ts` — updates from GitHub Releases;
  - `sync.ts` — Google sign-in and syncing through Drive; the merging is in
    `src/core/sync.ts`.
- `src/renderer/` — React 19 + Tailwind 4:
  - `overlay/` — the pill, the live card, the word suggestions and microphone capture;
  - `history/` — the history, usage and settings window;
  - `mic.ts` — the connected microphones and opening the one chosen in Settings.
- `src/preload/` — the IPC bridge exposed to the renderer as `window.ciao`.
- `native/win-input/` — the Windows keyboard and paste helper (C#); it also reads
  the focused field through UI Automation (`FieldReader.cs`) and pauses the music
  through the system media sessions (`Media.cs`).
- `src/linux-input/` — the Linux one, with the same protocol: evdev for the keys,
  X11 (libX11/libXtst through koffi) for the active window, bringing an app forward
  (`_NET_ACTIVE_WINDOW`), Ctrl+V and Enter, uinput for
  Ctrl+V on Wayland, AT-SPI (libatspi) for the focused field, and MPRIS over D-Bus
  for pausing the music (`media.ts`). Electron runs it as plain Node.
- `native/mac-input/` — the macOS one (Swift), same protocol: an event tap for
  the keys, the frontmost app, bringing an app forward (Launch Services), ⌘V and
  Return, the Accessibility API for the focused field, and
  AppleScript to pause Music and Spotify.
- `native/asr/` — the on-device recognizer (Rust, GPL-3.0-or-later): tinyasr behind
  Ciao's audio format (24 kHz PCM16 in, resampled to 16 kHz) as a library, run on
  the desktop as the `ciao-asr` helper process (its protocol is at the top of
  `src/main.rs`) and on Android over JNI. `scripts/build-asr.mjs` builds the
  helper and fetches the model files into `build/tinyasr` (shipped as
  `resources/tinyasr`), pinned to the same tinyasr commit as `Cargo.toml`.
- `assets/icon.svg` — the icon. `scripts/build-icons.sh` renders the PNG, ICO and
  tray icons from it; don't edit those by hand.
- `site/` — the landing page, [sayciao.vercel.app](https://sayciao.vercel.app), and
  `privacy.html`, the privacy policy Google's sign-in screen links to: static
  HTML, deployed with `vercel deploy --prod` from `site/`. Its card
  demo is also the GIF at the top of this README: `node site/record-demo.mjs`
  re-records `assets/demo-*.gif`.

- `android/` — the Android app (Kotlin; its dependencies are OkHttp and Google
  Play services' sign-in):
  - `CiaoService.kt` — the accessibility service: the icon over the keyboard
    (`Spring.kt` moves it), the dictation pipeline, typing into the field;
  - `CardView.kt` — the live card;
  - `MainActivity.kt` — the settings; `SetupActivity.kt` — the setup steps and
    the check of what the service sees (`Diag.kt`); `Kit.kt` — the rows, cards,
    switches and selects both are built from; `Editors.kt` — the service, key
    and proxy fields both share; `KeyCheck.kt` — the key check, as `checkKey` in
    `src/main/transcribe.ts`; `Background.kt` — battery optimization and the
    phone makers' app launch screens;
  - `RecordingService.kt` — the foreground service and notification of a
    running dictation; `Recovery.kt` — transcribes dictations cut off by a kill;
  - `History.kt`, `HistoryActivity.kt` — the history, stored as on the desktop
    (`src/main/history.ts`), one folder per dictation, and its screen;
    `Usage.kt`, `UsageActivity.kt` — the Usage screen, as `src/core/usage.ts`
    and `src/renderer/history/UsagePanel.tsx`;
    `Telemetry.kt` — the usage counts of `src/main/telemetry.ts`; `Ui.kt` — the
    interface language and theme; `PasteLastTile.kt` — *Paste last*;
    `Retry.kt` — its *More accurate* and *Live*, as `retry` in `src/main/main.ts`
    and `transcribeLive` in `src/main/transcribe.ts`; `Player.kt` plays a recording;
  - `Realtime.kt`, `Gemini.kt`, `Nemotron.kt`, `ChatGPT.kt`, `FileTranscriber.kt`,
    `KeyCheck.kt` — the same calls to OpenAI, Gemini, Nemotron and ChatGPT as
    `src/core/realtime.ts`, `src/core/gemini.ts`, `src/core/nemotron.ts`,
    `src/core/chatgpt.ts` and `src/main/transcribe.ts` (`ChatGPT.kt` also signs in
    and renews the token, as `src/main/chatgpt.ts`); `LocalAsr.kt` — tinyasr, the
    port of `src/core/local.ts` around `native/asr/src/android.rs` (JNI; Gradle
    builds the library with the NDK and ships the models as uncompressed assets,
    read straight from the APK); `ProviderParityTest` checks
    every service in `src/core/providers.ts` is there; `Proxy.kt` — the port of `src/core/proxy.ts` and
    `src/main/proxy.ts`, whose test holds the TypeScript outputs;
    `SilenceGate.kt` — the port of `src/core/silence.ts`, with the same kind of test; `Revision.kt` — the port of `src/core/revision.ts`,
    whose test holds its TypeScript outputs;
  - `Updater.kt` — updates from GitHub Releases through Android's package
    installer, like `src/main/updater.ts`;
  - `LiveLayout.kt`, `VoiceCommands.kt` — ports of `src/core/liveLayout.ts` and
    `src/core/voiceCommands.ts`. Their unit test holds the TypeScript outputs, so
    change both together;
  - `Sync.kt` — the port of `src/core/sync.ts`, with the same kind of test;
    `GoogleSync.kt` — sign-in and the Drive calls of `src/main/sync.ts`;
  - `Corrections.kt` — the port of `src/core/corrections.ts`, with the same kind
    of test; `SuggestionView.kt` — the card offering a corrected word for the terms.

`npm run typecheck` checks the desktop app. For Android you need JDK 17, the
Android SDK (platform 35) with NDK 28.2.13676358, Rust (`rustup`, `cargo`; the
build adds the Android targets) and the network on the first build (tinyasr's
model files); `cd android && ./gradlew assembleRelease` builds
`app/build/outputs/apk/release/Ciao-<version>-release.apk`, and
`./gradlew testReleaseUnitTest` runs the tests. Without
`android/keystore.properties` (`storeFile`, `storePassword`, `keyAlias`,
`keyPassword`) the APK is signed with your debug key.

## Roadmap

- Built-in dictation and read-aloud in [T3 Code](https://github.com/pingdotgg/t3code).
  The stack is the same (Electron, React, Tailwind, Vite), so the UI and the core
  can move into it.
- The wake word and signed, self-installing updates on macOS
  ([#4](https://github.com/iliyasone/ciao/issues/4)).

## License

Ciao's own code is MIT. The builds include tinyasr (GPL-3.0-or-later, its model
files too), and `native/asr`, which links it, is GPL-3.0-or-later, so the
installers and the APK as a whole are distributed under the GPL-3.0-or-later; its
text ships with them (`resources/tinyasr/LICENSE` on the desktop).
