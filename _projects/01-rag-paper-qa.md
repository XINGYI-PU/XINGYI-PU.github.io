---
layout: page
title: Retrieval-Augmented Question Answering for Scientific Papers
description: I compared Qwen2.5-7B and Mistral-7B with and without retrieval on 22 questions from 10 QASPER papers. Both models scored higher with retrieval on this sample.
importance: 1
selected: true
category: applied-ai
github: https://github.com/XINGYI-PU/rag-paper-qa
---

**2026 · Independent course project**

## Overview

Does giving a language model relevant passages from a paper improve its answers about that paper? I built a retrieval-augmented generation (RAG) pipeline and tested two models on the same 22 questions from 10 papers in the QASPER dataset.

## Technical approach

- I split each paper into overlapping passages, encoded them with BGE-M3, and indexed the embeddings with FAISS.
- For each question, I compared answers from Qwen2.5-7B and Mistral-7B with and without passages retrieved by cosine similarity.
- I built a Streamlit interface to inspect answers alongside retrieved passages and similarity scores.

## Results

I scored each answer manually on a scale from 0 (incorrect) to 2 (correct). On this sample, both models earned higher mean scores with retrieval.

- **Qwen2.5-7B** went from 0.18 without retrieval to 1.64 with retrieval.
- **Mistral-7B** went from 0.14 without retrieval to 1.27 with retrieval.

**Technologies:** Python, Hugging Face Transformers, BGE-M3, FAISS, and Streamlit.

[View source code and documentation on GitHub]({{ page.github }}).
