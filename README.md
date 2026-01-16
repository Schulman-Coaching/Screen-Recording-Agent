# Screen Recording Agent

> A dead-simple, legally sound, customer-friendly way to continuously capture screen activity, push it to the cloud, and make it analyzable.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: macOS | Windows](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-blue.svg)]()
[![Status: Design Phase](https://img.shields.io/badge/Status-Design%20Phase-orange.svg)]()

## 🎯 Overview

This project provides a **production-grade architecture** for continuous screen recording that:

- ✅ Installs once, runs forever
- ✅ Auto-segments recordings (10-minute chunks)
- ✅ Uploads to cloud automatically
- ✅ Captures metadata for analysis
- ✅ Respects privacy with transparent controls
- ✅ Recovers gracefully from crashes/network issues

**This is NOT a screen recording tool.** It's a workflow intelligence system that captures how work actually happens.

## 📋 What's Included

This repository contains complete design documentation and technical specifications:

### Design Documents

- **[Initial Concept](./initial-concept-screen-recording-cloud-storage.txt)** - Original vision and requirements
- **[Complete Design Specification](./docs/screen-recording-agent-design.md)** - 200+ page comprehensive design
- **[Technical Implementation Guide](./docs/technical-implementation-guide.md)** - Production-ready code samples and architecture
- **[UI/UX Mockups](./design/ui-mockups-and-design.pdf)** - Professional visual designs with specifications

### Key Features

#### User Experience
- **One-Click Operation**: Start/Stop recording with a single click
- **Always-Visible Indicator**: Legal compliance with transparent recording status
- **Automatic Privacy**: Default exclusions for password managers, banking apps, private browsing
- **Graceful Recovery**: Handles crashes, network failures, and interruptions silently

#### Technical Architecture
- **Native Applications**: Swift (macOS), .NET (Windows)
- **Embedded OBS**: Rock-solid recording engine with hardware encoding
- **Smart Segmentation**: 10-minute video files with metadata
- **Background Upload**: Resilient queue with automatic retries
- **Metadata Collection**: Window focus, app usage, screen changes, idle detection

#### Privacy & Security
- **Transparent Recording**: Always-visible indicator (cannot be dismissed)
- **App Exclusions**: Automatic detection and exclusion of sensitive apps
- **Retention Control**: User-configurable data retention (default: 14 days)
- **Activity Logging**: Complete visibility into what's recorded and uploaded
- **Local-First**: Record locally, upload asynchronously

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│         User Interface Layer            │
│  (Menu Bar Icon + Status Window)        │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│       Application Controller            │
│  • State Management                     │
│  • OBS Process Orchestration            │
│  • Health Monitoring                    │
└─────────────────────────────────────────┘
                    ↓
┌──────────────────┬──────────────────────┐
│  Recording       │  Upload              │
│  Engine          │  Manager             │
│  (OBS Headless)  │  (Background Queue)  │
└──────────────────┴──────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│        Cloud Processing Pipeline        │
│  • Video Storage (S3/GCS/Azure)         │
│  • Metadata Database (Postgres)         │
│  • Analysis (OCR, App Detection, etc.)  │
└─────────────────────────────────────────┘
```

## 🚀 Roadmap

### MVP (Weeks 1-6)
- ✓ Menu bar/system tray application
- ✓ Start/stop recording functionality
- ✓ OBS integration
- ✓ Local file management
- ✓ Basic S3 upload
- ✓ Recording indicator

**Deliverable**: Working macOS app that records and uploads

### V1 (Weeks 7-16)
- Privacy exclusions
- Activity logging
- Upload queue management
- Error recovery
- Auto-updates
- Windows support

**Deliverable**: Production-ready cross-platform application

### V2 (Months 5-6)
- Timeline view
- Activity search
- Smart retention
- Pause/resume
- Multi-display support

## 📚 Documentation

- **[Design Philosophy](./docs/screen-recording-agent-design.md#design-philosophy)** - Guiding principles and anti-patterns
- **[User Flows](./docs/screen-recording-agent-design.md#user-flows)** - Step-by-step workflows
- **[Visual Design System](./design/ui-mockups-and-design.pdf)** - Colors, typography, components
- **[Privacy & Security](./docs/screen-recording-agent-design.md#privacy--security)** - Trust model and safeguards
- **[Implementation Guide](./docs/technical-implementation-guide.md)** - Code samples and setup

## 🛠️ Technology Stack

### macOS
- **Language**: Swift 5.9+
- **UI Framework**: SwiftUI
- **Screen Capture**: ScreenCaptureKit
- **Recording Engine**: OBS Studio (embedded)
- **Storage**: SQLite (queue), JSON (metadata)
- **Updates**: Sparkle

### Windows
- **Language**: C# / .NET 8
- **UI Framework**: WPF or Electron
- **Screen Capture**: Windows.Graphics.Capture
- **Recording Engine**: OBS Studio (embedded)
- **Storage**: SQLite (queue), JSON (metadata)
- **Updates**: Squirrel.Windows

### Cloud Infrastructure
- **Video Storage**: S3 / GCS / Azure Blob
- **Metadata Database**: PostgreSQL
- **Analysis Pipeline**: Lambda/Cloud Functions
- **CDN**: CloudFront / Cloud CDN

## ⚖️ Privacy & Legal

This application is designed with **transparency and consent** as core principles:

### User Protections
- ✅ Explicit opt-in during setup
- ✅ Always-visible recording indicator
- ✅ Complete activity logging
- ✅ User-controlled retention
- ✅ One-click data deletion

### Default Privacy Features
- ✅ Automatic exclusion of password managers
- ✅ Banking app detection and blocking
- ✅ Private browsing window detection
- ✅ Custom app exclusions
- ✅ Blur detection for sensitive fields

### Compliance
- GDPR: Export and delete all data
- CCPA: Data access and deletion rights
- SOC 2: Audit logging and encryption
- HIPAA-ready: Can be configured for healthcare environments

## 🤝 Contributing

This project is currently in the **design phase**. Contributions are welcome in the form of:

- Feedback on design decisions
- Platform-specific implementation suggestions
- Security and privacy considerations
- User experience improvements

## 📄 License

MIT License - see [LICENSE](LICENSE) for details

## 🙏 Acknowledgments

- Built on [OBS Studio](https://obsproject.com/) - the most reliable screen recording engine
- Inspired by workflow archaeology and task intelligence research
- Designed with privacy-first principles from [EFF](https://www.eff.org/)

## 📬 Contact

For questions, feedback, or collaboration:
- GitHub Issues: [Screen-Recording-Agent/issues](https://github.com/Schulman-Coaching/Screen-Recording-Agent/issues)

---

**Note**: This is a design specification repository. Implementation coming soon.

*"If you want real task intelligence, you are not selling screen recording. You are selling: A temporary external memory of how work actually happens."*
