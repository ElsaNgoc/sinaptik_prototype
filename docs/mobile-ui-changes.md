# Mobile App UI Change Plan

This document describes **which parts of the interface will change** when the web mentor portal prototype becomes a mobile app.

## 1) Overall navigation

### Current (web)
- Left sidebar (Dashboard, Tasks, Learners, Notifications, Course Catalog).
- Header with chat, notifications, profile and language switcher.

### Mobile app (proposed)
- Remove the fixed sidebar.
- Use a **bottom tab bar** for the main sections:
  - Home
  - Tasks
  - Learners
  - Inbox
  - Programs
- Detail pages (Marking, Review, Learner Profile, Chat thread) use stack navigation with a back button at the top.

## 2) Dashboard

### Current (web)
- Multi column layout with KPI cards and a board that groups learners.

### Mobile app (proposed)
- Switch to a single column that scrolls vertically.
- Show KPI cards as a horizontal swipe, or keep the first two cards always visible.
- Change the learner board to either:
  - a segmented control (On Track / Needs Review / Stuck), or
  - three collapsible sections in priority order.
- Make each learner card more compact: small avatar, name, status and a quick action.

## 3) Tasks

### Current (web)
- Large calendar, a task list by day, and grouping by course and module.

### Mobile app (proposed)
- Reduce the calendar to either:
  - a week strip for choosing a day, or
  - a button that opens a date picker.
- Show tasks as vertical cards that put status and deadline first.
- Turn the course and module filters into horizontally scrolling chips.
- Make the main action (Open Marking / Open Review) a large, prominent button on each card.

## 4) Learners list

### Current (web)
- Multi column table (name, module, status, score, risk, last active and more).

### Mobile app (proposed)
- Replace the table with a list of cards.
- Each card includes:
  - name and avatar
  - current module
  - status badge
  - risk and score as secondary information
- Keep search at the top, and use chips for the status filter.
- Move advanced sorting into a modal or bottom sheet.

## 5) Learner Profile

### Current (web)
- Wide profile page with several charts and a timeline.

### Mobile app (proposed)
- Split into vertical sections:
  - Profile header
  - Mini KPIs (progress, score, engagement)
  - Skill snapshot
  - Activity timeline
- Make charts smaller and prioritise readability on small screens.
- Place actions (Message, Review Submission) in a sticky button or an action bar just below the header.

## 6) Notifications / Inbox

### Current (web)
- Notification list with filter tabs.

### Mobile app (proposed)
- Keep the filter tabs, restyled as a segmented control.
- Each notification card has:
  - notification type
  - related learner
  - CTA (Open / Mark read)
- Support a swipe action (mark as read) if native patterns are used.

## 7) Chat

### Current (web)
- Chat page with the conversation list and chat window side by side.

### Mobile app (proposed)
- Split into two screens:
  1. Conversation list
  2. Chat thread
- Keep the thread's input fixed at the bottom, moving up with the keyboard.
- Condense the learner profile into a bottom sheet or an info icon in the header.

## 8) Marking

### Current (web)
- Submission, comments, quiz and AI suggestion all visible at once on a wide screen.

### Mobile app (proposed)
- Split into steps or tabs:
  - Submission
  - Comments
  - Quiz / Structure scoring
  - AI Suggestion
- Clear main buttons:
  - Accept AI suggestion
  - Save grading
  - Mark resolved
- Avoid showing too many panels at once, and guide marking as a step by step process.

## 9) Requested Review

### Current (web)
- Full context and response on the same page.

### Mobile app (proposed)
- Use a sectioned layout with these blocks:
  - Learner request
  - Prior mentor feedback
  - Response editor
- Put the closing CTAs in a sticky footer:
  - Send response
  - Resolve request

## 10) Course Switcher + Language Switcher

### Current (web)
- Course switcher sits below the logo; language switcher is in the header.

### Mobile app (proposed)
- Place the course switcher in the header of Home, Tasks and Learners as a dropdown.
- Move the language switcher into the Settings / Profile menu to keep the header light.

## 11) Design system changes for mobile

- Increase tap targets to at least 44px.
- Reduce information density on each screen.
- Set the font scale and spacing with mobile tokens.
- Standardise these components:
  - Card
  - Badge
  - Chip filter
  - Bottom sheet
  - Sticky CTA bar

## 12) Logic that stays the same (reuse first)

- Overall business flow:
  - Dashboard triage
  - Daily task handling
  - Marking and review escalation
  - Inbox + Chat follow-up
- Status model:
  - ON_TRACK, PENDING_MENTOR, AT_RISK, STUCK, COMPLETED
- Current data and KPI calculation rules can be reused.

## 13) Mobile UI rollout order (proposed)

1. Navigation shell + tab bar
2. Tasks + Marking flow (main flow)
3. Learners list + Learner profile
4. Inbox + Chat
5. Dashboard polish + Programs

---

Possible follow-up documents:
- text wireframes for each mobile screen
- a detailed `web component -> mobile component` mapping
- an acceptance criteria checklist for QA
