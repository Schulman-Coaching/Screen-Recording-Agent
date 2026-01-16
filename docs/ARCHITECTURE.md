# Architecture Overview

This document provides a high-level overview of the Screen Recording Agent architecture.

## System Components

### 1. Native Desktop Application

**Purpose**: Customer-facing interface for controlling recording and managing settings

**Platform-Specific Implementations**:
- **macOS**: Swift + SwiftUI
- **Windows**: .NET 8 + WPF

**Key Responsibilities**:
- User interface (menu bar icon, status window, settings)
- OBS process orchestration
- Health monitoring and crash recovery
- Local file management
- Upload queue coordination

### 2. Recording Engine (OBS Studio)

**Purpose**: Reliable screen capture and video encoding

**Why OBS**:
- Battle-tested reliability (years of production use)
- Hardware-accelerated encoding
- Automatic file splitting
- Headless mode support

**Configuration**:
- 8 FPS (sufficient for task analysis)
- 1920x1080 resolution (scaled from source)
- H.264 encoding with hardware acceleration
- 10-minute segments
- MP4 container format

### 3. Metadata Collection System

**Purpose**: Capture contextual information about user activity

**Data Collected Per Segment**:
- Timestamp range
- Active applications and windows
- Screen resolution changes
- Idle/active periods
- Privacy exclusion events

**Storage Format**: JSON files alongside video segments

### 4. Upload Manager

**Purpose**: Reliable background upload to cloud storage

**Features**:
- Asynchronous queue with SQLite persistence
- Exponential backoff retry logic (3 attempts)
- Bandwidth throttling
- Resumable uploads
- 2 concurrent uploads maximum

**Flow**:
1. Segment completes recording
2. Added to upload queue with metadata
3. Background worker picks up and uploads
4. On success: Mark complete, optionally delete local
5. On failure: Retry with backoff, eventually mark failed

### 5. Cloud Infrastructure

**Storage Layer**:
- **Video**: S3 / Google Cloud Storage / Azure Blob
- **Metadata**: PostgreSQL database
- **Queue**: Redis (for processing jobs)

**Processing Pipeline**:
1. Video uploaded to object storage
2. Metadata inserted into database
3. Processing job triggered (Lambda/Cloud Function)
4. Analysis performed:
   - Keyframe extraction
   - OCR on UI elements
   - App/window detection from metadata
   - Idle vs active classification
5. Results stored back to database

**Analysis Outputs**:
- Timeline of application usage
- Task sequences and patterns
- Workflow bottlenecks
- Context switches
- Productivity insights

## Data Flow

```
User Starts Recording
        ↓
OBS Captures Screen → Writes 10-min segments to disk
        ↓
Segment Complete Event
        ↓
Metadata Collector → Generates segment.json
        ↓
Upload Manager → Adds to queue
        ↓
Background Uploader → POSTs to /api/v1/segments/upload
        ↓
Cloud Storage ← Stores video + metadata
        ↓
Processing Pipeline → Analyzes content
        ↓
Results Database ← Stores insights
        ↓
Dashboard API ← Serves to user
```

## Privacy Architecture

### Exclusion System

**Detection Methods**:
- Bundle ID matching (macOS)
- Process name matching (Windows)
- Window title pattern matching
- Accessibility API queries

**Default Exclusions**:
- Password managers (1Password, LastPass, etc.)
- Banking applications
- Private browsing windows

**User Controls**:
- Add custom app exclusions
- Temporarily disable exclusions
- View exclusion activity in log

**Implementation**:
When excluded app is active → OBS continues recording but outputs blank/frozen frame → Metadata marks time range as excluded

### Data Retention

**Local**:
- User configurable (7/14/30 days default)
- Automatic cleanup of old segments
- Manual deletion available

**Cloud**:
- Same retention policy as local
- User can delete anytime via dashboard
- Export all data (GDPR compliance)

## Reliability Features

### Crash Recovery

**Watchdog Process**:
- Monitors OBS every 30 seconds
- Detects crashes via process exit
- Automatically restarts recording
- Logs gap in metadata

**State Persistence**:
- Current session saved every 60s
- Queue state in SQLite (survives crashes)
- Settings auto-saved on change

### Network Resilience

**Upload Retry**:
```
Attempt 1 (immediate)
  ↓ fail
Wait 10s → Attempt 2
  ↓ fail
Wait 60s → Attempt 3
  ↓ fail
Mark as failed (manual retry available)
```

**Offline Mode**:
- Recording continues without network
- Segments queue locally
- Automatic upload when connectivity restored

### Disk Space Management

**Monitoring**:
- Check free space every 5 minutes
- Warn at <5 GB
- Pause at <1 GB

**Options When Low**:
- Delete old segments
- Change storage location
- Continue anyway (risky)

## Performance Characteristics

### Resource Usage

**CPU**:
- Idle: <1%
- Recording: 2-5% (with hardware encoding)
- Uploading: <2%

**Memory**:
- Base: 50 MB
- Recording: 150 MB
- Peak: 250 MB (recording + uploading)

**Disk I/O**:
- Write: ~330 KB/s continuous
- Burst: 5 MB/s (segment finalization)

**Network**:
- Upload: 2-5 Mbps typical (configurable)
- Bandwidth throttling available

### Battery Impact (Laptops)

**Target**: <5% battery drain per hour

**Optimizations**:
- Hardware encoding (VideoToolbox/NVENC)
- Coalesced disk writes
- Throttled uploads on battery
- Optional pause when lid closed

## Security Model

### Local Security

**File Encryption**:
- Relies on OS-level encryption (FileVault/BitLocker)
- App does not implement custom encryption
- Metadata stored in plain JSON (no PII)

**Permissions**:
- Screen Recording (required)
- Microphone (optional, user-controlled)
- Full Disk Access (for file watching)

### Network Security

**In Transit**:
- TLS 1.3 for all API calls
- Certificate pinning
- Signed uploads to prevent tampering

**Authentication**:
- JWT tokens for API access
- Refresh token rotation
- Device registration

### Cloud Security

**At Rest**:
- AES-256 server-side encryption
- Key management via AWS KMS / Cloud KMS
- Access logging

**Access Control**:
- User owns their data exclusively
- No admin backdoors
- Audit trail for all access

## Scalability Considerations

### Client-Side

**Per User**:
- ~10 GB/day storage (8 hours recording)
- ~50 segments/day
- ~150 API calls/day (uploads + status checks)

### Server-Side

**Per 1000 Users**:
- Storage: 10 TB/day
- Ingress: 100 Mbps average
- Database: 50K inserts/day (segments + metadata)
- Processing: 50K jobs/day (analysis pipeline)

**Scaling Strategy**:
- Object storage scales infinitely
- Database: Read replicas + partitioning by user_id
- Processing: Horizontal scaling of workers
- CDN for dashboard assets

## Monitoring & Observability

### Client-Side Telemetry

**Events Tracked** (opt-in):
- Recording started/stopped
- Segments created
- Upload success/failure
- Errors and crashes

**No PII**: Only technical metrics, no screen content

### Server-Side Metrics

**Key Indicators**:
- Upload success rate
- Processing queue depth
- API response times
- Storage growth rate
- Error rates by type

**Alerting**:
- Upload failures >5%
- Processing lag >1 hour
- API errors >1%
- Disk space <20%

## Future Enhancements

### V2 Features

- Multi-display support (separate streams)
- Real-time collaboration markers
- AI-powered privacy detection
- Smart retention (keep important, delete idle)
- Mobile companion app

### Advanced Analysis

- Automated task clustering
- Workflow pattern recognition
- Anomaly detection
- Productivity scoring
- Context-aware search

---

For detailed implementation, see [Technical Implementation Guide](./technical-implementation-guide.md).
