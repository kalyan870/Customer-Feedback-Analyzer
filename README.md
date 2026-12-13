# FeedbackIQ — Customer Feedback Analyzer

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2FCustomer-Feedback-Analyzer-181717?style=flat-square&logo=github)](https://github.com/kalyan870/Customer-Feedback-Analyzer) [![Primary language](https://img.shields.io/badge/Primary%20language--2563eb?style=flat-square)](https://github.com/kalyan870/Customer-Feedback-Analyzer) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://react-9bhfes.onspace.build/)

**A hosted prototype for collecting customer feedback and exploring sentiment, trends, and recurring themes.** This repository is the project showcase and documentation; it does not contain the hosted app's source code.

<p align="center">
  <a href="https://react-9bhfes.onspace.build/"><strong>Open Feedback Form</strong></a>
  ·
  <a href="https://react-9bhfes.onspace.build/dashboard"><strong>Open Dashboard</strong></a>
</p>

![Earlier FeedbackIQ concept dashboard](docs/images/feedbackiq-early-concept-dashboard.png)

*Earlier concept screenshot; the current hosted interface may look different.*

## What you can explore

The hosted interface currently exposes these views:

- **Public form:** enter feedback with product, category, rating, and submission channel fields.
- **Dashboard:** view sentiment summaries, rating and response counts, a sentiment trend chart, and recent feedback.
- **Feedback browser:** review entries and filter by sentiment, product, or category; change the sort order.
- **Analytics:** explore sentiment-over-time, score-gauge, and category-performance visualizations.
- **Keyword view:** inspect a sentiment-colored keyword cloud and ranked terms.

The interface displays sample-looking entries and summary values. Treat them as demonstration content: this repository does not include source data, an evaluation set, or evidence that the displayed percentages represent measured production accuracy.

## Project context

Customer feedback arrives through forms, app reviews, support conversations, and other channels. FeedbackIQ explores an interface for organizing those signals so a team can spot recurring concerns and decide what to investigate.

The hosted landing page describes the interface as AI-powered and shows claims such as **98% accuracy** and **under one second** analysis. Those claims have not been independently verified: the app source, model configuration, backend, and benchmark results are not included here.

## Visual concepts

The repository keeps the original concept artwork as reference material. These illustrations are **not verified diagrams of the hosted app's implementation**:

![Proposed retrieval-augmented feedback workflow](docs/images/feedbackiq-proposed-rag-workflow.png)

*Proposed RAG workflow concept. The depicted models, vector stores, services, and processing stages have not been confirmed in the hosted app.*

For the repository's conceptual architecture map, see [the architecture notes](docs/architecture.md) or the [editable SVG](docs/images/customer-feedback-analyzer-architecture.svg).

## Repository scope

This repo contains the project overview, concept images, and architecture notes. It currently has no frontend or backend source, dependency manifest, API implementation, model/provider settings, sample dataset, or evaluation code. As a result, the hosted interface cannot be installed, reproduced, or audited from this repository.

The hosted page identifies its UI stack as **React, TypeScript, and Tailwind CSS**. That is a statement shown by the hosted site, not a source-level verification from this repo. No model or retrieval stack is claimed here.

### Run locally

There are no local run or test commands because runnable application source and dependency files are not present.

## Before using real customer data

The public form asks for a name, email address, and feedback text. Use fictional test information while exploring. Before collecting real customer data, the app needs a documented privacy notice, retention and deletion policy, access controls, secure storage, and a clear account of any third-party AI processing.

## Suggested next steps

1. Add the actual frontend and backend source, with setup and deployment instructions.
2. Document which routes and data are live versus demo-only, including persistence and API behavior.
3. Identify each model/provider and its role; document prompts, limitations, and data handling.
4. Add a representative, privacy-safe evaluation dataset and report measured quality and latency before publishing performance claims.
5. Add automated checks for form validation, sentiment handling, filters, and failure states.

## Maintainer

[Saragadam Kalyan](https://github.com/kalyan870)
