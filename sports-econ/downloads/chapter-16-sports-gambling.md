# Sports Gambling

How much of a baseball game do you have to fix to cash a bet? If the bet is on who wins, changing one pitch might not do much. If the bet is on whether that pitch is a ball, one pitch is enough.

On December 7, 2026, a federal jury in Brooklyn convicted former Cleveland Guardians closer Emmanuel Clase in a case about wagers on individual pitches. Teammate Luis Ortiz was convicted on a different, narrower basis. We'll come back to what the jury decided and what it did not. The economic question is why a sportsbook would sell a bet on a single pitch in the first place, and how offering that bet changes the choices of people on the field.[^edny2026cleveland][^neumeister2026verdict]

In Chapter 6, broadcasters sold access to an audience. A sportsbook sells another reason to pay attention. That can make a game more enjoyable for a fan who otherwise wouldn't care who wins. It can also give a bettor a financial interest in a player's next move. The difference matters for the fan, the league, and the state deciding what bets to allow.

## Learning Goals

After reading this chapter, you should be able to:

- Explain what spreads, moneylines, totals, props, parlays, and live bets pay on.
- Read American odds and distinguish a bettor's break-even rate from a sportsbook's hold.
- Explain why a sportsbook might change a line or accept uneven wagers.
- Use evidence to evaluate whether betting prices reflect information.
- Distinguish the growth of regulated wagering from the growth of all wagering.
- Explain how certain bets create opportunities for insider abuse, and compare ways to protect athletes, bettors, and the game.

## What Are You Betting On?

Suppose Buffalo is a seven-point favorite against Miami. A fan who says, “I think the Bills will win,” has not answered the same question as a sportsbook asking whether Buffalo will win by *more than seven*. The first question is about the winner. The second is about the winning margin. If Buffalo wins 24–20, a bet on Buffalo to win pays, but a bet on Buffalo against a seven-point spread loses. These numbers are an example, not odds for an upcoming game.

::: quickconcept
**Point Spread**

A **point spread** is a handicap applied to the score for settling a bet. With Buffalo at $-7$, subtract seven points from Buffalo's actual score. With Miami at $+7$, add seven to Miami's score. A whole-number spread can end in a **push**: if Buffalo wins by exactly seven, the stake is returned on either straight spread bet.
:::

A **moneyline** bet is on the winner. A favored team can be the better team and still be a poor bet: the price may require it to win more often than it actually does. A **total**, or over/under, is on the combined score. At a total of 44.5, a 24–20 game goes under. The half point rules out a push on the score.

A **proposition bet**, or **prop**, pays on a particular event or statistic instead of the game result. A prop might ask whether a quarterback will throw for more than 250.5 yards or a pitcher will strike out at least six batters. A pitch-by-pitch market is narrower still. One event can offer many things to bet on, and they do not all carry the same integrity risks.

In a **parlay**, multiple bets, called legs, make up one wager. In the simple case with no pushes or voids, every leg has to win for the parlay to pay. Even if two independent legs each have a 50 percent chance, both win only 25 percent of the time. Two bets in the same game may not be independent: a quarterback having a big passing day may make his team more likely to win. You cannot infer what a parlay should pay just by counting the legs or assuming that each one is independent.

**Live betting** describes *when* the wager is placed, not what it pays on. After kickoff a sportsbook can offer a new moneyline, spread, total, or prop. The new price may reflect a lead, an injury, or simply how little time is left. Live betting also changes the number and pace of decisions a customer can make. Watching one game no longer limits someone to making one decision before kickoff.

### What Do the Odds Mean?

American odds tell you how much you can win *in addition to getting the stake back*. At $-150$, a winning \$150 wager earns \$100. At $+130$, a winning \$100 wager earns \$130. The signs tell you which amount is quoted relative to \$100; they don't tell you how to settle a point spread. At a spread of $-7$ priced at $-110$, seven points is the handicap and \$110 is the stake required to win \$100.

The quoted price tells you how often you would have to win to break even, assuming no pushes. Divide what you lose on a losing bet by the sum of what you lose on a loss and what you win on a win. At $-110$ that is $110/(110+100)$, or about 52.38 percent. It is a **break-even probability**, not necessarily the true chance the bet will win.

<div id="tab:ch16-odds-and-break-even">

**Table 16.1. Three prices and what they require**

| American odds | Stake | Net gain if it wins | Break-even win rate |
| ---: | ---: | ---: | ---: |
| $-150$ | \$150 | \$100 | 60.00% |
| $-110$ | \$110 | \$100 | 52.38% |
| $+130$ | \$100 | \$130 | 43.48% |

Each row describes a separate bet. The thresholds assume no pushes, taxes, or other charges.

</div>

::: sideline
**What Does Being Right Half the Time Buy You?**

Consider a \$110 bet at $-110$. If the two outcomes actually are equally likely, half the time you gain \$100 and half the time you lose \$110. The **expected value** is the average net result implied by those probabilities:

$$
EV = 0.50(100) - 0.50(110) = -5.
$$

That is a \$5 expected loss, not a prediction that the customer will lose exactly \$5 on this bet. Even over many bets, actual results can differ from the average implied by the odds. A person might still pay for the entertainment; that doesn't make the financial return positive.
:::

## How a Sportsbook Makes Money

If both sides of a two-outcome market are priced at $-110$, the two break-even rates add to 104.76 percent. The true probabilities cannot add to more than 100 percent. The difference reflects the margin built into the quoted prices, sometimes called the **vig** or **juice**. But that 4.76 percentage-point excess is not the percentage of stakes that the book will keep.

Suppose the sportsbook takes one \$110 wager on each side. It collects \$220 in total **handle**: the amount staked. With no push, it returns \$210 to the winner, including that bettor's original stake, and nothing to the loser. It keeps \$10. Divide \$10 by \$220 to get **hold**, about 4.55 percent of handle in this example. This is gross betting revenue as a share of handle. Wages, advertising, technology, taxes, and other expenses still have to come out of revenue. In actual reporting, regulators can also treat promotional credits and deductions differently.

What if the book takes ten \$110 bets on Buffalo and only one on Miami? It has \$1,210 of handle. If Buffalo covers, payouts are \$2,100, and the book loses \$890 on this market. If Miami covers, the book pays out \$210 and keeps \$1,000 before costs. At equal chances of covering and no pushes, it expects to keep \$55, but it gets neither a guaranteed \$55 nor a guaranteed profit. The same price margin can be paired with very different risk.

::: keypoint
**A Sportsbook Prices a Bet and Manages Its Exposure**

Balancing the two sides is one way to reduce risk. A sportsbook may also accept an uneven book if it likes the price, can bear the loss, or has other ways to manage exposure. The vig builds an advantage into the quoted terms. It does not make every game profitable.
:::

Economist Steven Levitt studied wagers from an NFL handicapping contest and found behavior inconsistent with a book that always moves its lines to split money evenly. A book that believes customers are paying too much for one side may prefer to take their bets at that price. That does not imply all books behave the same way, or that they're indifferent to how much they might have to pay out. It means earning a margin and managing risk are two different decisions.[^levitt2004gambling]

This is also why a book can retain a larger or smaller share of handle from one period to another without changing the price of a typical spread bet. Different products can carry different margins. And in any given month, it matters which sides win, how much customers staked, and what bets were popular. A national hold figure is the average result across all those wagers, not the price of any one bet.

## What Do Betting Prices Tell Us?

A sportsbook's **opening line** is an early quote. The **closing line** is the last available quote before play begins at that book. Imagine the Bills opening at $-7$, then moving to $-5.5$ after word that a key player will miss the game. At the same payout odds, the smaller handicap makes betting on Buffalo more attractive than it was at $-7$. That is consistent with a downgrade in Buffalo's prospects, but a line move by itself cannot tell you why it happened. A book might have updated its forecast, responded to wagers from customers it considers well informed, reacted to other books' prices, or tried to limit what it stood to lose.

::: quickconcept
**Market Efficiency**

In an informationally efficient betting market, prices incorporate available information quickly enough that you cannot systematically earn more than the cost of betting by using that information alone. That is a claim about what a person could have earned at the prices actually available, not a claim that favorites always win.
:::

Good forecasts do not have to call every game correctly. A set of events forecast at 60 percent should happen about 60 percent of the time, not every time. On the other hand, predicting the winner often isn't the same as beating the prices. A bettor who wins 60 percent of the time at a price requiring 65 percent loses money on average. You need the payout and the win rate to know how the strategy performed.

Does the closing line always give the best forecast? Jay Simon followed prices from four sportsbooks for 3,681 MLB games. The prices were mostly reliable, but the last quote did not always improve on an earlier one. In the sample, line changes also tended to partly reverse, which is consistent with books sometimes moving farther than the new information warranted. That's a counterexample to perfect efficiency, not proof that the same pattern will produce a profit in a new season or at a different book.[^simon2024forecasts]

The chapter on analytics will return to a useful distinction. A bettor can disagree with a price and be right about the probability, then still lose the bet. What matters for evaluating the prediction is how it does over many events. What matters for evaluating the wager is also what the bettor had to pay.

## From a Nevada Market to a National Business

In 2018 the U.S. Supreme Court struck down the Professional and Amateur Sports Protection Act (PASPA) in *Murphy v. NCAA*. The law had largely kept states from authorizing sports betting, with exceptions for existing arrangements. The decision did not enact a national system of sports betting. It removed that federal barrier to state authorization. A state could still say no, allow retail betting only, or also license mobile books.[^scotus2018murphy]

Licensing brings transactions into reported markets. Mobile access also lowers the full price of placing a bet: a customer no longer has to drive to a casino or wait for it to open. Both forces can raise recorded handle. Some customers move a bet they would have placed elsewhere into the legal market; others bet for the first time or bet more often. The legal totals alone don't tell us how much of the growth is new wagering.

<div id="tab:ch16-us-wagering">

**Table 16.2. Selected years in reported U.S. sports betting**

| Year | Handle (billions) | Gross betting revenue (billions) |
| ---: | ---: | ---: |
| 2018 | \$6.6 | \$0.4 |
| 2019 | \$13.0 | \$0.9 |
| 2021 | \$57.2 | \$4.3 |
| 2025 | \$166.9 | \$17.0 |

Rounded benchmarks from American Gaming Association releases on regulated commercial wagering, with state-lottery operations included in the early report where noted. The series does not count all unregulated, informal, or separately reported wagering. The 2025 figures are paired from the February 2026 release.[^aga2020states][^aga2022tracker][^aga2026tracker]

</div>

In 2025 the reported handle was about \$167 billion. The gross revenue was about \$17 billion, or roughly 10 cents per dollar wagered. Neither is a measure of how much money people deposited: if someone stakes \$20, gets it back with winnings, then places another \$20 bet, the two wagers already contribute \$40 to handle. Nor does the \$17 billion tell us sportsbook profit or government tax revenue.

The Super Bowl puts this distinction in a setting students know. Before Super Bowl LX in February 2026, the AGA estimated about **\$1.76 billion in legal wagers on that one game**. That is an industry estimate of stakes, not actual nationwide receipts, the amount the books expected to keep, or a count of informal pools. It gives a sense of the scale possible when one game attracts an unusually broad audience.[^aga2026superbowl]

### Why Leagues Changed Their Minds

In 2021 the NFL announced its first official U.S. sportsbook partnerships, with Caesars, DraftKings, and FanDuel. The league could sell sponsorship rights and access to its marks. The sportsbooks could use a familiar league to reach customers. Earlier chapters make the business reason familiar: a game has value to sponsors because it attracts attention, and an extra reason to keep watching may make that audience more valuable. The deal is evidence of what the NFL and its partners were willing to buy and sell, not a measure of how many extra minutes fans actually watched.[^nfl2021partners]

The league has a second interest. It needs people to believe that athletes, officials, and teams are trying to win within the rules. A book can market a bet on one player's next action. The benefit to the sportsbook comes from that product, but the cost of a scandal can reach people who never bet: the rest of the team, rival clubs, sponsors, and fans. As in Chapter 7, members of a league compete with each other while relying on something they produce in common.

::: sideline
**A Wager or a Contract?**

Some prediction markets list contracts on sports. For example, a contract might pay \$1 if a team wins and nothing otherwise. Someone who pays 60 cents for it has much the same financial exposure as a bettor with a break-even win rate of 60 percent, ignoring fees. On an exchange the price can come from orders to buy and sell; at a sportsbook the book quotes the price and takes the other side. The distinction matters for how the market is organized. It doesn't remove the incentive to influence an event that determines payment.

The legal distinction matters too. In December 2026 the Commodity Futures Trading Commission announced approval of a federal rule for evaluating certain event contracts. Federal and state authority over sports contracts had already been disputed in court. Don't assume that a contract on an exchange is governed by the same rules as a wager at a state-licensed sportsbook, or that every contract is permitted in every state.[^cftc2026contracts]
:::

## Integrity: What Can One Person Change?

A game is played by people whose effort and choices are hard to observe. A manager sees that a pitcher missed the strike zone. The manager cannot always tell whether the pitcher missed accidentally, was trying to get the batter to chase, or wanted to throw a ball for some other reason. This is a **principal–agent problem**: the league and team depend on decisions made by people whose interests may differ from theirs and whose actions they cannot fully monitor.

There are different ways a bet can create a conflict:

- **Outcome manipulation** aims at the winner. The 1919 Black Sox case concerned accusations that White Sox players agreed to lose the World Series in return for money. Eight players were acquitted in court and then banned by Commissioner Kenesaw Mountain Landis. League discipline and a criminal verdict answer different questions.[^mlbdiscipline]
- **Insider betting** can matter without proof that a game was fixed. Pete Rose accepted permanent ineligibility in 1989 after an investigation into his betting while managing the Reds. Even betting on one's own team to win can create a conflict: a manager with a wager today might have a reason to use a tired reliever he would otherwise save for tomorrow. That is a possible incentive, not a claim about a specific decision Rose made. In 2025 MLB announced that permanent ineligibility ends at death, a rule about eligibility that did not erase the underlying conflict.[^mlbdiscipline][^mlb2025ineligibility]
- **Selling nonpublic information** can change who gets a favorable price. Former NBA referee Tim Donaghy pleaded guilty in 2007 in a scheme involving paid betting picks, including on games he officiated, based in part on information accessible through his job. The plea isn't evidence that a particular disputed call was fixed.[^edny2007donaghy]
- **Spot-fixing** targets part of a contest, whether or not the final score changes. The NBA found that Toronto's Jontay Porter disclosed confidential information and limited his participation in a game to influence bets on his performance. The league banned him in April 2024. A bettor did not have to predict which team would win to profit from knowing a player would leave early.[^nba2024porter]

The information and manipulation problems can overlap. A coach who leaks a lineup change gives someone information about a decision. A player who accepts payment to change what happens on the field goes a step further: the bet gives the player a reason to create the very outcome being predicted.

::: casestudy
**The Cleveland Case: How Much Is One Pitch Worth?**

On December 7, 2026, the jury convicted Emmanuel Clase on all four conspiracy counts in his federal case, including conspiracy to influence sporting contests by bribery. Luis Ortiz was convicted of money-laundering conspiracy but acquitted on the other three counts. The verdict was not a sentencing. As of December 8, neither pitcher had been sentenced. The jury's decisions are not interchangeable: Ortiz's conviction was not a conviction for conspiring to rig a pitch.[^edny2026cleveland][^neumeister2026verdict]

Federal prosecutors said bettors coordinated with Clase to wager on pitches he could influence, including whether a pitch would be a ball. According to prosecutors, his co-conspirators won at least \$400,000 in fraudulent wagers tied to the rigged pitches. That figure describes what the bettors won, not what Clase personally received. It is also not necessary to conclude that any particular ballgame's winner changed to understand the harm to the betting market.[^edny2026cleveland]

MLB had already acted in November 2025, after the charges became public and before the verdict. It announced that its authorized gaming operators would cap wagers in pitch-level markets at \$200 and exclude those bets from parlays. It did not eliminate all baseball props. This was a change to the product itself, not just a punishment for a participant.[^mlb2025pitchlimits]

**For discussion:** Suppose you're advising MLB. Would you keep pitch-level bets with limits, ask regulators to prohibit them, or keep the full market and spend more on monitoring? Who gets the benefit of offering the bet, and who bears the cost if trust in games falls? Which outcome would you measure to decide whether your policy worked?
:::

The scale of the bet changes the cost of influencing it. To alter a game winner, a player might need to overcome what teammates and opponents do throughout a game. To influence a single pitch, the player may only have to control a decision already in his hands. A small event with an ordinary explanation for going either way may also be hard to flag by watching video alone. A single bad pitch is not evidence that anything improper happened.

This suggests two ways to deter manipulation. Cut the expected payoff by limiting what can be won on the vulnerable event, or increase the chance that wrongdoing is detected and punished. A severe penalty matters less if someone thinks they won't get caught. Monitoring for suspicious wagers and resolving them with independent evidence can matter even if the penalty does not change.

<div id="tab:ch16-integrity-policy">

**Table 16.3. Three different ways to address a vulnerable betting market**

| What changes? | Why it might help | What to check |
| --- | --- | --- |
| Cap pitch-level bets and exclude them from parlays | Reduces how much can be staked on or tied to one pitch at a participating operator. | Does risky activity decline overall, or move across products and operators? |
| Remove the most easily manipulated bets | Removes that payout in the regulated market where the rule applies. | How much betting moves elsewhere, and how much ordinary fan demand is lost? |
| Strengthen monitoring and enforcement | Gives suspicious patterns a better chance of being detected and investigated. | How many flags turn into verified cases, and how often does ordinary behavior trigger a flag? |

</div>

::: warning
**More Betting Data Does Not Eliminate Integrity Risk**

A legal market can leave transaction records that help investigators. A legal app can also make betting much easier and create more markets that need monitoring. More detected cases after legalization could mean more wrongdoing, better detection, or both. The count by itself cannot tell us which changed.
:::

## Who Benefits, and Who Bears the Costs?

Some fans enjoy having a stake in a game. Licensed books also offer a way to enforce rules about who can bet, how bets are settled, and what operators must report. But the point of a policy comparison is to ask what would happen under the alternative. If the same bet moves from an unregulated bookmaker to a licensed book, the gain may come from oversight. If someone who would not have bet at all starts betting from a phone every night, the main change is greater access. Both responses can happen at once.

The same convenience that benefits a casual customer can hurt someone trying to cut back. A person can value the excitement and still make choices at midnight that they would prefer not to make the next morning. For that customer, a time-out or a limit chosen in advance can be valuable. From a sportsbook's side, more betting generates more chances to earn a margin. The two interests do not necessarily line up.

Scott Baker and coauthors used household transaction data and differences in when states legalized online sports betting to study financial outcomes. They found evidence that legalization reduced savings and increased signs of financial strain such as overdrafts and credit-card debt, with the strain concentrated among households that were already financially constrained. That is more informative than a comparison of bettors and nonbettors in one state, who could differ before anyone places a bet. It does not imply that every bettor is harmed or tell us the dollar value of the entertainment people received.[^baker2026stability]

As in Chapter 3, a cost to the person making the decision is not automatically an **external cost**. But a gambling decision can affect other people. Teammates and fans can lose trust in the competition, and a player can be harassed over a bet they never placed. In January 2026 the NCAA urged state regulators to eliminate individual college-player props, citing harassment and integrity risks. That is an argument for targeting bets tied to particular athletes, not evidence that removing those props would end all harassment or manipulation.[^ncaa2026props]

### What Should Regulators Try to Change?

Start with the problem rather than the total amount wagered. Age and identity checks address who can bet. Deposit limits and self-exclusion can help a person stick to an earlier decision to stop or spend less. Rules about advertising and inducements change how aggressively books can prompt new bets. Pitch-level limits and access to data address a different problem: the incentives of people who can influence the outcome. A rule can work well on one margin and do little on another.

Tax receipts are real to a state budget, but they aren't a measure of what gambling produces for society. Part of the money is transferred to the government from the betting market. To judge the fiscal gain, ask what spending and tax receipts would have been without legal betting and what it costs to regulate it. To judge the broader gain, count the value people get from betting and the costs to them and others. A policy can raise tax revenue without passing that larger test.

There is also a reason not to set taxes and restrictions without considering substitutes. If licensed books respond to a tax by offering worse prices or fewer products, some customers may leave rather than pay more. If customers have a close substitute that regulators can't monitor, a rule intended to reduce harm can shift some activity out of view. How much moves, who moves, and whether the substitute is worse are empirical questions. Neither “there will always be an illegal market” nor “the legal handle went up” settles the policy choice.

## Big Picture

Sportsbooks sell bets on uncertain outcomes. The price can convey information, but it also reflects a margin and the book's willingness to take risk. A new way to bet can give fans another reason to watch. The choice of what to put on the betting menu helps determine who can influence the payout. That is why the right comparison isn't always between allowing every bet and banning sports betting altogether. A bet on one pitch can have a different balance of costs and benefits from a bet on the game.

## Study and Learn

::: studyandlearn
**Practice with Examples, Not Live Wagers**

1. Buffalo wins 24–20. Compare a Buffalo moneyline, Buffalo $-7$, and the under at 44.5. Which win? What happens to the spread bet if Buffalo wins by exactly seven instead?
2. Why is winning half the time insufficient at $-110$? Explain first in dollars, then compare with the break-even rate in Table 16.1.
3. If both sides of a market are priced at $-110$, why might the book still lose money on that game? Explain how the book's exposure changes when most of the money is on one side.
4. A sportsbook lowers a favorite's spread after an injury report. Give two reasons why the line move alone does not tell you whether the book is balancing its wagers.
5. A state records a big jump in legal handle after allowing mobile bets. Give two possible explanations besides existing bettors losing more money. Identify one statistic you would want to help distinguish them.
6. Compare the conflict involved in a manager betting on his own team with a player agreeing to influence a single pitch. Does either mechanism require the team to lose?
7. Suppose a state removes individual college-player props but leaves game totals available. What risks might fall? What would you measure to see whether the rule merely moved betting or harassment elsewhere?
:::

::: aitutor
**AI tutoring protocol for Chapter 16**

Use fictional lines or the fixed examples in the chapter. Ask one question at a time and wait for an answer. Begin with identifying what the bet pays on; then ask about price, expected value, or sportsbook risk. Use simple arithmetic only when explicitly requested. Distinguish quoted break-even rates, actual probabilities, and realized hold. Keep the Cleveland verdict dated; do not invent a sentence or attribute pitch-fixing to Ortiz based on the money-laundering conviction. Evaluate mechanisms, not exact headline figures or dates. Do not give betting picks or ask students to open an account or make a wager.
:::

## Source Notes

[^edny2026cleveland]: U.S. Attorney's Office, Eastern District of New York, “Two Cleveland Guardians Baseball Players and a Third Individual Convicted in Sports Betting Scheme,” December 7, 2026, <https://www.justice.gov/usao-edny/pr/two-cleveland-guardians-baseball-players-and-third-individual-convicted-sports-betting>, accessed December 8, 2026. The release reports the jury's convictions and provides the prosecution's account of Clase's pitch manipulation and the bettors' winnings. It does not report a sentence.

[^neumeister2026verdict]: Larry Neumeister, Associated Press, “Cleveland Guardians Pitchers Emmanuel Clase and Luis Ortiz Convicted in Sports Betting Case,” December 7, 2026, <https://apnews.com/article/8580ab93003cd45d5545e7ec89fe205c>, accessed December 8, 2026. Independent reporting on Ortiz's acquittals and the fact that sentencing did not occur with the verdict.

[^levitt2004gambling]: Steven D. Levitt, “Why Are Gambling Markets Organised so Differently from Financial Markets?” *The Economic Journal* 114, no. 495 (2004): 223–246, <https://doi.org/10.1111/j.1468-0297.2004.00207.x>. The study's NFL wagers came from a handicapping contest; the findings reject a strict balancing account in that setting.

[^simon2024forecasts]: Jay Simon, “Inefficient Forecasts at the Sportsbook: An Analysis of Real-Time Betting Line Movement,” *Management Science* 70, no. 12 (2024): 8583–8611, <https://doi.org/10.1287/mnsc.2022.00456>. Forecasts are generally informative, but line movement is not always consistent with fully efficient updating.

[^scotus2018murphy]: U.S. Supreme Court, *Murphy v. National Collegiate Athletic Association*, 584 U.S. 453 (2018), decided May 14, 2018, <https://www.supremecourt.gov/opinions/17pdf/584us2r36_9ol1.pdf>. The ruling invalidated PASPA; it did not itself enact sports betting laws.

[^aga2020states]: American Gaming Association, *State of the States 2020*, p. 57, <https://www.americangaming.org/wp-content/uploads/2020/06/AGA-2020-State_of_the_States.pdf#page=58>, accessed December 8, 2026. The report gives \$6.58 billion and \$13.04 billion in handle in 2018 and 2019, and \$430.7 million and \$908.9 million in revenue.

[^aga2022tracker]: American Gaming Association, “2021 Commercial Gaming Revenue Shatters Industry Record, Reaches \$53B,” February 15, 2022, <https://www.americangaming.org/2021-commercial-gaming-revenue-shatters-industry-record-reaches-53b/>, accessed December 8, 2026. Reports 2021 sports betting handle of \$57.22 billion and revenue of \$4.29 billion.

[^aga2026tracker]: American Gaming Association, “Commercial Gaming Revenue Hits \$78.7 Billion in 2025, Driving Record \$18.1 Billion in Gaming Taxes Nationwide,” February 26, 2026, <https://americangaming.org/commercial-gaming-revenue-hits-78-7-billion-in-2025-driving-record-18-1-billion-in-gaming-taxes-nationwide/>, accessed December 8, 2026. Reports \$166.94 billion of 2025 sports betting handle and \$16.96 billion of sports betting revenue. Later AGA estimates revise revenue slightly; the table uses the same release for both numbers.

[^aga2026superbowl]: American Gaming Association, “Americans to Legally Wager Estimated \$1.76 Billion on Super Bowl LX,” January 30, 2026, <https://www.americangaming.org/americans-to-legally-wager-estimated-1-76-billion-on-super-bowl-lx/>, accessed December 8, 2026. This is a pregame estimate for regulated legal betting, not an audited total or a measure of all bets.

[^nfl2021partners]: NFL, “NFL Announces Tri-Exclusive Official Sports Betting Partners,” April 15, 2021, <https://www.nfl.com/news/nfl-announces-tri-exclusive-sports-betting-partners>, accessed December 8, 2026. Documents the first U.S. deals, not the league's current roster of sponsors.

[^cftc2026contracts]: Commodity Futures Trading Commission, “CFTC Approves Final Rule Concerning Event Contracts Involving Enumerated Activities,” December 4, 2026, <https://www.cftc.gov/PressRoom/PressReleases/9334-26>; final rule, *Federal Register*, December 9, 2026, <https://www.govinfo.gov/content/pkg/FR-2026-12-09/html/2026-25000.htm>; and *FY 2026 Agency Financial Report*, <https://www.cftc.gov/media/14961/2026AFR/download#page=92>, accessed December 12, 2026. The published rule lists an effective date of February 8, 2027. The report records federal–state litigation over sports contracts.

[^mlbdiscipline]: MLB.com, “Notable Suspensions and Discipline in Baseball History,” <https://www.mlb.com/news/notable-suspensions-and-discipline-in-baseball-history>, accessed December 8, 2026. Historical summaries of the Black Sox and Rose discipline. For the change to the status of deceased individuals, see MLB's 2025 announcement below.

[^mlb2025ineligibility]: Major League Baseball, “Major League Baseball Issues Policy Decision on Permanent Ineligibility Status After Death,” May 13, 2025, <https://www.mlb.com/amp/press-release/press-release-major-league-baseball-issues-policy-decision-on-permanent-ineligibility-status-after-death.html>, accessed December 8, 2026. This is a league policy decision, not a Hall of Fame induction decision.

[^edny2007donaghy]: U.S. Attorney's Office, Eastern District of New York, “National Basketball Association Referee Pleads Guilty to Participating in an Illegal Sports Betting Scheme Involving NBA Games,” August 15, 2007, <https://www.justice.gov/archive/usao/nye/pr/2007/2007aug15.html>, accessed December 8, 2026. The plea establishes the betting scheme, not that specific calls changed a particular game's result.

[^nba2024porter]: National Basketball Association, “Jontay Porter Banned from NBA for Violating League's Gaming Rules,” April 17, 2024, <https://official.nba.com/jontay-porter-banned-from-nba-for-violating-leagues-gaming-rules/>, accessed December 8, 2026. The cited conduct is from the league's findings.

[^mlb2025pitchlimits]: Major League Baseball, “MLB in Collaboration with Major Sportsbook Partners Announce New Limits on Pitch-Level Markets,” November 10, 2025, <https://www.mlb.com/press-release/press-release-mlb-in-collaboration-with-major-sportsbook-partners-announce-new-limits-on-pitch-level-markets>, accessed December 8, 2026. The \$200 cap and the exclusion from parlays apply to pitch-level bets at MLB Authorized Gaming Operators under the announced agreement.

[^baker2026stability]: Scott R. Baker, Justin Balthrop, Mark J. Johnson, Jason D. Kotter, and Kevin Pisciotta, “Gambling Away Stability: Sports Betting's Impact on Vulnerable Households,” *Journal of Financial Economics* 183 (2026): 104330, <https://doi.org/10.1016/j.jfineco.2026.104330>; open version, <https://www.nber.org/papers/w33108>. The authors use household transaction data and staggered state legalization; the chapter reports their findings about the households studied, not a national welfare estimate.

[^ncaa2026props]: NCAA, “NCAA Urges Gambling Commissions to Eliminate Prop Bets,” January 15, 2026, <https://www.ncaa.org/news/media-center-ncaa-urges-gambling-commissions-to-eliminate-prop-bets/>, accessed December 8, 2026. This documents the NCAA's reasons for asking regulators to change policy, not a change in the law.
