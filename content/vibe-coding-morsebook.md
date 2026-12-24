---
title: "Vibe Coding Morsebook"
date: 2026-11-27T09:32:26-05:00
draft: true
---

# Observations
- Greenfield is faster than expected since there is not existing code to spider and fit into.  I thought an "overnight run" of core+CLI+python waveform analysis would take an hour, but it only took 4 minutes.
- Iterate a lot on the spec: `@README.md Is there anything inconsistent or unclear about this plan?`
- AI was more likely to add than change the contract.  Even something simple like changing the return type from a raw int to a data object with two named ints.  This was the contract between core and app, but it did not first look to see if the refactoring cost was small enough to avoid duplication.
- Focus on the things that matter.  Wrote the functional requirements by hand with minimal-diff AI edits.  Then architecture and test plan were more AI after having a conversation and pointing at best-practice documentation.
- https://www.aihero.dev/skills-to-tickets created the DAG to progress through.
- Android implementation used quota much faster than I expected.  I think there is more feedback loop here with the emulator and such as opposed to the plain Kotlin synthesizer that AI could just spit out from memory/reasoning.  2 GH issues per 5-hour quota.

I was way off: assumed I would need a 10 second audio buffer.  That informed assumptions about the checkpointing like thinking there would be multiple words of morse code in the buffer.  That meant I would need to return a list of words (based on string offset within the chapter) and the.

This is an example of where being more involved in the design was actually detrimental.  If AI designed this part by itself, I would not have polluted it with my buffer size assumptions.  I noticed it on [code review](https://github.com/danieladams456/morsebook/pull/12#pullrequestreview-6098652581).

Token efficiency when running tests
https://github.com/danieladams456/morsebook/issues/18

Feature implementation without tests on Astra medium: 10% of 5 hour limit.
```
./gradlew :app:testDebugUnitTest

android emulator start medium_phone
./gradlew :app:connectedDebugAndroidTest
 android emulator stop medium_phone
```

On a budget, be the meat proxy or build tools to accomplish the tasks with less tokens.

I noticed the app was using DefaultMorseCodeStream instead of only the interface methods.  This was a problem since I was defining the interface I wanted the Android app to consume.


Co-design worked through various concepts.  I made the call that I wanted a single data model when Astra was pushing for composition of pre-install and post-install data elements.  I wanted something more fluid that could change the boundary of which fields were available at what stages of the discovery process.  I was involved to the end, like pointing out there was a prefix discrepancy: `chapter_id` but not `chapter_title`.  We updated it to be just `id` and `title`, mirroring `Book`.
```
message Chapter {
  string chapter_id = 1;
  string title = 2;
  int32 text_length_utf16 = 3;
}
```

Small model:
run local_test.sh and make sure everything looks good.  Then push and link to https://github.com/danieladams456/morsebook/issues/49.  Explicitly kick off coderabbit


### Hidden Bad Stuff
I thought we were done, but tab-complete in the prompt box suggested: "Why are we calculating the quality score in both Python and Kotlin? Shouldn't we calculate it once in the builder and store the numeric score in the Book protobuf?"

I asked: Are there any other architecturally suspect things like this I should be aware of?
Result: 4 real findings

### Post-Audit
Do a deep audit of the codebase and find any architectural inconsistencies in each component (android app, content creation pipeline, content publishing pipeline, any others I'm forgetting) as well in the interfaces between them.  Each component should have clear roles and stay within them.

### Actually running the fixes
After walking through the architecture audit with /grill-me to align on the direction I wanted the fixes to go, I had it create 7 child issues.  These roughly were in two tracks: App and Content releases.  It didn't originally have dependencies between issues, but I asked it to go back and add them.  This revealed there were two separate work streams.  I worked on them in parallel using worktrees so two agents wouldn't step on each other.