# Surveyor (Survey Responder)

!!! enterprise "Enterprise Feature"
    The Surveyor module is available exclusively in OpenGRC Enterprise. [Learn more about Enterprise](https://opengrc.com).

OpenGRC Surveyor automates the process of responding to vendor security questionnaires, RFPs, and compliance assessments. Using AI, Surveyor searches your organization's documented policies, procedures, standards, and control implementations to generate evidence-based responses.

## Overview

Surveyor helps organizations:

- Respond to vendor security questionnaires in minutes instead of hours
- Generate evidence-based answers grounded in your documented security posture
- Process individual questions or batch-upload entire questionnaires via CSV
- Receive structured assessments with verdict, confidence, and coverage ratings
- Track batch processing jobs with real-time progress updates

## How It Works

```mermaid
block-beta
    columns 4
    step1["Submit\nQuestion"]
    space
    step2["AI Searches\nYour Evidence"]
    space
    step3["Generate\nResponse"]
    space
    step4["Review &\nDeliver"]

    step1 --> step2
    step2 --> step3
    step3 --> step4
```

1. **Submit a question** -- Enter a single question or upload a CSV file with multiple questions
2. **Evidence gathering** -- Surveyor searches your policies, procedures, standards, and implementations for relevant evidence
3. **AI response generation** -- An AI agent crafts a professional response with supporting assessment details
4. **Review and deliver** -- Review the response, adjust if needed, and deliver to the requesting party

![A sample question and the response Surveyor generated](../img/enterprise/surveyor.png)
