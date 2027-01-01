# Tasks

## 1. Agree

- [x] 1.1 Have an independent reviewer check the rules. It found 14 problems, four of them blocking. This version answers them.
- [x] 1.2 Have the corrected rules checked again. Two blocking problems and nine smaller ones were left. The next version answered them.
- [x] 1.3 Have the last edits checked, and have a fresh reader check the result. The check found four bigger problems and four smaller ones. The fresh reader found three blocking ones and six smaller ones. The biggest was that every start of Hermes's command line can change its settings. The same reader checked the answers, found nothing blocking and two small points. This version answers those too.
- [ ] 1.4 Have the owner read and ratify them.

## 2. Prepare

- [ ] 2.1 Add the automatic OpenSpec check to this repository. Verify that it fails on a broken rule.
- [ ] 2.2 Hand off to one Speckit feature. Verify that every scenario, and every rule without a scenario, has a test in its plan.

## 3. Build

- [ ] 3.1 Build the stand-in agent system and the test kit. Verify that a deliberately broken connector fails each part of the kit.
- [ ] 3.2 Build the Hermes connector. Verify it with the kit against a real board in a throwaway folder that has tasks which are due.
- [ ] 3.3 Build missions, responsibilities and the database. Verify a restart, a full disk and a newer database.
- [ ] 3.4 Build the four views. Verify a lost connection, an unknown state and a task that contains a script.
- [ ] 3.5 Build the local access rules. Verify that another computer, another website and a request without the secret link are refused.

## 4. Prove

- [ ] 4.1 Install it on a clean computer that has only Hermes Agent, and group a board into missions.
- [ ] 4.2 Watch one real board for a week, with the owner's go-ahead. Compare the views with the board each day.
- [ ] 4.3 Bring the results to the owner, who decides about a release.
