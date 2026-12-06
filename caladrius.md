# Project Caladrius

**Undergraduate thesis in progress · Virtual patient simulation**

A medical student interviews a simulated patient. The patient needs to communicate the case while sustaining a recognizable conversational style. Our Talkative persona initially averaged about 205 words per reply, which made a simulated exchange hard to conduct.

## How we evaluated the change

We crossed two prompt designs (basic and structured) with two ways of supplying the case (full context and retrieval). I ran the basic-prompt batches for both context settings. Fixed questions and separate interview histories let us compare how the personas behaved as conversations progressed.

The same-model follow-up covered 200 simulated interviews and 6,000 replies. After the prompt revision, Talkative averaged 36 words per reply, about 83% shorter. It still averaged about 22 words more than Neutral on the repeated closing questions.

## What the result supports

Length is directly measurable. A shorter reply can still sound talkative relative to another persona, but the word count alone cannot establish whether the interaction feels realistic. Our estimated tone difference on routine questions was inconclusive. A blinded human review of paired conversations would address that question more directly.

[Back to selected projects](README.md)
