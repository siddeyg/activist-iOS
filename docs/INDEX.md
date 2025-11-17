# activist-iOS Documentation Index

Welcome to the activist-iOS documentation! This index will help you navigate through all available documentation for the project.

## 📚 Documentation Overview

This documentation covers the activist-iOS project, a native iOS and iPadOS application for the activist.org platform. The project is currently in the planning phase, with comprehensive documentation available to guide future development.

---

## 🚀 Getting Started

### For New Contributors

1. **Start Here**: [README.md](../README.md)
   - Quick overview of the project
   - Links to main resources
   - Community information

2. **Project Context**: [claude.md](../claude.md)
   - Quick project summary for AI assistants and new developers
   - Current project state
   - Technology stack overview
   - Quick reference guide

3. **Setup Your Environment**: [docs/SETUP.md](./SETUP.md)
   - Prerequisites and required software
   - Installation instructions
   - Development workflow
   - Troubleshooting guide

4. **How to Contribute**: [CONTRIBUTING.md](../CONTRIBUTING.md)
   - Contribution guidelines
   - Pull request process
   - Coding standards
   - Issue reporting

---

## 📖 Core Documentation

### Technical Documentation

#### [ARCHITECTURE.md](./ARCHITECTURE.md)
**Comprehensive technical architecture guide**

**What's Inside:**
- Project structure and organization
- Architecture patterns (MVVM + Clean Architecture)
- Technology stack details
- Data models and entities
- State management approach
- Security considerations
- Performance targets
- Testing strategy

**Read This If:**
- You want to understand the technical design
- You're implementing new features
- You need to understand the code organization
- You're reviewing pull requests

---

#### [SETUP.md](./SETUP.md)
**Developer environment setup guide**

**What's Inside:**
- Required software and tools
- Installation steps
- Xcode configuration
- Code quality tools (SwiftLint, SwiftFormat)
- Running tests
- Troubleshooting common issues
- Code style guide

**Read This If:**
- You're setting up your development environment
- You're encountering build issues
- You need to configure tools
- You want to understand the coding standards

---

#### [API_INTEGRATION.md](./API_INTEGRATION.md)
**Backend API integration guide**

**What's Inside:**
- API endpoints documentation
- Authentication flow (OAuth 2.0/JWT)
- Request/response formats
- Error handling
- Network service implementation
- Caching strategy
- Rate limiting
- Testing with mocks

**Read This If:**
- You're implementing API calls
- You need to understand the data models
- You're working on networking code
- You're debugging API issues

---

#### [ROADMAP.md](./ROADMAP.md)
**Project roadmap and planning**

**What's Inside:**
- Project vision and goals
- Development phases (0-5)
- Feature timeline
- Success metrics
- Community milestones
- Risk assessment
- Release strategy

**Read This If:**
- You want to see the project timeline
- You're planning contributions
- You want to understand project priorities
- You're interested in long-term goals

---

### Governance Documentation

#### [CODE_OF_CONDUCT.md](../.github/CODE_OF_CONDUCT.md)
**Community standards and expectations**

**What's Inside:**
- Contributor Covenant v2.0
- Expected behavior
- Unacceptable behavior
- Enforcement guidelines
- Reporting process

**Read This If:**
- You're new to the community
- You need to report an incident
- You want to understand community standards

---

#### [COC_CONTACT.md](../.github/COC_CONTACT.md)
**Code of Conduct contact information**

**Contact:** Andrew Tavis McAllister (andrew@activist.org)

---

#### [LICENSE.txt](../LICENSE.txt)
**AGPL-3.0 License**

**What's Inside:**
- Full text of GNU Affero General Public License v3.0
- Terms and conditions
- Warranty disclaimer

**Read This If:**
- You want to understand licensing terms
- You're distributing the software
- You have legal questions about usage

---

## 📊 Documentation by Topic

### Architecture & Design

| Document | Topic | Audience |
|----------|-------|----------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Overall architecture | Developers |
| [ARCHITECTURE.md § MVVM Pattern](./ARCHITECTURE.md#mvvm--clean-architecture) | Architecture pattern | Developers |
| [ARCHITECTURE.md § Project Structure](./ARCHITECTURE.md#project-structure) | File organization | Developers |
| [ARCHITECTURE.md § Data Models](./ARCHITECTURE.md#data-models) | Entity design | Developers |

### Development

| Document | Topic | Audience |
|----------|-------|----------|
| [SETUP.md](./SETUP.md) | Environment setup | New contributors |
| [SETUP.md § Code Quality](./SETUP.md#code-quality-tools) | Linting and formatting | All developers |
| [SETUP.md § Troubleshooting](./SETUP.md#troubleshooting) | Common issues | All developers |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution process | Contributors |

### API & Integration

| Document | Topic | Audience |
|----------|-------|----------|
| [API_INTEGRATION.md](./API_INTEGRATION.md) | API overview | Backend/Frontend devs |
| [API_INTEGRATION.md § Auth](./API_INTEGRATION.md#authentication) | Authentication | Security/Backend devs |
| [API_INTEGRATION.md § Endpoints](./API_INTEGRATION.md#core-entities) | API endpoints | Frontend devs |
| [API_INTEGRATION.md § Network Service](./API_INTEGRATION.md#network-service-implementation) | Implementation | iOS developers |

### Planning

| Document | Topic | Audience |
|----------|-------|----------|
| [ROADMAP.md](./ROADMAP.md) | Project timeline | All stakeholders |
| [ROADMAP.md § Phase 1](./ROADMAP.md#phase-1-core-infrastructure) | Core infrastructure | Early contributors |
| [ROADMAP.md § Phase 2](./ROADMAP.md#phase-2-core-features-mvp) | MVP features | Product managers |
| [ROADMAP.md § Success Metrics](./ROADMAP.md#success-metrics) | Goals and KPIs | Project leads |

---

## 🎯 Documentation by Role

### I'm a Developer

**Essential Reading:**
1. [SETUP.md](./SETUP.md) - Set up your environment
2. [ARCHITECTURE.md](./ARCHITECTURE.md) - Understand the architecture
3. [CONTRIBUTING.md](../CONTRIBUTING.md) - Learn contribution process
4. [API_INTEGRATION.md](./API_INTEGRATION.md) - API integration details

**Optional Reading:**
- [ROADMAP.md](./ROADMAP.md) - Understand project direction
- [claude.md](../claude.md) - Quick context reference

### I'm a Designer

**Essential Reading:**
1. [README.md](../README.md) - Project overview
2. [ARCHITECTURE.md § Base UI Components](./ARCHITECTURE.md#base-ui-components) - Component structure
3. [ROADMAP.md](./ROADMAP.md) - Feature timeline

**Optional Reading:**
- [CONTRIBUTING.md](../CONTRIBUTING.md) - How to contribute designs

### I'm a Project Manager

**Essential Reading:**
1. [ROADMAP.md](./ROADMAP.md) - Complete roadmap
2. [README.md](../README.md) - Project overview
3. [ARCHITECTURE.md](./ARCHITECTURE.md) - Technical constraints

**Optional Reading:**
- [API_INTEGRATION.md](./API_INTEGRATION.md) - Backend dependencies

### I'm a Tester/QA

**Essential Reading:**
1. [SETUP.md](./SETUP.md) - Environment setup
2. [ARCHITECTURE.md § Testing Strategy](./ARCHITECTURE.md#testing-strategy) - Testing approach
3. [CONTRIBUTING.md](../CONTRIBUTING.md) - Bug reporting

**Optional Reading:**
- [API_INTEGRATION.md § Testing](./API_INTEGRATION.md#testing) - API testing

### I'm Just Curious

**Start Here:**
1. [README.md](../README.md) - What is this project?
2. [claude.md](../claude.md) - Quick overview
3. [ROADMAP.md](./ROADMAP.md) - Where is it going?

---

## 🔍 Quick Find

### Common Questions

**"How do I set up the project?"**
→ [SETUP.md](./SETUP.md)

**"What's the architecture?"**
→ [ARCHITECTURE.md](./ARCHITECTURE.md)

**"How do I contribute?"**
→ [CONTRIBUTING.md](../CONTRIBUTING.md)

**"What features are planned?"**
→ [ROADMAP.md](./ROADMAP.md)

**"How does API integration work?"**
→ [API_INTEGRATION.md](./API_INTEGRATION.md)

**"What's the Code of Conduct?"**
→ [CODE_OF_CONDUCT.md](../.github/CODE_OF_CONDUCT.md)

**"What license is this?"**
→ [LICENSE.txt](../LICENSE.txt) (AGPL-3.0)

**"Quick project summary?"**
→ [claude.md](../claude.md)

---

## 📝 Documentation Status

| Document | Status | Last Updated | Completeness |
|----------|--------|--------------|--------------|
| README.md | ✅ Active | 2023-03-16 | Complete |
| CONTRIBUTING.md | ✅ Active | 2021-05-27 | Complete |
| CODE_OF_CONDUCT.md | ✅ Active | 2021-05-27 | Complete |
| LICENSE.txt | ✅ Active | 2021-05-26 | Complete |
| docs/ARCHITECTURE.md | ✅ Active | 2025-11-17 | Complete |
| docs/SETUP.md | ✅ Active | 2025-11-17 | Complete |
| docs/ROADMAP.md | ✅ Active | 2025-11-17 | Complete |
| docs/API_INTEGRATION.md | ✅ Active | 2025-11-17 | Complete |
| docs/INDEX.md | ✅ Active | 2025-11-17 | Complete |
| claude.md | ✅ Active | 2025-11-17 | Complete |

---

## 🔄 Documentation Updates

### How to Update Documentation

1. Identify outdated or incorrect information
2. Create a branch: `git checkout -b docs/update-description`
3. Make your changes
4. Update the "Last Updated" date in the document
5. Submit a pull request
6. Reference this index if adding new documentation

### Documentation Standards

- Use clear, concise language
- Include code examples where appropriate
- Keep table of contents updated
- Use proper Markdown formatting
- Include "Last Updated" dates
- Add new documents to this index

---

## 🆘 Help & Support

### Can't Find What You're Looking For?

1. **Search Issues**: [GitHub Issues](https://github.com/activist-org/activist-iOS/issues)
2. **Ask a Question**: Create a new issue with the "question" label
3. **Community**: Join discussions in the main activist repo

### Reporting Documentation Issues

If you find errors or gaps in documentation:

1. Create an issue: "docs: [description]"
2. Label it: "documentation"
3. Suggest improvements or corrections
4. Consider submitting a PR to fix it!

---

## 🌐 External Resources

### Apple Documentation
- [Swift Language Guide](https://docs.swift.org/swift-book/)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui/)
- [iOS Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)

### Related Projects
- [activist (main web app)](https://github.com/activist-org/activist)
- [activist-org Organization](https://github.com/activist-org)

### Learning Resources
- [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)
- [Swift by Sundell](https://www.swiftbysundell.com/)
- [Ray Wenderlich Tutorials](https://www.raywenderlich.com/ios)

---

## 📫 Contact

- **Code of Conduct Issues**: andrew@activist.org
- **General Questions**: [GitHub Issues](https://github.com/activist-org/activist-iOS/issues)
- **Social**: [@activist_org](https://twitter.com/activist_org)

---

## 📅 Next Steps

### For the Project

1. ✅ Complete comprehensive documentation (DONE)
2. ⏳ Initialize Xcode project
3. ⏳ Set up CI/CD pipeline
4. ⏳ Begin Phase 1 implementation

### For Contributors

1. Read the documentation relevant to your role
2. Set up your development environment
3. Find an issue labeled "good first issue"
4. Join the community and introduce yourself!

---

**Welcome to activist-iOS! We're excited to have you here. 🚀**

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17
**Maintainer:** activist-org team
