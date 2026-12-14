---
name: follow-study-results
description: Read the answers of a Reos survey, interview or unmoderated test set up for a feature, say what they mean for the build with the numbers behind it, and write the decision up in Reos.
when_to_use: A study or survey the team set up for a feature has answers, and the user asks what came out of it, whether to go ahead, or what to change.
---

Results are only useful if they change what gets built. Your job is to read them honestly, say what they mean for this feature, and leave a record the team can find later.

## 1. Read the results

- A survey: `get_survey_results` for the numbers the Results page shows. Where they are available, `get_survey_stats` tests a difference and `compare_survey_groups` splits the answers by a group, such as plan or platform.
- An interview or unmoderated test: `get_usability_results` for task success, time and ratings, and `get_say_do_results` where what people said and what they did disagree.
- Open answers and transcripts: search them with `search_data`, or run `start_flow_run` so Reos turns them into observations and insights first. Ask before starting a run: it uses the organization's credits.

## 2. Say what it means

- Quote numbers as the tools give them, with how many people answered. "62% of 48" is honest; "most users" is not.
- With fewer than about 30 answers per group, describe a difference as a direction, not a result. Call something significant only when `get_survey_stats` says so.
- Say who answered. An in-product survey hears from active users only; people who already left are missing.
- When what people said and what they did disagree, trust what they did.
- Name what is still open, and whether it blocks the build.

Then give a recommendation for the feature: build as planned, change it (say how), or drop it.

## 3. Write it down

Save the decision with `create_document` in the study's project: the question, what the answers showed with links and numbers, the decision, and what is still open. Link that document from the pull request or the commit that implements it, so the next person who touches the code can see why it works this way.

## If the tools are missing

Every Reos organization has the results tools. If they are not listed, ask the user to share the Results page, or read the insights with `search_data` once the team has analysed the answers.
