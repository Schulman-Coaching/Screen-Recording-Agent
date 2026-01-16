# Screen Recording Agent: Technical Implementation Guide

## Overview

This guide provides step-by-step instructions for implementing the screen recording agent on macOS and Windows. It covers project setup, dependency management, core modules, and deployment.

---

## Development Environment Setup

### macOS Development

**Required Tools:**
- Xcode 15.0 or later
- macOS 13.0+ SDK
- Swift 5.9+
- Homebrew (for dependencies)

**Initial Setup:**
```bash
# Install Homebrew if needed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install dependencies
brew install cmake pkg-config

# Clone OBS Studio for embedding
git clone --recursive https://github.com/obsproject/obs-studio.git
cd obs-studio
mkdir build && cd build
cmake .. -DENABLE_UI=OFF -DBUILD_BROWSER=OFF
make -j4

# Create Xcode project
cd ~/ScreenRecordingAgent
xcodegen generate
```

**Project Structure:**
```
ScreenRecordingAgent/
├── ScreenRecordingAgent/
│   ├── App/
│   │   ├── AppDelegate.swift
│   │   ├── AppController.swift
│   │   └── Config.swift
│   ├── UI/
│   │   ├── StatusBarController.swift
│   │   ├── StatusWindow.swift
│   │   ├── SettingsWindow.swift
│   │   ├── RecordingIndicator.swift
│   │   └── ActivityLog.swift
│   ├── Recording/
│   │   ├── OBSManager.swift
│   │   ├── ScreenCaptureManager.swift
│   │   └── MetadataCollector.swift
│   ├── Upload/
│   │   ├── UploadManager.swift
│   │   ├── QueueManager.swift
│   │   └── NetworkMonitor.swift
│   ├── Storage/
│   │   ├── FileManager.swift
│   │   ├── SegmentStore.swift
│   │   └── SettingsStore.swift
│   ├── Privacy/
│   │   ├── ExclusionManager.swift
│   │   ├── WindowMonitor.swift
│   │   └── BlurDetector.swift
│   └── Utilities/
│       ├── Logger.swift
│       ├── Crypto.swift
│       └── Extensions.swift
├── Resources/
│   ├── Assets.xcassets/
│   ├── obs-config/
│   └── Info.plist
└── Tests/
    ├── UnitTests/
    └── IntegrationTests/
```

### Windows Development

**Required Tools:**
- Visual Studio 2022
- .NET 8 SDK
- Windows 10 SDK (10.0.19041.0 or later)
- CMake 3.20+

**Initial Setup:**
```powershell
# Install dependencies via winget
winget install Microsoft.VisualStudio.2022.Community
winget install Microsoft.DotNet.SDK.8
winget install Kitware.CMake

# Clone OBS Studio
git clone --recursive https://github.com/obsproject/obs-studio.git
cd obs-studio
mkdir build
cd build
cmake .. -DENABLE_UI=OFF -DBUILD_BROWSER=OFF
cmake --build . --config Release

# Create .NET project
dotnet new wpf -n ScreenRecordingAgent
cd ScreenRecordingAgent
```

**Project Structure:**
```
ScreenRecordingAgent/
├── ScreenRecordingAgent/
│   ├── App/
│   │   ├── App.xaml
│   │   ├── App.xaml.cs
│   │   └── AppController.cs
│   ├── UI/
│   │   ├── TrayIcon.cs
│   │   ├── StatusWindow.xaml
│   │   ├── SettingsWindow.xaml
│   │   └── RecordingIndicator.xaml
│   ├── Recording/
│   │   ├── OBSManager.cs
│   │   ├── ScreenCaptureManager.cs
│   │   └── MetadataCollector.cs
│   ├── Upload/
│   │   ├── UploadManager.cs
│   │   ├── QueueManager.cs
│   │   └── NetworkMonitor.cs
│   ├── Storage/
│   │   ├── FileManager.cs
│   │   ├── SegmentStore.cs
│   │   └── SettingsStore.cs
│   ├── Privacy/
│   │   ├── ExclusionManager.cs
│   │   ├── WindowMonitor.cs
│   │   └── BlurDetector.cs
│   └── Utilities/
│       ├── Logger.cs
│       └── Crypto.cs
├── Resources/
│   ├── Icons/
│   ├── obs-config/
│   └── app.manifest
└── Tests/
    ├── UnitTests/
    └── IntegrationTests/
```

---

## Core Module Implementation

### 1. OBS Manager (macOS - Swift)

```swift
// OBSManager.swift
import Foundation
import AppKit

class OBSManager {
    private var obsProcess: Process?
    private var configPath: URL
    private var outputPath: URL
    private var isRecording = false
    
    // MARK: - Configuration
    
    struct RecordingConfig {
        let fps: Int
        let resolution: CGSize
        let bitrate: Int
        let segmentDuration: Int
        let audioEnabled: Bool
        
        static let `default` = RecordingConfig(
            fps: 8,
            resolution: CGSize(width: 1920, height: 1080),
            bitrate: 2000,
            segmentDuration: 600, // 10 minutes
            audioEnabled: false
        )
    }
    
    // MARK: - Initialization
    
    init(configPath: URL, outputPath: URL) {
        self.configPath = configPath
        self.outputPath = outputPath
        setupOBSConfig()
    }
    
    // MARK: - Recording Control
    
    func startRecording(config: RecordingConfig = .default) async throws {
        guard !isRecording else { return }
        
        // Create new session directory
        let sessionID = UUID().uuidString
        let sessionPath = outputPath.appendingPathComponent("session_\(sessionID)")
        try FileManager.default.createDirectory(at: sessionPath, withIntermediateDirectories: true)
        
        // Generate OBS config
        try generateOBSConfig(config: config, outputPath: sessionPath)
        
        // Launch OBS in headless mode
        obsProcess = Process()
        obsProcess?.executableURL = Bundle.main.url(forResource: "obs", withExtension: nil)
        obsProcess?.arguments = [
            "--startrecording",
            "--minimize-to-tray",
            "--profile", "ScreenRecorder",
            "--scene-collection", "ScreenCapture"
        ]
        
        try obsProcess?.run()
        isRecording = true
        
        // Start monitoring
        startHealthMonitor()
    }
    
    func stopRecording() async throws {
        guard isRecording else { return }
        
        // Send stop signal to OBS
        obsProcess?.terminate()
        obsProcess?.waitUntilExit()
        
        isRecording = false
        stopHealthMonitor()
    }
    
    // MARK: - Health Monitoring
    
    private var healthTimer: Timer?
    
    private func startHealthMonitor() {
        healthTimer = Timer.scheduledTimer(withTimeInterval: 30, repeats: true) { [weak self] _ in
            self?.checkOBSHealth()
        }
    }
    
    private func stopHealthMonitor() {
        healthTimer?.invalidate()
        healthTimer = nil
    }
    
    private func checkOBSHealth() {
        guard let process = obsProcess else { return }
        
        if !process.isRunning {
            // OBS crashed, attempt restart
            Logger.error("OBS crashed, attempting restart")
            Task {
                try? await startRecording()
            }
        }
    }
    
    // MARK: - Configuration Generation
    
    private func generateOBSConfig(config: RecordingConfig, outputPath: URL) throws {
        let configContent = """
        [Output]
        Mode=Advanced
        Type=ffmpeg_muxer
        FilePath=\(outputPath.path)/segment_%CCYY%MM%DD_%hh%mm%ss.mp4
        Format=mp4
        MuxerSettings=movflags=frag_keyframe+empty_moov
        VEncoder=h264_nvenc
        AEncoder=aac
        
        [Video]
        BaseCX=\(Int(config.resolution.width))
        BaseCY=\(Int(config.resolution.height))
        OutputCX=\(Int(config.resolution.width))
        OutputCY=\(Int(config.resolution.height))
        FPSType=0
        FPSCommon=\(config.fps)
        
        [Audio]
        Enabled=\(config.audioEnabled)
        SampleRate=44100
        Channels=1
        
        [AdvOut]
        RecType=Standard
        RecFilePath=\(outputPath.path)
        RecFormat=mp4
        RecSplitFile=true
        RecSplitFileTime=\(config.segmentDuration / 60)
        """
        
        let configURL = configPath.appendingPathComponent("basic.ini")
        try configContent.write(to: configURL, atomically: true, encoding: .utf8)
    }
    
    private func setupOBSConfig() {
        // Create config directories
        try? FileManager.default.createDirectory(at: configPath, withIntermediateDirectories: true)
    }
}
```

### 2. Upload Manager (macOS - Swift)

```swift
// UploadManager.swift
import Foundation

actor UploadManager {
    private let uploadQueue: OperationQueue
    private let queueStore: QueueStore
    private let apiClient: APIClient
    private var activeUploads: Set<String> = []
    
    // MARK: - Configuration
    
    struct UploadConfig {
        let maxConcurrentUploads: Int
        let maxRetries: Int
        let chunkSize: Int
        let bandwidthLimit: Int? // bytes per second
        
        static let `default` = UploadConfig(
            maxConcurrentUploads: 2,
            maxRetries: 3,
            chunkSize: 5 * 1024 * 1024, // 5 MB chunks
            bandwidthLimit: nil
        )
    }
    
    // MARK: - Initialization
    
    init(queueStore: QueueStore, apiClient: APIClient) {
        self.queueStore = queueStore
        self.apiClient = apiClient
        
        self.uploadQueue = OperationQueue()
        self.uploadQueue.maxConcurrentOperationCount = UploadConfig.default.maxConcurrentUploads
        self.uploadQueue.qualityOfService = .background
    }
    
    // MARK: - Queue Management
    
    func enqueue(segment: VideoSegment) async throws {
        // Add to persistent queue
        try await queueStore.add(segment)
        
        // Start upload if not already active
        if !activeUploads.contains(segment.id) {
            await startUpload(segment: segment)
        }
    }
    
    func retryFailed() async throws {
        let failedSegments = try await queueStore.fetchFailed()
        
        for segment in failedSegments {
            await startUpload(segment: segment)
        }
    }
    
    func pauseAll() async {
        uploadQueue.isSuspended = true
    }
    
    func resumeAll() async {
        uploadQueue.isSuspended = false
    }
    
    // MARK: - Upload Execution
    
    private func startUpload(segment: VideoSegment) async {
        activeUploads.insert(segment.id)
        
        let operation = UploadOperation(
            segment: segment,
            apiClient: apiClient,
            config: .default
        ) { [weak self] result in
            Task {
                await self?.handleUploadCompletion(segment: segment, result: result)
            }
        }
        
        uploadQueue.addOperation(operation)
    }
    
    private func handleUploadCompletion(segment: VideoSegment, result: Result<UploadResponse, Error>) async {
        activeUploads.remove(segment.id)
        
        switch result {
        case .success(let response):
            // Mark as uploaded
            try? await queueStore.markCompleted(segmentID: segment.id, uploadURL: response.url)
            Logger.info("Upload completed: \(segment.filename)")
            
        case .failure(let error):
            // Increment retry count
            let retries = try? await queueStore.incrementRetries(segmentID: segment.id)
            
            if let retries = retries, retries < UploadConfig.default.maxRetries {
                // Retry with exponential backoff
                let delay = pow(2.0, Double(retries)) * 10.0
                Task {
                    try? await Task.sleep(nanoseconds: UInt64(delay * 1_000_000_000))
                    await startUpload(segment: segment)
                }
            } else {
                // Mark as failed
                try? await queueStore.markFailed(segmentID: segment.id, error: error)
                Logger.error("Upload failed permanently: \(segment.filename) - \(error)")
            }
        }
    }
}

// MARK: - Upload Operation

class UploadOperation: Operation {
    private let segment: VideoSegment
    private let apiClient: APIClient
    private let config: UploadManager.UploadConfig
    private let completion: (Result<UploadResponse, Error>) -> Void
    
    init(segment: VideoSegment, apiClient: APIClient, config: UploadManager.UploadConfig, 
         completion: @escaping (Result<UploadResponse, Error>) -> Void) {
        self.segment = segment
        self.apiClient = apiClient
        self.config = config
        self.completion = completion
    }
    
    override func main() {
        guard !isCancelled else { return }
        
        let semaphore = DispatchSemaphore(value: 0)
        var uploadResult: Result<UploadResponse, Error>?
        
        Task {
            do {
                let response = try await uploadSegment()
                uploadResult = .success(response)
            } catch {
                uploadResult = .failure(error)
            }
            semaphore.signal()
        }
        
        semaphore.wait()
        
        if let result = uploadResult {
            completion(result)
        }
    }
    
    private func uploadSegment() async throws -> UploadResponse {
        // Read file
        let fileURL = URL(fileURLWithPath: segment.filePath)
        let fileData = try Data(contentsOf: fileURL)
        
        // Read metadata
        let metadataURL = URL(fileURLWithPath: segment.metadataPath)
        let metadataData = try Data(contentsOf: metadataURL)
        
        // Create multipart request
        let boundary = UUID().uuidString
        var body = Data()
        
        // Add video file
        body.append("--\(boundary)\r\n".data(using: .utf8)!)
        body.append("Content-Disposition: form-data; name=\"video\"; filename=\"\(segment.filename)\"\r\n".data(using: .utf8)!)
        body.append("Content-Type: video/mp4\r\n\r\n".data(using: .utf8)!)
        body.append(fileData)
        body.append("\r\n".data(using: .utf8)!)
        
        // Add metadata
        body.append("--\(boundary)\r\n".data(using: .utf8)!)
        body.append("Content-Disposition: form-data; name=\"metadata\"\r\n".data(using: .utf8)!)
        body.append("Content-Type: application/json\r\n\r\n".data(using: .utf8)!)
        body.append(metadataData)
        body.append("\r\n".data(using: .utf8)!)
        
        body.append("--\(boundary)--\r\n".data(using: .utf8)!)
        
        // Send request
        var request = URLRequest(url: apiClient.uploadEndpoint)
        request.httpMethod = "POST"
        request.setValue("multipart/form-data; boundary=\(boundary)", forHTTPHeaderField: "Content-Type")
        request.httpBody = body
        
        let (data, response) = try await URLSession.shared.upload(for: request, from: body)
        
        guard let httpResponse = response as? HTTPURLResponse, 
              (200...299).contains(httpResponse.statusCode) else {
            throw UploadError.serverError
        }
        
        let uploadResponse = try JSONDecoder().decode(UploadResponse.self, from: data)
        return uploadResponse
    }
}
```

### 3. Metadata Collector (Cross-platform concept)

```swift
// MetadataCollector.swift
import Foundation
import AppKit

actor MetadataCollector {
    private var currentSegmentEvents: [SegmentEvent] = []
    private var timer: Timer?
    
    // MARK: - Event Types
    
    enum SegmentEvent: Codable {
        case appFocus(AppFocusEvent)
        case exclusion(ExclusionEvent)
        case screenChange(ScreenChangeEvent)
        case idle(IdleEvent)
    }
    
    struct AppFocusEvent: Codable {
        let timestamp: Date
        let appName: String
        let windowTitle: String
        let bundleID: String
    }
    
    struct ExclusionEvent: Codable {
        let timestamp: Date
        let appName: String
        let reason: String
    }
    
    struct ScreenChangeEvent: Codable {
        let timestamp: Date
        let resolution: CGSize
        let displayID: UInt32
    }
    
    struct IdleEvent: Codable {
        let timestamp: Date
        let duration: TimeInterval
    }
    
    // MARK: - Collection
    
    func startCollecting() {
        // Start window monitoring
        NSWorkspace.shared.notificationCenter.addObserver(
            forName: NSWorkspace.didActivateApplicationNotification,
            object: nil,
            queue: .main
        ) { [weak self] notification in
            Task {
                await self?.handleAppActivation(notification)
            }
        }
        
        // Start screen monitoring
        NotificationCenter.default.addObserver(
            forName: NSApplication.didChangeScreenParametersNotification,
            object: nil,
            queue: .main
        ) { [weak self] notification in
            Task {
                await self?.handleScreenChange()
            }
        }
        
        // Start idle detection
        startIdleMonitoring()
    }
    
    func stopCollecting() {
        NSWorkspace.shared.notificationCenter.removeObserver(self)
        NotificationCenter.default.removeObserver(self)
        timer?.invalidate()
    }
    
    func finalizeSegment(segmentID: String) async throws -> SegmentMetadata {
        let metadata = SegmentMetadata(
            segmentID: segmentID,
            events: currentSegmentEvents,
            device: DeviceInfo.current()
        )
        
        // Save to JSON
        let encoder = JSONEncoder()
        encoder.dateEncodingStrategy = .iso8601
        let data = try encoder.encode(metadata)
        
        let metadataPath = FileManager.default.metadataPath(for: segmentID)
        try data.write(to: metadataPath)
        
        // Reset for next segment
        currentSegmentEvents = []
        
        return metadata
    }
    
    // MARK: - Event Handlers
    
    private func handleAppActivation(_ notification: Notification) {
        guard let app = notification.userInfo?[NSWorkspace.applicationUserInfoKey] as? NSRunningApplication else { return }
        
        let event = SegmentEvent.appFocus(AppFocusEvent(
            timestamp: Date(),
            appName: app.localizedName ?? "Unknown",
            windowTitle: getActiveWindowTitle(),
            bundleID: app.bundleIdentifier ?? ""
        ))
        
        currentSegmentEvents.append(event)
    }
    
    private func handleScreenChange() {
        guard let screen = NSScreen.main else { return }
        
        let event = SegmentEvent.screenChange(ScreenChangeEvent(
            timestamp: Date(),
            resolution: screen.frame.size,
            displayID: screen.deviceDescription[NSDeviceDescriptionKey.screenNumber] as? UInt32 ?? 0
        ))
        
        currentSegmentEvents.append(event)
    }
    
    private func startIdleMonitoring() {
        timer = Timer.scheduledTimer(withTimeInterval: 60, repeats: true) { [weak self] _ in
            Task {
                await self?.checkIdleTime()
            }
        }
    }
    
    private func checkIdleTime() {
        let idleTime = CGEventSource.secondsSinceLastEventType(.combinedSessionState, eventType: .any)
        
        if idleTime > 300 { // 5 minutes
            let event = SegmentEvent.idle(IdleEvent(
                timestamp: Date(),
                duration: idleTime
            ))
            currentSegmentEvents.append(event)
        }
    }
    
    private func getActiveWindowTitle() -> String {
        // Use Accessibility API to get window title
        // Implementation depends on granted permissions
        return "" // Placeholder
    }
}

// MARK: - Models

struct SegmentMetadata: Codable {
    let segmentID: String
    let events: [MetadataCollector.SegmentEvent]
    let device: DeviceInfo
}

struct DeviceInfo: Codable {
    let os: String
    let osVersion: String
    let hostname: String
    let screenResolution: CGSize
    
    static func current() -> DeviceInfo {
        let os = ProcessInfo.processInfo.operatingSystemVersionString
        let hostname = Host.current().localizedName ?? "Unknown"
        let screen = NSScreen.main?.frame.size ?? .zero
        
        return DeviceInfo(
            os: "macOS",
            osVersion: os,
            hostname: hostname,
            screenResolution: screen
        )
    }
}
```

### 4. Privacy & Exclusion Manager

```swift
// ExclusionManager.swift
import Foundation
import AppKit

class ExclusionManager {
    private var excludedBundleIDs: Set<String>
    private var excludedAppNames: Set<String>
    private let userDefaults: UserDefaults
    
    // MARK: - Default Exclusions
    
    static let defaultExclusions = [
        // Password Managers
        "com.agilebits.onepassword7",
        "com.lastpass.LastPass",
        "com.dashlane.dashlanephonefinal",
        "com.bitwarden.desktop",
        
        // Banking
        "com.chase.app",
        "com.bankofamerica.mobile",
        "com.wellsfargo.mobile",
        
        // Finance
        "com.mint.app",
        "com.youneedabudget.app",
        
        // Browsers (private mode detection is separate)
        // Note: We detect private windows by title/state, not app exclusion
    ]
    
    // MARK: - Initialization
    
    init(userDefaults: UserDefaults = .standard) {
        self.userDefaults = userDefaults
        self.excludedBundleIDs = Set(Self.defaultExclusions)
        self.excludedAppNames = []
        
        loadCustomExclusions()
    }
    
    // MARK: - Exclusion Management
    
    func addExclusion(bundleID: String, appName: String) {
        excludedBundleIDs.insert(bundleID)
        excludedAppNames.insert(appName)
        saveCustomExclusions()
    }
    
    func removeExclusion(bundleID: String) {
        excludedBundleIDs.remove(bundleID)
        saveCustomExclusions()
    }
    
    func isExcluded(bundleID: String) -> Bool {
        return excludedBundleIDs.contains(bundleID)
    }
    
    func isExcluded(appName: String) -> Bool {
        return excludedAppNames.contains(appName)
    }
    
    // MARK: - Active Window Monitoring
    
    func shouldPauseRecording() -> Bool {
        guard let frontApp = NSWorkspace.shared.frontmostApplication else { return false }
        
        // Check bundle ID
        if let bundleID = frontApp.bundleIdentifier, isExcluded(bundleID: bundleID) {
            return true
        }
        
        // Check app name
        if let appName = frontApp.localizedName, isExcluded(appName: appName) {
            return true
        }
        
        // Check for private browsing windows
        if isPrivateBrowsingWindow() {
            return true
        }
        
        return false
    }
    
    private func isPrivateBrowsingWindow() -> Bool {
        // Detect private/incognito windows by title
        // This requires Accessibility permissions
        let windowTitle = getActiveWindowTitle()
        
        let privateIndicators = [
            "Private Browsing",
            "Incognito",
            "InPrivate",
            "Private Window"
        ]
        
        return privateIndicators.contains { windowTitle.contains($0) }
    }
    
    private func getActiveWindowTitle() -> String {
        // Use Accessibility API
        // Simplified - real implementation requires AXUIElement
        return ""
    }
    
    // MARK: - Persistence
    
    private func loadCustomExclusions() {
        if let saved = userDefaults.stringArray(forKey: "customExclusions") {
            excludedBundleIDs.formUnion(saved)
        }
    }
    
    private func saveCustomExclusions() {
        let custom = excludedBundleIDs.subtracting(Self.defaultExclusions)
        userDefaults.set(Array(custom), forKey: "customExclusions")
    }
}
```

---

## Testing Strategy

### Unit Tests

```swift
// OBSManagerTests.swift
import XCTest
@testable import ScreenRecordingAgent

final class OBSManagerTests: XCTestCase {
    var obsManager: OBSManager!
    var tempConfigPath: URL!
    var tempOutputPath: URL!
    
    override func setUp() async throws {
        tempConfigPath = FileManager.default.temporaryDirectory.appendingPathComponent(UUID().uuidString)
        tempOutputPath = FileManager.default.temporaryDirectory.appendingPathComponent(UUID().uuidString)
        
        obsManager = OBSManager(configPath: tempConfigPath, outputPath: tempOutputPath)
    }
    
    override func tearDown() async throws {
        try? FileManager.default.removeItem(at: tempConfigPath)
        try? FileManager.default.removeItem(at: tempOutputPath)
    }
    
    func testConfigGeneration() async throws {
        let config = OBSManager.RecordingConfig.default
        try obsManager.generateOBSConfig(config: config, outputPath: tempOutputPath)
        
        let configFile = tempConfigPath.appendingPathComponent("basic.ini")
        XCTAssertTrue(FileManager.default.fileExists(atPath: configFile.path))
        
        let content = try String(contentsOf: configFile)
        XCTAssertTrue(content.contains("FPSCommon=8"))
        XCTAssertTrue(content.contains("BaseCX=1920"))
    }
    
    func testStartStopRecording() async throws {
        // Note: This requires OBS to be installed
        // In CI, use mock process
        try await obsManager.startRecording()
        XCTAssertTrue(obsManager.isRecording)
        
        try await obsManager.stopRecording()
        XCTAssertFalse(obsManager.isRecording)
    }
}
```

### Integration Tests

```swift
// EndToEndTests.swift
import XCTest
@testable import ScreenRecordingAgent

final class EndToEndTests: XCTestCase {
    func testCompleteRecordingWorkflow() async throws {
        // 1. Start recording
        let appController = AppController()
        try await appController.startRecording()
        
        // 2. Wait for segment to be created
        try await Task.sleep(nanoseconds: 15_000_000_000) // 15 seconds
        
        // 3. Stop recording
        try await appController.stopRecording()
        
        // 4. Verify segment exists
        let segments = try await appController.fileManager.listSegments()
        XCTAssertGreaterThan(segments.count, 0)
        
        // 5. Verify metadata exists
        let firstSegment = try XCTUnwrap(segments.first)
        let metadata = try await appController.fileManager.loadMetadata(for: firstSegment.id)
        XCTAssertNotNil(metadata)
        
        // 6. Verify upload was queued
        let queuedUploads = try await appController.uploadManager.queuedItems()
        XCTAssertTrue(queuedUploads.contains { $0.segmentID == firstSegment.id })
    }
}
```

---

## Deployment

### macOS Code Signing & Notarization

```bash
# 1. Create Developer ID Application certificate in Apple Developer Portal

# 2. Build for release
xcodebuild -scheme ScreenRecordingAgent -configuration Release -archivePath ./build/ScreenRecordingAgent.xcarchive archive

# 3. Export app
xcodebuild -exportArchive -archivePath ./build/ScreenRecordingAgent.xcarchive -exportPath ./build/export -exportOptionsPlist ExportOptions.plist

# 4. Code sign
codesign --deep --force --verify --verbose --sign "Developer ID Application: Your Name (TEAM_ID)" ./build/export/ScreenRecordingAgent.app

# 5. Create DMG
create-dmg \
  --volname "Screen Recording Agent" \
  --window-pos 200 120 \
  --window-size 600 400 \
  --icon-size 100 \
  --icon "ScreenRecordingAgent.app" 175 190 \
  --app-drop-link 425 190 \
  "ScreenRecordingAgent.dmg" \
  "./build/export/ScreenRecordingAgent.app"

# 6. Notarize
xcrun notarytool submit ScreenRecordingAgent.dmg \
  --apple-id "your@email.com" \
  --team-id "TEAM_ID" \
  --password "app-specific-password" \
  --wait

# 7. Staple notarization
xcrun stapler staple ScreenRecordingAgent.dmg
```

### Windows Code Signing

```powershell
# 1. Obtain code signing certificate from CA

# 2. Build release
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true

# 3. Sign executable
signtool sign /f certificate.pfx /p password /tr http://timestamp.digicert.com /td sha256 /fd sha256 ScreenRecordingAgent.exe

# 4. Create installer (using WiX or Inno Setup)
# Example with WiX:
candle ScreenRecordingAgent.wxs
light ScreenRecordingAgent.wixobj -out ScreenRecordingAgent.msi

# 5. Sign installer
signtool sign /f certificate.pfx /p password /tr http://timestamp.digicert.com /td sha256 /fd sha256 ScreenRecordingAgent.msi
```

---

## CI/CD Pipeline

### GitHub Actions (macOS)

```yaml
# .github/workflows/build-macos.yml
name: Build macOS

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: macos-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Select Xcode
      run: sudo xcode-select -s /Applications/Xcode_15.0.app
    
    - name: Build OBS
      run: |
        git clone --recursive https://github.com/obsproject/obs-studio.git
        cd obs-studio
        mkdir build && cd build
        cmake .. -DENABLE_UI=OFF -DBUILD_BROWSER=OFF
        make -j4
    
    - name: Build App
      run: xcodebuild -scheme ScreenRecordingAgent -configuration Release build
    
    - name: Run Tests
      run: xcodebuild test -scheme ScreenRecordingAgent -destination 'platform=macOS'
    
    - name: Archive
      if: github.ref == 'refs/heads/main'
      run: xcodebuild -scheme ScreenRecordingAgent -configuration Release -archivePath ./build/ScreenRecordingAgent.xcarchive archive
    
    - name: Upload Artifact
      uses: actions/upload-artifact@v3
      with:
        name: ScreenRecordingAgent-macOS
        path: ./build/ScreenRecordingAgent.xcarchive
```

### GitHub Actions (Windows)

```yaml
# .github/workflows/build-windows.yml
name: Build Windows

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: windows-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: '8.0.x'
    
    - name: Build OBS
      shell: powershell
      run: |
        git clone --recursive https://github.com/obsproject/obs-studio.git
        cd obs-studio
        mkdir build
        cd build
        cmake .. -DENABLE_UI=OFF -DBUILD_BROWSER=OFF
        cmake --build . --config Release
    
    - name: Restore Dependencies
      run: dotnet restore
    
    - name: Build
      run: dotnet build --configuration Release --no-restore
    
    - name: Test
      run: dotnet test --no-build --verbosity normal
    
    - name: Publish
      if: github.ref == 'refs/heads/main'
      run: dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
    
    - name: Upload Artifact
      uses: actions/upload-artifact@v3
      with:
        name: ScreenRecordingAgent-Windows
        path: ./bin/Release/net8.0/win-x64/publish/
```

---

## Performance Optimization

### Memory Management

**macOS:**
```swift
// Use autoreleasepool for repeated operations
for segment in segments {
    autoreleasepool {
        processSegment(segment)
    }
}

// Monitor memory warnings
NotificationCenter.default.addObserver(
    forName: NSApplication.didReceiveMemoryWarningNotification,
    object: nil,
    queue: .main
) { _ in
    performMemoryCleanup()
}
```

### Battery Optimization

```swift
// Detect power state
let isPowerConnected = ProcessInfo.processInfo.isOperatingOnACPower

if !isPowerConnected {
    // Reduce upload speed
    uploadManager.setBandwidthLimit(1_000_000) // 1 Mbps
    
    // Use more efficient encoding
    obsManager.updateConfig(fps: 5, quality: .efficient)
}
```

---

## Troubleshooting Guide

### Common Issues

**Issue: OBS fails to start**
```
Error: obs process terminated with code 1
Solution: Check OBS config file syntax, verify permissions
Debug: cat ~/Library/Application Support/ScreenRecorder/obs/basic.ini
```

**Issue: Uploads failing**
```
Error: Network request timed out
Solution: Check network connectivity, verify API endpoint
Debug: curl -v https://api.example.com/v1/segments/upload
```

**Issue: High CPU usage**
```
Error: CPU usage > 50%
Solution: Verify hardware encoding is enabled, reduce FPS
Debug: Check "VEncoder=h264_nvenc" in OBS config
```

---

## Appendix

### Required Permissions (macOS)

```xml
<!-- Info.plist -->
<key>NSCameraUsageDescription</key>
<string>Screen Recorder needs to capture your screen</string>

<key>NSMicrophoneUsageDescription</key>
<string>Screen Recorder needs microphone access for audio recording</string>

<key>NSSystemExtensionUsageDescription</key>
<string>Screen Recorder uses a system extension for screen capture</string>
```

### Required Permissions (Windows)

```xml
<!-- app.manifest -->
<requestedExecutionLevel level="asInvoker" uiAccess="false" />
<compatibility xmlns="urn:schemas-microsoft-com:compatibility.v1">
  <application>
    <supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}"/>
  </application>
</compatibility>
```

---

## Next Steps

1. Set up development environment
2. Implement core modules (OBS Manager, Upload Manager)
3. Build UI components
4. Integrate privacy features
5. Conduct thorough testing
6. Prepare for deployment (code signing, etc.)
7. Beta test with internal users
8. Launch MVP

---

*This implementation guide is a living document. Update as the project evolves.*
