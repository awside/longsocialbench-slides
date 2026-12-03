---
theme: seriph
title: "Using LLMs to Understand Long Conversations"
info: |
  LongSocialBench · DS 5690-01
  Kevin Amanna · Andrew Whiteside
class: deck title-page
transition: fade
colorSchema: light
mdc: true
layout: default
---

<div class="title-slide-content">
  <div class="title-kicker">DS 5690 · GENERATIVE AI</div>
  <h1>Using LLMs to Understand Long Conversations</h1>
  <p class="paper-title">Insights from LongSocialBench</p>
  <div class="title-rule"></div>
</div>

<div class="title-meta">
  <div class="presenters"><span>PRESENTED BY</span><p>Kevin Amanna · Andrew Whiteside</p></div>
  <div class="presenters"><span>DATE</span><p>3 Dec 2026</p></div>
</div>

<div class="thread-teaser" role="img" aria-label="A playful Reddit-style thread about boiling water, branching into confused replies">
  <div class="thread-soft" aria-hidden="true">
    <svg class="thread-backdrop" viewBox="0 0 340 320">
      <g fill="none" stroke="currentColor" stroke-linecap="round" stroke-width="2">
        <path d="M20 160h48M68 55v210M68 55h65M68 160h65M68 265h65M145 55h40M185 25v60M185 25h45M185 85h45M145 160h40M185 130v60M185 130h45M185 190h45M145 265h40M185 235v60M185 235h45M185 295h45"/>
        <rect x="228" y="12" width="92" height="25" rx="5"/><rect x="228" y="72" width="92" height="25" rx="5"/>
        <rect x="228" y="117" width="92" height="25" rx="5"/><rect x="228" y="177" width="92" height="25" rx="5"/>
        <rect x="228" y="222" width="92" height="25" rx="5"/><rect x="228" y="282" width="92" height="25" rx="5"/>
      </g>
      <g fill="currentColor">
        <circle cx="18" cy="160" r="6"/><circle cx="145" cy="55" r="6"/><circle cx="145" cy="160" r="6"/><circle cx="145" cy="265" r="6"/>
      </g>
    </svg>
    <div>My kettle has been loading since 2018.</div>
    <div>Do I unplug the water when it's done?</div>
    <div>My pot is hot. Is the water supposed to be too?</div>
    <div>Should I stir it clockwise or counterclockwise?</div>
    <div>It started bubbling. Is that the water typing?</div>
    <div>I put ice in a pan. How long?</div>
  </div>
  <div class="thread-card thread-post">
    <div class="thread-meta"><img src="/icons/reddit.svg" alt="" /> r/AskTheInternet <span>· 4 min</span></div>
    <strong>How do I boil water?</strong>
  </div>
  <div class="thread-replies">
    <div class="thread-reply">
      <span class="thread-vote">↑ 42</span>
      <p>Put it in a pot and heat it.</p>
    </div>
    <div class="thread-reply thread-child">
      <span class="thread-vote">↑ 18</span>
      <p>How do I know when it's ready?</p>
    </div>
    <div class="thread-reply thread-grandchild">
      <span class="thread-vote">↑ 9</span>
      <p>When it starts bubbling.</p>
    </div>
    <div class="thread-reply thread-branch">
      <span class="thread-vote">↑ 11</span>
      <p>Can I use a microwave?</p>
    </div>
    <div class="thread-reply thread-child thread-joke">
      <span class="thread-vote">↑ 6</span>
      <p>Do you even know how to use a microwave?</p>
    </div>
    <div class="thread-reply thread-child">
      <span class="thread-vote">↑ 3</span>
      <p>Your cooked.</p>
    </div>
    <div class="thread-reply thread-grandchild">
      <span class="thread-vote">↑ 2</span>
      <p>Based.</p>
    </div>
  </div>
</div>

<!--
SPEAKER NOTES — Andrew · 0:30
Open with the setting: a long online discussion is not simply a wall of text;
it is a set of connected replies. Introduce LongSocialBench as a paper about
whether LLMs can recover and interpret those connections.
-->

---
layout: default
class: deck
---


<div class="slide2-layout">
  <figure class="conversation-art">
    <img src="/illustrations/long-conversation.svg" alt="One main post about free public transit surrounded by many floating comments, replies, and side conversations." />
  </figure>
  <h1>Can LLMs understand long conversations?</h1>
  <div class="slide2-copy">
    <div class="slide2-card card-panel">
      <p class="slide-lede sentence-dash">One post can attract hundreds of comments—some helpful, some off topic, and some replying to a reply.</p>
      <p class="slide-lede sentence-dash">LLMs read text as one flat sequence of tokens, so a branching conversation is not a natural structure for them—the reply tree has to be reconstructed from the transcript.</p>
    </div>
    <figure class="paper-quote">
      <blockquote>Understanding their social discourse requires more than reading a long document…</blockquote>
      <figcaption>Liu et al., EMNLP 2026 · Abstract</figcaption>
    </figure>
    <figure class="paper-quote">
      <blockquote>It remains unclear whether current systems can understand such discussions as structured social interaction.</blockquote>
      <figcaption>Liu et al., EMNLP 2026 · §1</figcaption>
    </figure>
  </div>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Andrew · 0:45
Use the picture to show how one post can turn into a noisy web of replies.
Emphasize that an LLM reads a flat token stream; the reply tree is not a native
structure it can see, only something it must rebuild from the transcript.
Read the first grey panel aloud — it is the authors saying the same thing — then
introduce the question: can a model track the branches, find useful comments,
and understand how the discussion changes? The paper introduces a benchmark,
not a new model.
-->

---
layout: default
class: deck thread-slide
---


<div class="slide3-layout">
  <h1>Can a model follow one conversation through 800 comments?</h1>
  <div class="slide3-cards">
    <div class="slide3-card card-panel">
      <div class="sentence-stack slide3-statements">
        <p class="sentence-dash">Imagine a Reddit discussion with 800 comments. People are arguing, replying to different people, changing their positions, and starting side conversations.</p>
        <p class="sentence-dash">Now ask the LLM to identify all the shifts and sort the arguments into a coherent summary.</p>
        <p class="sentence-dash">According to the article, the LLM won't be able to organically untangle these threads on its own.</p>
      </div>
    </div>
    <figure class="paper-quote">
      <blockquote>The missing capability is not context access or prompting alone, but social understanding over structured reply trees.</blockquote>
      <figcaption>Liu et al., EMNLP 2026 · Abstract</figcaption>
    </figure>
    <figure class="paper-quote">
      <blockquote>Additional reasoning … does little to resolve the capabilities that require organizing evidence across larger thread structures.</blockquote>
      <figcaption>Liu et al., EMNLP 2026 · §5.1</figcaption>
    </figure>
  </div>
  <figure class="thread-shift-art">
    <img src="/illustrations/branch-topic-shift.svg" alt="An 800-comment discussion with two topic shifts and many labelled side replies." />
  </figure>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 0:45
Read the setup once, then use the diagram: the two gold blocks are the topic
shifts, and the pale cards around them are side conversations that look like
replies. Point out that the ask is not one lookup — the model has to find every
shift and put each argument back in order. Emphasize that keyword search cannot
do this: every branch talks about pay and funding, so the words alone do not say
which chain a comment belongs to. If someone pushes back on "it won't do a good
job", the numbers are C3 collective structure, the closest capability: 40.8%
averaged over the 18 models, 49.1% for the best one, and chain-of-thought leaves
it at 40.1%. C4 temporal dynamics, the shifts, is 43.0% and stays there. The
paper's own sentence is that the difficulty emerges when evidence has to be
integrated across the thread into a higher-level social judgment.
-->

---
layout: default
class: deck
---


# A conversation is a tree, not a document.

<figure class="slide4-figure">
  <img src="/illustrations/list-vs-tree.svg" alt="Eight comments shown twice: on the left as a flat numbered list in reading order, on the right as a reply tree where each comment hangs off the one it answers, with one branch running five replies deep." />
</figure>

<DeckFooter />

<!--
SPEAKER NOTES — Andrew · 0:45
Same eight comments, two shapes. On the left they are a numbered list — one
after another, the reading order a model gets as text. On the right the reply
lines are drawn back in, so each comment hangs off the one it answers, and one
branch runs five replies deep. The words are identical; the links are where the
context lives, and the model has to recover them from the flat text. Don't read
the list as a summary of the discussion — read it as the input the model
actually sees.
-->

---
layout: default
class: deck
---


# So what did the researchers do in LongSocialBench?

<div class="slide5-build">
  <div class="slide5-figures">
    <div class="figure"><b>94</b><span>complete discussions</span></div>
    <div class="figure"><b>1,462</b><span>verified questions</span></div>
    <div class="figure"><b>18</b><span>models put through them</span></div>
  </div>
  <div class="slide5-where">
    <p class="slide5-where-label">Threads came from:</p>
    <p class="slide5-site"><img src="/icons/hacker-news.svg" alt="" />Hacker News</p>
    <p class="slide5-site"><img src="/icons/reddit.svg" alt="" />Reddit r/ChangeMyView</p>
    <p class="slide5-site"><img src="/icons/stack-exchange.svg" alt="" />Stack Exchange</p>
  </div>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Andrew · 1:00
Ninety-four whole threads, from three sites with very different habits: Hacker
News, a Reddit debate forum, and Stack Exchange. They cut those into 1,462
questions, and each one was checked so that exactly one option is defensible —
so a wrong answer is a real miss, not a badly written question. Every item ships
with the complete thread, its reply structure, and the comments that justify the
answer. Eighteen models went through the whole set.
-->

---
layout: default
class: deck
---


# How does a model “see” a thread?

<div class="serialize-block">
  <p class="serialize-title">THE WHOLE PROMPT: ONE LINE PER COMMENT</p>
  <pre class="serialize"><code><span class="s-id">[12</span> | parent=<span class="s-lit">ROOT</span> | depth=<span class="s-num">0</span> | <span class="s-auth">kayak</span>]   Is public transit free here?
<span class="s-id">[48</span> | parent=<span class="s-num">12</span>   | depth=<span class="s-num">1</span> | <span class="s-auth">busfan</span>]  No — someone pays every ride.
<span class="s-id">[51</span> | parent=<span class="s-num">48</span>   | depth=<span class="s-num">2</span> | <span class="s-auth">city</span>]    Who pays — riders or the city?
<span class="s-id">[52</span> | parent=<span class="s-num">48</span>   | depth=<span class="s-num">2</span> | <span class="s-auth">fares</span>]   Fares cover most of it.</code></pre>
</div>

<div class="serialize-row">
  <div class="point">
    <b>73,000 tokens, median</b>
    <span>Roughly a short book. The longest thread runs to 119,000.</span>
  </div>
  <div class="point">
    <b>Four fields per comment</b>
    <span>id, parent, depth and author, then the text itself.</span>
  </div>
  <div class="point">
    <b>No tree in the prompt</b>
    <span>It is one flat list. The model has to rebuild the branches from the parent ids.</span>
  </div>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 1:00
The prompt is not a diagram — it is a flat text block, one line per comment: id,
parent, depth, author, then the text. The median thread is about 73,000 tokens
and the longest is 119,000, so the whole discussion goes in at once. Nothing in
that block draws the tree; the only way back is to follow the parent ids, and
that is what attention has to do while it runs across the whole input. This is
the technical heart: the paper is about representation, not a new model.
-->

---
layout: default
class: deck
---


# Models were tested on these six capabilities.

<div class="capability-card card-panel">
  <p class="cap-tier">One comment at a time</p>
  <div class="cap-row">
    <span class="cap-tag">C1</span>
    <b>Local social meaning</b>
    <span class="cap-q">What is this comment doing — supporting, arguing, or neither?</span>
    <span class="cap-pct">59.8%</span>
  </div>
  <div class="cap-row">
    <span class="cap-tag">C2</span>
    <b>Reply-pair interaction</b>
    <span class="cap-q">Does the reply agree with its parent, push back, or add to it?</span>
    <span class="cap-pct">50.7%</span>
  </div>

  <p class="cap-tier">The whole thread</p>
  <div class="cap-row">
    <span class="cap-tag">C3</span>
    <b>Collective structure</b>
    <span class="cap-q">How do the positions across the thread fit together?</span>
    <span class="cap-pct">40.8%</span>
  </div>
  <div class="cap-row">
    <span class="cap-tag">C4</span>
    <b>Temporal dynamics</b>
    <span class="cap-q">Where does the argument change as the thread runs on?</span>
    <span class="cap-pct">43.0%</span>
  </div>
  <div class="cap-row">
    <span class="cap-tag">C5</span>
    <b>Participant profile</b>
    <span class="cap-q">Where does one person's stance shift?</span>
    <span class="cap-pct">42.7%</span>
  </div>
  <div class="cap-row">
    <span class="cap-tag">C6</span>
    <b>Cross-subdiscussion</b>
    <span class="cap-q">How do two branches of the same thread differ?</span>
    <span class="cap-pct">38.6%</span>
  </div>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 1:00
The percentages are the full-context baseline, averaged over the 18 models
(Table 3). Walk down the six rows — the paper's C1 to C6. The first two only need one
comment in view, and the 18 models average about 55 there. The last four need
the wider thread: the positions across it, the turning point, one person's
drift, two branches compared. Those land in the high 30s and low 40s. Same
models, same threads — the drop comes from how far the evidence reaches.
-->

---
layout: default
class: deck
---


# Using these methods…

<div class="method-table card-panel">
  <div class="method-row">
    <img src="/icons/feather/file-text.svg" alt="" />
    <b>Full context</b>
    <span>The whole discussion is handed over at once, and the model answers from it. It sees every comment, but not how they connect.</span>
  </div>
  <div class="method-row">
    <img src="/icons/feather/edit-3.svg" alt="" />
    <b>Reasoning prompts</b>
    <span>Before answering, the model is told to list the evidence, follow how the argument changes, rule out wrong answers, and check itself.</span>
  </div>
  <div class="method-row">
    <img src="/icons/feather/search.svg" alt="" />
    <b>Retrieval</b>
    <span>A search step picks the comments that look relevant — by words, by meaning, or with another model — and only those are sent.</span>
  </div>
  <div class="method-row">
    <img src="/icons/feather/git-merge.svg" alt="" />
    <b>Structure-aware retrieval</b>
    <span>The search sends whole reply chains instead of single comments, so each reply arrives with the comment it answers.</span>
  </div>
</div>

<figure class="paper-quote method-quote">
  <blockquote>Reasoning methods are generally beneficial, while flat retrieval often reduces accuracy, especially on C3.</blockquote>
  <figcaption>Liu et al., EMNLP 2026 · Fig. 2</figcaption>
</figure>

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 1:15
Four kinds of help: hand over everything, tell it how to think, hand over what
search finds, or hand over whole reply subtrees. Reasoning prompts give the only
reliable gain, about two points. Flat retrieval usually hurts: word search lands
at 37.2% where simply reading the whole thread gets 43.9%. Structure-aware
retrieval is the best of the search family and still comes in at 41.1%, below
just giving the model everything. And none of them fixes the second half — even
with the right comments in front of it, the model still misreads them.
-->

---
layout: default
class: deck
---


# How well did they do?

<div class="results-framework">
  <div class="accuracy-panel card-panel">
    <h2>All 18 models · 1,462 questions</h2>
    <div class="accuracy-row floor"><div class="row-label"><span>Guessing</span><small>One in four by luck.</small></div><div class="accuracy-track"><i style="width:25%"></i></div><b>25.0%</b></div>
    <div class="accuracy-row"><div class="row-label"><span>Word search</span><small>Matching words, nothing else.</small></div><div class="accuracy-track"><i style="width:37.2%"></i></div><b>37.2%</b></div>
    <div class="accuracy-row"><div class="row-label"><span>Whole thread</span><small>Every comment at once.</small></div><div class="accuracy-track"><i style="width:43.9%"></i></div><b>43.9%</b></div>
    <div class="accuracy-row supplied"><div class="row-label"><span>Right comments supplied</span><small>The useful comments are given.</small></div><div class="accuracy-track"><i style="width:55%"></i></div><b>55.0%</b></div>
    <div class="accuracy-row"><div class="row-label"><span>Best setup</span><small>The best of 29 workflows.</small></div><div class="accuracy-track"><i style="width:63%"></i></div><b>63.0%</b></div>
    <div class="accuracy-row human pick"><div class="row-label"><span>Five readers</span><small>People on a separate short set.</small></div><div class="accuracy-track"><i style="width:72.4%"></i></div><b>72.4%</b></div>
  </div>

  <div class="oracle-panel card-panel">
    <h2>Claude Opus 4.7 · 510 questions</h2>
    <div class="oracle-row"><div class="row-label"><span>On its own</span><small>No help added.</small></div><b>63.1%</b><i></i></div>
    <div class="oracle-row"><div class="row-label"><span>Told where to look</span><small>The right replies are handed over.</small></div><b>66.7%</b><i>+3.6</i></div>
    <div class="oracle-row"><div class="row-label"><span>Told how to judge</span><small>A human labels what each reply is doing.</small></div><b>81.4%</b><i>+18.3</i></div>
    <div class="oracle-row pick"><div class="row-label"><span>Told both</span><small>Both kinds of help, supplied by hand.</small></div><b>98.6%</b><i>+35.5</i></div>
  </div>
</div>

<DeckFooter />

<!--
SPEAKER NOTES — Andrew · 2:15
Start on the left: even the best setup tops out at 63.0, and five readers get
72.4 on a separate 150-item set. Then the right, which is one model on 510 items.
Hand it the right replies and it moves 3.6 points. Hand it the right labels and
it jumps 18.3. So locating the evidence is the smaller half of the problem;
interpreting it is the rest. The 98.6 is an oracle — the labels were written by
hand — not something a system reached on its own.
-->

---
layout: default
class: deck
---


# How LongSocialBench improved on end-to-end reasoning


<div class="pipe-flow">
  <div class="pipe-step">
    <span class="pipe-icon" style="--icon: url(/icons/feather/git-branch.svg)"></span>
    <p class="pipe-stage"><em>01</em><span class="pipe-dash">—</span>Enumerate</p>
    <p class="pipe-desc">Identify the relevant comments and reply branches.</p>
    <p class="pipe-tag">Evidence localization</p>
  </div>
  <div class="pipe-arrow" aria-hidden="true"></div>
  <div class="pipe-step">
    <span class="pipe-icon" style="--icon: url(/icons/feather/tag.svg)"></span>
    <p class="pipe-stage"><em>02</em><span class="pipe-dash">—</span>Label</p>
    <p class="pipe-desc">Evaluate each comment against the question’s criterion.</p>
    <p class="pipe-tag">Evidence interpretation</p>
  </div>
  <div class="pipe-arrow" aria-hidden="true"></div>
  <div class="pipe-step">
    <span class="pipe-icon" style="--icon: url(/icons/feather/list.svg)"></span>
    <p class="pipe-stage"><em>03</em><span class="pipe-dash">—</span>Aggregate</p>
    <p class="pipe-desc">Combine the labeled evidence to determine the answer.</p>
    <p class="pipe-tag">Final reasoning</p>
  </div>
</div>

<div class="pipe-bottom">
  <div class="pipe-gain">
    <p class="pipe-kicker">Performance improvement</p>
    <p class="pipe-big"><span class="from">63.1%</span><span class="arrow">→</span><span class="to">70.0%</span></p>
    <p class="pipe-delta">+6.9 percentage points</p>
    <p class="pipe-note">Without supplied correct annotations</p>
  </div>
  <div class="pipe-chart">
    <div class="pipe-bar-row alone">
      <div class="pipe-bar-head"><span>Standard reasoning</span><b>63.1%</b></div>
      <div class="pipe-bar-track"><i style="width:63.1%"></i></div>
    </div>
    <div class="pipe-bar-row pipeline">
      <div class="pipe-bar-head"><span>Structured pipeline</span><b>70.0%</b></div>
      <div class="pipe-bar-track"><i style="width:70%"></i></div>
    </div>
    <div class="pipe-bar-row ceiling">
      <div class="pipe-bar-head"><span>Supplied correct labels <em class="oracle">oracle</em></span><b>81.4%</b></div>
      <div class="pipe-bar-track"><i style="width:81.4%"></i></div>
    </div>
  </div>
</div>

<p class="pipe-takeaway">Structured reasoning improves accuracy, but interpreting evidence remains a bottleneck.</p>
<p class="pipe-source">Claude Opus 4.7 · 510 questions · Liu et al., EMNLP 2026 · Table 21</p>

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 1:00
Same model, same 510 questions. End-to-end means one pass over the whole thread;
this splits the work into three tasks: find the comments, judge each against the
criterion, then combine them. The staged version reaches 70.0, against 63.1 for
standard reasoning, so the split buys 6.9 points. The ceiling says where the loss
sits: handing over the labels takes the same model to 81.4. The weak step is
interpretation, not search. That 81.4 is an oracle, not a system result.
-->

---
layout: default
class: deck
---


# A conversation is a tree, not a document.

<div class="closing">
  <div class="closing-panel card-panel">
    <p class="closing-kicker">Conclusion</p>
    <div class="closing-point">
      <span class="closing-num">01</span>
      <div>
        <b>Access does not equal understanding.</b>
        <p>A model can read the entire discussion and still misunderstand it.</p>
      </div>
    </div>
    <div class="closing-point">
      <span class="closing-num">02</span>
      <div>
        <b>Structure matters.</b>
        <p>Understanding a conversation requires following replies, branches, and participants.</p>
      </div>
    </div>
    <div class="closing-point">
      <span class="closing-num">03</span>
      <div>
        <b>Finding evidence is only half the problem.</b>
        <p>Models must also interpret it correctly and combine it into a meaningful answer.</p>
      </div>
    </div>
  </div>
  <div class="closing-art">
    <img src="/illustrations/conclusion-tree.svg" alt="A muted reply tree with one connected branch highlighted in teal." />
  </div>
</div>

<p class="closing-line">Better reasoning, not just bigger context windows.</p>

<DeckFooter />

<!--
SPEAKER NOTES — Andrew · 1:00
Close on the line the deck opened with. The main takeaway from LongSocialBench is
that more context does not automatically buy understanding. A model can read the
whole discussion and still miss it, because it has to follow the replies, the
branches and the participants; finding the evidence is only half the job, and the
other half is interpreting it and combining it into an answer. Improving those
capabilities is what builds better systems for long conversations. End on:
better reasoning, not just bigger context windows.
-->

---
layout: default
class: deck
---


# Thread Detective

<DemoActivity />

<DeckFooter />

<!--
SPEAKER NOTES — Kevin · 5:00 activity
Hand out the link or QR code and start them together. The game explains itself
one screen at a time, so walk around and only step in if someone is stuck. Each
round ends with one line that names the paper table behind it: the flat list,
the two question types, what keyword search finds, and how hard judging is.
Everyone finishes on "You vs. AI", where their own answers sit beside Claude
Opus 4.7, GPT-5, Gemini 2.5 Pro and the 18-model average. At 5:00, ask for a
show of hands: who beat Claude Opus 4.7 on sorting the reply cards, and who got
the joke card wrong? That second question sets up the closing point: judging is
hard even when you know where to look. If time is short, play round 4 only and
skip to the results. If the site or Wi-Fi fails, walk the screenshots in the demo
repository's demo/fallback/ directory.
-->

---
layout: default
class: deck questions
---


# Questions

<QuestionReveal />

<DeckFooter />

<!--
SPEAKER NOTES — Andrew and Kevin · 1:15
Let the room answer before you click. Each question has a one-line answer
underneath it; click it and it fades in, and it stays up when you move to the
next question, so the slide fills as you go. These are the three takeaways, not
new material. The tree gives reply relationships, who answered whom and how the
branches developed. Keyword search misses context, because replies rarely repeat
the words they answer. And even with the right comments, the model still has to
interpret them: their meaning, intent, and role. If nobody has an answer, do not
fill the silence — these answers are the summary.
-->
