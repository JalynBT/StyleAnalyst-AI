# Software Design Document (SDD)

## Personalized Style AI

| Document Information | Details |
|---|---|
| Document Version | 0.1 |
| Status | Draft |
| Project Name | Personalized Style AI |
| Course | Senior Software Engineering Capstone (SWEG) |
| Authors | Jalyn Thompson, Will Miller, Cole Milam |
| Last Updated | 2026-10-29 |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [System Architecture](#2-system-architecture)
3. [Technology Stack](#3-technology-stack)
4. [Component Design](#4-component-design)
5. [Data Design](#5-data-design)
6. [Interface Design](#6-interface-design)
7. [AI and Recommendation Design](#7-ai-and-recommendation-design)
8. [Security and Privacy Design](#8-security-and-privacy-design)
9. [Error Handling](#9-error-handling)
10. [Testing Strategy](#10-testing-strategy)
11. [Deployment and Maintenance](#11-deployment-and-maintenance)
12. [Design Decisions and Risks](#12-design-decisions-and-risks)
13. [Appendices](#13-appendices)

---

# 1. Introduction

## 1.1 Purpose

*Explain the purpose of this document.*

This Software Design Document describes the planned architecture, components, data structures, interfaces, and technical implementation of Personalized Style AI. It serves as a reference for developers during implementation, testing, and maintenance.

## 1.2 Project Overview

*Summarize the system and its primary goals.*

Personalized Style AI is an application that provides personalized styling recommendations based on user preferences, facial photographs, optional full-body photographs or measurements, color analysis, and contextual information.

The system is intended to provide recommendations for clothing, hairstyles, hair colors, makeup, and outfits. Recommendations may also consider the user’s requested occasion, budget, and local weather conditions.

## 1.3 Scope

*Identify which requirements from the SRS will be implemented in the initial version.*

### Included in the MVP
- [Feature]
- [Feature]
- [Feature]

### Future Enhancements
- [Feature]
- [Feature]
- [Feature]

## 1.4 References

- Software Requirements Specification (SRS): `SRS.md`
- Project README: `README.md`
- [Course guidelines]
- [Relevant API and model documentation]

---

# 2. System Architecture

## 2.1 Architectural Approach

*Describe the overall architecture and why it was selected.*

Selected architecture: [To be determined]

Potential options:
- Client-server architecture
- Modular monolithic application
- Frontend and backend connected through an API

Explain why the selected architecture is appropriate for the project scope, team size, and development timeline.

## 2.2 High-Level Architecture Diagram

*Insert a diagram showing the major components and their connections.*

Suggested components:
- User Interface
- Backend/API
- Authentication and User Profile
- Image Processing
- Facial and Body Analysis
- Personal Color Analysis
- Hair and Makeup Recommendations
- Clothing and Outfit Recommendations
- Weather Service Integration
- Database

[Insert architecture diagram here.]

## 2.3 Component Communication

*Explain how the components exchange information.*

Example workflow:
1. The user submits an image or styling request through the interface.
2. The backend validates the request.
3. The appropriate analysis module processes the input.
4. Analysis results are combined with the user’s style profile.
5. The recommendation engine generates personalized suggestions.
6. Weather and occasion data are incorporated when applicable.
7. The interface displays the results and their explanations.

## 2.4 Architectural Constraints

*List constraints that affect the design.*

- Development timeline: August 2026 – April 2027
- Available computing resources: [Specify]
- External API limits or costs: [Specify]
- Image-processing limitations: [Specify]
- Privacy and data-retention requirements: [Specify]

---

# 3. Technology Stack

## 3.1 Frontend

**Selected technology:** [TBD]

**Purpose:** Display analysis results, collect user input, and allow users to interact with the styling assistant.

**Alternatives considered:** [List alternatives]

## 3.2 Backend

**Selected technology:** [TBD]

**Purpose:** Handle application logic, coordinate AI modules, communicate with the database, and integrate external services.

## 3.3 Database

**Selected technology:** [TBD]

**Purpose:** Store user accounts, preferences, analysis results, and saved recommendations as required.

## 3.4 AI and Computer Vision

**Selected models/libraries:** [TBD]

**Purpose:** Process images, estimate relevant features, analyze colors, and support personalized recommendations.

## 3.5 External Services

| Service | Purpose | Selection |
|---|---|---|
| Weather API | Retrieve weather information | [TBD] |
| AI model/API | Support recommendations | [TBD] |
| Image analysis library/model | Extract visual features | [TBD] |

## 3.6 Version Control and Collaboration

- Repository: [GitHub repository URL]
- Branching strategy: [Specify]
- Issue tracking: [GitHub Issues or other]
- Code review process: [Specify]

---

# 4. Component Design

## 4.1 User Account and Profile Module

**Purpose:** Manage user accounts and preferences.

**Inputs:** Registration details, login credentials, profile updates.

**Processing:**
- Validate user input.
- Authenticate users.
- Store and retrieve profile information.
- Enforce access controls.

**Outputs:** Authentication results and profile data.

**Dependencies:** Backend, database, authentication mechanism.

## 4.2 Image Processing Module

**Purpose:** Prepare uploaded images for analysis.

**Inputs:** Facial photographs and full-body photographs.

**Processing:**
- Validate file type and size.
- Check image quality.
- Resize or crop images when necessary.
- Detect faces or body landmarks when supported.

**Outputs:** Validated images and extracted visual features.

**Dependencies:** Image-processing libraries and analysis models.

## 4.3 Facial Analysis Module

**Purpose:** Estimate facial characteristics used for styling recommendations.

**Inputs:** Validated facial photograph and extracted landmarks.

**Processing:**
- Estimate face shape.
- Identify relevant facial regions.
- Provide supported features to the recommendation system.

**Outputs:** Estimated facial characteristics.

## 4.4 Personal Color Analysis Module

**Purpose:** Estimate the user’s personal color palette.

**Inputs:** Suitable facial image and relevant color information.

**Processing:**
- Analyze color characteristics using the selected method.
- Estimate hue/undertone, value, and chroma.
- Assign a seasonal palette and subset where supported.
- Generate recommended color groups.

**Outputs:** Estimated season, subset, palette, and relevant limitations.

**Design considerations:**
- How will lighting differences be handled?
- How will the system communicate uncertainty?
- Will users be able to correct or override the estimated season?

## 4.5 Hair Recommendation Module

**Purpose:** Generate personalized hair recommendations.

**Inputs:** Estimated facial characteristics, color palette, and user preferences.

**Processing:**
- Identify suitable hair-color families.
- Recommend haircuts and hairstyles.
- Consider maintenance preferences where provided.

**Outputs:** Hair-color, haircut, and hairstyle suggestions.

## 4.6 Makeup Recommendation Module

**Purpose:** Provide personalized makeup suggestions.

**Inputs:** Color palette, supported facial characteristics, preferences, and occasion.

**Processing:**
- Recommend eyebrow shape and grooming style.
- Recommend eyelash styles.
- Recommend blush and bronzer colors.
- Recommend eyeshadow colors and combinations.
- Recommend eyeliner colors and styles.
- Recommend lip-color families.
- Provide foundation/concealer guidance where supported.
- Suggest finishes, intensity, and optional placement guidance.

**Outputs:** Makeup recommendations with explanations and alternatives.

**Design considerations:**
- How will color analysis influence makeup colors?
- How will the system avoid claiming an exact cosmetic shade from an unreliable photograph?
- Which makeup features are part of the MVP?

## 4.7 Body Analysis Module

**Purpose:** Estimate styling-related body proportions.

**Inputs:** Full-body photograph and/or user-entered measurements.

**Processing:**
- Validate the available input.
- Extract measurements or landmarks where supported.
- Estimate a styling-related body-shape classification.

**Outputs:** Estimated body proportions and classification.

**Design considerations:**
- What happens when only partial measurements are provided?
- Can users choose to use measurements instead of photographs?
- How will uncertainty be communicated?

## 4.8 Clothing Recommendation Module

**Purpose:** Recommend clothing based on user attributes and preferences.

**Inputs:** Body analysis, color palette, style preferences, clothing sizes, and budget.

**Processing:**
- Identify relevant clothing characteristics.
- Apply color and style preferences.
- Suggest alternatives when an option does not match the user’s preferences.

**Outputs:** Clothing recommendations and explanations.

## 4.9 Outfit Generation Module

**Purpose:** Generate coordinated outfits.

**Inputs:** Clothing recommendations, occasion, weather, and available wardrobe items or catalog data.

**Processing:**
- Select compatible clothing items.
- Consider color coordination and formality.
- Consider temperature, precipitation, and other available weather data.
- Rank or filter possible combinations.

**Outputs:** Complete outfit suggestions.

## 4.10 Conversational Assistant Module

**Purpose:** Accept natural-language requests and refine recommendations.

**Inputs:** User message, profile information, and relevant contextual data.

**Processing:**
- Interpret the request.
- Identify missing information.
- Ask follow-up questions when needed.
- Request recommendations from relevant modules.
- Explain the resulting suggestions.

**Outputs:** Natural-language responses and recommendations.

## 4.11 Weather Integration Module

**Purpose:** Retrieve weather information for outfit planning.

**Inputs:** Location and requested date/time.

**Processing:**
- Send a request to the selected weather API.
- Validate and normalize the response.
- Handle unavailable or incomplete data.

**Outputs:** Weather conditions for the recommendation engine.

---

# 5. Data Design

## 5.1 Database Overview

*Identify the data entities, relationships, and storage method.*

Potential entities:
- User
- StyleProfile
- ColorAnalysis
- BodyAnalysis
- HairRecommendation
- MakeupRecommendation
- ClothingItem
- Outfit
- SavedRecommendation
- UserFeedback

[Insert entity-relationship diagram here.]

## 5.2 Data Dictionary

| Entity/Field | Data Type | Purpose |
|---|---|---|
| `user_id` | [TBD] | Unique user identifier |
| `preferred_styles` | [TBD] | User’s style preferences |
| `color_palette` | [TBD] | Estimated palette information |
| `body_measurements` | [TBD] | Optional body measurements |
| `makeup_preferences` | [TBD] | Optional makeup preferences |
| `location` | [TBD] | Location for weather requests |
| `recommendation_id` | [TBD] | Unique recommendation identifier |

*Specify field types, required/optional status, validation rules, and relationships after choosing the database.*

## 5.3 Image Storage

*Explain whether images will be stored, processed temporarily, or deleted after analysis.*

- Storage approach: [TBD]
- Supported file types: [TBD]
- Maximum file size: [TBD]
- Retention policy: [TBD]
- Deletion behavior: [TBD]

## 5.4 Recommendation Data

*Describe what information will be saved with a recommendation.*

Potential fields:
- Recommendation identifier
- User identifier
- Recommendation category
- Generated suggestions
- Explanation
- Relevant profile attributes
- Occasion and weather context
- Creation timestamp
- User feedback, if implemented

---

# 6. Interface Design

## 6.1 User Interface Overview

*Describe the screens and navigation.*

Potential screens:
- Registration and login
- User profile and preferences
- Image upload
- Color analysis results
- Facial and hair recommendations
- Makeup recommendations
- Body analysis results
- Clothing and outfit recommendations
- Conversational assistant
- Saved recommendations
- Privacy and account settings

[Insert wireframes or mockups here.]

## 6.2 Backend API Design

*List the endpoints the application expects to use if a backend API is implemented.*

| Endpoint | Method | Purpose |
|---|---|---|
| `/users` | POST | Create a user account |
| `/profile` | GET | Retrieve the current user’s profile |
| `/profile` | PUT | Update profile information |
| `/analysis/color` | POST | Request color analysis |
| `/analysis/body` | POST | Request body analysis |
| `/recommendations` | POST | Generate recommendations |
| `/recommendations` | GET | Retrieve previous recommendations |
| `/images/{id}` | DELETE | Delete an image, if stored |

*These are proposed examples. Finalize endpoint names, request/response formats, authentication, and error codes during implementation.*

## 6.3 External API Interfaces

For each external service, document:
- Service name and purpose.
- Request parameters.
- Response fields used.
- Authentication requirements, if applicable.
- Rate limits and costs.
- Timeout and failure behavior.

---

# 7. AI and Recommendation Design

## 7.1 Analysis Pipeline

*Describe how raw inputs become useful styling information.*

Example:

`Image → Image Validation → Feature Extraction → Color/Face Analysis → Style Profile → Recommendations`

## 7.2 Recommendation Logic

*Explain how the system combines user attributes.*

Example:

`Color Palette + Body Proportions + Style Preferences + Occasion + Weather → Outfit Recommendations`

Document whether the implementation uses:
- Rule-based recommendations
- Machine-learning models
- A large language model
- A hybrid approach

## 7.3 Makeup Recommendation Logic

*Explain how makeup suggestions are generated.*

Potential inputs:
- Estimated color palette
- User’s makeup preferences
- Supported facial characteristics
- Desired look or intensity
- Occasion
- Budget, if relevant

Potential outputs:
- Eyebrow and eyelash styles
- Blush, bronzer, and eyeshadow color families
- Eyeliner and lip-color suggestions
- Foundation/concealer guidance
- Finish and placement suggestions

## 7.4 Explainability

*Describe how recommendations will include reasons and acknowledge uncertainty.*

For example, the system may explain that an eyeshadow color was suggested because it aligns with the estimated palette and requested occasion.

## 7.5 AI Evaluation

*Describe how you will assess the quality of the system.*

Potential evaluation methods:
- Curated test cases.
- Consistency checks.
- Review of recommendation relevance.
- User feedback.
- Testing across varied image conditions and appearances.
- Verification that relevant context, such as weather and occasion, affects the result.

---

# 8. Security and Privacy Design

## 8.1 Authentication and Authorization

*Describe how users log in and how access to private data is restricted.*

## 8.2 Data Protection

*Describe protection for credentials, profile data, and uploaded images.*

## 8.3 Image Privacy

*Document consent, processing, storage, retention, and deletion.*

## 8.4 External Service Security

*Explain how API keys and secrets will be stored and how external requests will be secured.*

## 8.5 User Data Deletion

*Describe how account deletion and associated data deletion will work, including any documented retention exceptions.*

---

# 9. Error Handling

Document expected errors and the system’s response.

| Error Scenario | Expected Behavior |
|---|---|
| Unsupported image type | Explain supported formats |
| Poor image quality | Explain the issue and request another image |
| Missing measurements | Request measurements or offer another input method |
| Weather API unavailable | Explain that weather data is unavailable |
| AI service failure | Display a useful message and avoid inventing results |
| Database error | Handle the failure without exposing sensitive details |
| Unauthorized access | Deny access to private information |

---

# 10. Testing Strategy

## 10.1 Unit Testing

*Describe how individual functions and modules will be tested.*

Examples:
- Input validation.
- Color classification logic.
- Recommendation filtering.
- Profile update logic.

## 10.2 Integration Testing

*Test interactions between components.*

Examples:
- Image processing to color analysis.
- Color analysis to makeup recommendations.
- Profile data to outfit recommendations.
- Weather API to outfit generation.
- Backend to database.

## 10.3 System Testing

*Test complete user workflows from input to displayed recommendation.*

## 10.4 Security and Privacy Testing

*Verify authentication, access controls, image deletion, and protection of sensitive data.*

## 10.5 Acceptance Criteria

*Link each requirement in the SRS to a test or other verification method.*

| SRS Requirement | Test/Verification | Expected Result |
|---|---|---|
| FR-03 | Upload a valid image | Image is accepted |
| FR-15 | Generate recommendations using a color palette | Palette affects relevant suggestions |
| FR-16–FR-25 | Request makeup recommendations | Supported makeup categories and explanations are returned |
| FR-35 | Simulate weather service failure | System handles the failure gracefully |
| NFR-03 | Attempt cross-user data access | Access is denied |

*Update the requirement identifiers above to match the final SRS before submission.*

---

# 11. Deployment and Maintenance

## 11.1 Development Environment

- Operating system: [TBD]
- Programming language: [TBD]
- Frameworks: [TBD]
- AI libraries/models: [TBD]
- Database: [TBD]

## 11.2 Deployment Environment

*Describe where and how the application will run.*

- Hosting platform: [TBD]
- Environment variables: [TBD]
- Database hosting: [TBD]
- Deployment steps: [TBD]

## 11.3 Logging and Monitoring

*Describe what errors and system events will be logged. Avoid logging passwords, private images, or unnecessary sensitive user data.*

## 11.4 Maintenance

*Describe how dependencies, models, recommendation rules, and external API integrations will be maintained.*

---

# 12. Design Decisions and Risks

## 12.1 Design Decision Log

| Decision | Alternatives | Selected Approach | Reason |
|---|---|---|---|
| Frontend framework | [Options] | [TBD] | [Reason] |
| Database | [Options] | [TBD] | [Reason] |
| Image analysis | [Options] | [TBD] | [Reason] |
| Recommendation approach | [Options] | [TBD] | [Reason] |

## 12.2 Technical Risks

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Inconsistent lighting | Less reliable color analysis | Image checks and uncertainty messaging |
| AI service unavailable | Recommendations may fail | Error handling and fallback behavior |
| Scope too large | MVP may not be completed | Prioritize committed requirements |
| Limited training/evaluation data | Uncertain recommendation quality | Define test cases and document limitations |
| Sensitive image data | Privacy risk | Minimize storage and restrict access |

---

# 13. Appendices

## Appendix A — Architecture Diagram

[Insert final architecture diagram.]

## Appendix B — Database Diagram

[Insert entity-relationship diagram.]

## Appendix C — UI Wireframes

[Insert screen mockups.]

## Appendix D — API Specifications

[Link to detailed API documentation, if maintained separately.]

## Appendix E — Revision History

| Version | Date | Changes | Author |
|---|---|---|---|
| 0.1 | 2026-10-29 | Initial SDD template | Jalyn Thompson |
