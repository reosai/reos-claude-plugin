---
name: integrate-reos-sdk
description: Add the Reos SDK to this codebase (website, iOS, Android, React Native or Flutter) so a Reos survey or interview shows up inside the product at the right moment, and verify it with the test key before anything reaches real users.
when_to_use: The user wants to ask their users something inside their own website or app, or a Reos study should appear after a specific action. Also when a Reos prompt does not show up and you need to find out why.
---

The point of an in-product study is to ask people while the moment is fresh: right after they exported, gave up on checkout, or used a feature for the third time. The code is small. Picking the moment and the audience is the part worth your care.

## 1. Find the platform

Read the codebase before calling anything:

- `package.json` with Next.js, React, Vue or Nuxt, or plain HTML pages: web. Note the framework and, for Next.js, app router or pages router.
- `Package.swift`, a `Podfile` or an `.xcodeproj`: iOS (SwiftUI or UIKit).
- `build.gradle` or `build.gradle.kts`: Android (Compose or Views).
- `react-native` in `package.json`: React Native. `pubspec.yaml`: Flutter.

## 2. Get the channel and the code

1. `list_sdk_channels` for the project. A channel is one website or one app. Reuse the one that matches. Create one only if none does: `create_sdk_channel`, with a new `requestId` you keep for retries.
2. `get_sdk_integration` with the channel, the platform and the framework you found. Add exactly the code it returns, where it says. Don't improvise API calls: if a method is not in the answer or the `reos://sdk/...` guide, it does not exist.
3. Keys:
   - The test key goes in development and staging builds, the live key only in production builds. Put both in the project's existing config or environment setup, not inline.
   - The identity secret never goes in client code, a mobile binary, a `NEXT_PUBLIC_*` or `VITE_*` variable, or the repo. If the product verifies users, its own server computes the `userHash` from it. The user copies the secret from the channel page in Reos; the MCP server never returns it.
4. Call `identify` once the user is signed in, with the app's stable user id, never an email address as the id. Send only traits the targeting needs.
5. Send `track` with the exact event names the targeting uses, at the moment the action has finished (after the export file is ready, not when the button is pressed).

## 3. Target the moment

Set targeting on a draft study with `set_study_targeting`. Advice from research practice:

- Trigger on the action you want to learn about, not on app open.
- Keep the audience narrow: the people who did the thing, on the plan or platform the question is about. Leave out internal staff.
- Start with a small `samplePercent` and a response `goal`. Forty good answers beat four hundred annoyed people.
- Never interrupt someone in the middle of a task. After it is better than during it.

## 4. Verify with the test key

1. Run the app with the test key and do the action yourself.
2. `check_sdk_install` shows whether the SDK started and which events arrived.
3. If the study does not appear, `explain_sdk_prompt` with the events and traits you sent says which rule stopped it.

The test key sees draft studies, so this is safe. Real users see nothing until the study is launched, and targeting is set only on a draft, so set it before launching. Launch it (`set_study_status`, or `set_survey_status` for a survey) only when the user says so: the first call answers what goes live and to whom, including this placement; show the user, and call again with `userConfirmed: true` only after their yes. Don't tell the user it is live before then.

## Consent and privacy

If the product has a consent manager, wire it to `Reos.setConsent` the way the product's other analytics are wired, so nothing runs before the person agrees. `reos://sdk/consent-and-privacy` has the details per platform, including what to mask in replays.

## If the tools are missing

Every Reos organization has the SDK tools. If they are not listed (the user may not be allowed to set up studies), point the user to the SDK guides in the Reos docs and stop.
