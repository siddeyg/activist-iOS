# activist-iOS Project Roadmap

## Overview

This roadmap outlines the planned development phases for the activist-iOS application. It serves as a living document and will be updated as the project progresses.

**Last Updated:** 2025-11-17
**Status:** Planning Phase

## Vision

To create a native, high-performance iOS and iPadOS application that brings the activist.org platform to Apple mobile users, enabling seamless activism and community organizing on the go.

## Project Phases

### Phase 0: Foundation (Current Phase)
**Status:** In Progress
**Timeline:** Q4 2025 - Q1 2026
**Goal:** Establish project infrastructure and technical foundation

#### Deliverables
- [x] Repository initialization
- [x] Governance documents (CODE_OF_CONDUCT, CONTRIBUTING)
- [x] License selection (AGPL-3.0)
- [ ] Project structure documentation
- [ ] Technical architecture documentation
- [ ] Developer setup guide
- [ ] Xcode project initialization
- [ ] CI/CD pipeline setup
- [ ] Code quality tools configuration

#### Success Criteria
- Repository has complete documentation
- Contributors can clone and build the project
- Automated testing pipeline is functional
- Code style and quality gates are enforced

---

### Phase 1: Core Infrastructure
**Status:** Planned
**Timeline:** Q1 2026 - Q2 2026
**Goal:** Build the foundational technical components

#### Objectives

##### 1.1 Project Setup
- [ ] Create Xcode project with proper configuration
- [ ] Set up Swift Package Manager dependencies
- [ ] Configure build schemes (Debug, Release, Staging)
- [ ] Implement code signing and provisioning
- [ ] Set up SwiftLint and SwiftFormat
- [ ] Create GitHub Actions workflows

##### 1.2 Networking Layer
- [ ] Implement base networking service
- [ ] Create API client with URLSession
- [ ] Add request/response models (DTOs)
- [ ] Implement error handling
- [ ] Add request/response logging
- [ ] Unit tests for networking (>80% coverage)

##### 1.3 Data Persistence
- [ ] Set up Core Data stack
- [ ] Define data models and relationships
- [ ] Implement repository pattern
- [ ] Add caching layer
- [ ] Create database migration strategy
- [ ] Unit tests for persistence layer

##### 1.4 Authentication System
- [ ] Implement secure token storage (Keychain)
- [ ] Create authentication flow (login/register)
- [ ] Add OAuth 2.0 / JWT support
- [ ] Implement token refresh mechanism
- [ ] Add biometric authentication (Face ID/Touch ID)
- [ ] Handle session management

##### 1.5 Base UI Components
- [ ] Design system foundation (colors, typography, spacing)
- [ ] Reusable SwiftUI components
- [ ] Navigation infrastructure
- [ ] Tab bar structure
- [ ] Loading and error states
- [ ] Accessibility support

#### Success Criteria
- App can authenticate with backend
- Data can be fetched, cached, and persisted
- Navigation flows between screens
- All components are unit tested
- UI components follow design system

---

### Phase 2: Core Features (MVP)
**Status:** Planned
**Timeline:** Q2 2026 - Q3 2026
**Goal:** Implement minimum viable product features

#### Features

##### 2.1 User Authentication & Profile
- [ ] Login screen
- [ ] Registration screen
- [ ] Password reset flow
- [ ] User profile view
- [ ] Profile editing
- [ ] Avatar upload
- [ ] Settings screen
- [ ] Logout functionality

##### 2.2 Organizations
- [ ] Organizations list view
- [ ] Organization detail view
- [ ] Organization search
- [ ] Organization filtering by category/tags
- [ ] Join/leave organization
- [ ] Organization members list
- [ ] Follow/unfollow organizations

##### 2.3 Events
- [ ] Events list view (upcoming/past)
- [ ] Event detail view
- [ ] Event calendar view
- [ ] RSVP functionality
- [ ] Event search and filters
- [ ] Add event to device calendar
- [ ] Event location map integration

##### 2.4 Discovery & Feed
- [ ] Home feed with recommended content
- [ ] Trending organizations
- [ ] Trending events
- [ ] Category browsing
- [ ] Location-based discovery

##### 2.5 Offline Support
- [ ] Cache API responses
- [ ] Offline data access
- [ ] Queue mutations for sync
- [ ] Sync status indicators
- [ ] Conflict resolution

#### Success Criteria
- Users can browse organizations and events
- Users can join organizations
- Users can RSVP to events
- Core features work offline
- App performance meets targets (<2s launch)

---

### Phase 3: Enhanced Features
**Status:** Planned
**Timeline:** Q3 2026 - Q4 2026
**Goal:** Add advanced features and polish

#### Features

##### 3.1 Social & Engagement
- [ ] User-to-user messaging
- [ ] Organization discussions/forums
- [ ] Event comments and discussions
- [ ] Share content externally
- [ ] Invite friends to organizations/events
- [ ] Activity feed

##### 3.2 Notifications
- [ ] Push notification infrastructure
- [ ] Event reminders
- [ ] Organization updates
- [ ] Message notifications
- [ ] Notification preferences
- [ ] In-app notification center

##### 3.3 Media & Content
- [ ] Image gallery for organizations
- [ ] Event photo uploads
- [ ] Video content support
- [ ] Document attachments
- [ ] Rich text editor for posts

##### 3.4 Advanced Search
- [ ] Full-text search
- [ ] Advanced filters
- [ ] Search history
- [ ] Saved searches
- [ ] Location-based search with radius

##### 3.5 iPad Optimization
- [ ] Split-view layouts
- [ ] Multi-column views
- [ ] Keyboard shortcuts
- [ ] Drag and drop support
- [ ] iPadOS-specific navigation

#### Success Criteria
- Push notifications are reliable
- Social features drive engagement
- iPad experience is optimized
- User retention improves

---

### Phase 4: Platform Expansion
**Status:** Future
**Timeline:** Q1 2027 - Q2 2027
**Goal:** Expand to other Apple platforms

#### Objectives

##### 4.1 Apple Watch App
- [ ] Companion watch app
- [ ] Event reminders on watch
- [ ] Quick RSVP functionality
- [ ] Organization notifications
- [ ] Complication support

##### 4.2 Widgets
- [ ] Home screen widgets (iOS 14+)
- [ ] Lock screen widgets (iOS 16+)
- [ ] Upcoming events widget
- [ ] Organization updates widget
- [ ] Interactive widgets (iOS 17+)

##### 4.3 Siri Shortcuts
- [ ] "Find events near me"
- [ ] "Show my organizations"
- [ ] "RSVP to [event]"
- [ ] Custom voice commands
- [ ] Shortcuts app integration

##### 4.4 Share Extensions
- [ ] Share to activist from other apps
- [ ] Share events/organizations externally
- [ ] Quick post creation
- [ ] Share with specific organizations

#### Success Criteria
- Watch app provides value-add
- Widgets increase daily engagement
- Siri integration is seamless
- Share extensions are functional

---

### Phase 5: Advanced Features & Scale
**Status:** Future
**Timeline:** Q3 2027+
**Goal:** Advanced capabilities and optimization

#### Features

##### 5.1 Advanced Analytics
- [ ] Personal impact dashboard
- [ ] Organization analytics (for admins)
- [ ] Event attendance tracking
- [ ] Engagement metrics
- [ ] Goal tracking

##### 5.2 Gamification
- [ ] Achievement system
- [ ] Badges and rewards
- [ ] Leaderboards (optional)
- [ ] Participation milestones
- [ ] Streak tracking

##### 5.3 AR Features
- [ ] AR event venue previews
- [ ] AR protest/march visualization
- [ ] AR information overlays
- [ ] Location-based AR content

##### 5.4 Advanced Accessibility
- [ ] Sign language support
- [ ] Enhanced screen reader optimization
- [ ] Motor accessibility improvements
- [ ] Cognitive accessibility features

##### 5.5 Performance & Scale
- [ ] Advanced caching strategies
- [ ] Image optimization
- [ ] Lazy loading optimizations
- [ ] Background refresh optimization
- [ ] Reduce app size

#### Success Criteria
- App handles 100k+ users smoothly
- Advanced features differentiate from competitors
- Accessibility exceeds standards
- App size remains reasonable (<50MB)

---

## Technical Milestones

### Testing & Quality

| Phase | Unit Test Coverage | UI Test Coverage | Performance |
|-------|-------------------|------------------|-------------|
| Phase 1 | 80%+ | N/A | N/A |
| Phase 2 | 85%+ | 50%+ | <2s cold start |
| Phase 3 | 85%+ | 60%+ | <1.5s cold start |
| Phase 4 | 85%+ | 70%+ | <1.5s cold start |
| Phase 5 | 90%+ | 75%+ | <1s cold start |

### Platform Support

| Phase | Min iOS Version | Devices |
|-------|----------------|---------|
| Phase 1-2 | iOS 14.0+ | iPhone |
| Phase 3 | iOS 14.0+ | iPhone, iPad |
| Phase 4 | iOS 14.0+ | iPhone, iPad, Watch |
| Phase 5 | iOS 15.0+ | iPhone, iPad, Watch |

---

## Release Strategy

### Beta Testing

#### Internal Testing (Phase 2)
- Team members and contributors
- Ad-hoc distribution via Xcode
- Focus: Core functionality validation

#### External Beta (Phase 3)
- TestFlight with 100+ testers
- 4-6 week beta period
- Focus: Bug fixing and UX refinement

#### Public Beta (Phase 4)
- TestFlight public link
- Open to activist.org community
- Focus: Scale testing and feedback

### App Store Releases

#### Version 1.0 (MVP)
- End of Phase 2
- Core features only
- Initial App Store submission

#### Version 1.5
- End of Phase 3
- Enhanced features
- Performance improvements

#### Version 2.0
- End of Phase 4
- Multi-platform support
- Major feature additions

---

## Community Milestones

### Contributor Growth

- **Phase 1:** 5-10 active contributors
- **Phase 2:** 15-25 active contributors
- **Phase 3:** 30-50 active contributors
- **Phase 4+:** 50+ active contributors

### Documentation

- **Phase 1:** Complete technical documentation
- **Phase 2:** API documentation, user guides
- **Phase 3:** Video tutorials, onboarding materials
- **Phase 4+:** Comprehensive wiki, contributor courses

---

## Dependencies & Risks

### Critical Dependencies

1. **activist.org API**: Backend API must be stable and documented
2. **Design Assets**: UI/UX designs and brand guidelines needed
3. **Apple Developer Account**: Required for App Store distribution
4. **Contributor Availability**: Open-source project depends on volunteer time

### Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| API changes | High | Version API, maintain backward compatibility |
| Low contributor count | High | Active recruitment, good documentation |
| Apple policy changes | Medium | Stay updated, maintain flexibility |
| Performance issues | Medium | Early profiling, performance budgets |
| Security vulnerabilities | High | Regular security audits, dependency updates |

---

## Success Metrics

### Phase 2 (MVP)
- [ ] 100+ TestFlight beta testers
- [ ] 500+ downloads in first month
- [ ] <5% crash rate
- [ ] 4.0+ App Store rating

### Phase 3 (Enhanced)
- [ ] 5,000+ active users
- [ ] 50+ daily active contributors to codebase
- [ ] <2% crash rate
- [ ] 4.5+ App Store rating

### Phase 4 (Platform Expansion)
- [ ] 20,000+ active users
- [ ] Featured in App Store
- [ ] 10+ platform integrations
- [ ] <1% crash rate

---

## How to Contribute

We're looking for contributors with skills in:

- **Swift/SwiftUI Development**
- **iOS UI/UX Design**
- **Backend/API Integration**
- **Testing & QA**
- **Documentation Writing**
- **DevOps & CI/CD**
- **Accessibility Expertise**

See [CONTRIBUTING.md](../CONTRIBUTING.md) for details on how to get involved.

---

## Changelog

| Date | Version | Changes |
|------|---------|---------|
| 2025-11-17 | 1.0 | Initial roadmap created |

---

## Feedback

This roadmap is a living document. Have suggestions or want to propose changes?

- Open an [issue](https://github.com/activist-org/activist-iOS/issues)
- Start a [discussion](https://github.com/activist-org/activist-iOS/discussions)
- Submit a pull request with proposed changes

---

**Let's build something impactful together! 🌍✊**

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** activist-org team
