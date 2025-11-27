# Readiate App Design
*Design Date: November 26, 2025*

## Vision

Readiate is a daily reading habit app that helps people get back into reading through very short fiction pieces that gradually increase in length. The app features a minimal, cozy, distraction-free interface that feels warm and inviting rather than ultra-modern.

## Core Concept & User Experience

### The Big Picture

Readiate works like Wordle for reading habits. Each user progresses through a curated sequence of short fiction stories, with one new story unlocking each day. Stories are ordered by gradually increasing length and complexity, helping readers rebuild their reading stamina naturally over weeks and months.

### The Reading Journey

When you open the app, you see today's story ready to read - warm, earthy design with serif typography that feels like settling into a comfortable reading chair. One tap takes you into full-screen reading mode where the text is all that exists. Tap anywhere to reveal minimal controls (font size, back button, progress).

After finishing a story, you see a simple completion moment - a gentle checkmark and an encouraging phrase like "Well read" or "Story complete" - then return home where tomorrow's story awaits (locked until the next day). If you missed previous days, those stories remain available in a minimal library view.

### The Shared Reading Layer

Though progression is personal, there's a subtle sense of shared experience. The app hints "Others have walked this path" or uses similar gentle language, knowing that everyone reads the same curated sequence. No numbers, no social features, just the quiet knowledge of a shared literary journey.

## Technical Architecture

### Technology Foundation

- Native iOS app using SwiftUI and SwiftData
- iCloud sync via CloudKit for seamless device switching
- Local-first data with automatic cloud sync
- No custom backend needed initially

### Core Data Models

**Story**
- id: UUID
- title: String
- author: String
- body: String (the full text)
- wordCount: Int
- estimatedMinutes: Int
- sequenceNumber: Int (1, 2, 3...)
- isBundled: Bool (true for offline stories, false for downloaded)

**UserProgress**
- currentDay: Int (which story they're on)
- unlockedUpTo: Int (highest story number available)
- lastUnlockDate: Date (for daily unlock logic)

**ReadingSession**
- id: UUID
- storyId: UUID
- startedAt: Date
- completedAt: Date?
- wasFinished: Bool (did they reach the end)
- lastPosition: Int (bookmark for in-progress reading)

**UserPreferences**
- fontSize: Int
- isDarkMode: Bool
- notificationTime: Date
- notificationsEnabled: Bool

### Content Strategy

**Bundled Content**
- Ship with ~30 bundled stories (first month of content) baked into the app
- Ensures offline functionality and immediate value
- Stories stored as text files in app bundle, parsed on first launch into SwiftData

**Remote Content**
- Additional stories live in a simple JSON feed
- App checks periodically, downloading new stories in background
- Stories are small text files, lightweight downloads

**Content API Structure**
```json
GET /stories/manifest.json
{
  "stories": [
    {
      "id": 31,
      "title": "The Garden",
      "author": "Author Name",
      "wordCount": 1200,
      "url": "/stories/31.txt",
      "addedDate": "2025-01-15"
    }
  ]
}
```

### Daily Unlock Logic

Each day at midnight (local time), check if currentDay should increment. If user hasn't finished yesterday's story, it stays available but the new one still unlocks - forgiveness built in. First day experience: Story #1 is immediately available, no waiting.

## Screen Structure & Navigation

### Home Screen

The heart of the app. Shows today's story with its title, author, and estimated reading time. Simple card design with warm tones and serif typography.

**Elements:**
- Story card with title, author, word count/estimated time
- Primary CTA: "Read" button (or "Continue Reading" if in progress)
- Minimal top navigation: settings icon (top right), library icon (top left)

### Reading Screen

Full screen immersion. Just the story text in a comfortable serif font with generous margins and line spacing.

**Tap Interaction:**
- Tap anywhere to reveal overlay controls
- Back button
- Font size controls (A-, A+)
- Progress indicator ("Page 3 of 7")
- Brightness/mode toggle

**Nice-to-have:**
- Double-tap word for definition lookup
- Swipe gestures for page turning

### Library Screen

Simple list of unlocked stories. Each row shows title, author, completion status (subtle checkmark if finished).

**Behavior:**
- Stories always in sequence order
- Tap any unlocked story to read it
- Locked stories show with gentle lock icon and unlock date

### Stats Screen

Tucked away in settings. Minimal stats to avoid pressure.

**Shows:**
- Current streak ("7 day streak" with subtle calendar icon)
- Total stories completed
- Nothing else - no graphs, no detailed analytics

### Onboarding

Single welcome screen with a warm illustration.

**Content:**
- Brief text: "Build your reading habit, one story at a time. Each day brings a new short story, gradually building your stamina."
- "Start Reading" button → straight to Story #1

## Visual Design & Theming

### Color Palette (Warm Earthy Theme - Default)

- Primary background: Soft cream (#FAF7F2)
- Text: Deep warm brown (#3D2817)
- Accent: Terracotta/clay (#C1735C) for buttons and highlights
- Secondary: Sage green (#8B9D83) for completed items
- Cards/surfaces: Slightly warmer white (#FFFEF9)

### Typography

- **Reading text:** Classic serif like Georgia, Iowan Old Style, or Crimson Text at 18-20pt default
- **UI text:** Warm sans-serif like SF Pro Rounded or Avenir for navigation and buttons
- **Line height:** 1.6-1.8 for comfortable reading
- **Paragraph spacing:** Generous, letting the text breathe

### Reading View Specifics

- **Margins:** 24-32pt on sides, 40pt top/bottom on iPhone
- **Max line length:** ~65 characters for optimal readability
- **Page transitions:** Gentle fade or slide, never jarring

### Dark Mode

- Background: Deep warm charcoal (#2A2520)
- Text: Cream (#FAF7F2)
- Maintains warmth rather than pure black/white

### Interactions & Animations

Everything feels gentle and unhurried:
- Completion checkmark: Soft scale-in animation, ~0.4s
- Page transitions: Smooth 0.3s easing
- Button presses: Subtle scale feedback
- Story unlock: Gentle "bloom" animation

### Accessibility

- Font size range: 16pt to 28pt
- Support Dynamic Type for system-level scaling
- Maintain 4.5:1 contrast ratio minimum
- Full VoiceOver support

## Notifications & Habit Building

### Notification Strategy

Single daily notification (optional, asked during first launch or in settings).

**Default:** 7:00 AM
**Message variants:**
- "Today's story is waiting"
- "A new story awaits"
- "Time for today's read"

Tone is gentle and inviting, never guilt-inducing. No "You missed yesterday!" or streak warnings.

### Streak Logic

**Increments when:** User completes a story (reaches the end)
**Daily limit:** Reading multiple stories in one day still only increments streak once
**Grace period:** Missing a day doesn't break streak immediately - 24-hour grace period
**Reset:** After 48 hours of no reading, streak resets to 0

This is forgiving without being meaningless.

### Story Completion Detection

A story is "completed" when the user scrolls/pages to the final screen and stays there for at least 3 seconds (prevents accidental completion from rapid scrolling).

**Auto-save:** Reading position saved automatically every 30 seconds so they can pick up where they left off.

### Edge Cases

- **Finished entire library:** "You've caught up! New stories coming soon" with option to re-read favorites
- **Timezone changes:** Use local midnight for unlocks, so traveling doesn't break rhythm
- **First day:** Story #1 immediately available, no waiting

## Content Curation & Management

### Story Selection Criteria

Each story should:
- Be complete, standalone fiction (no cliffhangers or series dependencies)
- Start very short and gradually increase in length
- Vary in genre and tone (avoid monotony)
- Be published work or public domain, properly licensed
- Feel timeless - avoid references that quickly date

### Progression Curve

- **Week 1 (Stories 1-7):** 200-400 words (micro-fiction, very quick wins)
- **Week 2 (Stories 8-14):** 400-800 words (still building confidence)
- **Week 3-4 (Stories 15-28):** 800-1,500 words (habit solidifying)
- **Month 2 (Stories 29-56):** 1,500-2,500 words (extending stamina)
- **Month 3+ (Stories 57+):** 2,500-4,000 words (comfortable sustained reading)

The first story could be a beautiful 200-word piece they finish in 60 seconds - instant gratification and proof they can do this.

### Curation Philosophy

Quality over quantity. Better to have 90 exceptional stories than 365 mediocre ones. Each story should feel like a gift, not content to consume.

### Content Delivery

- **Bundled stories:** Text files in app bundle, parsed on first launch
- **Remote stories:** JSON manifest with metadata, download text files on demand
- **Story format:** Simple markdown or plain text with minimal formatting
- **Update frequency:** Check for new stories weekly, download in background when on WiFi

## Error Handling & Resilience

### Offline Behavior

App works fully offline with bundled stories. If remote stories haven't downloaded yet, they simply don't appear in the library. No error messages, just graceful absence. Connection indicator only appears if actively trying to fetch and failing.

### Failed Downloads

Retry failed story downloads silently in background. If a story fails to download 3 times, skip it in the sequence (don't block progression). Log it for manual review.

### iCloud Sync Conflicts

SwiftData + CloudKit handles most conflicts automatically.

**Edge cases:**
- Same story marked complete on two devices while offline → last-write-wins
- Reading progress → use furthest position
- Streak → use most generous calculation

### Data Migration

Version the data models from day one. When adding features later, migration should be seamless. User never sees "rebuilding database" messages.

### Graceful Degradation

- **Notifications permission denied:** App works fine, just no reminders
- **iCloud disabled:** Everything works locally, just no sync
- **Low storage:** Limit remote story caching to most recent 10

## MVP Scope

### Must-Have for V1 (Minimum Lovable Product)

1. Home screen with today's story
2. Full-screen reading experience with tap-to-reveal controls
3. Font size adjustment (accessibility baseline)
4. Story completion tracking and simple checkmark celebration
5. Daily unlock mechanism (one story per day)
6. 30 bundled stories (first month of content)
7. Basic library view showing unlocked stories
8. Streak tracking (hidden in settings)
9. Optional daily notification
10. One-screen onboarding
11. iCloud sync via SwiftData/CloudKit

### Nice-to-Have for V1.1 (Post-Launch)

- Dark mode (the warm charcoal theme)
- Remote story fetching and background downloads
- Reading position bookmark/resume
- Multiple theme options (pastels, paper, etc.)
- Definition lookup on word tap
- Landscape reading mode

### Deliberately Excluded (For Now)

- Adaptive difficulty (keeping it sequential)
- Social features, sharing, or comments
- Reading statistics beyond streak
- Story ratings or feedback
- Audio narration
- User-imported content

### Success Metrics (Private, Not Shown to Users)

- Daily active readers (goal: 40%+ of installs)
- Completion rate per story (goal: 70%+)
- Week 1 retention (goal: 50%+)
- Average streak length (goal: 7+ days)

## Implementation Philosophy

Ship something simple and beautiful that solves the core problem - getting people reading again. Add features based on real usage, not speculation.

The app should feel like a gift to the reader, not a productivity tool or gamification engine. Every design decision should ask: "Does this help someone fall back in love with reading?"
