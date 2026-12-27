# Playwright Lead Gen

**A desktop tool for real estate agents in Algeria**

Python · Playwright · SQLite · Windows

A person looking for a flat and an owner offering one might use almost the same words. An agent needs to know which side of the deal each person is on, whether the post is a repeat and who needs a call back.

I built Playwright Lead Gen to bring those decisions into one workspace. I shared it with real estate agents, who tested it and gave me positive feedback.

## Try the demo

**[Open the interactive workspace ↗](https://playwright-lead-gen.sofianebelhia150.workers.dev/)**

Start with Lyna Benali’s two posts. Compare the wording, merge the duplicate and schedule a callback. Then run a demo scan to bring in more leads.

The browser demo uses 18 fictional posts with prepared translations and intent labels. It simulates the Windows app’s workflow without connecting to Facebook, placing calls or sending messages. Refresh to clear your changes.

## A day in the app

An agent opens **Prospects** and sees due callbacks first. The app collects posts from Facebook groups and sorts them into requests and offers. The agent can check the original wording before acting.

Here’s how three fictional posts illustrate the difference.

| Example post | What the agent sees |
| --- | --- |
| “Je cherche un F3 à louer à Oran.” | A tenant looking for a three-room apartment in Oran. |
| “À louer, F3 à Oran, disponible en septembre.” | A rental offer in the same city. |
| “Je vends ma maison à Oran.” | A homeowner looking to sell. |

After a call, the agent can record the outcome, add a note and schedule the next call. If the same post appears in another group, the agent can review the possible duplicate before merging the records.

## Engineering decisions

- **Preserve the original post.** Playwright collects the source text. SQLite stores it separately from the agent’s notes and corrections, so the original stays available for review.
- **Make grouping reversible.** One agent can advertise several properties with the same phone number. Users can group related posts or undo a merge without losing the source records.
- **Keep uncertain cases visible.** Ambiguous wording and possible duplicates go into a review queue. The person using the app decides what to do next.
- **Support local workflows.** Agents can switch between French, English and right-to-left Arabic, then export the filtered list to CSV.

The source repository is private. All examples on this page are fictional.

[Back to my GitHub profile](https://github.com/BelhiaSofiane) · [Contact me](mailto:sofianemekkibelhia@gmail.com)
