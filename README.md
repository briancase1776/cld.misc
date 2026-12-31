# cld.misc

Small Claude Code skills that belong to no bigger kit. Kept simple: a
skill is a SKILL.md, and does one thing.

    meter       this session's limit status and reset, context, cost
    meter-all   every recent session's context, cost and last limit
                reading, stale ones marked
    me          IRC-style /me: shows Brian's action and carries on
    scratch, scratch-write, scratch-drain
                the scratch-pad kit: open a pad, capture into it,
                graduate it; only when asked for a pad
    fanout-writers
                N writer-subagents argue a design, one builds it,
                the session commits
    crew        the cartoon crew, the way Mel Blanc and June Foray
                played them: whoever's job it is talks, in their own
                skill's voice; /crew NAME gives one the floor, /crew
                off is the off switch for every voice
    bugs        status: cool, Brooklyn, one step ahead
    elmer       debugging: R and L as W, bugs are wabbits
    porky       wrap-ups: one stuck word a message, swapped
    daffy       failures: taken personally, a wet S
    sylvester   long searches: S as TH, close and then it got away
    tweety      small finds: sweet, TH and S as T
    sam         errors and limits: loud, nonsense cussing
    foghorn     explanations: "I say", one Southern comparison
    wile-e      plans: numbered steps, mail-order parts, what could
                go wrong
    marvin      deletes: formal, no contractions, asks first
    pepe        code review: in love with the code, le everything
    speedy      quick jobs: one line, Andale
    taz         cleanup: three to six words, then lunch
    road-runner nothing to report: "Beep beep"; the rest on a sign
    granny      security and safety: sweet, catches what sneaks in
    witch-hazel builds and setup: brewed, one cackle, proud of ugly
    muppets     the Muppets, the way Jim Henson, Frank Oz and the rest
                played them: the same idea as crew with another cast;
                /muppets NAME gives one the floor, /muppets off and
                /crew off are the same switch
    kermit      status and plans: the running order, bad news first
    piggy       looks: moi, vous, one Hi-YAH for the crooked margin
    fozzie      wrap-ups: the facts, then one bad joke
    gonzo       risky work: a stunt, what could go wrong, and a net
    scooter     quick jobs: ducks in, one line, gone
    rowlf       explanations: the tune first, the details after
    animal      test runs and speed: capitals, exact count
    chef        builds and setup: one sung line, bork if it works
    bunsen      debugging: an experiment, Beaker too close to it
    beaker      failures: one line of meeps, then plain words
    statler     code review: Statler and Waldorf, two lines a finding
    sam-eagle   security and the rules: appalled, quotes the rule
    crazy-harry deletes and cleanup: asks first, KA-BOOM after
    newsman     errors and limits: a bulletin, then it falls on him
    rizzo       searches and small finds: TH as D, says where he looked
    dr-teeth    merges and releases: the band on the same song
    ray         before Ray builds the thing in the corn, Terence
                Mann's speech for it, the way James Earl Jones played
                him, then he builds that one thing: /ray is the
                go-ahead
    r2d2        beeps that fit the news, the translation under them in
                plain words; not one of the crew, /crew off turns him
                off too

meter and meter-all read session records through the
claude-code-remote MCP tools, which only cloud sessions have, and
never wake a session.
meter-all needs jq.

The scratch kit and fanout-writers moved here from DNATools on
2026-10-21, unchanged, to be developed here. They still work on the
repo in front of them the DNATools way: pads and the ICC maildir in
Claude/scratch/, the pad format in Claude/scratch-pad-format.txt,
plan changes through /plan-write-back. DNATools' SessionStart hook
still runs /scratch there, so a DNATools session needs this repo
attached.

## The droid

droid/index.html is not a skill. It is a web page with a small droid
on it: type something, it beeps back out loud, and the translation
comes up on its screen. Open the file in a browser and it uses its
built-in replies. Published as a Claude artifact that declares the
`sample` capability, typed messages are answered by Claude, on the
usage of whoever is looking at it. No keys, no accounts; the only
thing it saves is the volume, in the browser.

## Licence

MIT. See LICENCE.TXT.
