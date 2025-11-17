# API Integration Guide

## Overview

This document describes how the activist-iOS app integrates with the activist.org backend API.

**Status:** Planning / Specification
**Last Updated:** 2025-11-17

## API Endpoints

### Base URL

```
Production:  https://api.activist.org/v1
Staging:     https://staging-api.activist.org/v1
Development: https://dev-api.activist.org/v1
```

**Note:** These URLs are placeholders and should be updated based on the actual activist.org backend deployment.

## Authentication

### OAuth 2.0 / JWT Authentication

The app uses token-based authentication to secure API requests.

#### Authentication Flow

```
┌─────────┐                ┌─────────┐                ┌─────────┐
│  User   │                │   App   │                │   API   │
└────┬────┘                └────┬────┘                └────┬────┘
     │                          │                          │
     │  1. Enter Credentials    │                          │
     ├─────────────────────────>│                          │
     │                          │                          │
     │                          │  2. POST /auth/login     │
     │                          ├─────────────────────────>│
     │                          │                          │
     │                          │  3. Access + Refresh     │
     │                          │     Tokens               │
     │                          │<─────────────────────────┤
     │                          │                          │
     │                          │  4. Store in Keychain    │
     │                          │                          │
     │  5. Show Home Screen     │                          │
     │<─────────────────────────┤                          │
     │                          │                          │
     │  6. User Action          │                          │
     ├─────────────────────────>│                          │
     │                          │                          │
     │                          │  7. API Request          │
     │                          │     + Access Token       │
     │                          ├─────────────────────────>│
     │                          │                          │
     │                          │  8. Response Data        │
     │                          │<─────────────────────────┤
     │                          │                          │
```

#### Token Storage

Tokens are stored securely in the iOS Keychain:

```swift
// KeychainService.swift
class KeychainService {
    func saveToken(_ token: String, for key: String) throws {
        let data = Data(token.utf8)
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecValueData as String: data
        ]

        SecItemDelete(query as CFDictionary)
        let status = SecItemAdd(query as CFDictionary, nil)

        guard status == errSecSuccess else {
            throw KeychainError.saveFailed
        }
    }

    func getToken(for key: String) throws -> String {
        let query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrAccount as String: key,
            kSecReturnData as String: true
        ]

        var result: AnyObject?
        let status = SecItemCopyMatching(query as CFDictionary, &result)

        guard status == errSecSuccess,
              let data = result as? Data,
              let token = String(data: data, encoding: .utf8) else {
            throw KeychainError.notFound
        }

        return token
    }
}
```

### Endpoints

#### POST /auth/login
Authenticate user and receive tokens.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "uuid-here",
    "email": "user@example.com",
    "username": "activist123"
  }
}
```

#### POST /auth/register
Create a new user account.

**Request:**
```json
{
  "email": "newuser@example.com",
  "username": "newactivist",
  "password": "securePassword123",
  "confirm_password": "securePassword123"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "uuid-here",
    "email": "newuser@example.com",
    "username": "newactivist"
  }
}
```

#### POST /auth/refresh
Refresh access token using refresh token.

**Request:**
```json
{
  "refresh_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

#### POST /auth/logout
Invalidate user tokens.

**Request:**
```
Headers:
  Authorization: Bearer {access_token}
```

**Response:**
```json
{
  "message": "Successfully logged out"
}
```

## Core Entities

### Users

#### GET /users/me
Get current user profile.

**Response:**
```json
{
  "id": "uuid-here",
  "username": "activist123",
  "email": "user@example.com",
  "display_name": "John Activist",
  "bio": "Passionate about climate change",
  "profile_image_url": "https://cdn.activist.org/users/uuid/profile.jpg",
  "location": {
    "city": "Berlin",
    "country": "Germany"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "organizations": ["org-uuid-1", "org-uuid-2"],
  "events_attending": ["event-uuid-1"]
}
```

#### PATCH /users/me
Update current user profile.

**Request:**
```json
{
  "display_name": "Jane Activist",
  "bio": "Fighting for social justice",
  "location": {
    "city": "Munich",
    "country": "Germany"
  }
}
```

### Organizations

#### GET /organizations
List all organizations with pagination.

**Query Parameters:**
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)
- `category`: Filter by category
- `location`: Filter by location
- `search`: Search query

**Response:**
```json
{
  "data": [
    {
      "id": "org-uuid-1",
      "name": "Climate Action Network",
      "slug": "climate-action-network",
      "description": "Global network fighting climate change",
      "logo_url": "https://cdn.activist.org/orgs/uuid/logo.jpg",
      "banner_url": "https://cdn.activist.org/orgs/uuid/banner.jpg",
      "website": "https://climateaction.org",
      "categories": ["environment", "climate"],
      "location": {
        "city": "Berlin",
        "country": "Germany"
      },
      "member_count": 1547,
      "event_count": 23,
      "created_at": "2023-06-10T12:00:00Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 10,
    "total_items": 200,
    "items_per_page": 20
  }
}
```

#### GET /organizations/{id}
Get organization details.

**Response:**
```json
{
  "id": "org-uuid-1",
  "name": "Climate Action Network",
  "slug": "climate-action-network",
  "description": "Global network fighting climate change",
  "long_description": "Full markdown description...",
  "logo_url": "https://cdn.activist.org/orgs/uuid/logo.jpg",
  "banner_url": "https://cdn.activist.org/orgs/uuid/banner.jpg",
  "website": "https://climateaction.org",
  "email": "contact@climateaction.org",
  "social_links": {
    "twitter": "https://twitter.com/climateaction",
    "instagram": "https://instagram.com/climateaction"
  },
  "categories": ["environment", "climate"],
  "tags": ["sustainability", "activism", "youth"],
  "location": {
    "city": "Berlin",
    "country": "Germany",
    "coordinates": {
      "latitude": 52.5200,
      "longitude": 13.4050
    }
  },
  "member_count": 1547,
  "event_count": 23,
  "admins": ["user-uuid-1", "user-uuid-2"],
  "created_at": "2023-06-10T12:00:00Z",
  "updated_at": "2025-11-15T08:20:00Z"
}
```

#### POST /organizations/{id}/join
Join an organization.

**Response:**
```json
{
  "message": "Successfully joined organization",
  "membership": {
    "organization_id": "org-uuid-1",
    "user_id": "user-uuid",
    "joined_at": "2025-11-17T10:00:00Z",
    "role": "member"
  }
}
```

#### DELETE /organizations/{id}/leave
Leave an organization.

**Response:**
```json
{
  "message": "Successfully left organization"
}
```

### Events

#### GET /events
List events with filtering.

**Query Parameters:**
- `page`: Page number
- `limit`: Items per page
- `organization`: Filter by organization ID
- `start_date`: Filter events after this date
- `end_date`: Filter events before this date
- `location`: Filter by location
- `search`: Search query

**Response:**
```json
{
  "data": [
    {
      "id": "event-uuid-1",
      "title": "Climate Strike March",
      "slug": "climate-strike-march-2025",
      "description": "Join us for a peaceful march...",
      "start_date": "2025-12-01T14:00:00Z",
      "end_date": "2025-12-01T18:00:00Z",
      "location": {
        "name": "Brandenburg Gate",
        "address": "Pariser Platz, Berlin",
        "city": "Berlin",
        "country": "Germany",
        "coordinates": {
          "latitude": 52.5163,
          "longitude": 13.3777
        }
      },
      "image_url": "https://cdn.activist.org/events/uuid/image.jpg",
      "organization": {
        "id": "org-uuid-1",
        "name": "Climate Action Network",
        "logo_url": "https://cdn.activist.org/orgs/uuid/logo.jpg"
      },
      "attendee_count": 234,
      "capacity": 1000,
      "tags": ["climate", "protest", "march"],
      "created_at": "2025-10-15T09:00:00Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 5,
    "total_items": 100,
    "items_per_page": 20
  }
}
```

#### GET /events/{id}
Get event details.

**Response:**
```json
{
  "id": "event-uuid-1",
  "title": "Climate Strike March",
  "slug": "climate-strike-march-2025",
  "description": "Join us for a peaceful march for climate action",
  "long_description": "Full markdown description...",
  "start_date": "2025-12-01T14:00:00Z",
  "end_date": "2025-12-01T18:00:00Z",
  "location": {
    "name": "Brandenburg Gate",
    "address": "Pariser Platz, Berlin",
    "city": "Berlin",
    "country": "Germany",
    "coordinates": {
      "latitude": 52.5163,
      "longitude": 13.3777
    }
  },
  "images": [
    "https://cdn.activist.org/events/uuid/image1.jpg",
    "https://cdn.activist.org/events/uuid/image2.jpg"
  ],
  "organization": {
    "id": "org-uuid-1",
    "name": "Climate Action Network",
    "logo_url": "https://cdn.activist.org/orgs/uuid/logo.jpg"
  },
  "attendee_count": 234,
  "capacity": 1000,
  "attendees": ["user-uuid-1", "user-uuid-2"],
  "tags": ["climate", "protest", "march"],
  "created_at": "2025-10-15T09:00:00Z",
  "updated_at": "2025-11-10T12:30:00Z"
}
```

#### POST /events/{id}/rsvp
RSVP to an event.

**Response:**
```json
{
  "message": "Successfully RSVP'd to event",
  "rsvp": {
    "event_id": "event-uuid-1",
    "user_id": "user-uuid",
    "rsvp_at": "2025-11-17T10:00:00Z",
    "status": "attending"
  }
}
```

#### DELETE /events/{id}/rsvp
Cancel RSVP to an event.

**Response:**
```json
{
  "message": "Successfully cancelled RSVP"
}
```

## Network Service Implementation

### Base Network Service

```swift
// NetworkService.swift
import Foundation
import Combine

protocol NetworkService {
    func request<T: Decodable>(
        endpoint: APIEndpoint,
        method: HTTPMethod,
        parameters: [String: Any]?,
        headers: [String: String]?
    ) async throws -> T
}

class DefaultNetworkService: NetworkService {
    private let baseURL: URL
    private let session: URLSession
    private let tokenManager: TokenManager

    init(
        baseURL: URL,
        session: URLSession = .shared,
        tokenManager: TokenManager
    ) {
        self.baseURL = baseURL
        self.session = session
        self.tokenManager = tokenManager
    }

    func request<T: Decodable>(
        endpoint: APIEndpoint,
        method: HTTPMethod,
        parameters: [String: Any]? = nil,
        headers: [String: String]? = nil
    ) async throws -> T {
        var request = try buildRequest(
            endpoint: endpoint,
            method: method,
            parameters: parameters,
            headers: headers
        )

        // Add auth token if available
        if let token = try? await tokenManager.getAccessToken() {
            request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
        }

        let (data, response) = try await session.data(for: request)

        guard let httpResponse = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }

        // Handle 401 - token expired
        if httpResponse.statusCode == 401 {
            try await tokenManager.refreshToken()
            return try await self.request(
                endpoint: endpoint,
                method: method,
                parameters: parameters,
                headers: headers
            )
        }

        guard (200...299).contains(httpResponse.statusCode) else {
            throw NetworkError.httpError(httpResponse.statusCode)
        }

        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        decoder.keyDecodingStrategy = .convertFromSnakeCase

        do {
            return try decoder.decode(T.self, from: data)
        } catch {
            throw NetworkError.decodingError(error)
        }
    }

    private func buildRequest(
        endpoint: APIEndpoint,
        method: HTTPMethod,
        parameters: [String: Any]?,
        headers: [String: String]?
    ) throws -> URLRequest {
        let url = baseURL.appendingPathComponent(endpoint.path)
        var request = URLRequest(url: url)
        request.httpMethod = method.rawValue
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")

        // Add custom headers
        headers?.forEach { key, value in
            request.setValue(value, forHTTPHeaderField: key)
        }

        // Add parameters
        if let parameters = parameters, method != .get {
            request.httpBody = try JSONSerialization.data(withJSONObject: parameters)
        }

        return request
    }
}

enum HTTPMethod: String {
    case get = "GET"
    case post = "POST"
    case put = "PUT"
    case patch = "PATCH"
    case delete = "DELETE"
}

enum NetworkError: LocalizedError {
    case invalidURL
    case invalidResponse
    case httpError(Int)
    case decodingError(Error)
    case unauthorized

    var errorDescription: String? {
        switch self {
        case .invalidURL:
            return "Invalid URL"
        case .invalidResponse:
            return "Invalid response from server"
        case .httpError(let code):
            return "HTTP error: \(code)"
        case .decodingError(let error):
            return "Decoding error: \(error.localizedDescription)"
        case .unauthorized:
            return "Unauthorized access"
        }
    }
}
```

### API Endpoints Enum

```swift
// APIEndpoint.swift
enum APIEndpoint {
    // Auth
    case login
    case register
    case refresh
    case logout

    // Users
    case currentUser
    case updateUser
    case userProfile(String)

    // Organizations
    case organizations
    case organization(String)
    case joinOrganization(String)
    case leaveOrganization(String)

    // Events
    case events
    case event(String)
    case rsvpEvent(String)
    case cancelRSVP(String)

    var path: String {
        switch self {
        case .login:
            return "/auth/login"
        case .register:
            return "/auth/register"
        case .refresh:
            return "/auth/refresh"
        case .logout:
            return "/auth/logout"
        case .currentUser:
            return "/users/me"
        case .updateUser:
            return "/users/me"
        case .userProfile(let id):
            return "/users/\(id)"
        case .organizations:
            return "/organizations"
        case .organization(let id):
            return "/organizations/\(id)"
        case .joinOrganization(let id):
            return "/organizations/\(id)/join"
        case .leaveOrganization(let id):
            return "/organizations/\(id)/leave"
        case .events:
            return "/events"
        case .event(let id):
            return "/events/\(id)"
        case .rsvpEvent(let id):
            return "/events/\(id)/rsvp"
        case .cancelRSVP(let id):
            return "/events/\(id)/rsvp"
        }
    }
}
```

## Error Handling

### API Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Invalid or expired token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 422 | Invalid input data |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |

## Rate Limiting

- **Unauthenticated requests:** 100 requests per hour
- **Authenticated requests:** 1000 requests per hour
- Rate limit headers included in response:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`

## Caching Strategy

### Cache Headers

The API should return appropriate cache headers:
```
Cache-Control: max-age=3600
ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
```

### Client-Side Caching

```swift
// CacheService.swift
class CacheService {
    private let cache = NSCache<NSString, CacheEntry>()

    func get<T: Decodable>(for key: String) -> T? {
        guard let entry = cache.object(forKey: key as NSString),
              !entry.isExpired else {
            return nil
        }
        return entry.value as? T
    }

    func set<T: Encodable>(_ value: T, for key: String, ttl: TimeInterval = 300) {
        let entry = CacheEntry(value: value, expiresAt: Date().addingTimeInterval(ttl))
        cache.setObject(entry, forKey: key as NSString)
    }
}
```

## Testing

### Mock API Responses

For testing, use mock responses:

```swift
// MockNetworkService.swift
class MockNetworkService: NetworkService {
    var mockResponse: Any?
    var shouldFail: Bool = false

    func request<T: Decodable>(
        endpoint: APIEndpoint,
        method: HTTPMethod,
        parameters: [String: Any]?,
        headers: [String: String]?
    ) async throws -> T {
        if shouldFail {
            throw NetworkError.httpError(500)
        }

        guard let response = mockResponse as? T else {
            throw NetworkError.decodingError(NSError())
        }

        return response
    }
}
```

## API Versioning

The API follows semantic versioning:
- Current version: `v1`
- Version specified in base URL: `/v1/`
- Breaking changes require new version: `/v2/`

## CORS & Mobile Considerations

- API should allow requests from mobile apps
- Proper CORS headers for web version
- Consider GraphQL for flexible data fetching (future consideration)

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** activist-org team
