# Optimize generative AI systems and model performance

[AI-300 home](../../README.md) · Domain 5 · 10–15% · [Browse readings](#study-resources)

**Is the failure in retrieval or generation?** Use judged passages to tune search and distinguish a missing fact from a persistent behavior that warrants training.

Start with [Preserve an exact parcel code](preserve-an-exact-parcel-code/README.md).

| Decision | What to establish |
| --- | --- |
| Preserve an exact parcel code | Compare lexical matches with vector neighbors before changing the generator. |
| Score the retrieval change | Count relevant hits before examining generated answers. |
| Choose the training signal | Match the tuning method to the supervision available. |
| Promote a tuned model with a fallback | Compare its gains with safety, cost and performance limits. |

## Try it

An assistant quotes last month's cutoff. The updated document is absent from the index. Should you train first?

**Answer.** Refresh the corpus and check retrieval of the new cutoff first. Training on stale evidence would leave the missing source unresolved.

<a id="study-resources"></a>

## Explore by topic

### Preserve an exact parcel code

Why does semantic search miss a short identifier? Compare lexical matches with vector neighbors before changing the generator.

[Practice this decision](preserve-an-exact-parcel-code/README.md) · 9 min

- [Optimize retrieval-augmented generation (RAG) performance and accuracy](https://learningpathx.com/material/AI-300/optimize-retrieval-augmented-generation-rag-performance-and-accuracy.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Material*
- [AI-300: Designing Vector, Keyword, and Hybrid RAG Retrieval](https://learningpathx.com/news/ai-300-designing-vector-keyword-and-hybrid-rag-retrieval.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*
- [AI-300: Selecting and Adapting Embedding Models](https://learningpathx.com/news/ai-300-selecting-and-adapting-embedding-models.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*

### Score the retrieval change

Did more useful passages reach the model? Count relevant hits before examining generated answers.

[Practice this decision](score-the-retrieval-change/README.md) · 7 min

- [AI-300: Lab: Comparing RAG Retrieval Configurations](https://learningpathx.com/news/ai-300-lab-comparing-rag-retrieval-configurations.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*

### Choose the training signal

Do reviewers know the right answer or only which reply is better? Match the tuning method to the supervision available.

[Practice this decision](choose-the-training-signal/README.md) · 9 min

- [Implement advanced fine-tuning and model customization](https://learningpathx.com/material/AI-300/implement-advanced-fine-tuning-and-model-customization.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Material*
- [AI-300: Choosing Supervised, Preference, and Reinforcement Fine-Tuning](https://learningpathx.com/news/ai-300-choosing-supervised-preference-and-reinforcement-fine-tuning.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*
- [AI-300: Qualifying Synthetic Fine-Tuning Data](https://learningpathx.com/news/ai-300-qualifying-synthetic-fine-tuning-data.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*

### Promote a tuned model with a fallback

When should a tuned model stay in staging? Compare its gains with safety, cost and performance limits.

[Practice this decision](promote-a-tuned-model-with-a-fallback/README.md) · 9 min

- [AI-300: Promoting and Operating Fine-Tuned Models](https://learningpathx.com/news/ai-300-promoting-and-operating-fine-tuned-models.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=domain_reference__tuning) *Guide*
