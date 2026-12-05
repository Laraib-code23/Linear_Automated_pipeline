
```Readme
# One Idea, Three Posts

An AI-powered **n8n workflow** that transforms a single content idea and a requested writing tone into three ready-to-post, platform-specific social media drafts for **LinkedIn**, **X (Twitter)**, and **Instagram**.



---

## Overview

Repurposing a single concept across multiple social media platforms requires adjusting length, tone, and formatting for each audience. This automated content pipeline takes a raw `idea` and `tone`, processes them through **Anthropic Claude** using a structured prompt, enforces a strict JSON schema, and validates character limits before outputting clean, ready-to-use drafts.

---

## Key Features

- **Multi-Platform Generation:** Produces tailored drafts for LinkedIn, X, and Instagram from a single input.
- **Adaptable Across Content & Tones:** Tested with multiple distinct ideas and writing tones (e.g., warm/playful, formal/corporate, educational), proving that one workflow reliably adapts to different content types without code or node changes.
- **Structured JSON Output:** Uses a Structured Output Parser to guarantee predictable, automation-ready JSON with `linkedin`, `x`, and `instagram` keys.
- **Automated Length Guardrail:** Validates that the X draft is strictly under 280 characters (`x.length < 280`) and halts with an error if the limit is exceeded.

---

## Workflow Architecture

1. **Edit Fields (Set):** Accepts two input parameters: `idea` and `tone`.
2. **Basic LLM Chain:** Connects the inputs and system prompt to the language model.
3. **Anthropic Chat Model (Claude):** Generates platform-specific social media copy using a Role-Task-Format prompt.
4. **Structured Output Parser:** Enforces valid JSON output matching the required schema.
5. **Validation Check:** Evaluates `x.length < 280`. If the X post is 280 characters or longer, the workflow stops with an error requesting a shorter draft.

---

## Platform Formatting Rules

| Platform | Style & Formatting Rules |
| :--- | :--- |
| **LinkedIn** | Professional tone, 2–4 short paragraphs, no hashtags |
| **X (Twitter)** | Punchy and concise, strictly under 280 characters (including spaces) |
| **Instagram** | Engaging caption paired with 5–8 relevant hashtags |

---

## How to Run

1. Import or open the workflow JSON file in your **n8n** instance.
2. Add your **Anthropic API credentials** in the Anthropic Chat Model node.
3. Open the **Edit Fields (Set)** node and enter:
   - `idea`: Your core topic or announcement.
   - `tone`: The desired writing style.
4. Click **Execute workflow**.
5. Review the final output node for the validated JSON response.

---

## Example Usage

### Input
```json
{
  "idea": "A small coffee shop launching a loyalty app",
  "tone": "Warm, confident, slightly playful"
}
```

### Output
```json
{
  "linkedin": "Professional LinkedIn post (2–4 short paragraphs, no hashtags)",
  "x": "X post strictly under 280 characters",
  "instagram": "Engaging Instagram caption with 5–8 hashtags"
}
```

---

## Validation Rule

```text
x.length < 280
```
If `x.length >= 280`, execution stops with an error to prevent oversized posts from passing downstream.

---

## Acknowledgments

- **Trainer:** Sir Talha Khan
- **Collaborator:** Tanzeel Ahmad

```
