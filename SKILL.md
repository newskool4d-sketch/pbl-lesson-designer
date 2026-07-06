---
name: pbl-lesson-designer
description: Design Korean PBL lessons with driving questions, inquiry, collaboration, student products, assessment, and lesson flow.
metadata:
  short-description: 토론·탐색·글쓰기 기반 PBL 수업을 설계하는 스킬
---

# PBL Lesson Designer

## Safety And Preflight

- Do not include student-identifying data in project scenarios, groups, examples, or assessment materials.
- Verify grade level, subject, time allocation, and required curriculum links before finalizing.
- Mark unsupported facts, local constraints, or resource assumptions as `[확인 필요]`.

Use this skill to design a Korean PBL lesson that turns a topic into an inquiry and production process.

This skill is for the PBL lesson itself.

- Use it when the core need is the project flow, driving question, phases, roles, and facilitation.
- Do not use it as the default for bundled lesson packages.
- Do not use it as the default for standalone 수행평가 requests.
- If the user wants a rubric, criteria, or evidence-based report assessment, hand off to `inquiry-report-assessment`.
- If the user wants a PDF textbook converted into a student-facing HTML worksheet, hand off to `html-worksheet-generator`.
- If the user wants multiple lesson outputs together, hand off to `class-total-package`.

Read these bundled files only when needed:

- For the PBL learning core and checkpoint structure, use [references/pbl-core.md](references/pbl-core.md)
- For source reliability and evidence checking, use [references/source-validation-guide.md](references/source-validation-guide.md)
- For classroom AI-use logging, use [references/ai-verification-log.md](references/ai-verification-log.md)
- For subject-specific examples drawn from local PBL PDFs, use [references/pbl-subject-example-bank.md](references/pbl-subject-example-bank.md)
- For ready classroom outputs, use [references/pbl-template-pack.md](references/pbl-template-pack.md)

## What this skill produces

- a PBL lesson frame
- a driving question
- phase-by-phase activity flow
- team roles or collaboration structure
- student artifact ideas
- teacher facilitation notes
- optional checkpoints for discussion, writing, research, and verification
- optional handoff to an HTML worksheet when the user needs a printable student handout from a PDF source

## Required defaults

Apply these unless the user explicitly asks otherwise.

- Build the lesson around a meaningful question or problem
- Keep the lesson tied to core knowledge, concepts, skills, and achievement standards
- Include authenticity, sustained inquiry, student choice, reflection, critique or revision, and a public-facing artifact when possible
- Include student discussion, writing, and exploration
- Treat searching as evidence gathering, not keyword collecting only
- Treat AI as a support tool that must be checked, not as an answer machine
- Require source verification when AI or online information is used
- Prefer higher-trust sources before lower-trust sources
- Keep the final task visible from the start of the lesson
- Make teacher facilitation prompts short and practical

## Mandatory PBL core

Every output should reflect these learning actions:

- question formation
- exploration or research
- discussion and negotiation
- evidence comparison
- writing or structured expression
- revision or reflection
- critical AI use and fact verification

If any of these are missing in the initial request, add them unless the user explicitly excludes them.

## Subject adaptation rule

When the user names a subject or course, adapt the PBL output to that discipline rather than keeping the task generic.

- Match the school level first: use the elementary/middle sections of `pbl-subject-example-bank.md` for 초·중 requests, the 고등학교 sections for high school.
- Use language and artifacts that fit the subject.
- Prefer the subject-specific examples in `pbl-subject-example-bank.md` when they help.
- Do not copy the sample projects directly unless the user asks for adaptation from those examples.
- High school course names in the bank follow the 2015 curriculum — for 2022 개정 적용 학년, verify the reorganized course name before citing it.

## AI use rules

When the lesson includes AI use, always instruct students to:

- record what prompt or question they used
- compare AI responses with at least one other credible source
- mark uncertain claims for rechecking
- distinguish facts, interpretations, and suggestions
- reflect on possible bias, omission, or hallucination

Do not design AI use as copy-and-paste completion.

## Output workflow

1. Identify the subject, learner level (학교급·학년군), lesson topic, time scope (총 차시), and the relevant 2022 개정 교육과정 achievement standards. If the standard code is uncertain, write `(성취기준 코드 확인 필요)` instead of guessing.
2. Define the real question, problem, or challenge.
3. Set the final student artifact.
4. Design the inquiry phases.
5. Insert discussion, writing, exploration, and verification checkpoints.
6. Set source-check expectations and AI-use logging when relevant.
7. Add teacher prompts and observation points.
8. Verify that AI use, if included, is critical and evidence-based.

## Default response structure

1. `PBL 개요` — 학교급·학년군, 교과·단원, 성취기준(또는 확인 필요 마커), 총 차시 포함
2. `Driving Question`
3. `수업 단계` — 차시 배분 포함 (총 차시 미제공 시 6~8차시 기본안)
4. `학생 산출물`
5. `교사 지원 포인트`
6. `AI 사용 및 검증 규칙`

## Package-mode compatibility

When invoked through `class-total-package`, the shared anchor block comes first and is inserted verbatim at the top of the output. Fields that overlap with the PBL overview (주제·핵심 질문·성취기준·최종 산출물·평가 포인트) must follow the anchor block values exactly — do not restate them differently.

## Quality checklist

Before finishing, confirm all of the following:

- the lesson is driven by a real question or problem
- discussion, writing, and exploration are all included
- AI use is paired with verification
- the artifact matches the lesson flow
- teacher support points are concrete enough for classroom use
- source validation expectations are visible when research is included
