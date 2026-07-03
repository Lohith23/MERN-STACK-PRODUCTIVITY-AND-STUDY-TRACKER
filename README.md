# Focus & Productivity App

## Overview
full-stack productivity app that blends the Pomodoro Technique with personalized music integration. It helps students and professionals stay focused, track progress, and create the perfect study environment by combining timers, tasks, playlists, and analytics into one seamless experience.

![Dashboard](docs/images/dashboard.png)

**Problem:** Productivity apps often feel rigid and uninspiring, lacking personalization and engagement.

**Solution:** Pairs focus sessions with customizable music and environments, making productivity both effective and enjoyable.

**Outcome:** A tool that not only tracks focus time, but motivates users to sustain deep work through personalization and behavioral design.

## ✨ Core Features

### Pomodoro Timer & To-Do Integration
- **Customizable focus/break intervals** with auto-start options
- **Drag-and-drop to-do list** linked directly to focus sessions
- **Automatic session tracking** for analytics
- **Sound & visual notifications** when sessions complete


### Personalized Study Environment
- **Integrated YouTube music player** with playlist builder
- **Theme customization** (dark/light, custom, community themes)
- **Settings saved** across sessions/devices
- **Background playback** continues while you work

![Music Player](docs/images/playlists.png)
![Theme Selector](docs/images/theme-selector.png)

### Analytics & Insights
- **Productivity dashboard** with focus trends and session stats
- **Visual charts** for workload balance and consistency
- **Daily averages and streaks** to encourage habits
- **Performance patterns** to optimize your schedule

![Stats Dashboard](docs/images/stats-dashboard.png)

### User Profiles & Security
- **Secure authentication** (JWT, bcrypt)
- **Role-based access control** and OAuth login options
- **Persistent cross-device syncing**
- **Privacy-focused data handling**

![Login Screen](docs/images/login.png)

## 🛠️ Implementation (Tech Stack)

**Frontend:** React, TypeScript, Material UI, Recharts

**Backend:** Node.js/Express, PostgreSQL

**Integrations:** YouTube API for music, OAuth providers (Google/GitHub)

## 📄 License

MIT License – see [LICENSE](LICENSE) file.

## ⭐ Why This Matters

It transforms productivity from a chore into an experience. By combining proven focus techniques with personalization and data-driven insights, we're helping thousands of users achieve their goals while enjoying the process.
