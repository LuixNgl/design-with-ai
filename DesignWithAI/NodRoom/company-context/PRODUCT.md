# Product Context: NodRoom

## Overview
**NodRoom** is a video meeting platform that uses AI to bring structure and accountability to meetings. It started as a clean alternative to Zoom and Teams, but is now evolving to solve the real problem: meetings that waste time and produce nothing.

## The Insight
After 8 months of operation, the data is clear:
- Video/audio quality is **not the problem** (NPS 52)
- Meeting **outcomes** are the problem (NPS -8)
- People don't need better calls — they need better meetings

The gap in the market: every competitor focuses on what happens **before** the meeting (agendas, scheduling) or **after** (transcripts, summaries). Nobody owns the **during** — the actual meeting experience where decisions happen (or don't).

## Product Vision
NodRoom becomes the platform where meetings actually produce results. AI doesn't replace the meeting — it adds structure, tracks progress, and creates accountability in real time.

## Core Features (Full Product)

### 1. Video Meeting (Existing — Solid)
*   HD video/audio with low latency
*   Screen sharing, reactions, chat
*   Recording and basic transcription
*   Calendar integration (Google, Outlook)

### 2. Meeting Goals (New — The Differentiator)
*   Organiser sets goals before the meeting (or AI suggests them based on the invite title and past meetings)
*   Goals visible to all attendees during the call
*   AI tracks discussion progress against each goal
*   Visual indicator: goal addressed / goal confirmed / goal unresolved

### 3. Conclusion Confirmation (New — Key Innovation)
*   When AI detects a decision or conclusion in the conversation, it surfaces a confirmation toast
*   Attendees can confirm ("Yes, that's what we decided") or flag ("Not quite, let's revisit")
*   Confirmed conclusions become the official meeting record
*   Prevents the "I thought we agreed on X" problem

### 4. Timeline Bar (New — Meeting Health)
*   Visual progress bar showing time elapsed vs. scheduled duration
*   Gentle nudge when meeting approaches scheduled end time
*   Shows which goals have been addressed and which haven't
*   Helps the organiser pace the meeting

### 5. Smart Attendee List (New — Context & Roles)
*   Attendee sidebar with mini-profiles and meeting roles
*   Shows who's spoken, who hasn't, speaking time distribution
*   AI-suggested "You might want to hear from [name] on this topic"

### 6. Post-Meeting Summary (Planned — v2)
*   Auto-generated summary based on confirmed conclusions
*   Action items with assignees extracted from the conversation
*   Sent to all attendees and relevant stakeholders
*   Integrates with project management tools (Jira, Linear, Notion)

## MVP Scope (What Gets Designed)

**One screen: the active meeting view (mid-meeting state)**

### Included in MVP
- Video grid (main area, 4-6 participants)
- Right sidebar: attendee list with mini-profiles and roles
- Meeting goals section with AI-driven progress tracking
- Conclusion confirmation toast (bottom-right, triggered when AI detects a decision)
- Timeline bar showing meeting progress vs. scheduled time

### Consciously Excluded (Scope Reduction)
| Feature | Reason | When |
|---------|--------|------|
| Anonymous relevance voting | Interesting but complex UX | v2 |
| Attendees vs. affected/informed separation | Simplified in MVP — just attendees | v2 |
| Auto-generated to-do lists with assignees | Need confirmed conclusions first | v2 |
| Post-meeting summary page | Mentioned but not designed in MVP | v2 |
| Wrap-up reminder notification | Timeline bar handles this for now | v2 |
| Meeting scheduling/calendar view | Out of scope — focus on the meeting itself | v2 |
| Mobile app | Desktop-first — matches user behaviour | v2 |

## Design Philosophy

1.  **Invisible AI:** The AI should feel like a helpful colleague taking notes, not a robot interrupting the conversation. Subtle, contextual, non-intrusive.
2.  **Meeting-first, not tool-first:** The video call is the main event. AI features are in the periphery — sidebar, bottom bar, subtle toasts. Never blocking the conversation.
3.  **Confirm, don't assume:** AI suggests conclusions, humans confirm them. The AI is never the final word.
4.  **Respect attention:** People in meetings are already divided. Don't demand more attention — reduce cognitive load.
5.  **Desktop-first:** 95% of NodRoom users are on desktop. The meeting view must be optimised for 1440px+ screens.

## Technical Context (For Design)
*   **Frontend:** React (functional components)
*   **Design:** Figma (Variables, Auto-layout)
*   **Documentation:** Storybook
*   **Real-time:** WebSocket connections for AI features
*   **Viewport:** 1440px desktop as primary target

## Competitors
| Competitor | Focus | Gap |
|-----------|-------|-----|
| Zoom | Video hosting, dominant incumbent | No meeting management |
| Fellow.app | Agendas, notes, action items | Before/after focus, not during |
| Otter.ai | AI transcription and summaries | Passive recording, no structure |
| MeetWell | Meeting goals and ratings | Post-meeting focus, lightweight |
| Grain | Meeting recording and highlights | Recording-centric, not real-time |

**NodRoom's opportunity:** Own the "during-meeting" experience. Make the meeting itself better, not just what surrounds it.
