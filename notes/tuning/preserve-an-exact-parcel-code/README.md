# Preserve an exact parcel code

[AI-300](../../../README.md) / [Optimize generative AI systems and model performance](../README.md) · Practice lesson · 9 min

**Why does semantic search miss a short identifier?** Compare lexical matches with vector neighbors before changing the generator.

[Lab 5.2](#lab-52-replace-a-vector-index)

## Core concepts

Hybrid retrieval can combine precise token matches with paraphrase similarity. Chunk boundaries must preserve exceptions. When changing embedding models, rebuild compatible document vectors and compare using the same judged set.

## Worked example

A chunk ends after free returns. The next line excludes chilled goods. Retrieving only the first passage gives incomplete evidence even when the similarity score is high.

## Practice

Queries include literal Z19 and a paraphrase of chilled return. Vector retrieval finds the paraphrase only. Keyword search finds Z19 only. Propose a test that improves both.

**Answer key**

Fuse keyword and vector rankings, retain the exception with the rule and sweep the cutoff against judged results for both groups. Compare an adapted embedding on the same held-out labels with a rebuilt index. Avoid mixing incompatible vector spaces.

### Lab 5.2 Replace a vector index

**Your turn.** The new encoder produces the same vector length. Can its queries run against the old embedding space?

**Lab answer 5.2**

Equal dimensions do not guarantee aligned meanings. Re-embed the corpus, test matched encoders and retain the former index for rollback.

## References

- [Optimize retrieval-augmented generation (RAG) performance and accuracy](https://learningpathx.com/material/AI-300/optimize-retrieval-augmented-generation-rag-performance-and-accuracy.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__preserve-an-exact-parcel-code) *Material*
- [AI-300: Designing Vector, Keyword, and Hybrid RAG Retrieval](https://learningpathx.com/news/ai-300-designing-vector-keyword-and-hybrid-rag-retrieval.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__preserve-an-exact-parcel-code) *Guide*
- [AI-300: Selecting and Adapting Embedding Models](https://learningpathx.com/news/ai-300-selecting-and-adapting-embedding-models.html?utm_source=github&utm_medium=referral&utm_campaign=ai-300_study_pack&utm_content=lesson_reference__preserve-an-exact-parcel-code) *Guide*
