# Developer Setup Guide

## Welcome to activist-iOS Development!

This guide will help you set up your development environment for the activist-iOS project.

## Prerequisites

### Required Software

1. **macOS**: Version 12.0 (Monterey) or later
2. **Xcode**: Version 14.0 or later
   - Download from the [Mac App Store](https://apps.apple.com/app/xcode/id497799835)
   - Or use `xcode-select --install` for command-line tools

3. **Git**: Version 2.30 or later
   ```bash
   # Check your Git version
   git --version

   # Install via Homebrew if needed
   brew install git
   ```

4. **Homebrew** (recommended): Latest version
   ```bash
   # Install Homebrew
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

### Recommended Software

- **SwiftLint**: For code style enforcement
- **SwiftFormat**: For automatic code formatting
- **fastlane**: For automation (future use)

## Initial Setup

### 1. Clone the Repository

```bash
# Clone the repository
git clone https://github.com/activist-org/activist-iOS.git

# Navigate to the project directory
cd activist-iOS
```

### 2. Configure Git

```bash
# Set your Git identity
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Configure line endings (recommended for cross-platform development)
git config core.autocrlf input
```

### 3. Install Development Tools

```bash
# Install SwiftLint
brew install swiftlint

# Install SwiftFormat
brew install swiftformat

# Verify installations
swiftlint version
swiftformat --version
```

### 4. Set Up Xcode

Once the Xcode project is created:

```bash
# Open the workspace (or project)
open activist.xcworkspace
# or
open activist.xcodeproj
```

**First-time Xcode setup:**
1. Open Xcode preferences (Cmd + ,)
2. Go to "Accounts" and add your Apple ID
3. Go to "Text Editing" and enable:
   - Line numbers
   - Code folding ribbon
4. Go to "Navigation" and enable:
   - Uses Focused Editor

## Project Configuration

### Swift Package Manager

The project uses Swift Package Manager for dependency management. Dependencies are automatically resolved when you open the project in Xcode.

**Manual dependency resolution:**
```
Xcode → File → Packages → Resolve Package Versions
```

**Update packages:**
```
Xcode → File → Packages → Update to Latest Package Versions
```

### Build Configurations

The project will have the following build configurations:

- **Debug**: Development builds with debugging enabled
- **Release**: Production-ready builds with optimizations
- **Staging**: Testing with staging API endpoints (future)

### Code Signing

For development:
1. Select your development team in Xcode project settings
2. Xcode will automatically create a development certificate
3. No paid Apple Developer account needed for Simulator testing

For device testing:
- Requires Apple Developer account (free tier available)
- Set up automatic signing in Xcode

## Running the Project

### Using Xcode

1. Select a simulator or connected device from the target selector
2. Press Cmd + R or click the Run button
3. Wait for the build to complete

### Recommended Simulators

- iPhone 14 Pro (iOS 16.0+)
- iPhone SE (3rd generation) - for small screen testing
- iPad Pro (12.9-inch) - for iPad testing

### Running Tests

```bash
# Run all tests
Cmd + U

# Run specific test class
Right-click test class → Run "TestClassName"
```

### Command Line Testing

```bash
# Build the project
xcodebuild -scheme activist -destination 'platform=iOS Simulator,name=iPhone 14 Pro'

# Run tests
xcodebuild test -scheme activist -destination 'platform=iOS Simulator,name=iPhone 14 Pro'
```

## Code Quality Tools

### SwiftLint

SwiftLint enforces Swift style and conventions.

**Configuration file:** `.swiftlint.yml` (to be created)

```bash
# Run SwiftLint manually
swiftlint

# Auto-fix issues
swiftlint --fix

# Lint specific files
swiftlint lint --path Sources/
```

**Xcode integration:**
Add a Run Script Phase in Build Phases:
```bash
if which swiftlint >/dev/null; then
  swiftlint
else
  echo "warning: SwiftLint not installed, download from https://github.com/realm/SwiftLint"
fi
```

### SwiftFormat

SwiftFormat automatically formats Swift code.

**Configuration file:** `.swiftformat` (to be created)

```bash
# Format all Swift files
swiftformat .

# Check formatting without changes
swiftformat --lint .

# Format specific directory
swiftformat Sources/
```

**Xcode integration:**
Add a Run Script Phase in Build Phases:
```bash
if which swiftformat >/dev/null; then
  swiftformat .
else
  echo "warning: SwiftFormat not installed"
fi
```

## Development Workflow

### Branch Strategy

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Create a bugfix branch
git checkout -b fix/bug-description

# Create a documentation branch
git checkout -b docs/documentation-update
```

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add user authentication flow
fix: resolve crash on organization detail view
docs: update setup instructions
refactor: reorganize network layer
test: add unit tests for LoginViewModel
chore: update dependencies
```

### Pull Request Process

1. Create your feature branch
2. Make your changes
3. Run tests and ensure they pass
4. Run SwiftLint and SwiftFormat
5. Commit your changes with conventional commits
6. Push to your fork
7. Create a Pull Request to the main repository

## Troubleshooting

### Common Issues

#### Issue: "Command PhaseScriptExecution failed"
**Solution:** Check that SwiftLint/SwiftFormat are installed correctly
```bash
brew reinstall swiftlint swiftformat
```

#### Issue: "No such module 'XYZ'"
**Solution:** Clean and rebuild
```bash
Cmd + Shift + K (Clean)
Cmd + B (Build)
```
Or resolve packages:
```
File → Packages → Resolve Package Versions
```

#### Issue: Simulator not launching
**Solution:** Reset simulator
```bash
# List all simulators
xcrun simctl list

# Erase a specific simulator
xcrun simctl erase "iPhone 14 Pro"
```

#### Issue: Derived Data corruption
**Solution:** Clean Derived Data
```bash
rm -rf ~/Library/Developer/Xcode/DerivedData
```
Or via Xcode:
```
Xcode → Preferences → Locations → Derived Data → Click arrow → Move to Trash
```

### Performance Tips

1. **Enable Indexing**: Let Xcode finish indexing before heavy development
2. **Close Other Apps**: Xcode is resource-intensive
3. **Use Simulator**: Faster than device for most development
4. **Disable Debug View Hierarchy**: In scheme settings if not needed

## Environment Configuration

### API Endpoints

The app will support multiple environments:

**Development:**
```swift
// Config.swift (future)
let baseURL = "https://dev-api.activist.org/v1"
```

**Staging:**
```swift
let baseURL = "https://staging-api.activist.org/v1"
```

**Production:**
```swift
let baseURL = "https://api.activist.org/v1"
```

Configuration will be managed via:
- `.xcconfig` files
- Build configurations
- Environment-specific schemes

## Testing on Device

### Requirements

1. Apple ID (free or paid developer account)
2. Connected iOS device
3. USB cable or wireless connection (Xcode 9+)

### Steps

1. Connect your device
2. Select your device in Xcode's target selector
3. Xcode → Signing & Capabilities → Select your team
4. Build and run (Cmd + R)

**First-time device setup:**
- Device will prompt to trust your computer
- May need to enable Developer Mode on device (Settings → Privacy & Security → Developer Mode)

## Continuous Integration

### GitHub Actions (Future)

The project will use GitHub Actions for:
- Automated testing on PRs
- Code quality checks
- Build verification

**Local testing of CI:**
```bash
# Install act for local GitHub Actions testing
brew install act

# Run workflow locally
act -l  # List workflows
act push  # Simulate push event
```

## Resources

### Documentation

- [Swift Documentation](https://swift.org/documentation/)
- [SwiftUI Tutorials](https://developer.apple.com/tutorials/swiftui)
- [iOS Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [activist Main Repo](https://github.com/activist-org/activist)

### Community

- [GitHub Discussions](https://github.com/activist-org/activist-iOS/discussions)
- [GitHub Issues](https://github.com/activist-org/activist-iOS/issues)
- [Twitter: @activist_org](https://twitter.com/activist_org)

### Learning Resources

- [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)
- [Swift by Sundell](https://www.swiftbysundell.com/)
- [Ray Wenderlich iOS Tutorials](https://www.raywenderlich.com/ios)

## Getting Help

If you encounter issues:

1. Check this documentation
2. Search existing [GitHub Issues](https://github.com/activist-org/activist-iOS/issues)
3. Join the discussion in existing issue threads
4. Create a new issue with:
   - Clear description of the problem
   - Steps to reproduce
   - Your environment (Xcode version, macOS version, etc.)
   - Error messages or screenshots

## Code Style Guide

### Swift Style

- Follow [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 120 characters
- Use trailing commas in multi-line arrays/dictionaries
- Prefer `let` over `var` when possible
- Use explicit `self` only when required

### Naming Conventions

```swift
// Classes, Structs, Enums, Protocols: UpperCamelCase
class UserViewModel { }
struct Organization { }
enum NetworkError { }
protocol DataRepository { }

// Variables, Functions: lowerCamelCase
var userName: String
func fetchOrganizations() { }

// Constants: lowerCamelCase
let maxRetryAttempts = 3

// Enum cases: lowerCamelCase
enum Result {
    case success
    case failure
}
```

### File Organization

```swift
// 1. Imports
import SwiftUI
import Combine

// 2. Type Definition
struct ContentView: View {

    // 3. Properties
    @StateObject private var viewModel: ContentViewModel

    // 4. Initialization
    init(viewModel: ContentViewModel) {
        _viewModel = StateObject(wrappedValue: viewModel)
    }

    // 5. Body
    var body: some View {
        // ...
    }

    // 6. Private Methods
    private func handleAction() {
        // ...
    }
}

// 7. Extensions
extension ContentView {
    // Additional functionality
}

// 8. Previews
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView(viewModel: ContentViewModel())
    }
}
```

## Next Steps

Once you have completed the setup:

1. Read the [ARCHITECTURE.md](./ARCHITECTURE.md) document
2. Review the [CONTRIBUTING.md](../CONTRIBUTING.md) guidelines
3. Check the [GitHub Issues](https://github.com/activist-org/activist-iOS/issues) for good first issues
4. Join the conversation and introduce yourself!

---

**Happy Coding! 🚀**

For questions or feedback, please open an issue or reach out to the maintainers.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** activist-org team
