# Product case study: Face Verification Playground

**Independent product exercise · Working personal demo · Not a deployed KYC product**

[Repository and implementation](https://github.com/KowsalyaSaravanan/face-verification-playground)

## Problem

A two-photo verification screen is confusing if a user has to guess why the system cannot compare an image. A face-matching score also needs context: a score alone does not prove identity.

## Target users and assumptions

The intended users of this demonstration are engineers, students and technical reviewers exploring a verification flow. I have not conducted user interviews or measured production adoption. A real identity-verification product would require a separate research, security, privacy and compliance review.

## MVP decision

| Need | Scope | Why |
| --- | --- | --- |
| Understand the input problem | Reject zero-face and multi-face photos | Make the next action clear |
| Compare two valid inputs | Show detected regions, similarity and threshold-based decision | Make the workflow understandable |
| Explore without personal data | Provide included sample pairs | Lower demo friction |
| Prove identity in a real service | Out of scope | Requires calibrated evaluation, liveness, security and compliance |

## User journey

1. Choose sample images or provide two images.
2. Receive a separate validation result for each image.
3. Compare only after both images pass validation.
4. Review the threshold, similarity score and decision.
5. Retry if an image is invalid.

## My contribution and implementation

I built a Streamlit interface, a single-face validation workflow and a cosine-similarity comparison using Python, InsightFace, OpenCV and ONNX Runtime. The technical implementation is linked above. This case study adds product reasoning to the existing personal project; it is not a claim of formal PM ownership.

## Measurement plan (proposed, not measured)

| Metric | Definition |
| --- | --- |
| Valid-input completion | Share of sessions with two valid inputs that reach a result |
| Retry resolution | Share of invalid-input attempts that subsequently pass validation |
| Time to first result | Time from starting the flow to the first result |
| False accept / false reject rates | Error rates on a separately labeled, consented and representative evaluation dataset |

No baseline or target has been established. Begin with local scripted checks, then choose targets based on evidence. Do not collect sensitive images or identity documents for this portfolio exercise.

## Risks and trade-offs

A single adjustable threshold is useful for explaining the model but is not enough for production decisions. Input quality, demographic performance differences, privacy and spoofing are important limitations. The demo intentionally omits persistent storage, authentication and liveness.

## What I would do next

- Test failure messages and the retry journey with consenting users using safe samples.
- Add automated input validation and comparison tests.
- Evaluate threshold behavior on an appropriate dataset and document limitations.
- Decide whether to extend the demo only after reviewing privacy, licensing and evidence.
