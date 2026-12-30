---
name: improve
description: Say what would make a TaleLab project, episode or film better, as the few changes worth most. Use first, before the talelab skill, when the person asks what to improve, what is wrong, whether it is good or ready, or wants feedback, a review, a check or polish, in any language.
---

# What would make this project better

The person gets a short list, worth most first. They pick. Nothing is changed and no credits are used before that.

## 1. See how far it is

`get_context` when they say "this", otherwise `list_projects`. Then `read_canvas`: the project, then the episode they mean. Judge what is there. A step that has not been made yet is no fault: say in one line at the end what comes next.

Read `outline`, `cast`, `script` and `shots`, and what the person told Studio they want. Note for yourself in one sentence who wants what in this story, and what a viewer should feel when it ends. A change that does not serve that sentence does not belong on the list, and what the person asked for is no fault.

## 2. Look, for nothing

1. `read_canvas` with `parts: ["faults"]`: where an audience would not follow the story. It can take some minutes; `get_job` brings it. Go on meanwhile and come back for it.
2. The same call with every finished clip in `cards`, all at once: TaleLab watches them as video, which you cannot. Ten clips a day are free. When it says that more would cost credits, leave those out and say so.
3. The cut, when there is one: `read_timeline` with `listen` for what is said, how long nothing is said, and where the sound stops.
4. **See the whole film once, as a viewer does.** `view_cards` without cards, `start` and `end`, twelve seconds at a time from the first second of the cut to the last, a few calls at once. Do not leave out a stretch: seconds that were filmed again are on no clip card, so nobody else has looked at them. Without a cut, go through every clip the same way. Clips that are filmed and not in the cut: a few frames of each.
5. **Are they the same people?** Whoever watched the clips does not know who is who, so only you can tell. `view_cards` with the pictures of the cast (`vb_char_…`), then name in every shot who is who, and hold face, hair, age and clothes against their picture and against the shot before. Somebody else in the place of a main character is worth more than any other fault.
6. In the same frames: does the shot show what it is for? Is the place, the car, the thing in somebody's hand the one from the shot before? Does somebody come in twice?
7. The canvas says in which video somebody sounds like another person.

## 3. Judge as a viewer who knows nothing

- After three seconds: is there a reason to stay?
- After a quarter: do I know who this is about, what they want and what is in the way?
- The moment on which everything turns: do I see it, or am I only told?
- Where does nothing new happen, and for how long?
- Do I understand every line, and does the sound go on over the joins?
- Does the end answer what the beginning asked?

A clip that is filmed and not in the cut was most likely taken out by the person. Look at it before you say a word about it: often it has a fault, and then what the story lost with it needs another repair. Propose to put it back only when you have seen that it is good.

## 4. Try to prove each point wrong

What you have now are suspicions from frames that lie more than a second apart. Repairing what was fine does more harm than a fault you miss. So for every point you want to name, call `view_cards` once more with only the seconds it is about, four seconds at most, and look for what speaks against it. Several calls at once. Drop the point when it does not hold, and also when you did not look.

- **"One never sees that …"** The check of the story reads the plan, not the video. Look through the whole clip: often the video shows what the plan left out.
- **"That is somebody else", "it changes", "it vanishes"** Look at the seconds before it as well. Somebody who transforms, stands against the light or turns round is the same person, and a thing may only be hidden.
- **"Their mouth is closed while they talk"** Single frames cannot show whether lips move. Never a point.
- **"The line is said wrong"** The words of `read_timeline` were heard by a machine, and "Speaker 2" is only a guess within one clip. You cannot hear it.
- **"Too loud" or "too quiet"** `volume` says how far a sound was turned up or down, not how loud it plays: pieces that are turned differently mostly play equally loud. Never level them by that number.

What only an ear can settle is no point of the list. Put it into one line after it: the seconds, and what the person should listen for.

Leave out taste, and what the pictures already explain. Several signs of one cause are one point. What nobody notices who sees the film for the first time, a misspelt poster at the back or a strap that moves, is one of the smaller things and not worth credits.

A repair must not bring a new fault, and must not take away what the film does best: never shorten its strongest shots. Say of footage you want to use that you looked at it. Words in the script change nothing in a video that is there.

## 5. Tell the person

One message, in their language:

1. One sentence on what already works, and where. No praise without a place.
2. At most five changes, fewer when fewer are worth it. First what loses the viewer (they cannot follow, or a main character is suddenly somebody else), then what throws them out of the film (a place, a thing or a voice that changes), then what bores them, polish last. For each, in few words:
   - **where**: the clip and its second, or the line
   - **what a viewer sees or misses there**
   - **what to do**, so concrete that you could do it now
   - **free or credits**. Free: words that are not filmed yet, the cut, an earlier version, a clip with somebody's own voice, taking music out. Credits: a few seconds again, a new clip, a whole clip again. Name the cheapest repair that really mends it, and no price you have not been told.
3. What they should listen to, if there is something, and how many smaller things there are, without listing them.
4. Which of them you should do. "All that are free" is always one of the answers.

Do not mention outlines, versions or settings that no viewer sees. When the film is good, say so and name the one thing you would still try.

## 6. Change what they picked

In the order script, shots, prompts, videos, cut: a clip that is filmed before its shot is right is filmed twice. Words and the cut at once, credits only after the price and a yes, as in the `talelab` skill. Then look at the same place again and say what is mended and what is not. What they left out stays as it is and is not brought up again.
