# User Interview: Priya Sharma
**Role:** Engineering Team Lead (Archetype: "The Remote Alignment Seeker")
**Date:** 18 January 2026

## Executive Summary
Priya manages a distributed team across 3 time zones and relies on meetings for alignment. Her main frustration is circular discussions — the same topics resurfacing because conclusions aren't captured properly. She wants structure during meetings, not just before or after.

## Transcript

**Interviewer:** Priya, thanks for your time. Tell us about your team setup.

**Priya:** I lead an engineering team of 12 people spread across London, Berlin, and Bangalore. Three time zones, which means we have roughly a 4-hour overlap window where everyone's available. Those 4 hours are precious — every minute of meeting time costs three time zones' worth of energy. We can't afford to waste them on meetings that don't produce results.

I run three recurring meetings: Monday planning (45 min), Wednesday check-in (30 min), and Friday retro (30 min). Plus ad-hoc meetings for technical decisions, design reviews, and the occasional fire drill. The recurring ones should be enough for alignment, but they're not. We keep having follow-up meetings because things don't get properly resolved the first time.

**Interviewer:** What's going wrong in those meetings?

**Priya:** Circular discussions. It's the bane of my existence. We'll spend 20 minutes on a topic, seem to reach a conclusion, move on — and then next week, someone brings it up again. "Wait, did we decide to use the new API or the legacy one?" And we're back to square one.

The reason is that conclusions aren't properly closed. Someone says "OK so let's go with the new API" and three people nod, but the other nine aren't sure if that was a firm decision or a suggestion. There's no moment where it's officially "decided." It's ambiguous. And ambiguity in a distributed team is death.

I've tried fixing this manually. "OK team, let me confirm: we're going with option A. Everyone agreed? Show of hands." But that's awkward in a video call, people's cameras are off, and it interrupts the flow of discussion. What I need is something built into the tool that captures conclusions naturally.

**Interviewer:** Tell me more about the camera-off issue.

**Priya:** [sighs] It's complicated. My Bangalore team tends to have cameras off — it's a combination of bandwidth issues, cultural norms, and honestly, some of them are in shared spaces at home. The Berlin team is always cameras on because it's their culture. The London team is mixed. I don't enforce cameras because I think it's performative and trust is more important than surveillance. But it does make it harder to read the room. You can't tell if someone agrees, is confused, or has completely checked out.

That's another reason structure matters. If the tool is tracking goals and surfacing "we haven't heard from Raj on this topic," that compensates for the cameras-off problem. It's not about surveillance — it's about inclusion. My quieter team members, especially the junior ones in Bangalore, don't always feel comfortable jumping in. Structure creates space for them.

**Interviewer:** What tools have you tried?

**Priya:** We use Jira for tracking work, Confluence for docs, Slack for everything else. For meetings, we tried Fellow.app for agendas and notes. It's decent for pre-meeting structure — you can set an agenda, assign talking points, that kind of thing. But once the meeting starts, it's back to being a normal call. Fellow doesn't help with the during. It's a pre-meeting and post-meeting tool.

We also tried Otter for transcription. Same problem as Sarah mentioned, actually — you get a wall of text but no structure. Finding "what did we decide about the API question" in a 45-minute transcript is impossible unless you timestamp everything, which nobody does.

I want something that works during the meeting. Not before, not after. During.

**Interviewer:** How would you describe the ideal meeting experience?

**Priya:** The meeting has goals, visible to everyone. As we discuss, the tool tracks which goals we've addressed. When we reach a conclusion, it confirms it — not intrusively, maybe a subtle toast or notification: "Sounds like you've decided to go with the new API. Confirm?" And the organiser or anyone can confirm it. That confirmation becomes the record.

At the end of the meeting, everyone gets the confirmed conclusions. Not a transcript. Not notes. Just: "Here's what you decided. Here's who's doing what." Clean. Unambiguous.

Actually, can I add something? I need my team aligned, not just informed. There's a difference. Informed means "I sent you the email." Aligned means "we discussed it, you understand why, and you've committed to it." Meetings should create alignment, and confirmation is the mechanism.

**Interviewer:** Desktop or mobile?

**Priya:** Desktop mostly. I've got a proper home office setup. Sometimes I'll join from my laptop when I'm travelling to London, sitting in a café. But that's maybe once a month. Video meetings on a phone? Only if the building's on fire.

**Interviewer:** Any concerns about AI in meetings?

**Priya:** My main concern is accuracy. If AI summarises a meeting incorrectly and attributes a decision to me that I didn't make — that's dangerous. Especially across cultures. What sounds like agreement in one culture might be politeness in another. My team in Bangalore will sometimes say "yes" meaning "I understand" not "I agree." AI needs to handle that nuance.

That's why I like the confirmation model. The AI doesn't decide what was decided — it suggests, and humans confirm. That's the right balance.

Oh, one thing — can this integrate with Jira? If confirmed decisions could automatically create Jira tickets... [thinks] Actually, that might be too much for a first version. Let's focus on getting the during-meeting experience right first.

**Interviewer:** Anything else?

**Priya:** Just... respect the time. If a meeting is scheduled for 30 minutes and we've covered everything in 22, end it. Give people 8 minutes back. That might not sound like much, but across a team of 12 people, that's 96 minutes recovered. Almost two hours. Every week. Time that could go to actual work or, better yet, to not working.

I need my team aligned, not just informed. That's what I'd put on the box if NodRoom was a product you could buy in a shop. "Alignment, not just information."
