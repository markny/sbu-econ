# Moneyball, Analytics, and the AI Revolution

If every baseball team knows that walks help score runs, can a team still get a bargain by signing hitters who walk? The answer depends on what everybody else is willing to pay for those hitters. A better statistic can tell you more about the player without giving you any advantage in signing him.

Now take a different decision. A football coach faces fourth-and-two. The analyst thinks going for it gives the team a better chance of winning. The coach knows how the failed attempt will look on television. Here the information doesn't have to be secret to be useful. An advantage can come from being prepared to act on it.

The final chapter brings those two ideas together. Analytics can improve how teams measure ability, how they spend their money, and how they choose what to do on the field. AI can make some of that work cheaper. Whether any of it is worth doing still depends on what changes as a result.

## Learning Goals

After reading this chapter, you should be able to:

- Distinguish a better measure of performance from an opportunity to buy that performance cheaply.
- Explain why a team might exchange future team control for current wins, and what a record of completed trades cannot tell us.
- Apply expected-value reasoning to basketball shots, hockey chances, and fourth-down decisions.
- Explain Romer's fourth-down result and why a coach's incentives may differ from a team's.
- Distinguish tracking data, a prediction model, and generative AI.
- Decide how to test an analytics or AI tool before relying on it for a consequential decision.

## Moneyball: Finding Value at the Price You Have to Pay

In 2002, the Oakland Athletics won 103 games with a small payroll. They had Miguel Tejada and a rotation led by Barry Zito, Tim Hudson, and Mark Mulder. Remember those players when you hear the story reduced to “Oakland discovered walks.” The team's record makes the story worth investigating. It doesn't tell us how many wins any one front-office practice produced.[^mlb2002oakland]

::: quickconcept
**Analytics**

Analytics uses data and statistical methods to improve prediction, evaluation, and decision-making. It starts with a question: what are you trying to predict or decide, and what would you do differently if you knew the answer?
:::

Batting average gives credit for hits, but not for walks, and it treats a single and a double the same. On-base percentage gives credit for reaching base in several ways, including walks. Slugging percentage gives more weight to extra-base hits. In Chapter 1, combining on-base and slugging percentage into OPS gave a much better fit to team scoring in 2025 than batting average alone. That's evidence about a *measure*. Neither regression uses player salaries, so it can't tell you whether any team can buy those skills cheaply.[^mlb2025hitting]

To make the *Moneyball* argument, you need the other side of the market. Suppose reaching base contributes more to a club than a hitter's salary suggests. The club can try to acquire that skill for less than it would cost to buy the same expected contribution another way. Economists Jahn Hakes and Raymond Sauer studied the relationship between performance and compensation around the period described in Michael Lewis's book. Their evidence suggests that on-base ability had been rewarded less than its contribution warranted and that the pricing gap narrowed. That's different from proving the publication of the book caused the change or that Oakland was the only club that knew what a walk was worth.[^hakes2006moneyball][^hakes2007anomaly]

Think back to sports betting in Chapter 16. Knowing a club is likely to win doesn't give you an edge if the price already reflects that likelihood. The salary comparison works the same way. A player can be very good and too expensive at the terms on offer. A less productive player can be the better acquisition if the price difference is large enough. As competitors copy a useful public measure, they're willing to bid more for the same player, and part of the advantage goes to the player in the form of higher pay.

### What Is Harder to Copy?

Reading the same leaderboards doesn't give clubs the same ability to draft, develop, or use players. Two teams can agree on the record of a young hitter and disagree about whether he can learn to handle a high fastball. Even if they make the same prediction, one might be better equipped to teach the skill or have more openings to give him regular at-bats. A new metric can spread faster than the ability to do something about what it reveals.

This is why a payroll table can't capture everything a team invests in talent. The team that drafts a player, spends time developing him, and gives him a place to play is doing something different from the team that buys an established player's services in free agency. As Chapter 14 explains, **team control** describes the club's contractual rights before the player can freely negotiate elsewhere. Those rights can be valuable if the player's production exceeds the cost of employing and developing him. They are not a promise that he reaches the majors. And players already developing in one organization can have different value to a club with a different roster, timetable, or ability to develop them.

## The Trade Deadline: Buying Wins Now or Keeping a Claim on the Future

At the deadline, two teams can look at the same player and see different things. A contender might be one win away from a materially better chance at the postseason. A seller out of the race might give up relatively little by losing the player's remaining starts. For the buyer, a prospect going the other way is a real cost, even if little cash changes hands. The club gives up a claim on uncertain production in future seasons. Chapter 7 asked what a win is worth *now*. The deadline makes us put the price of that win on the same page.

### Did Contenders Stop Paying Up for Rentals?

A working paper by Mark Wilson, Rodney J. Paul, and Adam R. Cook looked at 285 acquisitions of established players by MLB clubs within five games of a playoff place at the start of the deadline window. A case in the study is one buyer in one completed transaction. The authors classified the prospects using preseason Baseball America rankings, so a player's later success could not retroactively make him a Top-100 prospect. In the rental group, all incoming established players became free agents from the buyer before the following season. The comparison group had no recorded departure of an incoming established player in that interval. That is not the same as having verified years of long-term control for everyone in the second row.[^wilson2026beyondpayroll]

<div id="tab:ch17-deadline-prospects">

**Table 17.1. Acquisitions costing at least one preseason Top-100 prospect**

| Acquisitions by contenders | 2012–2017 | 2018–2020 |
| --- | ---: | ---: |
| Rentals | 12 of 94 (12.8%) | 1 of 63 (1.6%) |
| No observed departure | 13 of 79 (16.5%) | 5 of 49 (10.2%) |

Figures describe completed transactions in this sample, not everyone who entered or was discussed in the trade market.[^wilson2026beyondpayroll]

</div>

There's a striking decline in the share of rentals costing a ranked prospect. The count is also small: the later period contains only **one** such transaction. The comparison group shows a decline as well. That makes it hard to tell from this split whether something special happened to rentals or whether trading ranked prospects fell more generally.

The paper looks again with the pandemic-shortened 2020 season removed and the comparison split at the 2017 change in free-agent compensation rules. The rental decline remains, but the other group no longer shows a drop. The rule change matters for a different reason, too. A team that kept an eligible pending free agent could sometimes receive a compensatory draft pick after losing him. If that pick became less valuable, the seller had less to gain by keeping the player. It might accept fewer prospects even if the buyer's opinion of its own prospects had not changed at all.[^wilson2026beyondpayroll]

::: casestudy
**For Discussion: Was the Buyer Smarter or the Seller Weaker?**

A broadcaster sees the first row and concludes, “Analytics taught contenders to value their prospects.” What would you need to see to distinguish that account from a worse alternative for sellers or a change in the players available to trade?
:::

There's another question the table can't answer: were the deals actually *better*? A preseason list leaves out unranked players, and even a careful estimate of regular-season player value can miss what a better chance at the postseason is worth to that particular club. One failed prospect doesn't make a trade smart, any more than a prospect who becomes a star automatically makes it foolish. The term to compare is what the club could reasonably expect to give up or gain **when it chose**, including the option not to trade.

## What Is the Next Shot Worth?

Roster analytics asks what a player can contribute over many games. In basketball, a similar calculation can apply to a decision that takes a second. A three-point shot made 36 percent of the time produces 1.08 points per attempt on average. A two-point shot made 50 percent of the time produces 1.00. That comparison ignores fouls, rebounds, and what the shooter could have done instead. But it explains why shooting a lower percentage needn't mean producing fewer points.

The Houston Rockets took at least half of their field-goal attempts from three in three consecutive seasons beginning in 2017–18. That's a large change in the kinds of shots a team was willing to take. It doesn't tell another team to take half its shots from three. An open catch-and-shoot three by a good shooter and a contested three late in the clock are different opportunities. A defender who has to respect the three might also guard farther from the basket, creating more room to drive. What matters is the value of the **next** shot, given who plays and how the opponent responds.[^nba2024threepoint]

Hockey has a similar problem with a different scoring unit. Two teams can record the same number of shots on goal, but one may be creating better chances. An **expected goals** model, usually written xG, gives a shot an estimated probability of scoring based on features such as its location and angle. Three chances rated at 0.20 each add up to 0.60 expected goals. That number describes the modeled chances, not a final score. The NHL made tracking-derived measures such as shot location and speed available through NHL EDGE. A coaching staff could use those measurements to ask whether its attack creates good chances, not merely whether it shoots a lot. The choice of model and which features it can see still matters.[^nhl2023edge][^moneypuckxg]

## Romer's Fourth-Down Study

On fourth down, a football team typically has three options: run an offensive play, attempt a field goal, or punt. A punt often buys field position at the cost of possession. Keeping the offense on the field can buy a new set of downs, but a failure can give the opponent the ball in a good position. A field goal is worth three points *if it goes in*; the alternative after a miss matters as well.

Economist David Romer wanted to know whether competition among NFL teams was enough to get them to make good choices on fourth down. Using data from the 1998–2000 regular seasons, his main analysis valued first-quarter situations in terms of expected net points. He needed an estimate of what going for it might yield, but so few teams tried it in some situations that he used comparable third-down plays to help estimate the value. That gave him a benchmark—not an observation of both choices in the same game.[^romer2006fourthdown]

Romer found that teams often kicked when the model favored going for it. In the first quarters he examined, there were 959 kicks in situations where the estimated value of going for it was greater. The average difference in those situations was about a third of a point. A third of a point doesn't sound like much, and it wouldn't decide most games by itself. But it matters if an expensive, highly competitive organization regularly gives it away. The study is not a rule to go for it on fourth-and-short in every situation today. It doesn't estimate every current matchup, nor does it tell us what a coach saw or why he made the call.[^romer2006fourthdown]

### From Points to the Chance of Winning

**Expected points** measures the average net points associated with a game situation under a model. **Win probability** asks how often the team is expected to win from that situation. They aren't the same thing. A good field-goal attempt can make sense when a team trails by two with time for one play. The same kick is no use if the team trails by four and needs a touchdown. The NFL's Next Gen Stats Decision Guide illustrates the modern approach of comparing the modeled win probabilities associated with different fourth-down actions.[^nfl2021decisionguide]

Suppose the Bills have fourth-and-two at the opponent's 38-yard line, with the score tied early in the fourth quarter. Assume the staff has the following estimates. These are made-up numbers to show the comparison, not an NFL forecast.

<div id="tab:ch17-fourth-down">

**Table 17.2. Comparing fourth-down actions using illustrative win probabilities**

| Decision | Possible next situations | Estimated chance of winning, before the play |
| --- | --- | ---: |
| Go for it | Convert 65% of the time (61% chance of winning after a conversion); fail 35% (45% after failure). | 55.4% |
| Try a field goal | Make it 60% of the time (58% chance of winning after a make); miss 40% (48% after a miss). | 54.0% |
| Punt | Average over where the opponent takes over, including outcomes such as a short return or a touchback. | 53.0% |

</div>

For the first row, weight the 61 percent chance of winning by the probability of a conversion and the 45 percent chance by the probability of failure. The result, 55.4 percent, already allows for the bad outcome. That doesn't mean going for it will work or that the lead over kicking is large. If an injury or matchup lowers the conversion chance to 55 percent with the other estimates unchanged, the win probability from going for it drops to 53.8 percent. Now the field goal has a slight edge. When estimates are close, the answer can turn on information the coach actually has.

### Whose Risk?

::: quickconcept
**Risk Aversion in Coaching**

A failed fourth-down attempt is visible. The opportunity a coach passes up by punting is not. A coach who expects to be judged differently for the two decisions may face a different trade-off from the team that wants to maximize its chance of winning.
:::

A coach could reject the model for a good reason: he knows the center was injured on the previous play or the wind just turned. But suppose the staff agrees with the estimates and punts anyway because a failed conversion would bring more blame than a failed punt. That is a possible **principal–agent problem**. The owner's objective and the coach's personal payoff from making a particular call don't have to line up. Romer's evidence doesn't establish that this caused any particular decision.

There is something a team can do about it. Agree on the usual decision before kickoff. Decide which inputs will justify a change. On Monday, evaluate whether the call was reasonable given what the staff knew at the time, not simply whether it worked. That's accountability, not an instruction to follow the model blindly. Sometimes what the coach saw should change the recommendation; sometimes the reason for ignoring it won't survive the film review.

## From the Box Score to Tracking Data

The box score tells you that a ball fell for a single. Tracking data tells you how fast it left the bat, at what angle, and how a player moved. MLB's Statcast uses characteristics such as exit velocity and launch angle, and for certain balls sprint speed, to estimate hit probabilities from similar batted balls. One ball caught on the warning track may tell a scout something different from an infield single, even though the box score records only one of them as a hit.[^mlbstatcast]

**Machine learning** uses examples in data to fit a rule for making predictions or classifying new cases. In football, a model might use player positions and movement to estimate the chance of a completion. The NFL describes using its tracking data to build advanced statistics with machine learning. A club could use a model of its own to ask whether a coverage consistently left playable space, then use film to see how that space opened up. The number points to a question a coach can work on. It doesn't settle what a defender should do next week.[^nfltracking]

Before paying for a model, ask what it can beat. Predicting batted-ball outcomes better than a simple historical average is a useful start. If the decision is which player to promote, the test should also ask whether those predictions improve that choice compared with the information the farm director already has.

Two mistakes can make a model look much better than it is. **Overfitting** means learning noise or quirks in the examples rather than a pattern that holds in new ones. A model can explain last season in detail and miss this season badly. **Data leakage** means using information that wouldn't be available at the time of the decision. A draft model that includes a player's minor-league performance *after* the draft may look impressive, but its best input wasn't available when the club had to pick. Test on a later block of games or players not used to build the model, and make sure all inputs could actually have been known at the time.

What the data *don't* record is just as important. If we study only players who received substantial major-league playing time, we don't know how other prospects would have performed with the same opportunity. If established starters and injury replacements appear in different assignments, a comparison of raw results may reward the assignment rather than the player. Scouts can help explain why that happened. The combination of observations and judgment can be better than either one if the organization takes disagreements seriously enough to investigate them.

## AI: What Would You Actually Delegate?

Tracking records what happened. A prediction model estimates what might happen. **Generative AI** produces something new, such as a report, an answer, or code for an analysis. The same football department might use all three. The danger comes when a readable report sounds like it has produced a reliable probability or discovered a fact on its own.

In 2025, the NFL and Microsoft said club coaches and scouts used an AI-assisted app at the Scouting Combine and described development work on tools for reviewing practice video. That's a concrete use of AI in preparing information for staff. It does not establish that a model was calling plays on the sideline, that every available feature was allowed during games, or that the technology improved teams' winning percentages. Start with the task the source says was performed.[^nfl2025microsoft]

Take a football video staff preparing for a divisional game. It could ask a system to flag clips in which the opponent showed two deep safeties before the snap and rotated after it. A coach can open the flagged clips and correct the labels. That is a useful job if it saves real analyst time and finds plays that would otherwise be missed. It is different from asking the system to choose a play on third down. By then the staff has very little time to challenge an error, and the decision depends on the personnel, the score, and what the defense has already shown that day.

<div id="tab:ch17-ai-decisions">

**Table 17.3. Different tasks call for different checks**

| Task | What the tool supplies | What the person responsible should check |
| --- | --- | --- |
| Find clips for the game plan | A list of plays with proposed coverage labels and clip links. | The video coach checks wrong labels and reviews some unflagged clips for missed examples. |
| Evaluate minor-league talent | A forecast, including uncertainty, from information available before the decision. | The farm director compares it with a simple baseline and checks whether it works for less-scouted players as well as obvious prospects. |
| Prepare a ticket-pricing memo | Draft code, a table of results, and a proposed interpretation. | The analyst reruns the code and checks price, game, seat, and sales definitions before treating a result as evidence. |
| Help with a fourth-down call | A comparison of choices in a specific game situation. | The coaching staff confirms the inputs and decides in advance what it will do if the recommendation is close or unavailable. |

</div>

The price of an AI tool is only part of its cost. Review time, correcting errors, integrating new software, and training staff can use up the hours it seems to save. A tool can write a scouting report faster and still leave the department worse off if its mistakes are hard to catch. A pilot should count hours **including review**, compare the result against the current process, and give someone the authority to stop using the tool.

Who gets to use the data matters, too. A player's private medical information is not the same kind of input as a public play-by-play file. A club needs rules for what data may be entered, where outputs may go, and who can see or correct them. It also needs to be able to defend an important decision on something more than a confident paragraph. Generative systems can invent a citation or an explanation; check the original data or film, not just whether the prose sounds plausible.[^autio2024genai]

::: warning
**Better Data Does Not Automatically Mean Better Decisions**

Ask three questions: Did the tool improve the forecast? Did anyone make a better-informed choice because of it? Was the change worth what the organization spent, gave up, or put at risk? A tool can pass the first test and fail the second or third.
:::

## What the Book Has Been Asking All Along

The questions in this chapter are the same ones we've been asking about tickets, leagues, labor markets, and betting. What can a decision-maker control? What does an extra unit buy, and what has to be given up to get it? Which evidence tells us what would have happened under the alternative? Who gets the benefit if a choice works, and who bears the cost if it fails?

For Oakland, the crucial comparison was between what a skill could produce and what it cost to acquire. For the coach, it was between the chances of winning under the calls available *before* the ball was snapped. For the team testing AI, it is between what the staff does with the tool and what it could do without it. The techniques change. The discipline of making the right comparison doesn't.

## Study and Learn

::: studyandlearn
**Make a Decision, Then Defend It**

1. A team finds that a metric predicts future scoring better than a traditional statistic. Other clubs already use it in salary negotiations. Explain why the new measurement may be useful without revealing a bargain.
2. What is the denominator in the first row of Table 17.1? Explain why the fall in that share does not, by itself, show that analytics improved deadline decisions.
3. Why might a team take fewer threes after learning that its current threes are worth more than its current twos? Explain what could change about the next available shot.
4. A coach goes for it and fails. What would you need to know to judge the call? If the team had punted and lost, what evidence about the forgone attempt would still be missing?
5. A draft model uses each player's best minor-league season in its training records. Explain why that variable cannot be used on draft day, even if it is very useful for a later promotion decision.
6. A vendor claims its tool identifies defenses with 90 percent accuracy. Name a baseline to compare it with, a group of plays to hold out for testing, and an error that might matter more than average accuracy.
7. Pick a public sports question that an AI assistant could help investigate. Ask it for a data source and a reproducible plan. Find one detail in the original source that would change how the results should be interpreted. The object is an auditable answer, not a good-looking one.
:::

::: aitutor
**AI tutoring protocol for Chapter 17**

Use the chapter's fixed examples. Ask one question at a time. Distinguish measurement, prediction, price, and causal effect. Do not present the deadline comparison as proof of what caused the pattern or say that all comparison acquisitions were verified long-term control. The fourth-down numbers are hypothetical and use win probability, not Romer's estimated points. Calculations are optional; if requested, state all assumptions and use the same units for the branches of each action. Never claim a team or vendor uses a particular capability without a source. Ask the student what they would verify, who should decide, and what observation would make them change their mind.
:::

## Source Notes

[^mlb2002oakland]: Athletics, “Franchise Timeline: 2000s,” <https://www.mlb.com/athletics/history/timeline-2000s>; MLB.com, “Athletics' Best Seasons,” <https://www.mlb.com/news/athletics-best-seasons>; and MLB.com, “2002 Twins–A's ALDS Recap,” <https://www.mlb.com/news/2002-twins-a-s-alds-recap>, accessed December 12, 2026. These document the season record, key players, and the relatively small payroll, not the contribution of any specific analytical practice.

[^mlb2025hitting]: Major League Baseball, [2025 Team Hitting Statistics](https://www.mlb.com/stats/team/ops/2025); see this book's Chapter 1 regression appendix for definitions and data checks. The two regressions are team-level, same-season descriptions, not a study of salaries or out-of-sample forecasts.

[^hakes2006moneyball]: Jahn K. Hakes and Raymond D. Sauer, “An Economic Evaluation of the Moneyball Hypothesis,” *Journal of Economic Perspectives* 20, no. 3 (2006): 173–185, <https://doi.org/10.1257/jep.20.3.173>. Tests the hypothesized pricing discrepancy using productivity and compensation data for 1999–2004.

[^hakes2007anomaly]: Jahn K. Hakes and Raymond D. Sauer, “The Moneyball Anomaly and Payroll Efficiency: A Further Investigation,” *International Journal of Sport Finance* 2, no. 4 (2007): 177–189, <https://doi.org/10.1177/155862350700200402>. Extends the comparison and qualifies the degree of later correction.

[^wilson2026beyondpayroll]: Mark Wilson, Rodney J. Paul, and Adam R. Cook, “Beyond Payroll: Controlled Talent and the Economics of Analytics in Major League Baseball,” working draft dated November 30, 2026, section “What Contenders Surrendered at the Deadline.” The sample is 285 completed contender acquisitions in 2012–2020. The later-period boundary in Table 17.1 was chosen after observing the contraction. The working draft does not identify a causal effect of analytics or judge the optimality of individual deals.

[^nba2024threepoint]: John Schuhmann, NBA.com, “10 Stats to Know from the First 10 Days of 2024–25,” <https://www.nba.com/news/10-stats-first-10-days-2024-25>, accessed December 12, 2026. The chapter uses its historical comparison of Houston's three completed seasons, not its early-season estimates for 2024–25 teams.

[^nhl2023edge]: National Hockey League, “NHL EDGE Advanced Stats Section Brings Fans Closer to Game,” October 23, 2023, <https://www.nhl.com/news/nhl-edge-advanced-stats-section-brings-fans-closer-to-game>, accessed December 12, 2026. The launch announced public tracking-based measurements, not a causal effect of tracking on performance.

[^moneypuckxg]: MoneyPuck, “About and How It Works,” section “Expected Goals Model,” <https://www.moneypuck.com/about.htm>, accessed December 12, 2026. One public example of estimating a scoring probability from shot characteristics; the chapter's numerical shots are illustrative.

[^romer2006fourthdown]: David Romer, “Do Firms Maximize? Evidence from Professional Football,” *Journal of Political Economy* 114, no. 2 (2006): 340–365, <https://doi.org/10.1086/501171>, especially pp. 346–348 and 359–361. Romer's estimates refer to his historical setting and assumptions; Table 17.2 is not a reproduction of his estimates.

[^nfl2021decisionguide]: NFL Next Gen Stats, “Introducing the Next Gen Stats Decision Guide: A New Analytics Tool for Fourth Down, Two-Point Conversions,” 2021, <https://www.nfl.com/news/introducing-the-next-gen-stats-decision-guide-a-new-analytics-tool-for-fourth-do>, accessed December 12, 2026. Describes how the guide compares game decisions using win probability.

[^mlbstatcast]: Major League Baseball, “Statcast,” <https://www.mlb.com/glossary/statcast>, and “Expected Batting Average (xBA),” <https://www.mlb.com/glossary/statcast/expected-batting-average>, accessed December 12, 2026. Describes the tracking measures and the inputs to the expected batting average estimate.

[^nfltracking]: NFL Football Operations, “Performance Tracking Data (Next Gen Stats),” <https://operations.nfl.com/game-operations-logistics/technology/performance-tracking-data-next-gen-stats>, accessed December 12, 2026. The league describes tracking inputs and machine learning applications for its statistics. The club film example is hypothetical.

[^nfl2025microsoft]: NFL, “NFL and Microsoft Expand Partnership to Bring Copilot to the Sidelines and Beyond,” 2025, <https://media.nfl.com/news-and-releases/sponsorship/-nfl-and-microsoft-expand-partnership-to-bring-copilot-to-the-si>, accessed December 12, 2026. The lead describes the partnership; the account of Combine use and experimental practice tools appears later in the release. The announcement does not evaluate on-field outcomes.

[^autio2024genai]: Chloe Autio and coauthors, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*, NIST AI 600-1 (2024), <https://doi.org/10.6028/NIST.AI.600-1>, especially sections 2.2, 2.4, and 2.7 on invented outputs, data privacy, and human oversight. The profile is a general framework, not a rule governing a particular league.
