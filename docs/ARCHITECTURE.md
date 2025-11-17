# activist-iOS Architecture Documentation

## Overview

This document outlines the proposed technical architecture for the activist-iOS application, a native iOS and iPadOS client for the activist.org platform.

## Project Status

**Current Phase:** Pre-Development / Planning
**Last Updated:** 2025-11-17

The activist-iOS repository is currently an initialized shell awaiting implementation. This document serves as a blueprint for future development.

## Technical Stack

### Platform Requirements

- **Minimum iOS Version:** iOS 14.0+
- **Minimum iPadOS Version:** iPadOS 14.0+
- **Supported Devices:** iPhone, iPad
- **Target Swift Version:** Swift 5.9+
- **Xcode Version:** Xcode 14.0+

### Core Technologies

1. **UI Framework:** SwiftUI
   - Modern declarative UI framework
   - Native iOS/iPadOS components
   - Built-in accessibility support
   - Dark mode support out of the box

2. **Dependency Management:** Swift Package Manager (SPM)
   - Native to Xcode and Swift
   - No external tooling required
   - Integrated with Xcode Cloud
   - Version-controlled Package.swift

3. **Networking:** URLSession + Combine
   - Native Apple frameworks
   - Reactive programming with Combine
   - Async/await support in modern Swift

4. **Data Persistence:** Core Data + CloudKit (optional)
   - Core Data for local storage
   - CloudKit for optional cloud sync
   - NSPersistentContainer for stack management

## Proposed Architecture Pattern

### MVVM + Clean Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   SwiftUI    │  │  ViewModels  │  │   Routers    │ │
│  │    Views     │←→│   (State)    │  │ (Navigation) │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────┐
│                     Domain Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │  Use Cases   │  │   Entities   │  │ Repositories │ │
│  │ (Business    │  │   (Models)   │  │ (Protocols)  │ │
│  │   Logic)     │  │              │  │              │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────┐
│                      Data Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Network    │  │     Cache    │  │   Database   │ │
│  │   Service    │  │   Service    │  │   Service    │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Layer Responsibilities

#### Presentation Layer
- **Views (SwiftUI):** UI components, user interaction
- **ViewModels:** State management, view logic, formatting
- **Coordinators/Routers:** Navigation flow management

#### Domain Layer
- **Use Cases:** Business logic, validation, orchestration
- **Entities:** Core business models (platform-agnostic)
- **Repository Protocols:** Data access interfaces

#### Data Layer
- **Repositories (Implementations):** Concrete data access
- **Network Service:** API communication
- **Cache Service:** In-memory and disk caching
- **Database Service:** Core Data persistence

## Project Structure

```
activist-iOS/
├── activist/
│   ├── App/
│   │   ├── activistApp.swift           # App entry point
│   │   ├── AppDelegate.swift           # Legacy lifecycle (if needed)
│   │   └── SceneDelegate.swift         # Scene lifecycle (if needed)
│   │
│   ├── Core/
│   │   ├── Network/
│   │   │   ├── NetworkService.swift
│   │   │   ├── APIEndpoint.swift
│   │   │   ├── HTTPMethod.swift
│   │   │   └── NetworkError.swift
│   │   │
│   │   ├── Persistence/
│   │   │   ├── CoreDataStack.swift
│   │   │   ├── PersistenceService.swift
│   │   │   └── activist.xcdatamodeld
│   │   │
│   │   ├── Cache/
│   │   │   ├── CacheService.swift
│   │   │   └── ImageCache.swift
│   │   │
│   │   └── DependencyInjection/
│   │       ├── DIContainer.swift
│   │       └── ServiceFactory.swift
│   │
│   ├── Domain/
│   │   ├── Entities/
│   │   │   ├── User.swift
│   │   │   ├── Organization.swift
│   │   │   ├── Event.swift
│   │   │   └── Campaign.swift
│   │   │
│   │   ├── UseCases/
│   │   │   ├── Auth/
│   │   │   │   ├── LoginUseCase.swift
│   │   │   │   └── RegisterUseCase.swift
│   │   │   ├── Organizations/
│   │   │   │   ├── FetchOrganizationsUseCase.swift
│   │   │   │   └── JoinOrganizationUseCase.swift
│   │   │   └── Events/
│   │   │       ├── FetchEventsUseCase.swift
│   │   │       └── RSVPEventUseCase.swift
│   │   │
│   │   └── Repositories/
│   │       ├── UserRepositoryProtocol.swift
│   │       ├── OrganizationRepositoryProtocol.swift
│   │       └── EventRepositoryProtocol.swift
│   │
│   ├── Data/
│   │   ├── Repositories/
│   │   │   ├── UserRepository.swift
│   │   │   ├── OrganizationRepository.swift
│   │   │   └── EventRepository.swift
│   │   │
│   │   ├── Network/
│   │   │   ├── DTOs/
│   │   │   │   ├── UserDTO.swift
│   │   │   │   ├── OrganizationDTO.swift
│   │   │   │   └── EventDTO.swift
│   │   │   └── Mappers/
│   │   │       ├── UserMapper.swift
│   │   │       ├── OrganizationMapper.swift
│   │   │       └── EventMapper.swift
│   │   │
│   │   └── Local/
│   │       └── CoreDataEntities/
│   │           ├── UserEntity+CoreDataClass.swift
│   │           └── OrganizationEntity+CoreDataClass.swift
│   │
│   ├── Presentation/
│   │   ├── Scenes/
│   │   │   ├── Authentication/
│   │   │   │   ├── Login/
│   │   │   │   │   ├── LoginView.swift
│   │   │   │   │   └── LoginViewModel.swift
│   │   │   │   └── Register/
│   │   │   │       ├── RegisterView.swift
│   │   │   │       └── RegisterViewModel.swift
│   │   │   │
│   │   │   ├── Organizations/
│   │   │   │   ├── List/
│   │   │   │   │   ├── OrganizationsListView.swift
│   │   │   │   │   └── OrganizationsListViewModel.swift
│   │   │   │   └── Detail/
│   │   │   │       ├── OrganizationDetailView.swift
│   │   │   │       └── OrganizationDetailViewModel.swift
│   │   │   │
│   │   │   ├── Events/
│   │   │   │   ├── List/
│   │   │   │   └── Detail/
│   │   │   │
│   │   │   └── Profile/
│   │   │       ├── ProfileView.swift
│   │   │       └── ProfileViewModel.swift
│   │   │
│   │   ├── Components/
│   │   │   ├── Buttons/
│   │   │   ├── Cards/
│   │   │   ├── Forms/
│   │   │   └── Loading/
│   │   │
│   │   └── Navigation/
│   │       ├── AppCoordinator.swift
│   │       ├── TabBarView.swift
│   │       └── NavigationRouter.swift
│   │
│   ├── Resources/
│   │   ├── Assets.xcassets/
│   │   ├── Localizations/
│   │   │   ├── en.lproj/
│   │   │   ├── de.lproj/
│   │   │   ├── es.lproj/
│   │   │   └── fr.lproj/
│   │   └── Fonts/
│   │
│   └── Supporting Files/
│       ├── Info.plist
│       └── activist.entitlements
│
├── activistTests/
│   ├── Domain/
│   │   └── UseCases/
│   ├── Data/
│   │   └── Repositories/
│   ├── Presentation/
│   │   └── ViewModels/
│   └── Mocks/
│
├── activistUITests/
│   ├── Screenshots/
│   └── Flows/
│
└── Package.swift                       # SPM dependencies
```

## API Integration

### Backend Communication

The iOS app will communicate with the activist.org backend API.

**Base URL:** `https://api.activist.org/v1/` (placeholder)

### API Client Design

```swift
protocol APIClient {
    func request<T: Decodable>(
        endpoint: APIEndpoint,
        method: HTTPMethod,
        parameters: [String: Any]?,
        headers: [String: String]?
    ) async throws -> T
}
```

### Authentication Flow

1. **OAuth 2.0 / JWT-based authentication**
2. Store tokens securely in Keychain
3. Automatic token refresh
4. Biometric authentication (Face ID/Touch ID) for app unlock

### Offline Support

- Cache API responses locally
- Queue mutations for later sync
- Optimistic UI updates
- Conflict resolution strategies

## Data Models

### Core Entities

```swift
// User
struct User: Identifiable, Codable {
    let id: UUID
    let username: String
    let email: String
    let profileImageURL: URL?
    let bio: String?
    let organizations: [Organization]
    let createdAt: Date
}

// Organization
struct Organization: Identifiable, Codable {
    let id: UUID
    let name: String
    let description: String
    let imageURL: URL?
    let memberCount: Int
    let events: [Event]
    let tags: [String]
}

// Event
struct Event: Identifiable, Codable {
    let id: UUID
    let title: String
    let description: String
    let startDate: Date
    let endDate: Date
    let location: Location
    let organization: Organization
    let attendees: [User]
}
```

## Navigation Architecture

### Tab-Based Root Navigation

```
TabView
├── Home / Discover
├── Organizations
├── Events
├── My Activity
└── Profile
```

### Deep Linking Support

Support for universal links:
- `activist.org/organizations/:id`
- `activist.org/events/:id`
- `activist.org/users/:username`

## State Management

### Approach: Combine + ObservableObject

```swift
class OrganizationsListViewModel: ObservableObject {
    @Published var organizations: [Organization] = []
    @Published var isLoading: Bool = false
    @Published var error: Error?

    private let fetchOrganizationsUseCase: FetchOrganizationsUseCase
    private var cancellables = Set<AnyCancellable>()

    func loadOrganizations() {
        isLoading = true

        Task {
            do {
                let orgs = try await fetchOrganizationsUseCase.execute()
                await MainActor.run {
                    self.organizations = orgs
                    self.isLoading = false
                }
            } catch {
                await MainActor.run {
                    self.error = error
                    self.isLoading = false
                }
            }
        }
    }
}
```

## Testing Strategy

### Unit Tests
- ViewModels (business logic)
- Use Cases
- Repositories
- Mappers and DTOs
- Utilities

### Integration Tests
- API integration
- Core Data operations
- Cache operations

### UI Tests
- Critical user flows
- Accessibility validation
- Snapshot testing

### Code Coverage Target
- Minimum: 70%
- Goal: 85%+

## Dependency Management

### Swift Package Manager Dependencies (Proposed)

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/Alamofire/Alamofire.git", from: "5.8.0"),
    .package(url: "https://github.com/onevcat/Kingfisher.git", from: "7.10.0"),
    .package(url: "https://github.com/SwiftyJSON/SwiftyJSON.git", from: "5.0.1"),
]
```

**Or use native solutions only:**
- URLSession (no Alamofire)
- AsyncImage (no Kingfisher)
- Codable (no SwiftyJSON)

## Security Considerations

### Data Security
- Keychain for sensitive data (tokens, credentials)
- Certificate pinning for API requests
- Data encryption at rest (Core Data encryption)

### Code Security
- No hardcoded secrets
- Use environment-based configuration
- Obfuscation of sensitive strings

### Privacy
- Request minimum permissions
- Clear privacy policy
- GDPR compliance
- User data export/deletion features

## Accessibility

### Standards
- WCAG 2.1 Level AA compliance
- VoiceOver optimization
- Dynamic Type support
- High contrast mode support
- Haptic feedback

## Localization

### Supported Languages (Initial)
- English (en)
- German (de)
- Spanish (es)
- French (fr)

### Implementation
- Use `Localizable.strings`
- NSLocalizedString for all user-facing text
- Locale-aware date/number formatting

## Performance Targets

### Launch Time
- Cold start: < 2 seconds
- Warm start: < 1 second

### Memory
- Background: < 50 MB
- Active use: < 200 MB

### Network
- Minimize API calls
- Implement pagination
- Image optimization and caching

## CI/CD Pipeline

### GitHub Actions Workflows

1. **Build & Test**
   - Run on every PR
   - Execute unit tests
   - Generate code coverage

2. **Lint & Format**
   - SwiftLint checks
   - SwiftFormat validation

3. **UI Tests**
   - Run on main branch
   - Screenshot comparison

4. **Release**
   - TestFlight deployment
   - App Store submission automation

## Monitoring & Analytics

### Crash Reporting
- Use Apple's built-in crash reporting
- Or: Firebase Crashlytics

### Analytics
- Privacy-focused analytics
- User flow tracking
- Feature usage metrics
- Performance monitoring

## Future Considerations

### Features for Future Versions
- Push notifications
- Widget support (iOS 14+)
- Apple Watch companion app
- Siri shortcuts
- Share extensions
- Today extensions

### Technical Debt Prevention
- Regular dependency updates
- Periodic architecture reviews
- Code quality metrics tracking
- Technical debt backlog

## References

- [activist Main Repository](https://github.com/activist-org/activist)
- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Swift API Design Guidelines](https://www.swift.org/documentation/api-design-guidelines/)

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** activist-org team
