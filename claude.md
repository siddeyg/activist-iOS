# activist-iOS: Claude AI Context

## Quick Project Summary

**Project:** activist-iOS
**Type:** Native iOS/iPadOS mobile application
**License:** AGPL-3.0
**Status:** Pre-development (planning phase)
**Organization:** activist-org
**Repository:** https://github.com/activist-org/activist-iOS

## What is This Project?

activist-iOS is a planned native iOS and iPadOS application for activist.org, a platform dedicated to supporting activism and community organizing. This repository was initialized in May 2021 but currently contains **no production code** - only governance documentation and planning materials.

## Current State (November 2025)

### What Exists
- ✅ Repository structure
- ✅ Governance documents (CODE_OF_CONDUCT.md, CONTRIBUTING.md)
- ✅ AGPL-3.0 license
- ✅ Basic .gitignore
- ✅ Comprehensive documentation (ARCHITECTURE.md, SETUP.md, ROADMAP.md, API_INTEGRATION.md)

### What Doesn't Exist Yet
- ❌ Xcode project files
- ❌ Swift source code
- ❌ UI/UX implementations
- ❌ Test suites
- ❌ CI/CD pipelines
- ❌ Dependency configuration

## Project Vision

Create a high-quality, accessible, native iOS application that brings the activist.org platform to Apple mobile users, enabling:
- Discovery of activist organizations
- Finding and attending events
- Community engagement and organizing
- Social impact and change

## Technology Stack (Planned)

- **Language:** Swift 5.9+
- **UI Framework:** SwiftUI
- **Architecture:** MVVM + Clean Architecture
- **Dependency Management:** Swift Package Manager
- **Minimum iOS Version:** iOS 14.0+
- **Platforms:** iPhone, iPad, (future: Apple Watch)

## Project Structure Overview

```
activist-iOS/
├── .github/                 # GitHub-specific files
│   ├── CODE_OF_CONDUCT.md  # Community guidelines
│   └── COC_CONTACT.md      # CoC contact info
├── docs/                    # Comprehensive documentation
│   ├── ARCHITECTURE.md     # Technical architecture
│   ├── SETUP.md            # Developer setup guide
│   ├── ROADMAP.md          # Project roadmap
│   └── API_INTEGRATION.md  # API integration guide
├── .gitignore              # Git ignore rules (needs expansion)
├── CONTRIBUTING.md         # Contribution guidelines
├── LICENSE.txt             # AGPL-3.0 license
├── README.md               # Project overview
└── claude.md               # This file (Claude context)
```

## Key Features (Planned)

### Phase 1: MVP
- User authentication (login/register)
- Organization browsing and discovery
- Event listing and RSVP
- User profiles
- Offline support

### Phase 2: Enhanced
- Social features (messaging, discussions)
- Push notifications
- Rich media support
- Advanced search
- iPad optimization

### Phase 3: Platform Expansion
- Apple Watch app
- Widgets (home screen, lock screen)
- Siri Shortcuts
- Share extensions

## Architecture Approach

The planned architecture follows Clean Architecture principles:

```
Presentation (SwiftUI Views + ViewModels)
    ↕
Domain (Use Cases + Business Logic)
    ↕
Data (Repositories + API Services)
```

**Key Principles:**
- Separation of concerns
- Dependency injection
- Protocol-oriented programming
- Reactive programming with Combine
- Async/await for asynchronous operations

## API Integration

The app will integrate with the activist.org backend API (endpoint TBD):
- RESTful API design
- JWT/OAuth 2.0 authentication
- Secure token storage in Keychain
- Offline-first approach with caching

## Development Workflow

### Getting Started (Future)
1. Clone the repository
2. Open Xcode project
3. Resolve Swift Package Manager dependencies
4. Build and run

### Code Quality
- SwiftLint for style enforcement
- SwiftFormat for automatic formatting
- Unit test coverage target: 85%+
- Accessibility compliance (WCAG 2.1 AA)

### Contribution Process
1. Fork the repository
2. Create feature branch
3. Implement changes with tests
4. Follow Conventional Commits
5. Submit pull request

## Important Context for Claude

### When Working on This Project:

1. **No Code Exists Yet**: This is a planning-phase project. Any code implementation would be starting from scratch.

2. **Documentation First**: Focus on clear, comprehensive documentation to guide future development.

3. **Community-Driven**: This is an open-source project relying on volunteer contributors.

4. **Accessibility Matters**: Accessibility should be a first-class concern, not an afterthought.

5. **Privacy-Focused**: User privacy and data security are paramount.

6. **AGPL-3.0 License**: All code must be compatible with this strong copyleft license.

### Common Tasks You Might Help With:

- **Documentation**: Improving or creating technical documentation
- **Architecture Planning**: Refining the technical architecture
- **Code Review**: Reviewing Swift code contributions (once development begins)
- **Testing Strategy**: Helping design test approaches
- **Accessibility**: Ensuring VoiceOver and accessibility compliance
- **Localization**: Supporting internationalization efforts
- **CI/CD**: Setting up GitHub Actions workflows
- **Code Generation**: Creating boilerplate code structures

### Files to Reference:

- **docs/ARCHITECTURE.md**: For technical architecture questions
- **docs/SETUP.md**: For development environment setup
- **docs/ROADMAP.md**: For project timeline and features
- **docs/API_INTEGRATION.md**: For backend API integration
- **CONTRIBUTING.md**: For contribution guidelines
- **.github/CODE_OF_CONDUCT.md**: For community standards

### Known Issues and Gaps:

1. **.gitignore is incomplete** - needs iOS-specific entries
2. **No Xcode project exists** - needs initialization
3. **API endpoints are placeholders** - need coordination with backend team
4. **No design system** - needs UI/UX design work
5. **No CI/CD pipeline** - needs GitHub Actions setup
6. **Code style guide** - referenced in CONTRIBUTING.md but not documented

## Project Goals and Values

### Core Values:
- **Openness**: Open-source, transparent development
- **Accessibility**: Inclusive design for all users
- **Privacy**: Respect user data and privacy
- **Quality**: High code quality and reliability
- **Impact**: Enable real-world activism and change

### Success Metrics:
- Active user base on iOS platform
- Community engagement (organizations, events)
- Contributor growth and retention
- App Store rating and reviews
- Feature parity with web platform

## Related Projects

- **activist (main)**: https://github.com/activist-org/activist - The main web application
- **Organization**: https://github.com/activist-org - Parent organization

## Community

- **Twitter**: [@activist_org](https://twitter.com/activist_org)
- **Instagram**: [@activist_org](https://instagram.com/activist_org)
- **Issues**: [GitHub Issues](https://github.com/activist-org/activist-iOS/issues)
- **Discussions**: TBD

## Contact

- **CoC Contact**: Andrew Tavis McAllister (andrew@activist.org)
- **Issues/Questions**: Use GitHub Issues

## Development Phases

### Current: Phase 0 - Foundation
- Establishing documentation
- Planning architecture
- Setting up repository structure

### Next: Phase 1 - Core Infrastructure
- Xcode project creation
- Networking layer
- Authentication system
- Basic UI components

### Future: Phase 2+ - Feature Development
- MVP features
- Enhanced features
- Platform expansion

## Tips for Contributors

1. **Start Small**: Look for "good first issue" labels
2. **Ask Questions**: Use GitHub Discussions or Issues
3. **Follow Standards**: Adhere to Swift style guidelines
4. **Write Tests**: Maintain high test coverage
5. **Document**: Comment complex code, update docs
6. **Be Patient**: This is volunteer-driven, reviews take time
7. **Be Respectful**: Follow the Code of Conduct

## Quick Reference Commands

```bash
# Clone repository
git clone https://github.com/activist-org/activist-iOS.git

# Create feature branch
git checkout -b feature/my-feature

# Install dependencies (future)
# Dependencies auto-resolve in Xcode via SPM

# Run tests (future)
xcodebuild test -scheme activist

# Run linter (future)
swiftlint

# Format code (future)
swiftformat .
```

## File Locations Quick Reference

| Purpose | Location |
|---------|----------|
| Architecture docs | `docs/ARCHITECTURE.md` |
| Setup guide | `docs/SETUP.md` |
| Project roadmap | `docs/ROADMAP.md` |
| API integration | `docs/API_INTEGRATION.md` |
| Contributing guide | `CONTRIBUTING.md` |
| Code of Conduct | `.github/CODE_OF_CONDUCT.md` |
| License | `LICENSE.txt` |
| Git ignore | `.gitignore` |

## Recent Changes

- **2025-11-17**: Comprehensive documentation added (ARCHITECTURE, SETUP, ROADMAP, API_INTEGRATION)
- **2023-03-16**: Fixed GitHub organization banner route
- **2022-06-29**: Added Swift badge to README
- **2022-02-03**: Updated to iOS project designation
- **2021-05-27**: Added governance documents
- **2021-05-26**: Repository initialized

## For Future Claude Instances

This project is in its **early planning stages**. When you encounter this repository:

1. **Check the current state** - Has an Xcode project been created yet?
2. **Review recent commits** - What progress has been made?
3. **Read the documentation** - Especially ARCHITECTURE.md and ROADMAP.md
4. **Look at open issues** - What's the current focus?
5. **Respect the vision** - Stay aligned with the architectural plans
6. **Be helpful** - Contributors are volunteers, be patient and supportive

## Summary

activist-iOS is an ambitious open-source project to bring activist.org to iOS and iPadOS. While the repository exists and has excellent governance and planning documentation, actual development has not yet begun. The project welcomes contributors who are passionate about activism, social change, and building high-quality iOS applications.

**Key Takeaway**: This is a well-documented, well-planned project waiting for implementation. Contributors have a clear roadmap and architecture to follow, making it an ideal project for those wanting to contribute to meaningful open-source work in the iOS ecosystem.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintained by:** activist-org team and community
**Claude Context:** This file helps AI assistants understand the project quickly
