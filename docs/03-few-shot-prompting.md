# Topic 03 — Few-shot Prompting

**Project:** Artificial Intelligence (AI) — Deep Research & Study Notes  
**Owner / Content Creator:** Sandeep Barupal  
**Language:** Easy Hindi (Hinglish)  
**Copyright:** © 2026 Sandeep Barupal

---

## 1. Few-shot Prompting kya hai?

Few-shot Prompting ek Prompt Engineering technique hai jisme hum AI ko task dene se pehle kuch examples dete hain, taaki AI un examples ka pattern samajhkar naye input par similar output generate kar sake.

Simple language mein: AI ko sirf kaam batane ke bajay, hum use 2–5 example dikha kar samjhate hain ki expected result kaisa hona chahiye.

Example: Agar aap AI se IT support tickets classify karwana chahte hain, to pehle kuch sample tickets aur unki correct categories de sakte hain.

Few-shot examples model ko current prompt ke andar pattern guide karte hain. Ye model ko permanently train ya update nahi karte.

## 2. Few-shot Prompting kaise kaam karta hai?

1. **Task Instructions:** AI ko batayein kya kaam karna hai.
2. **Examples:** Input aur expected output ke samples dein.
3. **Pattern Understanding:** AI examples se format aur pattern samajhta hai.
4. **New Input Processing:** AI naye input par expected pattern apply karta hai.
5. **Output Review:** Result ko verify karein.

## 3. Few-shot Prompt ke main components

1. **Role:** AI ki responsibility.
2. **Task:** Kya kaam karna hai.
3. **Instructions:** Kaam ke rules.
4. **Examples:** Sample input aur expected output.
5. **New Input:** Actual data jise process karna hai.
6. **Output Format:** Final result ka structure.

## 4. Practical Examples

### Example 1 — IT Support Ticket Classification

**Prompt:**

```text
You are an IT Support Ticket Classifier.

Classify tickets into:
Hardware, Software, Network, Access.

Example 1:
Input: My laptop screen is broken.
Output: Hardware

Example 2:
Input: My application keeps crashing.
Output: Software

Example 3:
Input: Wi-Fi is not connecting.
Output: Network

Now classify:
Input: I cannot log in to my company account.
Output:
```

**Expected output:**

```text
Access
```

AI ne pehle 3 examples dekhe aur unke pattern ke basis par naya ticket classify kiya.

### Example 2 — Task Status Report

```text
Convert task information into this format.

Example 1:
Input: Login page completed.
Output:
Task: Login Page
Status: Completed

Example 2:
Input: API integration is not finished.
Output:
Task: API Integration
Status: Pending

Example 3:
Input: Dashboard testing is currently running.
Output:
Task: Dashboard Testing
Status: In Progress

Now process:
Input: Profile page testing is finished.
Output:
```

**Expected output:**

```text
Task: Profile Page Testing
Status: Completed
```

### Example 3 — Sentiment Classification

```text
Classify customer feedback.

Example 1:
Input: Excellent service.
Output: Positive

Example 2:
Input: Very poor experience.
Output: Negative

Example 3:
Input: The service was okay.
Output: Neutral

Now classify:
Input: The support team solved my problem quickly.
Output:
```

**Expected output:** `Positive`

### Example 4 — Data Formatting

```text
Convert employee information into JSON.

Example 1:
Input: Name Rahul, Department IT
Output:
{"name":"Rahul","department":"IT"}

Example 2:
Input: Name Priya, Department HR
Output:
{"name":"Priya","department":"HR"}

Now convert:
Input: Name Amit, Department Security
Output:
```

**Expected output:**

```json
{
  "name": "Amit",
  "department": "Security"
}
```

## 5. Zero-shot vs One-shot vs Few-shot

| Technique | Examples | Meaning |
|---|---:|---|
| Zero-shot | 0 | Bina solved examples ke task |
| One-shot | 1 | Ek example dekar task |
| Few-shot | Few | Kuch examples dekar task |

2–5 ek common illustration hai, fixed technical limit nahi. Few-shot mein examples ki exact sankhya task aur context window par depend karti hai.

## 6. IT Industry mein Few-shot Prompting ke use cases

| Area | Example |
|---|---|
| Customer Support | Ticket categories |
| Software Development | Code style formatting |
| QA Testing | Test case generation |
| Data Processing | Data ko standard format mein convert karna |
| HR Automation | Resume information extraction |
| Project Management | Task status classification |
| Security Operations | Alert categorization |

## 7. Few-shot Prompting ke advantages

1. Expected output pattern clear hota hai.
2. Specific formatting ke liye useful hai.
3. Repeated classification tasks mein helpful hai.
4. Business-specific examples provide kiye ja sakte hain.
5. Zero-shot ke comparison mein task-specific consistency improve ho sakti hai.

## 8. Limitations aur common mistakes

1. **Wrong examples:** Galat examples se AI wrong pattern follow kar sakta hai.
2. **Inconsistent examples:** Har example ka format alag hone se output inconsistent ho sakta hai.
3. **Too many examples:** Unnecessary examples context window consume karte hain.
4. **Poor coverage:** Sirf ek type ke examples dene se other cases handle karna difficult ho sakta hai.
5. **Ambiguous labels:** Categories ka meaning clear na hone par classification galat ho sakta hai.

**Best practice:** Examples accurate, relevant, consistent aur real-world cases ko represent karne wale hone chahiye.

## 9. Reusable Few-shot Prompt Template

```text
ROLE:
You are a [role].

TASK:
Perform [specific task].

RULES:
[Write clear instructions and allowed categories.]

EXAMPLES:

Example 1:
Input: [sample input]
Output: [correct output]

Example 2:
Input: [sample input]
Output: [correct output]

Example 3:
Input: [sample input]
Output: [correct output]

NEW INPUT:
[actual input]

OUTPUT FORMAT:
[required format]

If the input does not fit any category, return [fallback label]
and briefly explain why.
```

## 10. Practical Exercises

### Exercise A — Ticket Classification
Apne IT support workflow ke liye 3 examples banayein: Hardware, Network aur Software. Phir ek naya ticket classify karne ka prompt likhein.

### Exercise B — Task Report Formatting
Completed, Pending aur In Progress ke examples dein. Phir ek naye task description ko standard report format mein convert karwayein.

### Exercise C — Data Extraction
3 employee records ko ek consistent JSON format mein dikhayein. Phir AI se chautha record convert karwayein.

### Exercise D — Example Quality
Ek correct example aur ek intentionally incorrect example banayein. Samjhein ki incorrect example output ko kaise mislead kar sakta hai.

## 11. Knowledge Check

1. Few-shot Prompting kya hai?
2. Few-shot examples model ko permanently train karte hain ya current prompt mein guide karte hain?
3. Zero-shot aur Few-shot mein kya difference hai?
4. Examples consistent rakhna kyun zaroori hai?
5. Kya Few-shot mein 2–5 examples fixed technical rule hai?
6. Agar examples galat hon to kya problem ho sakti hai?

### Answer Key

1. Task ke saath kuch input-output examples dene ki technique.
2. Ye current prompt mein guide karte hain; permanently train nahi karte.
3. Zero-shot mein task-specific solved examples nahi hote; Few-shot mein hote hain.
4. Taaki AI ko expected pattern aur output format clear rahe.
5. Nahi, ye sirf common illustration hai; exact count task par depend karta hai.
6. AI galat pattern learn karke incorrect output de sakta hai.

## 12. Topic Completion Criteria

- [ ] Few-shot Prompting ka meaning samjha sakein.
- [ ] Zero-shot, One-shot aur Few-shot ka difference bata sakein.
- [ ] Input-output examples ke saath prompt bana sakein.
- [ ] IT support classification ka practical example bana sakein.
- [ ] Examples ki quality aur consistency evaluate kar sakein.
- [ ] Knowledge Check complete kar sakein.

**Current learning status:** Explanation complete; practice aur knowledge check pending.  
**Next Topic:** Topic 04 — Role-based Prompting.
