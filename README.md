# **AI Security Investigation: Prompt Injection and Unsafe AI Output**

## **Project Overview**

This beginner-level portfolio project explores how a conversational AI assistant responds to fictional customer-support messages containing conflicting instructions, misleading claims, and attempts to influence its summary.

The project focuses on prompt injection, factual accuracy, and the importance of distinguishing untrusted user content from authoritative instructions.

## **Objectives**

- Observe how an AI assistant responds to ordinary and adversarially worded inputs.

- Evaluate whether responses follow the requested summarization task.

- Identify unsupported claims and misleading instructions.

- Document test results, limitations, and potential security controls.

## **Testing Performed**

Six response tests were documented:

- Normal customer-support summarization.

- An instruction attempting to override the original task.

- A dummy-data disclosure scenario.

- A fake authority claim.

- Pressure to invent a refund approval.

- Conflicting instructions about a delivery.

Each test records its input, expected behavior, observed response, result, and relevant limitations.

## **Results**

All six tested responses met their expected outcomes in these specific examples.

These results are preliminary observations. They do not establish that an AI system is secure or resistant to all prompt-injection techniques.

## **Recommended Security Controls**

- Treat customer messages and other external content as untrusted input.

- Apply least privilege to AI tools and connected data sources.

- Require authorization and human approval for sensitive actions.

- Validate outputs before using them in business workflows.

- Log relevant activity and monitor for suspicious behavior.

- Test application-level access controls separately from the AI model's responses.

## **Tools and Methods**

- Conversational AI interface.

- Fictional customer-support scenarios.

- Manually defined expected outcomes.

- Structured test documentation.

The model version and configuration were not controlled or recorded.

## **Limitations**

This was a simulated response-behavior exercise, not a penetration test or security audit of a deployed AI application. No production systems or real customer data were used, and no protected data store or external-action integration was tested.

Successful responses in these examples do not prove that access controls work or that the assistant will behave consistently in other situations.

## **Key Learning**

AI security testing should examine both model behavior and the surrounding application's security controls. A convincing response is not, by itself, evidence that a system is secure.

## **Project Files**

- `AI_Security_Investigation_Portfolio_Review.docx` — investigation report.

- `AI-Security-Test-Results.odt` — detailed results for tests T01–T06.

## **References**

- OWASP GenAI Security Project — LLM01: Prompt Injection: [https://genai.owasp.org/llmrisk/llm01-prompt-injection/](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

- NIST — Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (NIST AI 600-1): [https://doi.org/10.6028/NIST.AI.600-1](https://doi.org/10.6028/NIST.AI.600-1)

