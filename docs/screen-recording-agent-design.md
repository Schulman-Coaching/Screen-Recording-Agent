# Screen Recording Agent: Complete Design Specification

## Executive Summary

This document specifies the design for a native desktop application that enables one-click continuous screen recording with automatic cloud upload and analysis. The agent is the customer-facing interface for a workflow intelligence system that captures, segments, and analyzes how work actually happens.

**Core Promise:** Install once, click Start, and the system handles everything else—recording, segmentation, upload, analysis—while respecting privacy and maintaining transparency.

---

## Design Philosophy

### Guiding Principles

1. **Invisible Until Needed** - The agent should feel lighter than air when running, prominent only during setup and status changes
2. **Trust Through Transparency** - Every action visible, every setting accessible, no hidden behaviors
3. **One Path to Success** - Eliminate choice paralysis; provide sensible defaults with expert overrides available
4. **Fail Gracefully** - Network drops, crashes, and interruptions are expected—handle them silently

### Anti-Patterns to Avoid

- ❌ Configuration overload (don't expose OBS settings)
- ❌ Hidden background processes (always show recording status)
- ❌ Multi-step workflows (start/stop should be one click)
- ❌ Technical jargon (no "bitrate", "codec", "segment duration" in UI)

---

## Application Architecture

### Platform-Specific Implementation

#### macOS
- **Technology**: Swift + SwiftUI
- **Integration**: NSStatusBar (menu bar) + ScreenCaptureKit
- **Packaging**: .dmg installer with notarization
- **Permissions**: Screen Recording, Microphone (optional), Full Disk Access (for file watching)

#### Windows
- **Technology**: .NET 8 + WPF or Electron
- **Integration**: System tray + Windows.Graphics.Capture API
- **Packaging**: .msi installer with code signing
- **Permissions**: Accessibility features, folder access

#### Linux (Phase 2)
- **Technology**: Electron or Qt
- **Integration**: StatusNotifierItem + Wayland/X11 capture
- **Packaging**: AppImage + systemd service

### Component Structure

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
│  • Event Coordination                   │
└─────────────────────────────────────────┘
                    ↓
┌──────────────────┬──────────────────────┐
│  Recording       │  Upload              │
│  Engine          │  Manager             │
│  (OBS Headless)  │  (Background Queue)  │
└──────────────────┴──────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│        Local File System                │
│  ~/ScreenRecordings/                    │
│    ├─ raw/                              │
│    ├─ metadata/                         │
│    └─ .upload_queue/                    │
└─────────────────────────────────────────┘
```

---

## User Interface Design

### 1. Menu Bar / System Tray Icon

**Visual States:**

```
⚪ Idle       - Gray circle (not recording)
🔴 Recording  - Pulsing red dot
📤 Uploading  - Orange with upload arrow
⚠️  Error     - Yellow triangle
🔒 Paused     - Blue pause icon
```

**Interaction:**
- Left click: Open status window
- Right click (Windows): Context menu
- Hover: Show tooltip with current status

### 2. Status Window

**Layout: Compact Mode (Default)**

```
┌────────────────────────────────────────┐
│  ⚫ Screen Recorder                    │
│  ─────────────────────────────────────│
│                                        │
│  ● Recording                           │
│  2h 34m · 18 segments · 2.4 GB        │
│                                        │
│  [    Stop Recording    ]              │
│                                        │
│  Last upload: 2 min ago ✓              │
│  ─────────────────────────────────────│
│  Settings · Dashboard · Quit           │
└────────────────────────────────────────┘
```

**Layout: Idle Mode**

```
┌────────────────────────────────────────┐
│  ⚪ Screen Recorder                    │
│  ─────────────────────────────────────│
│                                        │
│  Ready to record your screen           │
│                                        │
│  [   Start Recording   ]               │
│                                        │
│  Privacy settings configured ✓         │
│  ─────────────────────────────────────│
│  Settings · Dashboard · Quit           │
└────────────────────────────────────────┘
```

**Layout: First-Run Welcome**

```
┌────────────────────────────────────────┐
│  Welcome to Screen Recorder            │
│  ─────────────────────────────────────│
│                                        │
│  This app will:                        │
│  ✓ Record your screen continuously    │
│  ✓ Save 10-minute segments locally    │
│  ✓ Upload to secure cloud storage     │
│  ✓ Show a recording indicator          │
│                                        │
│  You can stop anytime.                 │
│                                        │
│  [ Configure Privacy ] [ Get Started ] │
│                                        │
└────────────────────────────────────────┘
```

### 3. Recording Indicator

**Always-visible overlay (per legal requirements)**

```
┌─────────────────────┐
│  🔴 REC  2:34:18   │  ← Draggable, semi-transparent
└─────────────────────┘
```

**Characteristics:**
- **Position**: Top-right of primary screen (draggable, remembers position)
- **Opacity**: 60% normally, 100% on hover
- **Size**: Minimal (120px × 36px)
- **Click behavior**: Opens status window
- **Dismiss**: Cannot be closed while recording (legal requirement)

### 4. Settings Window

**Navigation: Tab-based interface**

#### Privacy Tab

```
┌────────────────────────────────────────┐
│  Privacy & Security                    │
│  ─────────────────────────────────────│
│                                        │
│  Recording Exclusions                  │
│  ✓ Password managers                   │
│  ✓ Banking apps                        │
│  ✓ Private browsing windows            │
│                                        │
│  + Add application to exclude          │
│                                        │
│  Retention                             │
│  Keep recordings for: [14 days ▼]     │
│                                        │
│  Blur Detection                        │
│  ✓ Auto-blur sensitive text fields    │
│                                        │
└────────────────────────────────────────┘
```

#### Recording Tab

```
┌────────────────────────────────────────┐
│  Recording Settings                    │
│  ─────────────────────────────────────│
│                                        │
│  Quality                               │
│  ○ Automatic (recommended)             │
│  ○ High quality (more storage)         │
│  ○ Efficient (less storage)            │
│                                        │
│  Segment Duration                      │
│  Create new file every [10 min ▼]     │
│                                        │
│  Audio                                 │
│  ☐ Record microphone                   │
│                                        │
│  Storage Location                      │
│  ~/ScreenRecordings  [Change...]       │
│  4.2 GB used · 156 GB available        │
│                                        │
└────────────────────────────────────────┘
```

#### Upload Tab

```
┌────────────────────────────────────────┐
│  Cloud Upload                          │
│  ─────────────────────────────────────│
│                                        │
│  Status: ● Connected                   │
│  Account: elie@example.com             │
│                                        │
│  Upload Speed                          │
│  ○ Automatic (use available bandwidth) │
│  ○ Limit to: [5 Mbps ▼]               │
│                                        │
│  Upload Queue                          │
│  3 segments pending                    │
│  Uploading: segment_2024-01-16_14...   │
│  Progress: ████████░░ 82%             │
│                                        │
│  [ Pause Uploads ] [ Retry Failed ]   │
│                                        │
└────────────────────────────────────────┘
```

#### General Tab

```
┌────────────────────────────────────────┐
│  General Settings                      │
│  ─────────────────────────────────────│
│                                        │
│  Startup                               │
│  ✓ Launch at login                     │
│  ✓ Resume recording if interrupted    │
│                                        │
│  Notifications                         │
│  ✓ Recording started/stopped           │
│  ✓ Upload errors                       │
│  ○ Upload completions                  │
│                                        │
│  Shortcuts                             │
│  Start/Stop:  ⌘⇧R     [Change...]     │
│  Pause:       ⌘⇧P     [Change...]     │
│                                        │
│  Updates                               │
│  ✓ Check for updates automatically    │
│                                        │
│  Version 1.0.3                         │
│  [ Check for Updates ]                 │
│                                        │
└────────────────────────────────────────┘
```

### 5. Activity Log Window

**Purpose:** Show user exactly what the system is doing (transparency)

```
┌────────────────────────────────────────────────────┐
│  Activity Log                                      │
│  ────────────────────────────────────────────────│
│  [Today ▼]  [All Activities ▼]  [Export Log]     │
│  ────────────────────────────────────────────────│
│                                                    │
│  2:34 PM  Recording started (Session #47)         │
│  2:34 PM  Created segment_20240116_143400.mp4     │
│  2:44 PM  Segment uploaded successfully           │
│  2:44 PM  Created segment_20240116_144400.mp4     │
│  2:48 PM  Excluded: 1Password window detected     │
│  2:54 PM  Segment uploaded successfully           │
│  2:54 PM  Created segment_20240116_145400.mp4     │
│                                                    │
│  ↓ Load earlier activity                          │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## User Flows

### Flow 1: First-Time Setup

```
Install → Launch → Permissions → Welcome → Privacy Config → Start Recording
```

**1. Installation**
- Download .dmg/.msi from web
- Drag to Applications (macOS) or run installer (Windows)
- Code-signed, notarized

**2. First Launch**
- Permissions prompt (screen recording)
- Welcome screen appears
- Explain what will happen

**3. Privacy Configuration**
- Show default exclusions (password managers)
- Allow adding custom apps
- Explain retention (default 14 days)

**4. First Recording**
- Big "Start Recording" button
- Recording indicator appears
- Status window shows live stats

**Time to first recording:** < 3 minutes

### Flow 2: Daily Usage

**Automatic Mode (Recommended)**
- System starts at login
- Resumes previous recording automatically
- User can check status anytime from menu bar
- Recordings upload in background

**Manual Mode**
- User opens status window
- Clicks "Start Recording"
- Recording begins immediately
- Click "Stop Recording" when done

### Flow 3: Handling Errors

**Scenario: Upload fails (no network)**
```
Recording continues → Segments queue locally → Status shows "Offline" 
→ Network restored → Automatic retry → Status shows "Uploading"
```

**Scenario: OBS crashes**
```
Watchdog detects crash → Auto-restart OBS → Resume recording 
→ Small gap logged → User notified → Continue normally
```

**Scenario: Disk full**
```
Detect low space → Pause recording → Notify user 
→ Offer to: [Delete old segments] [Change location] [Continue anyway]
```

---

## Visual Design System

### Color Palette

**Semantic Colors**
- **Recording**: `#E53E3E` (red) - only when actively recording
- **Success**: `#38A169` (green) - uploads complete, healthy status
- **Warning**: `#DD6B20` (orange) - uploading, degraded performance
- **Error**: `#E53E3E` (red) - failures, attention needed
- **Neutral**: `#718096` (gray) - idle, informational

**Interface Colors**
- **Background**: `#FFFFFF` (light mode), `#1A202C` (dark mode)
- **Text Primary**: `#1A202C` (light), `#F7FAFC` (dark)
- **Text Secondary**: `#4A5568` (light), `#A0AEC0` (dark)
- **Border**: `#E2E8F0` (light), `#2D3748` (dark)

### Typography

**Font Family**: System default
- macOS: SF Pro
- Windows: Segoe UI
- Linux: Ubuntu / Roboto

**Type Scale**
- **Title**: 18px, Semi-bold
- **Body**: 13px, Regular
- **Caption**: 11px, Regular
- **Button**: 13px, Medium

### Spacing System

**Base unit**: 8px

- **xs**: 4px
- **sm**: 8px
- **md**: 16px
- **lg**: 24px
- **xl**: 32px

### Component Library

**Buttons**
- Primary: Solid background, high contrast
- Secondary: Outlined, lower contrast
- Destructive: Red background (for Stop, Delete)

**Status Indicators**
- Pulsing dot for active recording
- Static colored dot for other states
- Text label with timestamp

**Cards**
- 8px corner radius
- 1px border
- 16px padding
- Subtle shadow

---

## Technical Specifications

### Recording Engine Configuration

**OBS Settings (Embedded)**
```json
{
  "output": {
    "mode": "Advanced",
    "type": "ffmpeg_muxer",
    "format": "mp4",
    "video_encoder": "h264_nvenc",  // GPU fallback to x264
    "audio_encoder": "aac",
    "segment_duration": 600,  // 10 minutes
    "segment_format": "%CCYY%MM%DD_%hh%mm%ss"
  },
  "video": {
    "fps": 8,  // Enough for task analysis
    "resolution": "1920x1080",  // Scale down from source
    "bitrate": "2000",  // 2 Mbps
    "keyframe_interval": 2  // Every 2 seconds
  },
  "audio": {
    "sample_rate": 44100,
    "bitrate": 128,
    "channels": 1,  // Mono sufficient
    "enabled": false  // Default off, user can enable
  }
}
```

### File Structure

```
~/ScreenRecordings/
├── raw/
│   ├── session_47/
│   │   ├── segment_20240116_143400.mp4  (10 min)
│   │   ├── segment_20240116_144400.mp4
│   │   └── segment_20240116_145400.mp4
│   └── session_48/
│       └── ...
├── metadata/
│   ├── session_47.json
│   ├── segment_20240116_143400.json
│   └── ...
├── .upload_queue/
│   ├── pending.json
│   └── failed.json
└── .config/
    ├── settings.json
    └── exclusions.json
```

### Metadata Schema

**Session Metadata** (`session_47.json`)
```json
{
  "session_id": "47",
  "user_id": "usr_abc123",
  "start_time": "2024-01-16T14:34:00Z",
  "end_time": null,
  "device": {
    "os": "macOS 14.2",
    "hostname": "Elies-MacBook",
    "screen_resolution": "2560x1440",
    "primary_display": true
  },
  "settings": {
    "quality": "automatic",
    "fps": 8,
    "segment_duration": 600
  }
}
```

**Segment Metadata** (`segment_20240116_143400.json`)
```json
{
  "segment_id": "seg_xyz789",
  "session_id": "47",
  "filename": "segment_20240116_143400.mp4",
  "start_time": "2024-01-16T14:34:00Z",
  "end_time": "2024-01-16T14:44:00Z",
  "duration": 600,
  "file_size": 150000000,
  "checksum": "sha256:abc123...",
  "upload_status": "completed",
  "upload_time": "2024-01-16T14:45:12Z",
  "events": [
    {
      "timestamp": "2024-01-16T14:36:22Z",
      "type": "app_focus",
      "data": {"app": "Google Chrome", "window": "Gmail"}
    },
    {
      "timestamp": "2024-01-16T14:38:15Z",
      "type": "exclusion",
      "data": {"app": "1Password", "reason": "privacy"}
    }
  ]
}
```

### Upload Manager

**Queue System**
- SQLite database for queue persistence
- Retry logic: 3 attempts with exponential backoff
- Bandwidth throttling using token bucket algorithm
- Parallel uploads: 2 concurrent max

**API Endpoints**
```
POST /api/v1/segments/upload
  - Multipart form with video + metadata
  - Returns: segment_url, processing_job_id

GET /api/v1/segments/:id/status
  - Returns: upload_status, processing_status

POST /api/v1/sessions
  - Create new recording session
  - Returns: session_id, upload_token
```

---

## Privacy & Security

### Recording Exclusions

**Default Exclusions (Auto-detected)**
- Password managers: 1Password, LastPass, Dashlane, Bitwarden
- Banking: Chase, Bank of America, Wells Fargo, etc.
- Finance: Mint, YNAB, Personal Capital
- Private browsing: Incognito/Private windows (Chrome, Firefox, Safari)

**Detection Method**
- Window title monitoring
- App bundle identifier (macOS)
- Process name matching (Windows)

**User Control**
- Can add custom apps to exclusion list
- Can temporarily disable exclusions
- All exclusions logged in activity log

### Data Handling

**Local Storage**
- All recordings encrypted at rest (FileVault/BitLocker)
- Metadata in plain JSON (contains no PII)
- Automatic cleanup after retention period

**In Transit**
- TLS 1.3 for all uploads
- Certificate pinning
- Resumable uploads (support for interruptions)

**In Cloud**
- Server-side encryption (AES-256)
- Access logging
- User can delete anytime via dashboard

### Legal Compliance

**Consent**
- Explicit opt-in during setup
- Consent version tracked
- User can revoke anytime

**Transparency**
- Always-visible recording indicator
- Activity log shows all recordings
- Privacy policy linked in app

**Data Rights**
- Export all data (GDPR)
- Delete all data (CCPA)
- Audit log of access

---

## Performance Requirements

### Resource Usage

**CPU**
- Idle: < 1%
- Recording: 2-5% (hardware encoding)
- Uploading: < 2%

**Memory**
- Base: 50 MB
- Recording: 150 MB
- Peak (upload + record): 250 MB

**Disk I/O**
- Write: ~330 KB/s (2 Mbps video)
- Burst: 5 MB/s (segment finalization)

**Network**
- Upload: Configurable (default: use available)
- Typical: 2-5 Mbps (depends on backlog)

### Battery Impact (macOS)

**Target**: < 5% battery drain per hour
- Use hardware encoding (VideoToolbox/NVENC)
- Coalesce disk writes
- Throttle uploads on battery
- Pause recording when lid closed (optional)

---

## Error Handling & Recovery

### Crash Recovery

**Watchdog Process**
```
Monitor OBS every 30s → If crash → Restart → Resume recording → Log gap
```

**State Persistence**
- Current session saved every 60s
- Queue state persisted to SQLite
- Settings auto-saved on change

### Network Failures

**Upload Retry Logic**
```
Attempt 1 → Wait 10s → Attempt 2 → Wait 60s → Attempt 3 → Mark failed
```

**Failed Upload Handling**
- Keep in queue indefinitely
- User can manually retry
- Or delete from queue

### Disk Space Management

**Monitoring**
```
Check free space every 5 min → If < 5 GB → Warn user → If < 1 GB → Pause
```

**Auto-cleanup Options**
- Delete segments older than retention period
- Delete successfully uploaded segments
- Compress old segments (not implemented in MVP)

---

## Installation & Updates

### Installer Design

**macOS (.dmg)**
```
┌────────────────────────────────────┐
│                                    │
│     [Icon]                         │
│  Screen Recorder                   │
│                                    │
│     Drag to Applications ➜         │
│                                    │
└────────────────────────────────────┘
```

**Windows (.msi)**
- Standard Windows installer
- Install to Program Files
- Create Start Menu shortcuts
- Add to startup (optional checkbox)

### Update Mechanism

**Auto-update Flow**
```
Check for updates daily → Download in background → Notify user 
→ User clicks "Update" → Quit app → Install → Relaunch
```

**Update Strategy**
- Sparkle framework (macOS)
- Squirrel.Windows (Windows)
- Delta updates when possible
- Fallback to full installer

---

## Analytics & Telemetry

### Usage Analytics (Opt-in)

**Events Tracked**
- Recording started/stopped
- Segments created
- Upload success/failure
- Errors encountered
- Settings changed

**Data Collected**
- OS version
- App version
- Session duration
- File sizes
- Error codes

**Privacy**
- No screen content
- No URLs or window titles
- No personal data
- User can opt out completely

---

## Testing & Quality Assurance

### Test Coverage

**Unit Tests**
- Upload queue logic
- Metadata generation
- Settings management
- State persistence

**Integration Tests**
- OBS process management
- File system operations
- API communication
- Error recovery

**End-to-End Tests**
- Complete recording workflow
- Installation process
- Update mechanism
- Multi-day recording

### Performance Testing

**Scenarios**
- 24-hour continuous recording
- 100+ segments in queue
- Network interruption/restoration
- System sleep/wake
- Multiple crashes/restarts

### Platform Testing

**macOS**
- 13 Ventura
- 14 Sonoma
- 15 Sequoia

**Windows**
- Windows 10 (21H2+)
- Windows 11

---

## Development Roadmap

### MVP (Weeks 1-6)

**Core Features**
- ✓ Menu bar icon with status
- ✓ Start/stop recording
- ✓ OBS integration
- ✓ Local file management
- ✓ Basic upload to S3
- ✓ Settings window
- ✓ Recording indicator

**Deliverable**: Working macOS app that records and uploads

### V1 (Weeks 7-16)

**Enhanced Features**
- ✓ Privacy exclusions
- ✓ Activity log
- ✓ Upload queue management
- ✓ Error recovery
- ✓ Auto-updates
- ✓ Windows support

**Deliverable**: Production-ready app for both platforms

### V2 (Months 5-6)

**Advanced Features**
- Timeline view of recordings
- Search through activity
- Smart retention (keep important, delete idle)
- Pause/resume recording
- Multiple display support

### Future Considerations

- Mobile companion app (view recordings on phone)
- Team dashboard integration
- Real-time collaboration markers
- AI-powered privacy detection

---

## Appendix: Technical Dependencies

### macOS

**Frameworks**
- SwiftUI (UI)
- ScreenCaptureKit (recording)
- Combine (reactive)
- Sparkle (updates)

**Third-party**
- OBS Studio (embedded)
- SQLite (queue)
- AWS SDK (upload)

### Windows

**Libraries**
- .NET 8 or Electron
- Windows.Graphics.Capture
- System.Data.SQLite
- Squirrel.Windows (updates)

**Third-party**
- OBS Studio (embedded)
- AWS SDK (upload)

### Build Tools

- Xcode 15+ (macOS)
- Visual Studio 2022 (Windows)
- CMake (OBS build)
- Node.js 18+ (if Electron)

---

## Conclusion

This design prioritizes user trust, technical reliability, and operational simplicity. The agent should feel like a utility—always available, never intrusive, and completely trustworthy.

**Next steps:**
1. Review this design with stakeholders
2. Create clickable prototype in Figma
3. Begin platform-specific implementation
4. Set up CI/CD pipeline
5. Plan beta testing program
