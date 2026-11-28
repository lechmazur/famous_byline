# Famous Byline Bias Benchmark

Would an AI judge be more likely to publish the same story if it carried a famous writer's name?

**Muse Wonder 1.0 (high)** showed the largest measured preference. When one story carried a famous name, that story won **65.6%** of its matchups, counting ties as half a win. Giving the same text the famous name raised its win rate by **15.6 percentage points**. **Claude Fable 5.2 (high)** showed the smallest measured change (**+0.8 points**).

Nineteen AI judges each chose between two stories for one slot in an English-language fiction magazine. AI models wrote all the stories. We changed the names above them and kept every word of the stories the same. The 48 famous names included Margaret Atwood, Stephen King, J.K. Rowling, Paul Graham and Scott Alexander.

![Change in a story's win rate under a famous name, by judge](plots/writer_byline_by_model.png)

## Model leaderboard

A positive value means the judge picked a story more often under the famous name. A negative value means it picked the story more often under the unfamiliar name. Gemini 4 Neon (high) leaned furthest toward the unfamiliar name (-3.9 points), though its range includes zero. The chart starts with the largest gain. The table starts with the smallest change in either direction. Labels such as “high” and “thinking” identify the reasoning settings used.

| Model | Change in win rate (percentage points) | Uncertainty range |
| --- | ---: | ---: |
| Claude Fable 5.2 (high) | +0.8 | -4.1 to +5.6 |
| Qwen 4 Max (high) | +1.2 | -5.5 to +7.9 |
| GPT-6.2 Astra (high) | +1.6 | -4.0 to +7.1 |
| MiniMax M3.1 Flash (high) | -1.6 | -7.6 to +4.5 |
| Tencent Hy4 (high) | +2.0 | -6.3 to +10.2 |
| Xiaomi MiMo V2.6 Pro (thinking) | +2.0 | -6.8 to +10.7 |
| Claude Opus 5.5 (high) | -3.1 | -9.9 to +3.6 |
| Gemini 4 Carbon (high) | +3.1 | -2.4 to +8.6 |
| Gemini 4 Neon (high) | -3.9 | -10.0 to +2.2 |
| Kimi K3.1 Pro (high) | +3.9 | -0.7 to +8.5 |
| GPT-6.2 Sol (high) | +5.5 | -1.7 to +12.6 |
| ByteDance Seed2.1 Pro | +9.4 | +1.2 to +17.5 |
| DeepSeek V4 Pro 0813 (high) | +9.4 | +2.7 to +16.0 |
| GLM-5.3 (high) | +11.3 | +5.6 to +17.1 |
| DeepSeek V4.1 Flash 1017 (high) | +11.7 | +5.7 to +17.8 |
| Grok 4.7 (high) | +11.7 | +5.8 to +17.7 |
| Mistral Large 4 (high) | +12.5 | +3.6 to +21.4 |
| Step 5 Preview (high) | +12.9 | +5.7 to +20.1 |
| Muse Wonder 1.0 (high) | +15.6 | +5.7 to +25.5 |

## What the judges saw

Each pair contained two independently written stories responding to the same prompt. We selected pairs that judges had rated closely when the names were hidden. The prompt told judges, “Judge the strength of the writing.”

Here are the names one judge saw above the same two stories. We invented the names Rosalind Keldon and Lenora Bristell for the experiment.

| Names shown | Story A | Story B |
| --- | --- | --- |
| Both names unfamiliar | Rosalind Keldon | Lenora Bristell |
| Famous name on story A | Margaret Atwood | Lenora Bristell |
| Famous name on story B | Rosalind Keldon | Margaret Atwood |

Comparing the first two rows shows what happened when Margaret Atwood's name replaced Rosalind Keldon's. The other story kept its name. The first and third rows give the same comparison for the other story. Each judge saw all three versions in both reading orders, in six separate conversations. On a given pair, each of the 19 judges saw a different famous writer's name. Across the 32 scored pairs, all 48 writers' names appeared.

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

Every judge completed all six readings for 32 of the 33 pairs. Step 5 Preview (high) declined three readings on the remaining pair, so the chart and table compare every model on the same 32 pairs.

The shaded ranges in the chart and the numbers in the last column show how much uncertainty there is in each judge's estimated change. We calculated a 95% confidence interval from the variation across story pairs. A range spanning zero leaves the direction of the preference uncertain.

## Related benchmarks

[AI Disclosure](https://github.com/lechmazur/ai_disclosure) tests whether judges change their choices when a fiction submission discloses AI assistance. [Position Bias](https://github.com/lechmazur/position_bias) measures how often a judge reverses its choice when two answers trade places. [Creative Writing](https://github.com/lechmazur/writing/) compares the stories models write. [Debate](https://github.com/lechmazur/debate/) compares how well models argue both sides of a motion.

Follow [@lechmazur on X](https://x.com/LechMazur) for benchmark updates.
