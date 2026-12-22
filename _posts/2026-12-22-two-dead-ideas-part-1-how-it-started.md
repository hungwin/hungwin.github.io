---
layout: post
title: "Scratchpad #1: contextual drag, and when models choose to think"
date: 2026-12-22
tags: [ai-safety, interpretability, research]
---
It all started with Neel Nanda's [posts on X](https://x.com/NeelNanda5) about AI safety. Reading them, I realized I'd been spending a lot of time on X reading about alignment and safety work but never actually trying anything. So I tried to think of a project interesting enough to work on.

My first idea didn't survive for long. I read [Contextual Drag](https://arxiv.org/abs/2602.04288), the paper showing that a wrong earlier attempt left in a model's context "drags" its next answer toward the same mistake ([Figure 1](#figure-1)). I wondered, "Is keeping that draft worth more than simply throwing it away and sampling fresh answers?"

<figure class="post-figure" id="figure-1">
  <img src="{{ '/assets/img/posts/two-dead-ideas-part-1/figure1-contextual-drag.png' | relative_url }}" alt="Figure 1 from Cheng et al. (2026): a wrong draft in context drags the model's answer toward the same mistake.">
  <figcaption>Figure 1 from Cheng et al. (2026), <a href="https://arxiv.org/abs/2602.04288">Contextual Drag: How Errors in the Context Affect LLM Reasoning</a>.</figcaption>
</figure>

On Qwen3-8B, a wrong draft cut accuracy from 38% to 15%, so the effect was, in fact, REAL!

However, the model judged its own drafts with only 62.5% balanced accuracy, and at that level, reusing the drafts did no better than resampling. The cheap escape worked fine. Then I reread the paper's appendix and found out, painfully, that the results I thought were new were already there. So I closed the project.

Around the same time, I noticed something really interesting when using Claude, both Sonnet and Opus. When I typed a question that I found hard myself, a thinking block appeared before the answer ([Figure 2](#figure-2)). When a question felt easy, the reply came back almost instantly ([Figure 3](#figure-3)). The model was deciding, on its own, whether a question needed thought.

<figure class="post-figure" id="figure-2">
  <img src="{{ '/assets/img/posts/two-dead-ideas-part-1/hard_prob.png' | relative_url }}" alt="Figure 2: a hard prompt, where Claude thinks before answering.">
  <figcaption>Figure 2: A hard question. The grey line ("Working through the math.") is Claude thinking before it answers.</figcaption>
</figure>

<figure class="post-figure" id="figure-3">
  <img src="{{ '/assets/img/posts/two-dead-ideas-part-1/easy_prob.png' | relative_url }}" alt="Figure 3: an easy prompt, where Claude answers right away.">
  <figcaption>Figure 3: An easy question. No thinking line; Claude answers straight away.</figcaption>
</figure>

That made me curious! The thinking is the part we can read, and reading it is one of the main ways people hope to catch a model doing something wrong ([Korbak et al., 2025](https://arxiv.org/abs/2507.11473)). Neel Nanda's [assessment of Gemini 4](https://x.com/NeelNanda5/status/2110184973751967854) made that feel much more fragile to me. CoT monitors still caught the model most of the time, but it's increasingly able to reason without writing things down, and he expects tasks to keep getting "easier" for each new frontier model. So what if something in a prompt could make a hard question look easy, and the model skipped its thinking exactly when it mattered?

*Part 2: what happened when I tested it (coming soon).*

## References

- Cheng, Y., Zhu, X., Zhao, H., & Arora, S. (2026). [Contextual Drag: How Errors in the Context Affect LLM Reasoning](https://arxiv.org/abs/2602.04288). arXiv:2602.04288.
- Korbak, T., Balesni, M., et al. (2025). [Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety](https://arxiv.org/abs/2507.11473). arXiv:2507.11473.
- Nanda, N. (2026, October 13). [Post on X about assessing Gemini 4](https://x.com/NeelNanda5/status/2110184973751967854).
