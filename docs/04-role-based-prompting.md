# Topic 04 — Role-based Prompting

**Phase:** 1 — Prompt Engineering  
**Topic:** 04 of 10  
**Language:** Easy Hinglish  
**Project:** AI Learning & Research  
**Owner / Content Creator:** Sandeep Barupal  
**Copyright:** © 2026 Sandeep Barupal

---

## 1. Role-based Prompting kya hai?

Role-based Prompting ek Prompt Engineering technique hai jisme hum AI ko ek specific role, identity ya professional responsibility dete hain, taaki woh us role ke perspective, focus aur communication style ke hisaab se task perform kare.

Simple language mein: AI ko batana ki **tum kiski tarah kaam karo**.

Examples:
- Software Developer
- Senior QA Engineer
- Cybersecurity Analyst
- Project Manager
- UI/UX Designer
- Technical Writer
- Data Analyst

Role prompt AI ke response ko guide karta hai. Isse AI sach mein certified professional nahi ban jata aur na hi uske paas automatically real-world experience ya special access aa jata hai.

## 2. Role-based Prompting kyun use hota hai?

Ek hi task ko alag roles alag priorities ke saath dekh sakte hain.

Example: "Review this login page."

- QA Engineer: bugs, validation, test cases aur edge cases dekhega.
- UI/UX Designer: usability, layout, accessibility aur visual hierarchy dekhega.
- Security Analyst: authentication, session handling aur common security risks par focus karega.
- Frontend Developer: HTML, CSS, JavaScript quality aur maintainability dekhega.

Isliye role specify karne se response ka focus zyada relevant ho sakta hai.

## 3. Role-based Prompting kaise kaam karta hai?

1. Role define karein.
2. Task clearly batayein.
3. Relevant context dein.
4. Instructions aur constraints likhein.
5. Expected output format batayein.
6. Response ko verify karein.

### Simple flow

```text
Role
  ↓
Task
  ↓
Context + Instructions
  ↓
AI Response
  ↓
Review and Verification
```

## 4. Role-based Prompt ke main components

| Component | Kya batata hai? | Example |
|---|---|---|
| Role | AI kis perspective se kaam kare | Senior QA Engineer |
| Task | Kya kaam karna hai | Login page test karo |
| Context | Project ki background detail | React web application |
| Instructions | Kaam kaise karna hai | Step-by-step test cases do |
| Constraints | Kya avoid ya follow karna hai | Assumptions ko facts mat batao |
| Output Format | Result kis format mein chahiye | Table with priority |

## 5. Practical examples

### Example 1 — Software Developer

**Prompt:**

```text
You are a Senior Frontend Developer.

Review this React component.
Identify:
1. Code quality issues
2. Possible bugs
3. Performance improvements
4. Accessibility issues

Explain the findings in simple Hinglish.
Do not assume missing project details.
```

**Expected response focus:** Code quality, component structure, performance, accessibility aur possible fixes.

### Example 2 — QA Engineer

```text
You are a Senior QA Engineer.

Create test cases for a user login page.

Include:
- Test case ID
- Test scenario
- Test steps
- Expected result
- Priority

Cover valid login, invalid password, empty fields,
forgot password and account lockout scenarios.
```

**Expected response focus:** Structured test cases aur positive/negative scenarios.

### Example 3 — Cybersecurity Analyst

```text
You are a Cybersecurity Analyst.

Review this application security checklist.

Identify:
1. Missing security controls
2. Potential risks
3. Recommended defensive improvements
4. Items that need manual verification

Do not claim that the application is secure
without evidence.
```

**Expected response focus:** Risk identification, defensive recommendations aur verification requirements.

### Example 4 — Project Manager

```text
You are an IT Project Manager.

Organize these tasks into a project plan:

- Login page development
- API integration
- Dashboard testing
- Security review

For each task provide:
- Priority
- Dependency
- Status
- Suggested sequence

Do not invent deadlines or completion status.
```

**Expected response focus:** Task sequence, dependency aur project organization.

### Example 5 — Technical Writer

```text
You are a Technical Documentation Writer.

Explain how to use a password reset feature.

Write:
1. Purpose
2. Prerequisites
3. Step-by-step instructions
4. Common problems
5. Troubleshooting

Use simple Hinglish and clear headings.
```

**Expected response focus:** Easy-to-follow documentation.

## 6. Same task, different roles

Task: "Review a website homepage."

| Role | Kis cheez par focus karega? |
|---|---|
| UI/UX Designer | Layout, usability, visual hierarchy |
| Frontend Developer | Code, responsiveness, components |
| SEO Specialist | Metadata, headings, crawlability |
| QA Engineer | Functional issues, responsive testing |
| Security Analyst | Security risks and exposed information |
| Accessibility Reviewer | Keyboard access, labels, contrast |

**Learning point:** Role change karne se task ka focus aur response structure change ho sakta hai, lekin facts ko evidence ke saath verify karna zaroori hai.

## 7. IT Industry mein real-world use cases

1. **Software Development:** Developer role se code review, refactoring suggestions aur documentation.
2. **Software Testing:** QA role se test scenarios, test cases aur bug reports.
3. **Cybersecurity:** Security analyst role se defensive checklist aur risk review.
4. **Project Management:** Project manager role se task breakdown, dependencies aur status reports.
5. **UI/UX:** Designer role se usability review aur interface improvement ideas.
6. **IT Support:** Support engineer role se troubleshooting steps aur ticket responses.
7. **Data Analysis:** Analyst role se data interpretation aur report structure.

## 8. Advantages

- Response ka focus clear hota hai.
- Domain-specific language aur terminology guide ki ja sakti hai.
- Different professional perspectives compare kar sakte hain.
- Reusable prompts banana easy hota hai.
- Complex tasks ko role-wise divide karna helpful ho sakta hai.

## 9. Limitations aur common mistakes

1. **Role ko qualification samajhna:** "You are a doctor" likhne se AI licensed doctor nahi ban jata.
2. **Vague role:** "You are an expert" ke bajay specific role aur task batayein.
3. **Missing context:** Project details na dene par AI assumptions kar sakta hai.
4. **Unrealistic expectations:** Role prompt se unavailable tools, data ya permissions nahi milte.
5. **Role overload:** Ek prompt mein bahut saare conflicting roles dene se focus unclear ho sakta hai.
6. **No verification:** Important code, security ya business decisions ko independently validate karein.

## 10. Best practices

- Role ko task ke according select karein.
- Role ke saath responsibility bhi specify karein.
- Project context aur constraints dein.
- Output format pehle define karein.
- Missing information par clarification maangne ko kahein.
- High-impact output ko tests, documentation ya expert review se verify karein.
- Zaroorat ho to ek hi task par multiple roles se separate reviews lein.

## 11. Reusable Role-based Prompt Template

```text
ROLE:
You are a [specific professional role].

RESPONSIBILITY:
Your responsibility is to [area of focus].

TASK:
[Clearly describe the task.]

CONTEXT:
[Project, technology, audience and relevant background.]

INSTRUCTIONS:
1. [Instruction one]
2. [Instruction two]
3. [Instruction three]

CONSTRAINTS:
- Do not invent facts.
- Mention assumptions clearly.
- Ask questions if essential information is missing.

OUTPUT FORMAT:
[Table / checklist / report / code / explanation]

QUALITY CHECK:
Review your response for completeness, clarity
and consistency before presenting it.
```

## 12. Hands-on exercises

### Exercise A — Role comparison
Ek hi website homepage review task ko UI/UX Designer aur QA Engineer roles ke saath run karein. Dono outputs ka difference note karein.

### Exercise B — Developer role
AI ko Frontend Developer role dein aur kisi simple HTML/CSS snippet ka review karwayein.

### Exercise C — Project Manager role
Apne 5 daily IT tasks dein aur AI se priority aur dependency ke saath organize karwayein.

### Exercise D — Security role
Ek sample login workflow dein aur AI se defensive security checklist banwayein. Output ko final security audit na samjhein.

## 13. Knowledge Check

1. Role-based Prompting ka main purpose kya hai?
2. Kya role dene se AI real-world certified professional ban jata hai?
3. QA Engineer aur UI/UX Designer ek website ko kin different perspectives se review karenge?
4. Role ke saath context aur output format dena kyun useful hai?
5. Kya role prompt se AI ko automatically new tools ya permissions mil jaati hain?

### Answer Key

1. AI ke response ka perspective, focus aur style guide karna.
2. Nahi.
3. QA Engineer functionality aur defects dekhega; UI/UX Designer usability aur interface dekhega.
4. Isse task aur expected result clear hota hai.
5. Nahi. Tools aur permissions alag se available aur configured hone chahiye.

## 14. Completion Criteria

- [ ] Role-based Prompting ka meaning samajhna.
- [ ] Role, Task, Context, Instructions aur Output Format identify karna.
- [ ] Kam se kam 3 professional roles ke prompts banana.
- [ ] Same task ko 2 different roles se compare karna.
- [ ] Limitations aur verification requirements samajhna.
- [ ] Knowledge Check complete karna.

**Learning Status:** Explanation complete; hands-on practice aur knowledge check pending.

## 15. Quick Revision

- Role-based Prompting = AI ko specific role/perspective dena.
- Role response ka focus guide karta hai.
- Role prompt AI ki qualifications ya permissions change nahi karta.
- Clear task, context, constraints aur output format zaroori hain.
- Important results ko evidence ke saath verify karein.

**Next Topic 05:** Chain-of-Thought Concepts — complex tasks ko logical steps mein approach karne ke concepts aur safe prompting techniques.
