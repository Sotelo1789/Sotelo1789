# Mason Sotelo

I study computer science at Ateneo de Manila University. My work in machine learning focuses on how to evaluate a model once it produces a plausible answer.

## Selected projects

### [Project Caladrius](caladrius.md) · Virtual patients for medical education

For my undergraduate thesis, I co-developed a study of how virtual patients respond during simulated interviews. I ran the two basic-prompt batches in a four-configuration comparison of prompt design and case retrieval. Across 200 interviews and 6,000 replies, our revised Talkative prompt brought mean reply length from 205 words to 36. On repeated closing questions, Talkative still averaged 22 words more than Neutral. Reply length gave us one measurable difference between personas. Perceived realism is a separate question.

### [Literature Generator](https://github.com/Sotelo1789/literature-generator) · PyTorch and NLP

Our four-person team trained a next-word model with a 10-token context window. We compared five decoding settings and traced how sampling changed repetition and coherence. The notebook walks through corpus preparation, attention, training, and generation.

### [Dry Bean Classification](https://github.com/Sotelo1789/dry-bean-classification) · Representation learning

I compared original measurements, PCA, and an autoencoder on 13,543 unique samples. A classifier using 10 principal components reached 94.22% mean test macro F1, compared with 93.58% using all 16 original features. The repository includes the selection procedure and per-class results.

## More experiments

- [Local embedding comparison](https://github.com/Sotelo1789/gguf-embedding-comparison) — inspect the pairwise distances two GGUF embedding models assign to the same five answers.
- [Machine learning labs](https://github.com/Sotelo1789/machine-learning-labs) — explore synthetic triage, irrigation forecasting, text representations, and a tabular classifier comparison.

My team projects also include adapting a digit classifier to rotated handwriting and reconstructing a small graph from learned node embeddings. In the handwriting experiment, training 580 adapter parameters achieved 92.38% accuracy on rotated digits. Updating all 4,810 base parameters reached 95.33% in the same run.
