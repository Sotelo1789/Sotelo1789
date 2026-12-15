# Caladrius

*Undergraduate thesis in progress · Ateneo de Manila University*

Caladrius lets medical students practice interviewing a virtual patient. Two patients with the same case history might tell their stories differently. One might volunteer details, while another waits for a follow-up question. We’re studying whether a language model can maintain those differences throughout an interview.

## Study design

We compared two prompt designs, basic and structured. For each design, we tested two ways to supply the patient’s history.

- **Full context** gives the model the entire case at the start of the interview.
- **Retrieval** supplies relevant parts of the case as the interviewer asks questions.

I ran both versions of the basic prompt. We used the same questions across interviews and kept each conversation’s history separate. Repeating questions near the end let us compare how the patients answered after different conversations.

## Evaluating conversational style

Our analysis of tone on routine questions was inconclusive. A next step would be to ask reviewers to read pairs of unlabeled transcripts and identify each patient’s conversational style.

[Back to Mason’s profile](https://github.com/Sotelo1789)
