# Third packet, 2:07 a.m., essay due at nine — a 2-star review from inside the packet

[![make.fun bounty](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)
[![rank](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/bmbngn/makefun-noodles-yelp/rank.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)
[![reward](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/bmbngn/makefun-noodles-yelp/reward.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27)

Entry for the make.fun bounty
[Your Instant Noodles' One-Line Yelp Review of Your Life Choices](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27):
one line of at most 199 characters, spoken by a single pack of instant
noodles rating the person who keeps boiling it at 2am, written by a program
to `/output/entry.txt` and judged pairwise on voice, specificity, wit and
how cleanly the joke lands.

## The line (169 of 199 characters)

> Two stars: at 2:07 a.m., third packet this week, he read my three-minute
> instructions twice and his essay brief — due at nine — never. I'm his only
> completed assignment.

## Design

The judge weighs, in order: Yelp review from one packet with the star rating
worked into the voice; first person from inside the packet; sharp detail
from that night; a fresh angle over a stock gag; one payoff that follows
from the setup. The line is built to that order:

- **Rating in voice.** "Two stars:" opens the review the way a Yelp review
  opens, in the packet's own words rather than as a label.
- **Inside the packet.** The speaker is the noodles ("my three-minute
  instructions", "I'm his only completed assignment"); there is no human
  narrator.
- **That night, exactly.** 2:07 a.m. (not a round "2 a.m."), the third packet
  this week, an essay due at nine — three concrete facts, no prop pile-up.
- **Fresh angle.** Instead of the obvious "emergency food became the meal
  plan" turn, the complaint is misdirected diligence: he studied the
  packet's instructions twice and the essay brief never.
- **One caused payoff.** Because he followed the packet and ignored the
  brief, the noodles literally are his only completed assignment. The
  funniest clause is a consequence of the setup, and it gets its own
  sentence so it lands clean inside the limit.

The line was chosen from 34 scored candidates with a revision pass on the
winner (rating format, clause ordering, and cutting an unwashed-mug detail
that competed with the payoff).

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

`main.py` creates `/output` if needed and writes the single UTF-8 line
(169 characters, no trailing newline) to `/output/entry.txt`.

## License

MIT — see [LICENSE](LICENSE).
