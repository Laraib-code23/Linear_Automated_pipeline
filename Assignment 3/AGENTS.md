# One Idea, Three Posts

This n8n workflow turns one content idea and a requested tone into three ready-to-post social media drafts: LinkedIn, X, and Instagram.

## What it does

1. Takes an `idea` and a `tone` as input.
2. Sends them to Claude through n8n’s Basic LLM Chain.
3. Generates platform-specific drafts.
4. Returns structured JSON containing `linkedin`, `x`, and `instagram`.
5. Checks that the X draft is under 280 characters.
6. Stops with an error if the X draft is 280 characters or longer.

## Model used

- Anthropic Claude, connected through n8n’s Anthropic Chat Model node.
- The model is connected to the Basic LLM Chain node.
- A Structured Output Parser enforces the required JSON structure.

## How to run it

1. Open the workflow in n8n.
2. Open **Edit Fields (Set)**.
3. Enter:
   - `idea`: the content idea.
   - `tone`: the desired writing tone.
4. Click **Execute workflow**.
5. Review the final output JSON.

## Input

```json
{
  "idea": "A small coffee shop launching a loyalty app",
  "tone": "Warm, confident, slightly playful"
}
```

## Output

```json
{
  "linkedin": "Professional LinkedIn post",
  "x": "X post under 280 characters",
  "instagram": "Instagram caption with hashtags"
}
```

## Platform rules

- **LinkedIn:** Professional, 2–4 short paragraphs, no hashtags.
- **X:** Under 280 characters, including all characters and spaces.
- **Instagram:** Engaging caption with 5–8 hashtags.

## Validation

The workflow checks:

```text
x.length < 280
```

If the X post is 280 characters or more, the workflow stops with an error and asks for a shorter draft.

## Prompt

The workflow uses a role-task-format prompt. It instructs Claude to act as a social media copywriter, create three drafts, follow each platform’s length and style rules, avoid unsupported claims, and return valid JSON.

## Screenshots
Here I added the screenshots of my assignments.

 image_1: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_1.jpeg

 image_2: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_2.jpeg
 
 image_3: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_3.jpeg
 
 image_4: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_4.jpeg
 
 image_5: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_5.jpeg
 
 
 image_6: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_6.jpeg
 
 image_7: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_7.jpeg

image_8: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_8.jpeg
 

 image_9: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_19.jpeg
 
 image_10: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_1.jpeg
 
 image_11: https://github.com/Laraib-code23/Linear_Automated_pipeline/blob/main/Assignment%203/screenshots/ss_11.jpeg
