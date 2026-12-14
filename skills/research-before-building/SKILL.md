---
name: research-before-building
description: Check what customers said and did in Reos before building or changing a user-facing feature, judge whether that evidence is enough to decide, and propose one study when it is not.
when_to_use: The user asks you to build, redesign or remove something users see or use, or asks whether customers want it. Use it before writing code, not after.
---

Code is the most expensive way to find out nobody wanted the feature. Spend ten minutes in Reos first. Reos holds this team's interviews, survey answers, support conversations, feedback and, where it is set up, recordings of what people did on the website or in the app.

## 1. Find the evidence

1. If you don't know the project, call `list_projects` and `get_project_status`, and pick the one whose research covers this part of the product. Ask the user when two could.
2. Search with `search_data` three or four times, in different words. Use the words a customer would type into a support chat ("can't get my data out", "download everything") as well as the team's name for the feature ("CSV export"). Customers rarely use your feature names.
3. If `list_customer_requests` is available, call it with a word from the feature. It shows what was asked for, how often and by how many accounts.
4. Read the two or three strongest hits in full with `fetch`. For an insight, read the observations behind it with `get_linked_observations`.
5. If `search_replays` and `list_heatmaps` are available, look at what people did on the pages the feature touches. What people do beats what they say they do.

## 2. Judge it like a researcher

- Count people, not quotes. Five quotes from one angry customer are one data point.
- Check the date. Evidence from before the last redesign may describe a product that no longer exists.
- Check who said it. A need from three enterprise admins tells you little about self-serve users.
- Keep what customers said apart from what you infer. Never present a guess about users as something they said.
- Look for evidence against the idea. If you only searched for support, you found support.

## 3. Report before you code

Tell the user, briefly:

- **What we know.** Each point with its link in Reos, how many people it covers and how recent it is.
- **What we don't know.** The open question that decides the design.
- **Recommendation.** Build it as asked, build a smaller version, or find out first.

When the evidence is clear, stop here and build.

## 4. When it is not clear, propose one study

Pick the method by the question:

- Which option people prefer, or how many have the problem: a survey. Conjoint fits trade-offs between features or prices, MaxDiff ranks a long list.
- Why people do something, or what they need: an AI interview.
- Whether a design or flow works: an unmoderated test with tasks.
- When the moment matters, such as right after someone exports: the same survey or interview shown inside the product, aimed at that moment with the Reos SDK (the integrate-reos-sdk skill).

Propose it in a few lines: the method, why it fits, and three to eight draft questions or tasks. Draft it in Reos only once the user agrees: `create_survey` for a survey, `create_study` for an interview or a test. Show the user `get_study_preview` or `review_survey` before you call it done.

Launch it only when the user says so: `set_study_status` or `set_survey_status` with 'active' runs the same checks as Reos and emails nobody. Called without `userConfirmed` it changes nothing and answers what would go live and to whom (name, type, link, the people on its list, where it shows in the product, deadline): show the user that, ask, and only after they say yes call again with `userConfirmed: true`. Never pass it on your own, even with tool approvals off. Reopening a closed study asks the same way. These tools never email anyone: `prepare_study_invites` saves the invite email and gives a link where the user presses Send in Reos. Never claim a study is live because you drafted it. They can also edit a live study or survey, with the same safeguards as Reos; the answer then says it is live and how many responded, and the change applies to new participants: tell the user.

## If tools are missing

`search_data`, `fetch` and `get_linked_observations` work on every Reos plan, and so do customer requests and the drafting, SDK and results tools. Replays and heatmaps appear only where the organization has behavior capture. If a tool you need is not listed (the user may not be allowed to set up studies), finish steps 1 to 3 with what you have, write the proposed study into your answer, and suggest the user sets it up in Reos.
