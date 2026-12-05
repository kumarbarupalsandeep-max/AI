# Topic 02 — Zero-shot Prompting

**Project:** Artificial Intelligence (AI) — Deep Research & Study Notes  
**Owner / Content Creator:** Sandeep Barupal  
**Language:** Easy Hindi (Hinglish)  
**Phase:** 1 — Prompt Engineering  
**Topic Number:** 02 of 10  
**Copyright:** © 2026 Sandeep Barupal. Original educational notes; third-party names and trademarks belong to their respective owners.

> Ye notes easy Hinglish mein learning aur practical IT implementation ke liye banaye gaye hain.

## 1. Zero-shot Prompting kya hai?

Zero-shot Prompting ek prompting technique hai jisme hum AI ko task dete hain, lekin us task ko perform karne ke liye koi example (input-output demonstration) nahi dete.

Simple words mein: **AI ko batate hain ki kya karna hai, par pehle se sample result dikha kar nahi sikhate.**

Example:

```text
Classify this customer message as Positive, Negative, or Neutral:

"The support team solved my issue quickly."
```

Yahan AI ko task aur possible labels diye gaye hain, lekin koi sample classification nahi diya gaya. Isliye ye Zero-shot Prompting hai.

### Important distinction

- **Instruction dena:** Task ko clearly explain karna — ye allowed hai.
- **Context dena:** Task ke liye relevant background dena — ye bhi allowed hai.
- **Example dena:** Expected input-output sample dikhana — agar examples diye gaye, to prompt Few-shot ki taraf chala jata hai.

Zero-shot ka matlab context bilkul na dena nahi hai. Iska matlab hai task-specific demonstrations/examples na dena.

## 2. Zero-shot Prompting ka purpose

1. AI se bina sample examples diye task complete karwana.
2. Simple aur common tasks ko quickly perform karna.
3. Prompt likhne aur maintain karne ka effort kam karna.
4. Initial prototype aur quick experiments banana.
5. Ye check karna ki model instructions ko independently kitna achha follow karta hai.

## 3. Ye kaise kaam karta hai?

```text
User Task / Instruction
          |
          v
AI Model receives the prompt
          |
          v
Model uses learned patterns
and the provided context
          |
          v
Model generates a response
          |
          v
User reviews / validates output
```

AI model apni training se seekhe patterns aur current prompt mein di gayi information ka use karke response generate karta hai. Zero-shot prompt mein task-specific solved examples nahi diye jate.

## 4. Zero-shot Prompt ke important parts

Zero-shot prompt mein examples nahi hote, lekin prompt ko clear banane ke liye ye details di ja sakti hain:

| Part | Kya batana hai? |
|---|---|
| Task | AI ko kya karna hai |
| Input | Kis text, data ya problem par kaam karna hai |
| Instructions | Task perform karne ke rules |
| Constraints | Kya karna ya avoid karna hai |
| Output Format | Result kis format mein chahiye |
| Context (optional) | Task samajhne ke liye relevant background |

**Note:** Ye parts prompt ko clear banate hain. Inmein se koi solved input-output demonstration dena zaroori nahi.

## 5. Practical Examples

### Example 1 — Sentiment Analysis

```text
Task:
Identify the sentiment of the following customer feedback.

Feedback:
"The product is useful, but delivery was very late."

Return only one label:
Positive, Negative, or Neutral.
```

Possible output: `Negative` ya `Mixed` — ye depend karega ki aapne allowed labels kaise define kiye hain. Agar sirf 3 labels allowed hain, to AI ko unhi mein se ek choose karne ko kahein.

### Example 2 — Text Summarization

```text
Summarize the following project update in 3 concise bullet points.
Keep important deadlines, blockers and completed work.
Do not add information that is not present in the text.

[Paste project update here]
```

### Example 3 — Language Translation

```text
Translate the following English text into simple Hindi.
Preserve the original meaning and do not add explanations.

Text:
"Regular testing helps identify defects before release."
```

### Example 4 — IT Bug Classification

```text
Classify this bug report into one category:
UI, Backend, Database, Security, or Performance.

Bug report:
"After submitting the profile form, the page keeps loading
and the updated information is not displayed."

Return:
Category: <one category>
Reason: <one short sentence>
```

Yahan categories aur output format specify kiya gaya hai, lekin koi solved bug-report example nahi diya gaya. Isliye ye Zero-shot prompt hai.

### Example 5 — Task Priority

```text
Review the following IT task and assign a priority:
Critical, High, Medium, or Low.

Task:
"Users cannot log in to the production application."

Consider user impact and business impact.
Return the priority and a short reason.
```

AI ke suggested priority ko actual incident policy aur team ke rules ke against verify karein.

## 6. Practical IT Implementation

### Use Case A — Support Ticket Classification

Aapke IT helpdesk mein daily multiple tickets aate hain. Zero-shot prompt se ticket ko category aur priority assign karne ka initial draft banaya ja sakta hai.

```text
You are an IT helpdesk assistant.

Classify the ticket below.

Allowed categories:
- Account Access
- Network
- Software Bug
- Hardware
- Security

Allowed priorities:
- Critical
- High
- Medium
- Low

Ticket:
"Employee cannot access the company email account."

Return a JSON object with:
category, priority, reason.

If information is insufficient, write "Needs Review".
Do not claim that the issue has been fixed.
```

### Use Case B — Code Review Summary

```text
Review the code provided below for obvious bugs,
readability issues and potential security concerns.

Do not rewrite the entire code.
List each finding with:
1. Severity
2. File or code location (if available)
3. Explanation
4. Suggested fix

If no issue is found, say:
"No issue identified in this review."
Do not claim the code is fully secure.

[Paste code here]
```

### Use Case C — Daily Task Report

```text
Convert the following work notes into a daily IT report.

Separate the report into:
1. Completed
2. In Progress
3. Pending
4. Blocked

Keep task names and facts unchanged.
Do not move a task to Completed unless the notes clearly confirm it.
Mention missing information as "Not provided".

[Paste today's work notes here]
```

## 7. Zero-shot vs Few-shot Prompting

| Point | Zero-shot | Few-shot |
|---|---|---|
| Examples | Task-specific examples nahi | Kuch examples diye jate hain |
| Prompt size | Usually chhota | Usually bada |
| Setup | Simple | Examples prepare karne padte hain |
| Best for | Clear, common tasks | Specific pattern ya format follow karwana |
| Limitation | Output inconsistent ho sakta hai | Poor examples output ko mislead kar sakte hain |

### Same task — dono approaches

**Zero-shot:**

```text
Classify this message as Bug or Feature Request:
"Add a dark mode option."
```

**Few-shot:**

```text
Classify messages.

Example:
Message: "The save button crashes."
Label: Bug

Example:
Message: "Add export to PDF."
Label: Feature Request

Now classify:
Message: "Add a dark mode option."
Label:
```

Pehle prompt mein koi solved example nahi hai. Doosre prompt mein two demonstrations hain.

## 8. Zero-shot Prompting kab use karein?

- Summarization, translation aur rewriting jaise common tasks.
- Basic classification aur extraction.
- Initial AI prototype ya quick testing.
- Jab task aur output rules clearly define kiye ja sakte hon.
- Jab examples available na hon ya unhe prepare karna unnecessary ho.

### Kab carefully use karein?

- Complex business-specific rules.
- Strict output consistency ki requirement.
- Ambiguous ya incomplete input.
- High-impact security, legal, financial ya operational decisions.
- Aise tasks jahan exact format ya company-specific pattern follow karna zaroori ho.

Aise cases mein additional context, clear constraints, Few-shot examples, validation aur human review ki zaroorat ho sakti hai.

## 9. Common Mistakes

1. **Vague instruction:** "Analyze this" likhna, lekin analysis ka purpose na batana.
2. **Unclear output:** AI ko result ka format na batana.
3. **Missing allowed labels:** Classification task mein categories define na karna.
4. **Contradictory rules:** Ek hi prompt mein conflicting instructions dena.
5. **No input boundaries:** Actual input aur instruction ko separate na karna.
6. **Assuming perfect accuracy:** Zero-shot output ko bina review ke correct maan lena.
7. **Accidentally adding examples:** Prompt mein solved input-output samples daal dena aur phir use Zero-shot kehna.

## 10. Prompt Writing Template

Is reusable template ko copy karke apne task ke hisaab se fill karein:

```text
ROLE (optional):
You are a [relevant role].

TASK:
[Clearly explain the task.]

CONTEXT (optional):
[Provide only relevant background information.]

INPUT:
[Paste the text, data or problem.]

INSTRUCTIONS:
1. [Instruction 1]
2. [Instruction 2]
3. [Instruction 3]

CONSTRAINTS:
- [Rule or limitation]
- [What the AI must avoid]

OUTPUT FORMAT:
[Specify the required structure.]

IMPORTANT:
Do not use or invent task-specific examples.
If information is missing, clearly mention it.
```

Is template mein koi demonstration example nahi diya gaya, isliye ye Zero-shot use ke liye suitable hai. Role aur context optional hain; zaroorat ke hisaab se use karein.

## 11. Hands-on Practice

### Exercise A — Classification

Is message ko Positive, Negative ya Neutral classify karne ke liye Zero-shot prompt likhein:

```text
"The new dashboard looks clean, but some buttons are not working."
```

Prompt mein allowed labels aur output format define karein. Koi solved classification example mat dein.

### Exercise B — IT Task Summary

Neeche diye notes ko 3 bullet points mein summarize karne ka Zero-shot prompt banayein:

```text
Login page testing completed.
Profile page has a validation issue.
Deployment is waiting for approval.
```

Summary mein completed, issue aur blocker ka meaning preserve hona chahiye.

### Exercise C — Bug Category

```text
"When users upload a profile picture, the application returns an error."
```

Is report ko UI, Backend, Database, Security ya Performance mein classify karne ke liye prompt likhein. Agar exact category confirm karne ke liye information kam ho, to AI se uncertainty mention karwayein.

## 12. Knowledge Check

1. Zero-shot Prompting kya hai?
2. Kya Zero-shot prompt mein context diya ja sakta hai?
3. Kya task-specific solved examples Zero-shot mein diye jate hain?
4. Zero-shot Prompting ka ek IT use case batayein.
5. Zero-shot aur Few-shot mein main difference kya hai?
6. Kya Zero-shot output hamesha correct hota hai?
7. Classification prompt mein allowed labels define karna kyun useful hai?

### Answer Key

1. Bina task-specific solved examples diye AI se task karwana.
2. Haan. Relevant context diya ja sakta hai.
3. Nahi. Solved demonstrations nahi diye jate.
4. Helpdesk ticket classification, bug categorization ya task summarization.
5. Zero-shot mein examples nahi; Few-shot mein kuch examples hote hain.
6. Nahi. Output ko review aur validate karna chahiye.
7. Isse AI ko allowed choices clear hoti hain aur unexpected labels ka risk kam hota hai.

## 13. Topic Completion Criteria

Topic complete tab mark karein jab learner:

- [ ] Zero-shot Prompting ko apne words mein explain kar sake.
- [ ] Zero-shot aur Few-shot ka difference samjha sake.
- [ ] Bina solved examples ke clear prompt likh sake.
- [ ] Classification aur summarization ke prompts bana sake.
- [ ] Ek practical IT use case explain kar sake.
- [ ] Output ko validate karne ki importance samajh sake.
- [ ] Knowledge Check ke questions answer kar sake.

**Current Status:** In Progress — practice aur knowledge check verify hona baaki hai.  
**Next Topic:** Topic 03 — Few-shot Prompting.

---

## Quick Revision

- Zero-shot = task-specific solved examples ke bina prompting.
- Clear instructions, input, constraints aur output format phir bhi diye ja sakte hain.
- Context dena allowed hai; examples dena zaroori nahi.
- Simple aur common tasks ke liye useful hai.
- Important outputs ko hamesha validate karein.
