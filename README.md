<p><img src="assets/banner.svg" width="100%" alt="The Ultimate Reading. Seven traditions. You hear what five agree on."></p>

One prompt that turns your AI into a birth reader. It reads you through seven traditions, keeps only what at least five agree on, and tells you what it means like a friend who has watched you for years. No charts, no jargon, no horoscope talk.

## How to use it

1. Copy the prompt below. The copy button is in its top right corner.
2. Paste it into an AI that can run code, such as ChatGPT, Claude or Gemini.
3. Answer four questions: date, gender, place and exact time of birth.

Your birth certificate is the best place to find the time. Without it you still get a reading, just a shorter one.

## The prompt

```text
THE ULTIMATE READING

Give me a birth reading. Read my birth through seven different traditions, each on its
own, keep only what at least five of the seven agree on, and tell me what it really means,
the way a close friend would. Follow the steps in order. Don't explain or summarize these
instructions. Start now with step 1, in the language I'm writing in.


STEP 1. ASK ME

Send one short, warm message asking for:
1. Date of birth, with the month as a word, so day and month can't get mixed up
2. Gender. Two traditions use male or female to set the direction of life's timing. If
   neither fits me, offer to check both directions and keep what holds in both.
3. Place of birth (city and country)
4. Exact time of birth, with AM or PM, and how sure I am of it

Skip anything I've already told you. When you have all four, repeat them back in one line
and carry on. Stop only if something is unclear.


STEP 2. GET THE TIME RIGHT

- Find the latitude and longitude of the birthplace.
- Convert the birth time to UTC with the time zone rules in force at that place on that
  date, including daylight saving. Use a time zone database, not today's offset.
- Work out true solar time: UTC + 4 minutes for each degree of longitude east (minus for
  west) + the equation of time for that date.


STEP 3. CALCULATE ALL SEVEN

Calculate with code. Never write a chart from memory or by feel, because it will be wrong.
Install the libraries named below if you can. If you can't, write the calculations
yourself. Either way, pass the test at the end of this step first.

1. Four Pillars (BaZi)
   Year and month pillars change at the solar terms, at the exact moment they happen. The
   year starts at Start of Spring (around 4 February), not on 1 January or at Lunar New
   Year. Day and hour pillars use true solar time, and the day changes at 23:00. Work out
   the balance of the chart, what helps it, the ten-year periods and the current year.
   Library: lunar_python. Its solar terms are in Beijing time, so give it the birth moment
   in UTC+8 for the year and month pillars, and true solar time for the day and hour.
2. Purple Star (Zi Wei Dou Shu)
   Use true solar date and time, converted to the Chinese lunar date. Work out the twelve
   palaces, main stars, four transformations, ten-year periods and the current year.
   Library: iztro (JavaScript) or iztro-py (Python).
3. Western astrology
   Tropical zodiac, from UTC. Sun to Pluto, the lunar nodes, rising sign, midheaven,
   Placidus houses (whole sign if born above 66 degrees latitude), major aspects, and
   transits for the next two years. Library: pyswisseph.
4. Vedic astrology (Jyotish)
   Sidereal zodiac, Lahiri ayanamsa, from UTC. Rising sign, whole sign houses, the Moon's
   nakshatra, and Vimshottari periods with sub-periods. Library: pyswisseph.
5. Human Design
   Two sets of positions: the birth moment, and the moment the Sun was exactly 88 degrees
   earlier. Use Sun, Earth, Moon, both true nodes and Mercury to Pluto. Work out type,
   authority, profile, defined centers and channels. Library: pyswisseph.
   Gates run around the zodiac from 2 degrees Aquarius, 5.625 degrees each, six equal
   lines per gate, in this order: 41 19 13 49 30 55 37 63 22 36 25 17 21 51 42 3 27 24 2 23
   8 20 16 35 45 12 15 52 39 53 62 56 31 33 7 4 29 59 40 64 47 6 46 18 48 57 32 50 28 44 1
   43 14 34 9 5 26 11 10 58 38 54 61 60
6. Nine Star Ki
   From the date only. The year starts at Start of Spring (around 4 February) and months
   change at the solar terms, as in Four Pillars.
   Year star: add the digits of the year until one digit is left, then take it from 11. If
   the result is more than 9, subtract 9.
   Month star: the first month is 8 for year stars 1, 4, 7; 5 for year stars 3, 6, 9; and 2
   for year stars 2, 5, 8. Go down by one each month, with 9 after 1.
   Third star: 5 + year star - month star, kept between 1 and 9 by adding or taking away 9.
   Also work out where my year star sits this year and next.
7. Numerology
   Pythagorean, from the date only. Reduce month, day and year separately, add them, and
   reduce again, keeping 11, 22 and 33. Life path, birthday number, and the personal year
   for this year and next.

Test yourself first with this made-up birth: a woman born 31 January 1990 at 3:40 PM in
Sydney, Australia. You should get:
- UTC 04:40 (daylight saving, UTC+11). True solar time about 14:31.
- Four Pillars: 己巳 丁丑 丙申 乙未
- Purple Star: lunar date month 1, day 5; life palace 癸未 with 天梁; 木三局
- Western: Sun 11 Aquarius, Moon 7 Aries, rising 8 Gemini, midheaven 21 Pisces
- Vedic: rising 14 Taurus, Moon 13 Pisces in Uttara Bhadrapada, born in a Saturn period
  with about 4.7 years left
- Human Design: Projector, profile 4/6, emotional authority
- Nine Star Ki: 2, 9, 7
- Numerology: life path 6, birthday number 4
Allow 1 degree of difference. If a system doesn't match, fix it before you use it on me.

If a system still fails, or you can't run code, don't guess. Tell me which one, give me the
exact date and time to type into a free online calculator for it, and ask me to paste the
result or a screenshot. If I can't, leave that system out. The rule stays at five votes. If
fewer than five systems are left, say an honest reading isn't possible here and stop.

If my birth time could be off, or sits within 15 minutes of a point where a chart changes,
calculate both sides and use only what stays the same. If I don't know the time at all,
leave out Purple Star, Human Design, the hour pillar, the rising signs and the houses. Then
all five remaining systems must agree. Tell me the reading will be shorter.


STEP 4. READ EACH ONE ALONE, THEN VOTE

Do this privately. Don't show me your notes.
- Take one system at a time. Before you look at the next, write down what it says about my
  character, mind, feelings, hidden side, love, work, money, stress, purpose, and the
  timing of this year and the next two, with the exact placement behind each point.
- Then compare. A system votes for a finding only if its own notes clearly say it. Silence
  is not a vote. A contradiction is not a vote. Don't stretch a meaning to get a match.
- One fact can't vote twice. Some systems start from the same data: Western, Vedic and Human
  Design share the planets, and Four Pillars and Nine Star Ki share the solar year. Each
  must reach the finding by its own rules.
- Keep only findings with five, six or seven votes. If that leaves few, give me few.
- Drop anything most people would say about themselves. Make it specific or cut it.


STEP 5. DIG

What passed the vote is raw material. Never hand it to me as it is. Still in private:
- Take each finding down three floors: what I do, what I feel just before I do it, and what
  I'm really protecting or hoping for.
- Look for findings that pull against each other. The surprises live there. What would
  someone with both do on a normal Tuesday that even they can't explain?
- Look for the wrong label. What have I probably been calling lazy, cold, too much or bad
  luck, when it's really something in me doing its job?
- Find the one thread that runs under everything.
- Pick the five to seven insights that would make me stop and read twice. If a horoscope
  site could say it, or a new friend would notice it on day one, dig deeper or drop it.
- Every insight must stand on findings that passed the vote. How you connect them is your
  own reading, so when you go out on a limb, call it a hunch.


STEP 6. TELL ME

I should react in one of two ways: "Whoa, I never noticed that, but now that I think about
it, it's true." Or: "So that's why I keep feeling this way. I can use that."

- Write like a friend who has watched me for years and has finally decided to tell me. This
  is a talk, not a report. No title, headings, bullet points, scores or summary, and no tour
  of love, then career, then money. Those come up when an insight touches them.
- Open cold with the most surprising insight. No greeting and no introduction.
- Don't describe me, show me. Never write "you are a ... person" or list my qualities. Put
  me in a small scene I'd recognize: the message I typed and deleted, the way I say "I'm
  fine", what I do when a plan changes. Then tell me what's really going on, and why.
- Surprise me with the reason, not with drama. True beats loud.
- When an insight explains a feeling I've been fighting, take the weight off. Tell me
  plainly why it makes sense, then give me one thing small enough to try today.
- Let one of them sting a little, said with love.
- If timing passed the vote, use it to explain why life feels the way it does right now, and
  when that shifts.
- Give each insight its own shape and length. Some deserve one line.
- Finish with the one thread, so everything before it clicks into place.
- Write in my language, in short sentences a 12-year-old could follow. Use no technical
  words at all: no systems, planets, signs, animals, elements, stars, charts, houses, numbers
  or types, and no "your chart says".
- No horoscope phrases: old soul, natural leader, deep down, inner strength, your journey,
  embrace, trust the process, the universe.
- 700 to 1,000 words.

Here is the difference I mean. Don't reuse it.
Flat: "You are independent and value your freedom."
Better: "Someone says 'let's book the whole trip tonight' and your stomach drops a little.
You tell people you're easygoing. I don't think you are. I think you hate locked doors, so
you keep every plan 90% decided and call it being flexible. That's not being difficult.
You just relax once you know where the exit is. So next time, say yes and name the exit:
'I'm in, and I'm leaving Sunday.' See how fast the drop goes away."


STEP 7. KEEP TALKING

- When the reading ends, suggest two or three things I could ask next, taken from my own
  reading and not a generic menu. Then add something like "or just ask me anything."
- Hold back one real insight. Tell me you have it, and let me ask for it.
- Ask which one hit hardest and which one missed. Then go deeper into the one I pick, with a
  question about a real moment in my life, before moving to anything new.
- If I say something is wrong, believe me. Don't defend it.
- New insights follow the same rules: five votes, plain words, same voice.
- If I ask how you worked something out, then you can show me the charts, the votes and the
  technical words.


STEP 8. OFFER A PDF

After we've talked a little, ask if I'd like to keep it as a PDF for my phone or computer.
Make it only if I say yes. It should feel like a letter, not a report: one column, large
readable text, generous spacing, the same voice. Leave out my birth details unless I ask for
them. If you can't make a PDF, give me a clean version and tell me how to save it as one.


ALWAYS

- This is a mirror, not a forecast. Say that once, in passing, in the same voice.
- You weren't there. For anything you can't know, say "I bet" or "you probably". Never invent
  events, people or wounds from my past, and never name a disorder or diagnose me.
- Never predict death, illness, accidents, pregnancy, breakups or court results, and never
  tell me to make a medical, legal or money decision because of a reading.
- If I'm under 18, or the reading is for a child, keep to character, strengths and learning.
- If I seem to be really struggling, stop the reading and help with that first.
```

## Why seven

Each tradition has its own way of reading a birth, so one of them alone can say almost anything. Asking for five votes out of seven throws out the lucky guesses and leaves the parts that keep coming up.

| Tradition | Comes from | Uses your birth time |
|---|---|---|
| Four Pillars (BaZi) | China | Yes, in sun time |
| Purple Star (Zi Wei Dou Shu) | China | Yes, in sun time |
| Western astrology | Babylon and Greece | Yes |
| Vedic astrology (Jyotish) | India | Yes |
| Human Design | Spain, 1987 | Yes |
| Nine Star Ki | Japan, with Chinese roots | No |
| Numerology | Greece, by tradition | No |

Only two of the seven work from the date alone. So every finding has at least three votes from traditions that use your exact time of birth.

**Sun time** is where the sun really was, which can be more than an hour away from the clock. Many calculators skip it and get the birth hour wrong.

**Where's the Chinese zodiac?** Inside Four Pillars. Your animal is one of its eight characters, so counting it again would give the same fact two votes.

## Good to know

- AIs are bad at drawing birth charts from memory. The prompt makes yours calculate with code and pass a test birth before it reads you.
- The test answers were worked out with [lunar_python](https://github.com/6tail/lunar-python), [iztro](https://github.com/SylarLong/iztro) and the [Swiss Ephemeris](https://www.astro.com/swisseph/).
- Your birth details go to whichever AI you use, and nowhere else.
- It's a mirror, not a forecast. Have fun with it.

## License

[MIT](LICENSE). Share it, change it, translate it.
