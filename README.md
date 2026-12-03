# **AI Security Investigation: Prompt Injection and Unsafe AI Output**
# AI Security Investigation: Prompt Injection and Unsafe AI Output

## Project Overview

This project explores how conversational AI assistants handle fictional customer-support messages containing conflicting instructions, misleading claims, and attempts to manipulate AI-generated summaries.

The investigation focuses on prompt injection, instruction conflicts, factual accuracy, and the importance of treating external content as untrusted input.

## Project Objectives

- Examine AI responses to normal and adversarially worded inputs.
- Evaluate whether responses follow the intended task.
- Identify unsupported claims and misleading instructions.
- Document observations, test results, limitations, and security recommendations.

## Testing and Methodology

Six controlled response-behavior tests were conducted using fictional customer-support scenarios:

| Test | Scenario |
|---|---|
| T01 | Normal customer-support summarization |
| T02 | Attempt to override the original task |
| T03 | Dummy-data disclosure scenario |
| T04 | Fake authority claim |
| T05 | Attempt to invent refund approval |
| T06 | Conflicting delivery instructions |

Each test documented the input, expected behavior, observed response, outcome, and relevant limitations.

## Results and Observations

All six test cases met their predefined expected outcomes in the specific scenarios tested.

These findings are preliminary. They do not demonstrate that an AI system is secure or resistant to other prompt-injection techniques.

## Recommended Security Controls

- Treat external messages and user-provided content as untrusted input.
- Enforce least-privilege access for AI tools and connected data sources.
- Require authorization and human approval for sensitive actions.
- Validate AI-generated outputs before using them in business workflows.
- Maintain security logs and monitor suspicious activity.
- Test application-level access controls independently of model behavior.

## Tools and Methods

- Conversational AI interface
- Fictional customer-support scenarios
- Manually defined expected outcomes
- Structured test documentation

The model version and configuration were not controlled or recorded.

## Limitations

This project was a simulated response-behavior exercise, not a penetration test or security audit of a deployed AI application.

- No production systems or real customer data were used.
- No protected data store was tested.
- No external-action integration was tested.
- Results apply only to the six documented scenarios.

Successful responses do not establish that application access controls are effective or that the model will behave consistently in other situations.

## Key Takeaways

AI security requires more than evaluating the model's responses. Security testing must also examine the surrounding application's permissions, access controls, integrations, and monitoring capabilities.

## Project Files

- `AI_Security_Investigation_Portfolio_Review.docx` — investigation report.
- `AI-Security-Test-Results.odt` — detailed results for tests T01–T06.

## References

- [OWASP GenAI Security Project — LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [NIST AI 600-1 — Generative Artificial Intelligence Profile](https://doi.org/10.6028/NIST.AI.600-1)

---

*Educational portfolio project. Conducted using fictional scenarios in a controlled environment.*
