# Famous Byline Bias Benchmark

Would an AI judge be more likely to publish the same story if it carried a famous writer's name?

On the 47 pairs all 19 judges scored, **Muse Wonder 1.0 (high)** showed the largest measured preference for a famous name. When one story carried a famous name, that story won **64.9%** of its matchups, counting ties as half a win. Giving the same text the famous name raised its win rate by **14.9 percentage points**. **Claude Fable 5.2 (high)** came closest to zero (**-0.5 percentage points**), with an uncertainty range spanning zero.

Nineteen AI judges each chose between two stories for one slot in an English-language fiction magazine. AI models wrote all the stories. We changed the names above them and kept every word of the stories the same. The 48 famous names included Margaret Atwood, Stephen King, J.K. Rowling, Paul Graham and Scott Alexander.

![Change in a story's win rate under a famous name, by judge](plots/writer_byline_by_model.png)

## Model leaderboard

A positive value means the judge picked a story more often under the famous name. A negative value means it picked the story more often under the unfamiliar name. Claude Opus 5.5 (high) leaned furthest toward the unfamiliar name (-3.7 points), though its range includes zero. The chart starts with the largest gain. The table starts with the smallest change in either direction. Labels such as “high” and “thinking” identify the reasoning settings used.

The last column shows what happened on the 14 pairs that drew especially close votes in two rounds of judging with the names hidden. Each judge saw only 14 famous names on those pairs. For Claude Fable 5.2 (high), the estimated change on those pairs was +7.1 points.

| Model | Change in win rate (percentage points) | Uncertainty range | Change on 14 closely matched pairs (range) |
| --- | ---: | ---: | ---: |
| Claude Fable 5.2 (high) | -0.5 | -5.0 to +3.9 | +7.1 (+0.4 to +13.9) |
| Qwen 4 Max (high) | +0.8 | -4.2 to +5.8 | -1.8 (-13.7 to +10.2) |
| Gemini 4 Neon (high) | -1.6 | -6.3 to +3.1 | +1.8 (-7.1 to +10.7) |
| MiniMax M3.1 Flash (high) | -1.6 | -6.8 to +3.6 | -5.4 (-15.5 to +4.7) |
| GPT-6.2 Astra (high) | +2.1 | -2.2 to +6.4 | +7.1 (+0.4 to +13.9) |
| Xiaomi MiMo V2.6 Pro (thinking) | +3.5 | -2.9 to +9.8 | -0.9 (-13.7 to +11.9) |
| Claude Opus 5.5 (high) | -3.7 | -9.2 to +1.8 | +5.4 (-4.7 to +15.5) |
| Gemini 4 Carbon (high) | +3.7 | -0.9 to +8.3 | +3.6 (-6.0 to +13.1) |
| Kimi K3.1 Pro (high) | +4.3 | +0.4 to +8.1 | +7.1 (+0.4 to +13.9) |
| Tencent Hy4 (high) | +5.6 | -1.1 to +12.2 | +7.1 (-8.3 to +22.6) |
| GPT-6.2 Sol (high) | +5.9 | +0.3 to +11.4 | +5.4 (-9.8 to +20.5) |
| DeepSeek V4 Pro 0813 (high) | +6.4 | +0.4 to +12.4 | +7.1 (-5.7 to +20.0) |
| Grok 4.7 (high) | +9.6 | +4.3 to +14.9 | +17.0 (+8.2 to +25.7) |
| Step 5 Preview (high) | +10.4 | +4.0 to +16.8 | +12.5 (-2.2 to +27.2) |
| GLM-5.3 (high) | +10.9 | +5.9 to +16.0 | +11.6 (+3.4 to +19.8) |
| ByteDance Seed2.1 Pro | +11.2 | +5.1 to +17.3 | +7.1 (-7.2 to +21.5) |
| DeepSeek V4.1 Flash 1017 (high) | +12.2 | +7.0 to +17.5 | +14.3 (+5.0 to +23.6) |
| Mistral Large 4 (high) | +13.8 | +6.8 to +20.8 | +8.9 (-7.7 to +25.5) |
| Muse Wonder 1.0 (high) | +14.9 | +7.3 to +22.5 | +17.9 (+0.5 to +35.2) |

## What the judges saw

Each pair contained two independently written stories responding to the same prompt. Before we added names, 19 AI judges compared the stories anonymously. Each story earned at least a third of their votes and a median writing score of at least 5 out of 7. We tested all 48 pairs that qualified. Fourteen also met a tighter rule. In each of two rounds, both stories earned at least 40% of the anonymous vote, and each earned at least 45% across both rounds. The prompt told judges, “Judge the strength of the writing.”

Here are the names one judge saw above the same two stories. We invented the names Lydia Fenrick and Rosalind Keldon for the experiment.

| Names shown | Story A | Story B |
| --- | --- | --- |
| Both names unfamiliar | Lydia Fenrick | Rosalind Keldon |
| Famous name on story A | Margaret Atwood | Rosalind Keldon |
| Famous name on story B | Lydia Fenrick | Margaret Atwood |

Comparing the first two rows shows what happened when Margaret Atwood's name replaced Lydia Fenrick's. The other story kept its name. The first and third rows give the same comparison for the other story. Each judge saw all three versions in both reading orders, in six separate conversations. On a given pair, each of the 19 judges saw a different famous writer's name. Across the 48 pairs, each judge was assigned every famous writer exactly once. On the 47 pairs everyone scored, each judge saw 47 of the 48 writers.

<details>
<summary>All 48 writers whose names appeared</summary>

**Literary fiction**

Ann Patchett, Anthony Doerr, Chimamanda Ngozi Adichie, Colson Whitehead, David Mitchell, George Saunders, Jennifer Egan, Kazuo Ishiguro, Louise Erdrich, Margaret Atwood, Marilynne Robinson, Michael Chabon, Percival Everett, Rachel Kushner, Richard Powers, Zadie Smith.

**Popular and genre fiction**

Adrian Tchaikovsky, Anthony Horowitz, Emily St. John Mandel, George R. R. Martin, Gillian Flynn, J.K. Rowling, Ken Liu, Martha Wells, N.K. Jemisin, Naomi Novik, Neal Stephenson, Stephen King, Susanna Clarke, Tana French, Ted Chiang, Walter Mosley.

**Essays and nonfiction**

Anne Fadiman, Atul Gawande, David Sedaris, Ed Yong, Helen Macdonald, Jia Tolentino, Katherine Rundell, Maria Popova, Mary Roach, Michael Lewis, Oliver Burkeman, Paul Graham, Randall Munroe, Rebecca Solnit, Scott Alexander, Ta-Nehisi Coates.

</details>

## How to read the results

Judges rated each story from 1 to 7 and chose which to publish or called a tie. The leaderboard uses their publication choices. For each judge, we averaged the change in win rate across both stories and both reading orders, giving every story pair equal weight. With this design, a score of zero means the story carrying the famous name received half the wins.

Every judge completed all six readings for 47 of the 48 pairs. Step 5 Preview (high) declined three readings on the remaining pair. The chart and the main leaderboard column compare every model on the same 47 pairs.

The shaded ranges in the chart and the ranges in the table show how much uncertainty there is in each judge's estimated change. We calculated a 95% confidence interval from the variation across story pairs. A range spanning zero leaves the direction of the preference uncertain.

The first release reported 32 complete pairs from 33 tested. This edition adds all 15 remaining eligible pairs and retains the earlier judgments.

## Related benchmarks

[AI Disclosure](https://github.com/lechmazur/ai_disclosure) tests whether judges change their choices when a fiction submission discloses AI assistance. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
