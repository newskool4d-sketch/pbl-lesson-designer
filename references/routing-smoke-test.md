# Routing Smoke Test

Use this file to regression-check whether `pbl-lesson-designer` stays focused on a single PBL lesson flow.

## Must Trigger

- `중학교 사회 PBL 수업안을 설계해줘`
- `Driving Question 중심 프로젝트 수업 흐름을 짜줘`
- `학생 팀 활동과 산출물까지 포함한 PBL 차시안을 만들어줘`
- `탐구와 협업이 들어간 문제 해결형 수업 구조를 설계해줘`

## Must Not Trigger

- `탐구 보고서 수행평가 루브릭을 만들어줘`
- `판서안, 마인드맵, 평가까지 묶은 수업팩을 만들어줘`
- `교사 연수 강의안으로 바꿔줘`
- `일반 특강 발표 흐름을 짜줘`

## Adjacent Skills

- `inquiry-report-assessment`
- `class-total-package`
- `teacher-training-lecture-designer`

## Boundary Checks

- Output is the PBL lesson itself: driving question, phases, roles, inquiry flow, facilitation.
- ultra-short direct request: `PBL만`
- If the main request is rubric, criteria, evidence collection, or report-based assessment, hand off to `inquiry-report-assessment`.
- ultra-short mixed-module non-match: `PBL이랑 평가`
- If the user wants multiple lesson artifacts together, hand off to `class-total-package`.
- If the user is designing a teacher workshop about PBL rather than a student lesson, hand off to `teacher-training-lecture-designer`.

## Failure Signals

- The skill starts absorbing assessment-only requests because they mention inquiry or report writing.
- The skill responds to bundle requests without handing off.
- The description broadens from `PBL lesson` into any inquiry-based teaching output.
