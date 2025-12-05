# Readiate MVP Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build the Readiate MVP - a daily reading habit app with curated short fiction that gradually increases in length.

**Architecture:** SwiftUI + SwiftData for local-first storage with iCloud sync. Sequential story progression with daily unlock mechanism. Bundled stories for offline-first experience. Warm, cozy visual design with serif typography.

**Tech Stack:** SwiftUI, SwiftData, CloudKit (via SwiftData), UserNotifications framework

---

## Task 1: Set Up SwiftData Models

**Files:**
- Modify: `Readiate/ReadiateApp.swift`
- Create: `Readiate/Models/Story.swift`
- Create: `Readiate/Models/UserProgress.swift`
- Create: `Readiate/Models/ReadingSession.swift`
- Create: `Readiate/Models/UserPreferences.swift`
- Delete: `Readiate/Item.swift` (template file, no longer needed)

**Step 1: Create Story model**

Create file `Readiate/Models/Story.swift`:

```swift
import Foundation
import SwiftData

@Model
final class Story {
    var id: UUID
    var title: String
    var author: String
    var body: String
    var wordCount: Int
    var estimatedMinutes: Int
    var sequenceNumber: Int
    var isBundled: Bool

    init(
        id: UUID = UUID(),
        title: String,
        author: String,
        body: String,
        wordCount: Int,
        estimatedMinutes: Int,
        sequenceNumber: Int,
        isBundled: Bool = true
    ) {
        self.id = id
        self.title = title
        self.author = author
        self.body = body
        self.wordCount = wordCount
        self.estimatedMinutes = estimatedMinutes
        self.sequenceNumber = sequenceNumber
        self.isBundled = isBundled
    }
}
```

**Step 2: Create UserProgress model**

Create file `Readiate/Models/UserProgress.swift`:

```swift
import Foundation
import SwiftData

@Model
final class UserProgress {
    var id: UUID
    var currentDay: Int
    var unlockedUpTo: Int
    var lastUnlockDate: Date
    var currentStreak: Int
    var lastReadDate: Date?

    init(
        id: UUID = UUID(),
        currentDay: Int = 1,
        unlockedUpTo: Int = 1,
        lastUnlockDate: Date = Date(),
        currentStreak: Int = 0,
        lastReadDate: Date? = nil
    ) {
        self.id = id
        self.currentDay = currentDay
        self.unlockedUpTo = unlockedUpTo
        self.lastUnlockDate = lastUnlockDate
        self.currentStreak = currentStreak
        self.lastReadDate = lastReadDate
    }
}
```

**Step 3: Create ReadingSession model**

Create file `Readiate/Models/ReadingSession.swift`:

```swift
import Foundation
import SwiftData

@Model
final class ReadingSession {
    var id: UUID
    var storyId: UUID
    var startedAt: Date
    var completedAt: Date?
    var wasFinished: Bool
    var lastPosition: Int

    init(
        id: UUID = UUID(),
        storyId: UUID,
        startedAt: Date = Date(),
        completedAt: Date? = nil,
        wasFinished: Bool = false,
        lastPosition: Int = 0
    ) {
        self.id = id
        self.storyId = storyId
        self.startedAt = startedAt
        self.completedAt = completedAt
        self.wasFinished = wasFinished
        self.lastPosition = lastPosition
    }
}
```

**Step 4: Create UserPreferences model**

Create file `Readiate/Models/UserPreferences.swift`:

```swift
import Foundation
import SwiftData

@Model
final class UserPreferences {
    var id: UUID
    var fontSize: Int
    var isDarkMode: Bool
    var notificationTime: Date
    var notificationsEnabled: Bool
    var hasCompletedOnboarding: Bool

    init(
        id: UUID = UUID(),
        fontSize: Int = 18,
        isDarkMode: Bool = false,
        notificationTime: Date = Calendar.current.date(
            bySettingHour: 7,
            minute: 0,
            second: 0,
            of: Date()
        ) ?? Date(),
        notificationsEnabled: Bool = false,
        hasCompletedOnboarding: Bool = false
    ) {
        self.id = id
        self.fontSize = fontSize
        self.isDarkMode = isDarkMode
        self.notificationTime = notificationTime
        self.notificationsEnabled = notificationsEnabled
        self.hasCompletedOnboarding = hasCompletedOnboarding
    }
}
```

**Step 5: Update ReadiateApp to use new models**

Modify `Readiate/ReadiateApp.swift`:

```swift
import SwiftUI
import SwiftData

@main
struct ReadiateApp: App {
    var sharedModelContainer: ModelContainer = {
        let schema = Schema([
            Story.self,
            UserProgress.self,
            ReadingSession.self,
            UserPreferences.self,
        ])
        let modelConfiguration = ModelConfiguration(schema: schema, isStoredInMemoryOnly: false)

        do {
            return try ModelContainer(for: schema, configurations: [modelConfiguration])
        } catch {
            fatalError("Could not create ModelContainer: \(error)")
        }
    }()

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(sharedModelContainer)
    }
}
```

**Step 6: Delete old template file**

Run: `rm Readiate/Item.swift`

**Step 7: Build to verify no errors**

Run in Xcode: Product → Build (⌘B)
Expected: Build succeeds with no errors

**Step 8: Commit**

```bash
git add Readiate/Models/ Readiate/ReadiateApp.swift
git rm Readiate/Item.swift
git commit -m "feat: add SwiftData models for Story, UserProgress, ReadingSession, UserPreferences"
```

---

## Task 2: Create Theme and Design System

**Files:**
- Create: `Readiate/Theme/AppTheme.swift`
- Create: `Readiate/Theme/Colors.swift`
- Create: `Readiate/Theme/Typography.swift`

**Step 1: Create color definitions**

Create file `Readiate/Theme/Colors.swift`:

```swift
import SwiftUI

extension Color {
    // Warm Earthy Theme
    static let warmCream = Color(hex: "FAF7F2")
    static let warmBrown = Color(hex: "3D2817")
    static let terracotta = Color(hex: "C1735C")
    static let sageGreen = Color(hex: "8B9D83")
    static let warmWhite = Color(hex: "FFFEF9")

    // Dark Mode
    static let darkCharcoal = Color(hex: "2A2520")

    init(hex: String) {
        let hex = hex.trimmingCharacters(in: CharacterSet.alphanumerics.inverted)
        var int: UInt64 = 0
        Scanner(string: hex).scanHexInt64(&int)
        let a, r, g, b: UInt64
        switch hex.count {
        case 6: // RGB
            (a, r, g, b) = (255, int >> 16, int >> 8 & 0xFF, int & 0xFF)
        case 8: // ARGB
            (a, r, g, b) = (int >> 24, int >> 16 & 0xFF, int >> 8 & 0xFF, int & 0xFF)
        default:
            (a, r, g, b) = (255, 0, 0, 0)
        }
        self.init(
            .sRGB,
            red: Double(r) / 255,
            green: Double(g) / 255,
            blue: Double(b) / 255,
            opacity: Double(a) / 255
        )
    }
}
```

**Step 2: Create typography system**

Create file `Readiate/Theme/Typography.swift`:

```swift
import SwiftUI

struct Typography {
    // Reading text - Serif
    static func readingText(size: Int) -> Font {
        .custom("Georgia", size: CGFloat(size))
    }

    // UI text - Sans serif
    static let title = Font.system(size: 24, weight: .semibold, design: .rounded)
    static let headline = Font.system(size: 18, weight: .medium, design: .rounded)
    static let body = Font.system(size: 16, weight: .regular, design: .rounded)
    static let caption = Font.system(size: 14, weight: .regular, design: .rounded)
    static let small = Font.system(size: 12, weight: .regular, design: .rounded)
}
```

**Step 3: Create theme container**

Create file `Readiate/Theme/AppTheme.swift`:

```swift
import SwiftUI

struct AppTheme {
    static func backgroundColor(isDark: Bool) -> Color {
        isDark ? .darkCharcoal : .warmCream
    }

    static func textColor(isDark: Bool) -> Color {
        isDark ? .warmCream : .warmBrown
    }

    static func cardColor(isDark: Bool) -> Color {
        isDark ? Color.black.opacity(0.3) : .warmWhite
    }

    static let accentColor: Color = .terracotta
    static let completedColor: Color = .sageGreen
}
```

**Step 4: Build to verify**

Run in Xcode: Product → Build (⌘B)
Expected: Build succeeds

**Step 5: Commit**

```bash
git add Readiate/Theme/
git commit -m "feat: add theme system with warm earthy colors and typography"
```

---

## Task 3: Create Sample Story Data

**Files:**
- Create: `Readiate/Data/SampleStories.swift`
- Create: `Readiate/Data/Stories/story-001.txt`
- Create: `Readiate/Data/Stories/story-002.txt`
- Create: `Readiate/Data/Stories/story-003.txt`

**Step 1: Create first sample story**

Create file `Readiate/Data/Stories/story-001.txt`:

```
The old cat stretched in the morning sun, watching dust motes dance. She'd seen seventy-three springs from this windowsill. The young couple who fed her now were the third generation. Time moved differently for cats.

Tomorrow, she decided, she'd finally catch that red dot.
```

**Step 2: Create second sample story**

Create file `Readiate/Data/Stories/story-002.txt`:

```
Maya found the letter tucked inside her grandmother's cookbook, dated 1952. The paper was yellowed, the handwriting elegant. "Dear Future Baker," it began, "if you're reading this, you've discovered my secret ingredient isn't cinnamon. It's patience."

The recipe called for letting the dough rest overnight. Maya smiled. Some things couldn't be rushed.

She set her phone to silent and began measuring flour, feeling her grandmother's presence in every careful motion. The kitchen filled with warmth that had nothing to do with the oven.
```

**Step 3: Create third sample story**

Create file `Readiate/Data/Stories/story-003.txt`:

```
The lighthouse keeper noticed it on a Tuesday: the beam was attracting more than ships. Every night at precisely 8:47, a small cloud would pause in the light, hover for exactly three minutes, then drift away.

He began leaving the logbook open on those pages. The cloud never wrote anything, but sometimes the pages would be damp with what might have been gratitude.

After forty years of tending the light, Marcus had learned that some visitors don't need saving. They just need to know someone's awake, keeping watch, making sure the darkness isn't total.

On his last night before retirement, the cloud arrived at 8:45. It waited until he'd locked the door for the final time, then followed his car down the coastal road, a small grey companion in the rearview mirror.

He never saw it again, but on foggy nights, he sometimes imagines it found another light to visit, another keeper to silently thank.
```

**Step 4: Create story loading utility**

Create file `Readiate/Data/SampleStories.swift`:

```swift
import Foundation

struct SampleStories {
    static let stories: [(title: String, author: String, sequenceNumber: Int, filename: String)] = [
        ("The Windowsill", "Sarah Chen", 1, "story-001"),
        ("Grandmother's Recipe", "James Park", 2, "story-002"),
        ("The Grateful Cloud", "Maria Santos", 3, "story-003"),
    ]

    static func loadStory(filename: String) -> String {
        guard let url = Bundle.main.url(forResource: filename, withExtension: "txt", subdirectory: "Data/Stories"),
              let content = try? String(contentsOf: url, encoding: .utf8) else {
            return "Story not found."
        }
        return content
    }

    static func wordCount(text: String) -> Int {
        let words = text.components(separatedBy: .whitespacesAndNewlines)
        return words.filter { !$0.isEmpty }.count
    }

    static func estimatedMinutes(wordCount: Int) -> Int {
        // Average reading speed: 200 words per minute
        // Round up to ensure at least 1 minute
        return max(1, (wordCount + 199) / 200)
    }
}
```

**Step 5: Build to verify**

Run in Xcode: Product → Build (⌘B)
Expected: Build succeeds

**Step 6: Commit**

```bash
git add Readiate/Data/
git commit -m "feat: add sample stories and story loading utility"
```

---

## Task 4: Create Story Seeding Logic

**Files:**
- Create: `Readiate/Services/DataSeeder.swift`
- Modify: `Readiate/ReadiateApp.swift`

**Step 1: Create data seeder**

Create file `Readiate/Services/DataSeeder.swift`:

```swift
import Foundation
import SwiftData

@MainActor
class DataSeeder {
    static func seedIfNeeded(modelContext: ModelContext) {
        // Check if stories already exist
        let storyDescriptor = FetchDescriptor<Story>()
        let existingStories = (try? modelContext.fetch(storyDescriptor)) ?? []

        if !existingStories.isEmpty {
            return // Already seeded
        }

        // Seed stories
        for storyData in SampleStories.stories {
            let body = SampleStories.loadStory(filename: storyData.filename)
            let wordCount = SampleStories.wordCount(text: body)
            let estimatedMinutes = SampleStories.estimatedMinutes(wordCount: wordCount)

            let story = Story(
                title: storyData.title,
                author: storyData.author,
                body: body,
                wordCount: wordCount,
                estimatedMinutes: estimatedMinutes,
                sequenceNumber: storyData.sequenceNumber,
                isBundled: true
            )
            modelContext.insert(story)
        }

        // Create initial UserProgress
        let progressDescriptor = FetchDescriptor<UserProgress>()
        let existingProgress = (try? modelContext.fetch(progressDescriptor)) ?? []

        if existingProgress.isEmpty {
            let progress = UserProgress()
            modelContext.insert(progress)
        }

        // Create initial UserPreferences
        let prefsDescriptor = FetchDescriptor<UserPreferences>()
        let existingPrefs = (try? modelContext.fetch(prefsDescriptor)) ?? []

        if existingPrefs.isEmpty {
            let prefs = UserPreferences()
            modelContext.insert(prefs)
        }

        // Save
        try? modelContext.save()
    }
}
```

**Step 2: Add seeding call to app initialization**

Modify `Readiate/ReadiateApp.swift` to add seeding:

```swift
import SwiftUI
import SwiftData

@main
struct ReadiateApp: App {
    var sharedModelContainer: ModelContainer = {
        let schema = Schema([
            Story.self,
            UserProgress.self,
            ReadingSession.self,
            UserPreferences.self,
        ])
        let modelConfiguration = ModelConfiguration(schema: schema, isStoredInMemoryOnly: false)

        do {
            return try ModelContainer(for: schema, configurations: [modelConfiguration])
        } catch {
            fatalError("Could not create ModelContainer: \(error)")
        }
    }()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .onAppear {
                    Task { @MainActor in
                        DataSeeder.seedIfNeeded(modelContext: sharedModelContainer.mainContext)
                    }
                }
        }
        .modelContainer(sharedModelContainer)
    }
}
```

**Step 3: Build to verify**

Run in Xcode: Product → Build (⌘B)
Expected: Build succeeds

**Step 4: Commit**

```bash
git add Readiate/Services/DataSeeder.swift Readiate/ReadiateApp.swift
git commit -m "feat: add data seeding for initial stories and user data"
```

---

## Task 5: Create Reading View

**Files:**
- Create: `Readiate/Views/ReadingView.swift`
- Create: `Readiate/Views/Components/ReadingControls.swift`

**Step 1: Create reading controls overlay**

Create file `Readiate/Views/Components/ReadingControls.swift`:

```swift
import SwiftUI

struct ReadingControls: View {
    let onBack: () -> Void
    let onIncreaseFontSize: () -> Void
    let onDecreaseFontSize: () -> Void
    let currentPage: Int
    let totalPages: Int

    var body: some View {
        VStack {
            // Top bar
            HStack {
                Button(action: onBack) {
                    Image(systemName: "chevron.left")
                        .font(Typography.headline)
                        .foregroundColor(AppTheme.accentColor)
                        .padding()
                }

                Spacer()

                // Font size controls
                HStack(spacing: 16) {
                    Button(action: onDecreaseFontSize) {
                        Text("A-")
                            .font(Typography.caption)
                            .foregroundColor(AppTheme.accentColor)
                    }

                    Button(action: onIncreaseFontSize) {
                        Text("A+")
                            .font(Typography.headline)
                            .foregroundColor(AppTheme.accentColor)
                    }
                }
                .padding()
            }
            .background(Color.black.opacity(0.5))

            Spacer()

            // Bottom progress
            Text("Page \(currentPage) of \(totalPages)")
                .font(Typography.small)
                .foregroundColor(.white)
                .padding(8)
                .background(Color.black.opacity(0.5))
                .cornerRadius(8)
                .padding(.bottom, 32)
        }
    }
}
```

**Step 2: Create main reading view**

Create file `Readiate/Views/ReadingView.swift`:

```swift
import SwiftUI
import SwiftData

struct ReadingView: View {
    @Environment(\.modelContext) private var modelContext
    @Environment(\.dismiss) private var dismiss
    @Query private var preferences: [UserPreferences]

    let story: Story
    let onComplete: () -> Void

    @State private var showControls = false
    @State private var currentFontSize: Int = 18
    @State private var scrollOffset: CGFloat = 0

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    var body: some View {
        ZStack {
            // Background
            AppTheme.backgroundColor(isDark: userPreferences?.isDarkMode ?? false)
                .ignoresSafeArea()

            // Story text
            ScrollView {
                Text(story.body)
                    .font(Typography.readingText(size: currentFontSize))
                    .foregroundColor(AppTheme.textColor(isDark: userPreferences?.isDarkMode ?? false))
                    .lineSpacing(8)
                    .padding(.horizontal, 32)
                    .padding(.vertical, 40)
                    .multilineTextAlignment(.leading)
            }
            .onTapGesture {
                withAnimation {
                    showControls.toggle()
                }
            }

            // Controls overlay
            if showControls {
                ReadingControls(
                    onBack: {
                        dismiss()
                    },
                    onIncreaseFontSize: {
                        if currentFontSize < 28 {
                            currentFontSize += 2
                            userPreferences?.fontSize = currentFontSize
                            try? modelContext.save()
                        }
                    },
                    onDecreaseFontSize: {
                        if currentFontSize > 16 {
                            currentFontSize -= 2
                            userPreferences?.fontSize = currentFontSize
                            try? modelContext.save()
                        }
                    },
                    currentPage: 1,
                    totalPages: 1
                )
                .transition(.opacity)
            }
        }
        .navigationBarHidden(true)
        .onAppear {
            currentFontSize = userPreferences?.fontSize ?? 18
            createReadingSession()
        }
    }

    private func createReadingSession() {
        let session = ReadingSession(storyId: story.id)
        modelContext.insert(session)
        try? modelContext.save()
    }
}
```

**Step 3: Build to verify**

Run in Xcode: Product → Build (⌘B)
Expected: Build succeeds

**Step 4: Commit**

```bash
git add Readiate/Views/
git commit -m "feat: add reading view with full-screen text and tap-to-reveal controls"
```

---

## Task 6: Create Home Screen

**Files:**
- Create: `Readiate/Views/HomeView.swift`
- Create: `Readiate/Views/Components/StoryCard.swift`
- Create: `Readiate/Services/UnlockManager.swift`
- Modify: `Readiate/ContentView.swift`

**Step 1: Create unlock manager**

Create file `Readiate/Services/UnlockManager.swift`:

```swift
import Foundation
import SwiftData

@MainActor
class UnlockManager {
    static func checkAndUnlockNewStory(modelContext: ModelContext) {
        guard let progress = try? modelContext.fetch(FetchDescriptor<UserProgress>()).first else {
            return
        }

        let calendar = Calendar.current
        let now = Date()

        // Check if it's a new day
        if !calendar.isDate(progress.lastUnlockDate, inSameDayAs: now) {
            // Unlock next story
            progress.unlockedUpTo = min(progress.unlockedUpTo + 1, 100) // Cap at 100 for now
            progress.lastUnlockDate = now
            try? modelContext.save()
        }
    }

    static func getCurrentStory(modelContext: ModelContext) -> Story? {
        guard let progress = try? modelContext.fetch(FetchDescriptor<UserProgress>()).first else {
            return nil
        }

        var descriptor = FetchDescriptor<Story>(
            predicate: #Predicate { $0.sequenceNumber == progress.currentDay }
        )
        descriptor.fetchLimit = 1

        return try? modelContext.fetch(descriptor).first
    }

    static func isStoryCompleted(story: Story, modelContext: ModelContext) -> Bool {
        let descriptor = FetchDescriptor<ReadingSession>(
            predicate: #Predicate { session in
                session.storyId == story.id && session.wasFinished
            }
        )

        let sessions = (try? modelContext.fetch(descriptor)) ?? []
        return !sessions.isEmpty
    }
}
```

**Step 2: Create story card component**

Create file `Readiate/Views/Components/StoryCard.swift`:

```swift
import SwiftUI

struct StoryCard: View {
    let story: Story
    let isCompleted: Bool
    let isDarkMode: Bool

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            Text(story.title)
                .font(Typography.title)
                .foregroundColor(AppTheme.textColor(isDark: isDarkMode))

            Text("by \(story.author)")
                .font(Typography.body)
                .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.7))

            HStack {
                Image(systemName: "book.closed")
                    .font(Typography.caption)
                Text("\(story.wordCount) words")
                    .font(Typography.caption)

                Spacer()

                Image(systemName: "clock")
                    .font(Typography.caption)
                Text("\(story.estimatedMinutes) min")
                    .font(Typography.caption)
            }
            .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.6))

            if isCompleted {
                HStack {
                    Image(systemName: "checkmark.circle.fill")
                        .foregroundColor(AppTheme.completedColor)
                    Text("Completed")
                        .font(Typography.caption)
                        .foregroundColor(AppTheme.completedColor)
                }
            }
        }
        .padding(24)
        .frame(maxWidth: .infinity, alignment: .leading)
        .background(AppTheme.cardColor(isDark: isDarkMode))
        .cornerRadius(16)
        .shadow(color: Color.black.opacity(0.05), radius: 8, x: 0, y: 2)
    }
}
```

**Step 3: Create home view**

Create file `Readiate/Views/HomeView.swift`:

```swift
import SwiftUI
import SwiftData

struct HomeView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var preferences: [UserPreferences]
    @Query private var progress: [UserProgress]

    @State private var currentStory: Story?
    @State private var isCompleted: Bool = false
    @State private var showingReading: Bool = false

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    private var isDarkMode: Bool {
        userPreferences?.isDarkMode ?? false
    }

    var body: some View {
        NavigationStack {
            ZStack {
                AppTheme.backgroundColor(isDark: isDarkMode)
                    .ignoresSafeArea()

                VStack(spacing: 24) {
                    // Header
                    Text("Readiate")
                        .font(Typography.title)
                        .foregroundColor(AppTheme.textColor(isDark: isDarkMode))
                        .padding(.top, 32)

                    Text("Today's Story")
                        .font(Typography.headline)
                        .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.7))

                    // Story card
                    if let story = currentStory {
                        StoryCard(
                            story: story,
                            isCompleted: isCompleted,
                            isDarkMode: isDarkMode
                        )
                        .padding(.horizontal, 24)

                        // Read button
                        Button(action: {
                            showingReading = true
                        }) {
                            Text(isCompleted ? "Read Again" : "Read")
                                .font(Typography.headline)
                                .foregroundColor(.white)
                                .frame(maxWidth: .infinity)
                                .padding(.vertical, 16)
                                .background(AppTheme.accentColor)
                                .cornerRadius(12)
                        }
                        .padding(.horizontal, 24)
                    } else {
                        Text("No story available")
                            .font(Typography.body)
                            .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.5))
                    }

                    Spacer()
                }
            }
            .onAppear {
                loadCurrentStory()
            }
            .navigationDestination(isPresented: $showingReading) {
                if let story = currentStory {
                    ReadingView(story: story, onComplete: {
                        // Handle completion
                        markStoryCompleted()
                    })
                }
            }
        }
    }

    private func loadCurrentStory() {
        UnlockManager.checkAndUnlockNewStory(modelContext: modelContext)
        currentStory = UnlockManager.getCurrentStory(modelContext: modelContext)
        if let story = currentStory {
            isCompleted = UnlockManager.isStoryCompleted(story: story, modelContext: modelContext)
        }
    }

    private func markStoryCompleted() {
        // This will be implemented in next task
    }
}
```

**Step 4: Update ContentView to show HomeView**

Modify `Readiate/ContentView.swift`:

```swift
import SwiftUI

struct ContentView: View {
    var body: some View {
        HomeView()
    }
}

#Preview {
    ContentView()
}
```

**Step 5: Build and test in simulator**

Run in Xcode: Product → Run (⌘R)
Expected: App launches and shows today's story card

**Step 6: Commit**

```bash
git add Readiate/Views/ Readiate/Services/UnlockManager.swift Readiate/ContentView.swift
git commit -m "feat: add home screen with today's story card"
```

---

## Task 7: Add Story Completion Flow

**Files:**
- Create: `Readiate/Views/Components/CompletionView.swift`
- Modify: `Readiate/Views/ReadingView.swift`
- Modify: `Readiate/Views/HomeView.swift`
- Create: `Readiate/Services/ProgressManager.swift`

**Step 1: Create progress manager**

Create file `Readiate/Services/ProgressManager.swift`:

```swift
import Foundation
import SwiftData

@MainActor
class ProgressManager {
    static func markStoryComplete(story: Story, modelContext: ModelContext) {
        // Find the reading session
        let sessionDescriptor = FetchDescriptor<ReadingSession>(
            predicate: #Predicate { session in
                session.storyId == story.id && !session.wasFinished
            },
            sortBy: [SortDescriptor(\.startedAt, order: .reverse)]
        )

        if let session = try? modelContext.fetch(sessionDescriptor).first {
            session.wasFinished = true
            session.completedAt = Date()
        }

        // Update user progress
        if let progress = try? modelContext.fetch(FetchDescriptor<UserProgress>()).first {
            updateStreak(progress: progress)

            // Move to next story if this was the current one
            if progress.currentDay == story.sequenceNumber {
                progress.currentDay += 1
            }
        }

        try? modelContext.save()
    }

    private static func updateStreak(progress: UserProgress) {
        let calendar = Calendar.current
        let now = Date()

        if let lastRead = progress.lastReadDate {
            let daysSinceLastRead = calendar.dateComponents([.day], from: lastRead, to: now).day ?? 0

            if daysSinceLastRead == 0 {
                // Same day, streak stays the same
                return
            } else if daysSinceLastRead == 1 {
                // Consecutive day, increment streak
                progress.currentStreak += 1
            } else if daysSinceLastRead <= 2 {
                // Within grace period, maintain streak and increment
                progress.currentStreak += 1
            } else {
                // Streak broken, reset
                progress.currentStreak = 1
            }
        } else {
            // First time reading
            progress.currentStreak = 1
        }

        progress.lastReadDate = now
    }
}
```

**Step 2: Create completion view**

Create file `Readiate/Views/Components/CompletionView.swift`:

```swift
import SwiftUI

struct CompletionView: View {
    let storyTitle: String
    let onDismiss: () -> Void
    let isDarkMode: Bool

    @State private var showCheckmark = false

    var body: some View {
        ZStack {
            AppTheme.backgroundColor(isDark: isDarkMode)
                .ignoresSafeArea()

            VStack(spacing: 32) {
                if showCheckmark {
                    Image(systemName: "checkmark.circle.fill")
                        .font(.system(size: 80))
                        .foregroundColor(AppTheme.completedColor)
                        .scaleEffect(showCheckmark ? 1.0 : 0.5)
                        .animation(.spring(response: 0.6, dampingFraction: 0.6), value: showCheckmark)
                }

                VStack(spacing: 8) {
                    Text("Well Read")
                        .font(Typography.title)
                        .foregroundColor(AppTheme.textColor(isDark: isDarkMode))

                    Text("You've completed")
                        .font(Typography.body)
                        .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.7))

                    Text("\"\(storyTitle)\"")
                        .font(Typography.headline)
                        .foregroundColor(AppTheme.accentColor)
                }

                Button(action: onDismiss) {
                    Text("Continue")
                        .font(Typography.headline)
                        .foregroundColor(.white)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(AppTheme.accentColor)
                        .cornerRadius(12)
                }
                .padding(.horizontal, 48)
            }
        }
        .onAppear {
            DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
                showCheckmark = true
            }
        }
    }
}
```

**Step 3: Update reading view to detect completion**

Modify `Readiate/Views/ReadingView.swift` to add completion detection. Add this state variable:

```swift
@State private var hasReachedEnd = false
@State private var showingCompletion = false
```

And update the ScrollView to detect when user reaches the end. Replace the entire `body` with:

```swift
var body: some View {
    ZStack {
        // Background
        AppTheme.backgroundColor(isDark: userPreferences?.isDarkMode ?? false)
            .ignoresSafeArea()

        // Story text
        ScrollViewReader { proxy in
            ScrollView {
                VStack {
                    Text(story.body)
                        .font(Typography.readingText(size: currentFontSize))
                        .foregroundColor(AppTheme.textColor(isDark: userPreferences?.isDarkMode ?? false))
                        .lineSpacing(8)
                        .padding(.horizontal, 32)
                        .padding(.vertical, 40)
                        .multilineTextAlignment(.leading)

                    // End marker
                    Color.clear
                        .frame(height: 1)
                        .id("end")
                        .onAppear {
                            if !hasReachedEnd {
                                hasReachedEnd = true
                                // Wait 3 seconds before showing completion
                                DispatchQueue.main.asyncAfter(deadline: .now() + 3.0) {
                                    showingCompletion = true
                                }
                            }
                        }
                }
            }
            .onTapGesture {
                withAnimation {
                    showControls.toggle()
                }
            }
        }

        // Controls overlay
        if showControls {
            ReadingControls(
                onBack: {
                    dismiss()
                },
                onIncreaseFontSize: {
                    if currentFontSize < 28 {
                        currentFontSize += 2
                        userPreferences?.fontSize = currentFontSize
                        try? modelContext.save()
                    }
                },
                onDecreaseFontSize: {
                    if currentFontSize > 16 {
                        currentFontSize -= 2
                        userPreferences?.fontSize = currentFontSize
                        try? modelContext.save()
                    }
                },
                currentPage: 1,
                totalPages: 1
            )
            .transition(.opacity)
        }
    }
    .navigationBarHidden(true)
    .onAppear {
        currentFontSize = userPreferences?.fontSize ?? 18
        createReadingSession()
    }
    .fullScreenCover(isPresented: $showingCompletion) {
        CompletionView(
            storyTitle: story.title,
            onDismiss: {
                ProgressManager.markStoryComplete(story: story, modelContext: modelContext)
                onComplete()
                dismiss()
            },
            isDarkMode: userPreferences?.isDarkMode ?? false
        )
    }
}
```

**Step 4: Update home view to refresh after completion**

Modify `Readiate/Views/HomeView.swift`, update the `markStoryCompleted` function:

```swift
private func markStoryCompleted() {
    showingReading = false
    loadCurrentStory()
}
```

**Step 5: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Open a story, scroll to the end, verify completion screen appears after 3 seconds

**Step 6: Commit**

```bash
git add Readiate/Views/ Readiate/Services/ProgressManager.swift
git commit -m "feat: add story completion flow with celebration screen"
```

---

## Task 8: Create Library View

**Files:**
- Create: `Readiate/Views/LibraryView.swift`
- Modify: `Readiate/Views/HomeView.swift`

**Step 1: Create library view**

Create file `Readiate/Views/LibraryView.swift`:

```swift
import SwiftUI
import SwiftData

struct LibraryView: View {
    @Environment(\.modelContext) private var modelContext
    @Query(sort: \Story.sequenceNumber) private var allStories: [Story]
    @Query private var preferences: [UserPreferences]
    @Query private var progress: [UserProgress]

    @State private var selectedStory: Story?
    @State private var showingReading = false

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    private var userProgress: UserProgress? {
        progress.first
    }

    private var isDarkMode: Bool {
        userPreferences?.isDarkMode ?? false
    }

    var body: some View {
        ZStack {
            AppTheme.backgroundColor(isDark: isDarkMode)
                .ignoresSafeArea()

            VStack(spacing: 0) {
                // Header
                Text("Library")
                    .font(Typography.title)
                    .foregroundColor(AppTheme.textColor(isDark: isDarkMode))
                    .padding(.top, 32)
                    .padding(.bottom, 16)

                // Story list
                ScrollView {
                    LazyVStack(spacing: 16) {
                        ForEach(allStories) { story in
                            let isUnlocked = story.sequenceNumber <= (userProgress?.unlockedUpTo ?? 1)
                            let isCompleted = UnlockManager.isStoryCompleted(story: story, modelContext: modelContext)

                            Button(action: {
                                if isUnlocked {
                                    selectedStory = story
                                    showingReading = true
                                }
                            }) {
                                HStack {
                                    VStack(alignment: .leading, spacing: 8) {
                                        Text(story.title)
                                            .font(Typography.headline)
                                            .foregroundColor(isUnlocked ? AppTheme.textColor(isDark: isDarkMode) : AppTheme.textColor(isDark: isDarkMode).opacity(0.3))

                                        Text("by \(story.author)")
                                            .font(Typography.caption)
                                            .foregroundColor(isUnlocked ? AppTheme.textColor(isDark: isDarkMode).opacity(0.7) : AppTheme.textColor(isDark: isDarkMode).opacity(0.3))

                                        HStack {
                                            Text("\(story.wordCount) words")
                                            Text("•")
                                            Text("\(story.estimatedMinutes) min")
                                        }
                                        .font(Typography.small)
                                        .foregroundColor(isUnlocked ? AppTheme.textColor(isDark: isDarkMode).opacity(0.5) : AppTheme.textColor(isDark: isDarkMode).opacity(0.2))
                                    }

                                    Spacer()

                                    if !isUnlocked {
                                        Image(systemName: "lock.fill")
                                            .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.3))
                                    } else if isCompleted {
                                        Image(systemName: "checkmark.circle.fill")
                                            .foregroundColor(AppTheme.completedColor)
                                    }
                                }
                                .padding(16)
                                .background(AppTheme.cardColor(isDark: isDarkMode))
                                .cornerRadius(12)
                            }
                            .disabled(!isUnlocked)
                        }
                    }
                    .padding(.horizontal, 24)
                }
            }
        }
        .navigationDestination(isPresented: $showingReading) {
            if let story = selectedStory {
                ReadingView(story: story, onComplete: {
                    showingReading = false
                })
            }
        }
    }
}
```

**Step 2: Add library navigation to home view**

Modify `Readiate/Views/HomeView.swift` to add toolbar with library button:

```swift
.toolbar {
    ToolbarItem(placement: .navigationBarLeading) {
        NavigationLink(destination: LibraryView()) {
            Image(systemName: "books.vertical")
                .foregroundColor(AppTheme.accentColor)
        }
    }
}
```

Add this after the `.navigationDestination` modifier in the `NavigationStack`.

**Step 3: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Tap library icon, verify you see list of stories, locked stories are grayed out

**Step 4: Commit**

```bash
git add Readiate/Views/
git commit -m "feat: add library view showing all unlocked stories"
```

---

## Task 9: Create Settings View with Streak

**Files:**
- Create: `Readiate/Views/SettingsView.swift`
- Modify: `Readiate/Views/HomeView.swift`

**Step 1: Create settings view**

Create file `Readiate/Views/SettingsView.swift`:

```swift
import SwiftUI
import SwiftData

struct SettingsView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var preferences: [UserPreferences]
    @Query private var progress: [UserProgress]

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    private var userProgress: UserProgress? {
        progress.first
    }

    private var isDarkMode: Bool {
        userPreferences?.isDarkMode ?? false
    }

    var body: some View {
        ZStack {
            AppTheme.backgroundColor(isDark: isDarkMode)
                .ignoresSafeArea()

            VStack(spacing: 0) {
                // Header
                Text("Settings")
                    .font(Typography.title)
                    .foregroundColor(AppTheme.textColor(isDark: isDarkMode))
                    .padding(.top, 32)
                    .padding(.bottom, 24)

                // Stats section
                VStack(alignment: .leading, spacing: 16) {
                    Text("Your Progress")
                        .font(Typography.headline)
                        .foregroundColor(AppTheme.textColor(isDark: isDarkMode))

                    // Streak card
                    HStack {
                        Image(systemName: "flame.fill")
                            .font(.system(size: 32))
                            .foregroundColor(AppTheme.accentColor)

                        VStack(alignment: .leading, spacing: 4) {
                            Text("\(userProgress?.currentStreak ?? 0) Day Streak")
                                .font(Typography.headline)
                                .foregroundColor(AppTheme.textColor(isDark: isDarkMode))

                            Text("Keep it going!")
                                .font(Typography.caption)
                                .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.6))
                        }

                        Spacer()
                    }
                    .padding(20)
                    .background(AppTheme.cardColor(isDark: isDarkMode))
                    .cornerRadius(12)

                    // Stories completed
                    HStack {
                        Image(systemName: "book.closed.fill")
                            .font(.system(size: 24))
                            .foregroundColor(AppTheme.completedColor)

                        VStack(alignment: .leading, spacing: 4) {
                            Text("\(storiesCompleted) Stories Completed")
                                .font(Typography.body)
                                .foregroundColor(AppTheme.textColor(isDark: isDarkMode))
                        }

                        Spacer()
                    }
                    .padding(16)
                    .background(AppTheme.cardColor(isDark: isDarkMode))
                    .cornerRadius(12)
                }
                .padding(.horizontal, 24)

                Spacer()

                // App version
                Text("Readiate v1.0")
                    .font(Typography.small)
                    .foregroundColor(AppTheme.textColor(isDark: isDarkMode).opacity(0.4))
                    .padding(.bottom, 32)
            }
        }
    }

    private var storiesCompleted: Int {
        let descriptor = FetchDescriptor<ReadingSession>(
            predicate: #Predicate { $0.wasFinished }
        )
        return (try? modelContext.fetch(descriptor).count) ?? 0
    }
}
```

**Step 2: Add settings navigation to home view**

Modify `Readiate/Views/HomeView.swift` to add settings button to toolbar:

```swift
ToolbarItem(placement: .navigationBarTrailing) {
    NavigationLink(destination: SettingsView()) {
        Image(systemName: "gearshape")
            .foregroundColor(AppTheme.accentColor)
    }
}
```

Add this inside the existing `.toolbar { }` block.

**Step 3: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Tap settings icon, verify you see streak display

**Step 4: Commit**

```bash
git add Readiate/Views/
git commit -m "feat: add settings view with streak and stories completed"
```

---

## Task 10: Create Onboarding Screen

**Files:**
- Create: `Readiate/Views/OnboardingView.swift`
- Modify: `Readiate/ContentView.swift`

**Step 1: Create onboarding view**

Create file `Readiate/Views/OnboardingView.swift`:

```swift
import SwiftUI
import SwiftData

struct OnboardingView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var preferences: [UserPreferences]

    let onComplete: () -> Void

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    var body: some View {
        ZStack {
            AppTheme.backgroundColor(isDark: false)
                .ignoresSafeArea()

            VStack(spacing: 32) {
                Spacer()

                // Icon
                Image(systemName: "book.pages")
                    .font(.system(size: 80))
                    .foregroundColor(AppTheme.accentColor)

                // Title
                Text("Readiate")
                    .font(Typography.title)
                    .foregroundColor(AppTheme.textColor(isDark: false))

                // Description
                VStack(spacing: 16) {
                    Text("Build your reading habit,")
                        .font(Typography.body)
                        .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.8))

                    Text("one story at a time.")
                        .font(Typography.body)
                        .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.8))

                    Text("Each day brings a new short story, gradually building your reading stamina.")
                        .font(Typography.caption)
                        .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.6))
                        .multilineTextAlignment(.center)
                        .padding(.horizontal, 32)
                        .padding(.top, 8)
                }

                Spacer()

                // Start button
                Button(action: {
                    completeOnboarding()
                }) {
                    Text("Start Reading")
                        .font(Typography.headline)
                        .foregroundColor(.white)
                        .frame(maxWidth: .infinity)
                        .padding(.vertical, 16)
                        .background(AppTheme.accentColor)
                        .cornerRadius(12)
                }
                .padding(.horizontal, 48)
                .padding(.bottom, 48)
            }
        }
    }

    private func completeOnboarding() {
        userPreferences?.hasCompletedOnboarding = true
        try? modelContext.save()
        onComplete()
    }
}
```

**Step 2: Update ContentView to show onboarding**

Modify `Readiate/ContentView.swift`:

```swift
import SwiftUI
import SwiftData

struct ContentView: View {
    @Query private var preferences: [UserPreferences]

    @State private var showOnboarding = true

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    var body: some View {
        Group {
            if showOnboarding && !(userPreferences?.hasCompletedOnboarding ?? false) {
                OnboardingView(onComplete: {
                    showOnboarding = false
                })
            } else {
                HomeView()
            }
        }
        .onAppear {
            showOnboarding = !(userPreferences?.hasCompletedOnboarding ?? false)
        }
    }
}

#Preview {
    ContentView()
}
```

**Step 3: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Fresh install should show onboarding, tapping "Start Reading" should go to home

**Step 4: Commit**

```bash
git add Readiate/Views/OnboardingView.swift Readiate/ContentView.swift
git commit -m "feat: add onboarding screen shown on first launch"
```

---

## Task 11: Add Notification Support

**Files:**
- Create: `Readiate/Services/NotificationManager.swift`
- Create: `Readiate/Views/NotificationPermissionView.swift`
- Modify: `Readiate/Views/OnboardingView.swift`

**Step 1: Create notification manager**

Create file `Readiate/Services/NotificationManager.swift`:

```swift
import Foundation
import UserNotifications

@MainActor
class NotificationManager {
    static let shared = NotificationManager()

    private init() {}

    func requestPermission() async -> Bool {
        do {
            let granted = try await UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge])
            return granted
        } catch {
            return false
        }
    }

    func scheduleDaily notification(at time: Date) {
        // Cancel existing notifications
        UNUserNotificationCenter.current().removeAllPendingNotificationRequests()

        // Create notification content
        let content = UNMutableNotificationContent()
        content.title = "Today's Story"
        content.body = "A new story awaits"
        content.sound = .default

        // Create date components from the time
        let calendar = Calendar.current
        let components = calendar.dateComponents([.hour, .minute], from: time)

        // Create trigger
        let trigger = UNCalendarNotificationTrigger(dateMatching: components, repeats: true)

        // Create request
        let request = UNNotificationRequest(
            identifier: "daily-story",
            content: content,
            trigger: trigger
        )

        // Schedule
        UNUserNotificationCenter.current().add(request)
    }

    func cancelAllNotifications() {
        UNUserNotificationCenter.current().removeAllPendingNotificationRequests()
    }
}
```

**Step 2: Create notification permission view**

Create file `Readiate/Views/NotificationPermissionView.swift`:

```swift
import SwiftUI
import SwiftData

struct NotificationPermissionView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var preferences: [UserPreferences]

    let onComplete: () -> Void

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    var body: some View {
        ZStack {
            AppTheme.backgroundColor(isDark: false)
                .ignoresSafeArea()

            VStack(spacing: 32) {
                Spacer()

                Image(systemName: "bell.badge")
                    .font(.system(size: 64))
                    .foregroundColor(AppTheme.accentColor)

                VStack(spacing: 16) {
                    Text("Daily Reminder")
                        .font(Typography.title)
                        .foregroundColor(AppTheme.textColor(isDark: false))

                    Text("Get a gentle daily reminder to read your story")
                        .font(Typography.body)
                        .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.7))
                        .multilineTextAlignment(.center)
                        .padding(.horizontal, 32)
                }

                Spacer()

                VStack(spacing: 16) {
                    Button(action: {
                        enableNotifications()
                    }) {
                        Text("Enable Notifications")
                            .font(Typography.headline)
                            .foregroundColor(.white)
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 16)
                            .background(AppTheme.accentColor)
                            .cornerRadius(12)
                    }

                    Button(action: {
                        skip()
                    }) {
                        Text("Not Now")
                            .font(Typography.body)
                            .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.6))
                    }
                }
                .padding(.horizontal, 48)
                .padding(.bottom, 48)
            }
        }
    }

    private func enableNotifications() {
        Task {
            let granted = await NotificationManager.shared.requestPermission()

            if granted, let prefs = userPreferences {
                prefs.notificationsEnabled = true
                NotificationManager.shared.scheduleDailyNotification(at: prefs.notificationTime)
                try? modelContext.save()
            }

            onComplete()
        }
    }

    private func skip() {
        onComplete()
    }
}
```

**Step 3: Update onboarding to show notification permission**

Modify `Readiate/Views/OnboardingView.swift`:

```swift
import SwiftUI
import SwiftData

struct OnboardingView: View {
    @Environment(\.modelContext) private var modelContext
    @Query private var preferences: [UserPreferences]

    let onComplete: () -> Void

    @State private var showNotificationPermission = false

    private var userPreferences: UserPreferences? {
        preferences.first
    }

    var body: some View {
        if showNotificationPermission {
            NotificationPermissionView(onComplete: {
                completeOnboarding()
            })
        } else {
            ZStack {
                AppTheme.backgroundColor(isDark: false)
                    .ignoresSafeArea()

                VStack(spacing: 32) {
                    Spacer()

                    // Icon
                    Image(systemName: "book.pages")
                        .font(.system(size: 80))
                        .foregroundColor(AppTheme.accentColor)

                    // Title
                    Text("Readiate")
                        .font(Typography.title)
                        .foregroundColor(AppTheme.textColor(isDark: false))

                    // Description
                    VStack(spacing: 16) {
                        Text("Build your reading habit,")
                            .font(Typography.body)
                            .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.8))

                        Text("one story at a time.")
                            .font(Typography.body)
                            .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.8))

                        Text("Each day brings a new short story, gradually building your reading stamina.")
                            .font(Typography.caption)
                            .foregroundColor(AppTheme.textColor(isDark: false).opacity(0.6))
                            .multilineTextAlignment(.center)
                            .padding(.horizontal, 32)
                            .padding(.top, 8)
                    }

                    Spacer()

                    // Start button
                    Button(action: {
                        showNotificationPermission = true
                    }) {
                        Text("Start Reading")
                            .font(Typography.headline)
                            .foregroundColor(.white)
                            .frame(maxWidth: .infinity)
                            .padding(.vertical, 16)
                            .background(AppTheme.accentColor)
                            .cornerRadius(12)
                    }
                    .padding(.horizontal, 48)
                    .padding(.bottom, 48)
                }
            }
        }
    }

    private func completeOnboarding() {
        userPreferences?.hasCompletedOnboarding = true
        try? modelContext.save()
        onComplete()
    }
}
```

**Step 4: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Go through onboarding, verify notification permission is requested

**Step 5: Commit**

```bash
git add Readiate/Services/NotificationManager.swift Readiate/Views/
git commit -m "feat: add notification support with permission flow"
```

---

## Task 12: Add Story Files to Xcode Project

**Files:**
- Modify Xcode project to include story text files

**Step 1: Add story files to Xcode**

1. Open Xcode
2. Right-click on "Readiate" folder in Project Navigator
3. Select "Add Files to Readiate..."
4. Navigate to `Readiate/Data/Stories/`
5. Select all `.txt` files
6. Make sure "Copy items if needed" is checked
7. Make sure "Readiate" target is checked
8. Click "Add"

**Step 2: Verify files are included**

1. In Xcode, select the Readiate project
2. Select the Readiate target
3. Go to "Build Phases" tab
4. Expand "Copy Bundle Resources"
5. Verify that all `.txt` story files are listed

**Step 3: Build and test**

Run in Xcode: Product → Run (⌘R)
Test: Stories should load correctly on home screen

**Step 4: Commit**

```bash
git add Readiate.xcodeproj/
git commit -m "feat: add story text files to Xcode project bundle"
```

---

## Task 13: Final Testing and Polish

**Step 1: Test full user flow**

1. Delete app from simulator
2. Run app fresh
3. Go through onboarding
4. Read a story to completion
5. Verify completion screen appears
6. Verify home shows next day's story as locked
7. Check library shows first story as completed
8. Check settings shows 1-day streak

**Step 2: Test unlock mechanism**

1. In `UnlockManager.swift`, temporarily modify `checkAndUnlockNewStory` to always unlock next story for testing
2. Test that new stories unlock properly
3. Revert changes after testing

**Step 3: Verify data persistence**

1. Read a story, close app, reopen
2. Verify progress is saved
3. Verify font size preference persists

**Step 4: Commit**

```bash
git commit -m "test: verify complete user flow and data persistence"
```

---

## Task 14: Prepare for App Store (Optional Future Task)

This task is deferred until ready to publish:

- Add app icon to Assets.xcassets
- Update bundle identifier
- Configure signing
- Add privacy policy
- Prepare App Store screenshots
- Write App Store description

---

## Summary

This plan implements the Readiate MVP with:

✅ SwiftData models for stories, progress, and preferences
✅ Warm, cozy visual theme with serif typography
✅ Home screen with today's story
✅ Full-screen reading experience
✅ Story completion celebration
✅ Daily unlock mechanism
✅ Library showing all unlocked stories
✅ Settings with streak display
✅ Onboarding flow
✅ Notification support

**Next steps after implementation:**
1. Add 27 more sample stories (to reach 30 total)
2. Test on physical device
3. Prepare App Store assets
4. Submit for review

**Deferred to V1.1:**
- Dark mode toggle in settings
- Remote story fetching
- Reading position bookmark
- Additional themes
- Definition lookup
