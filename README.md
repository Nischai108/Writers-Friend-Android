# Writer's Friend — Android Storytelling & Publishing App

**Writer's Friend** is a native Android application built with **Kotlin** and **XML** in **Android Studio**. Designed as a collaborative creative hub for writers and readers, it enables authors to compose and publish short stories, real-life incidents, and multi-chapter novels while offering readers a customizable, distraction-free reading experience.

## Key Features
- **Multi-Format Literary Feed:** Browse, filter, and search across **Stories**, **Real Incidents**, **Novels**, and **Bookmarked** collections.
- **Customizable Reader Mode:**
  - Dynamic font scaling (`A-` / `A+`) for comfortable reading.
  - Three paper reading themes: **Crisp Light**, **Warm Literary Sepia**, and **Night Ink**.
  - Reader appreciation counter (likes), offline bookmarking, and native Android `ACTION_SEND` excerpt sharing.
- **Writer's Studio:** Distraction-free composition screen featuring a **real-time word counter** and **estimated reading-time calculator**.
- **Local SQLite Persistence:** Fast offline-first storage (`StoryDatabaseHelper`) pre-seeded with a starter literary anthology on first launch.

## Tech Stack
- **Language:** Kotlin 1.9
- **UI & Layouts:** Android XML, Material Design Components (`MaterialCardView`, `ChipGroup`, `ExtendedFloatingActionButton`, `TextInputLayout`), ViewBinding
- **Local Storage:** SQLite (`SQLiteOpenHelper`)
- **IDE & Build:** Android Studio, Gradle (SDK 34)

## Project Structure
```text
writers-friend-android/
├── app/src/main/
│   ├── AndroidManifest.xml
│   ├── java/com/example/writersfriend/
│   │   ├── model/Story.kt
│   │   ├── db/StoryDatabaseHelper.kt
│   │   ├── adapter/StoryAdapter.kt
│   │   └── ui/
│   │       ├── MainActivity.kt
│   │       ├── StoryDetailActivity.kt
│   │       └── WriteStoryActivity.kt
│   └── res/
│       ├── layout/ (activity_main.xml, item_story_card.xml, activity_story_detail.xml, activity_write_story.xml)
│       ├── menu/menu_main.xml
│       └── values/ (colors.xml, strings.xml, themes.xml)
├── build.gradle
├── settings.gradle
└── README.md
```

## Setup & Run Instructions
1. Open **Android Studio** and select **File > Open**, then choose the `writers-friend-android` folder.
2. Allow Gradle to sync dependencies (`androidx.appcompat`, `material`, `recyclerview`).
3. Select an Android Emulator or physical Android device (API 24+) and click **Run (`Shift + F10`)**.
