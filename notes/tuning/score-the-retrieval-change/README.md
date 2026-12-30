# Score the retrieval change

[AI-300](../../../README.md) / [Optimize generative AI systems and model performance](../README.md) · Practice lesson · 7 min

**Did more useful passages reach the model?** Count relevant hits before examining generated answers.

## Core concepts

Recall at k divides retrieved relevant documents by all judged relevant documents. Precision at k divides by returned slots. Decide whether to average per query or pool counts before comparing variants.

## Worked example

For a query with four relevant documents, two hits in three slots give recall 0.5 and precision about 0.67.

Use unique passage IDs for the hit count. A repeated result occupies a slot but cannot recover a second relevant document.

```python
from fractions import Fraction
def metrics(results, relevant):
    hits = len(set(results) & relevant)
    return Fraction(hits, len(relevant)), Fraction(hits, len(results))

assert metrics([1, 3, 7], {1, 2, 3, 4}) == (Fraction(1, 2), Fraction(2, 3))
assert metrics([1, 1, 7], {1, 2, 3, 4}) == (Fraction(1, 4), Fraction(1, 3))
```

## Practice

A and B return five passages each. A finds two of four relevant sources and B finds three. Compute both measures and design the next test.

**Answer key**

A gives 50% recall and 40% precision. B gives 75% and 60%. Repeat across representative query types. Randomize comparable users between versions, keep generation fixed and monitor supported answers and latency before expanding.

## References

- [AI-300: Lab: Comparing RAG Retrieval Configurations](https://learningpathx.com/news/ai-300-lab-comparing-rag-retrieval-configurations.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__score-the-retrieval-change) *Guide*
