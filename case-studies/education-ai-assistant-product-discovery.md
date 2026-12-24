# Product discovery concept: AI knowledge assistant for education

**Independent product-management exercise · Proposed concept, not a shipped project**

## Problem statement

School staff may need to answer repeated questions using policy documents, schedules and guidance. Manual searching can be slow, and a fluent AI answer is not useful if it is unsupported or out of date.

This is a hypothetical product concept informed by my AI engineering background. It does not describe a named client, confidential company implementation, verified commercial results or completed user research.

## Discovery plan

Interview a small group of administrators and support staff who volunteer to participate. Ask which questions recur, how answers are verified today, which information is sensitive and when a human must intervene. Use only sample or public documents in any prototype.

## Hypothesis

A document-grounded assistant that shows its supporting source and escalates uncertain requests could reduce lookup effort while preserving trust. Validate this before deciding to build.

## MVP scope and prioritization

| Priority | Feature | Acceptance condition |
| --- | --- | --- |
| Must | Search approved documents | Returned answers cite retrieved sources |
| Must | Uncertainty handling | Unsupported answers are declined or escalated |
| Must | Access boundaries | A user cannot retrieve documents outside their authorized scope |
| Should | Feedback | Reviewers can label an answer helpful, unsupported or incomplete |
| Later | Voice and multi-agent orchestration | Add only if the discovery evidence supports the need |

## Technical proposal

A Python/FastAPI service retrieves relevant text from approved documents using embeddings and a vector index, sends grounded context to an LLM and returns an answer with references. Use a small evaluation dataset with expected evidence, negative examples and ambiguous questions before evaluating any workflow expansion.

## Success criteria (proposed, not measured)

- Grounded answer rate on a labeled evaluation set.
- Unsupported-answer and appropriate-escalation rates.
- Median lookup time compared with a manual baseline.
- Reviewer-rated usefulness and cost per answered request.

Establish baselines and targets through discovery and evaluation, rather than inventing outcomes.

## Risks

Incorrect answers, stale documents, prompt injection, unauthorized access, evaluation bias and unnecessary infrastructure cost. Treat a clear refusal or escalation as preferable to a confident unsupported answer.

## Delivery plan

1. Discovery and problem validation.
2. Small MVP with approved non-sensitive documents.
3. Offline evaluation and failure review.
4. Limited usability test with consenting participants.
5. Decide whether to proceed, revise, or stop.

This concept is a learning artifact for demonstrating AI product discovery, prioritization, evaluation and implementation trade-offs.
