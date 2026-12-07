# Software Design Document (SDD)

## Personalized Style AI

| Document Information | Details |
|---|---|
| Document Version | 1.0 |
| Status | Draft for Capstone Review |
| Project Name | Personalized Style AI |
| Course | Senior Software Engineering Capstone (SWEG) |
| Authors | Jalyn Thompson, Will Miller, Cole Milam |
| Last Updated | 2026-12-06 |
| Associated SRS Version | 1.4 |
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

The purpose of this Software Design Document (SDD) is to describe the planned design and technical structure of Personalized Style AI. This document outlines the system architecture, components, technology stack, data structures, interfaces, and design decisions that will guide development.

The SDD will serve as a reference for the development team throughout implementation, integration, testing, and maintenance. It is intended to help team members understand how the system is organized, how its components interact, and how the software requirements will be translated into a working mobile application.

As development progresses, this document will be updated to reflect finalized design decisions and implementation changes.

## 1.2 Project Overview

Personalized Style AI is a mobile application designed to provide individualized style, beauty, and clothing recommendations based on a user's characteristics, preferences, and needs. The application aims to help users explore styles that complement their features, discover suitable colors, and make clothing and beauty decisions more easily.

The application will provide personalized recommendations for seasonal color palettes, hairstyles, hair colors, makeup, body-related styling, clothing, and outfit combinations. Recommendations may incorporate user-provided photographs, measurements, style preferences, clothing sizes, budget, occasion, and local weather conditions when applicable.

The goal of Personalized Style AI is to bring multiple aspects of personal styling into one application, providing users with recommendations that consider their preferences and relevant personal information rather than relying solely on generic suggestions.

## 1.3 Scope

The design of Personalized Style AI will follow the functional and nonfunctional requirements established in the Software Requirements Specification (SRS).

Development will be organized according to the four development tiers defined in the SRS, with initial development focusing on the Minimum Viable Product (MVP).

### Included in the MVP

- Anonymous access and optional account creation.
- User authentication and profile management.
- Image capture, selection, validation, and preprocessing.
- On-device image analysis under the current processing architecture.
- Personal color analysis and seasonal palette classification.
- Personalized color palette and jewelry metal recommendations.
- Body-shape analysis using photographs or supported measurements.
- Clothing and color-based styling recommendations.
- A unified style profile containing available analysis results and preferences.
- Optional storage of finalized results for authenticated users.
- Analysis consent, progress reporting, retry, and cancellation.
- Account and personal-data management.
- Applicable security, privacy, accessibility, and reliability functionality.

### Future Enhancements

Additional functionality may be introduced as higher-priority requirements are completed and verified.

Potential enhancements include:

- Detailed facial characteristic analysis.
- Hair and hairstyle recommendations.
- Eyebrow and eyelash recommendations.
- Personalized makeup recommendations.
- Eyewear recommendations.
- Advanced clothing and outfit recommendations.
- Occasion-aware and weather-aware styling.
- Natural-language styling assistant.
- Digital wardrobe and clothing catalog functionality.
- Recommendation history and individually saved styles.
- Preference adaptation using user feedback.
- Virtual styling previews and image generation.

The SRS shall serve as the authoritative source for requirement priorities and committed release scope.

Components necessary to support MVP requirements may be developed before the complete features associated with later development tiers.

The design may evolve based on technical feasibility, model performance, mobile device compatibility, available computing resources, and approved requirements changes.

## 1.4 References

- Software Requirements Specification (SRS), Version 1.4: `Style_Analyst_AI_SRS.md`
- Project README: `README.md`
- Senior Software Engineering Capstone course guidelines and project requirements

**Security and Privacy References**

- [OWASP Mobile Application Security Verification Standard (MASVS)](https://mas.owasp.org/MASVS/) — Provides security controls and guidance for mobile application storage, cryptography, authentication, network communication, platform interaction, and privacy.
- [OWASP Mobile Application Security Testing Guide (MASTG)](https://mas.owasp.org/MASTG/) — Provides testing procedures for evaluating mobile application security controls on Android and iOS.
- [OWASP Application Security Verification Standard (ASVS)](https://asvs.owasp.org/) — Provides security requirements for web applications and web services, including backend security.
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/) — Identifies common API security risks, including broken authentication and authorization vulnerabilities.

**Mobile Platform Security References**

- [Android Keystore System](https://developer.android.com/privacy-and-security/keystore) — Documentation for protecting cryptographic keys and restricting their use on Android devices.
- [Android Network Security Configuration](https://developer.android.com/privacy-and-security/security-config) — Documentation for configuring secure network connections and preventing unencrypted traffic on Android.
- [Apple Keychain Services](https://developer.apple.com/documentation/security/keychain-services) — Documentation for securely storing sensitive information, credentials, and cryptographic keys on Apple platforms.
- [Apple App Transport Security](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity) — Documentation for protecting network connections and requiring secure communication on Apple platforms.

**On-Device Image Processing References**

- [Google MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker) — Technical documentation for detecting facial landmarks and related facial features using on-device image processing.
- [Google MediaPipe Tasks Privacy Notice](https://developers.google.com/edge/mediapipe/solutions/privacy) — Describes MediaPipe's handling of input data and its collection of performance and usage metrics.

## 1.5 Definitions and Acronyms

| Term | Definition |
|---|---|
| SRS | Software Requirements Specification |
| SDD | Software Design Document |
| MVP | Minimum Viable Product |
| AI | Artificial Intelligence |
| ML | Machine Learning |
| CV | Computer Vision |
| API | Application Programming Interface |
| SDK | Software Development Kit |
| UI | User Interface |
| DBMS | Database Management System |
| ERD | Entity-Relationship Diagram |
| REST | Representational State Transfer |
| JSON | JavaScript Object Notation |
| HTTPS | Hypertext Transfer Protocol Secure |
| TLS | Transport Layer Security |
| RTM | Requirements Traceability Matrix |
| Client | The mobile application installed on the user's device. |
| Backend | Application services responsible for authorized data management and other server-side functionality. |
| Modular Monolith | An application organized into distinct functional modules within a unified backend codebase and deployment. |
| On-Device Processing | Processing performed locally on the user's device rather than transmitting raw inputs to a remote server. |
| Inference | Using a trained model to generate predictions or classifications from new inputs. |
| Derived Styling Attributes | Generalized styling characteristics produced from analysis or user-provided information. |
| Temporary Analysis Data | Photographs, landmarks, intermediate features, and other information retained only as needed for analysis. |
| Persistent Data | Authorized information retained beyond the current application session. |
| Authentication | Verification of a user's identity or account credentials. |
| Authorization | Verification that a user or application component has permission to perform a requested operation. |
| TBD | To Be Determined |

Additional styling, privacy, and requirements-related terminology is defined in the SRS.

## 1.6 Stakeholders and Design Concerns

The design of Personalized Style AI shall consider the needs of its intended users, development team, testers, maintainers, and academic reviewers.

| Stakeholder | Primary Design Concerns |
|---|---|
| Application Users | Usability, accessibility, privacy, recommendation relevance, and processing performance. |
| Development Team | Modular architecture, implementation feasibility, maintainability, component integration, and available resources. |
| Testers | Verifiable behavior, predictable interfaces, reproducible evaluation procedures, and requirements traceability. |
| Maintainers | Documentation, dependency management, model updates, troubleshooting, and secure operation. |
| Capstone Reviewers | Requirements satisfaction, design justification, technical feasibility, project scope, and development progress. |

The software design shall address the following primary concerns:

- Separation of application responsibilities.
- Protection of sensitive personal and potentially biometric information.
- Compatibility with supported mobile devices.
- Reliable and accessible application functionality.
- Maintainability and testability.
- Accuracy and transparency of analysis and recommendations.
- Development feasibility within the capstone schedule and available funding.

---

# 2. System Architecture

## 2.1 Architectural Approach

Personalized Style AI will use a client-server architecture with a modular monolithic backend and on-device image-analysis components.

The client-server architecture separates the mobile application from backend application services and persistent data management. The modular design organizes functionality into components with defined responsibilities and interfaces.

### Mobile Application

The mobile application will provide the user interface and coordinate interactions between users, local analysis components, and backend services.

The mobile application will be responsible for:

- User navigation and application interactions.
- Account access and profile management interfaces.
- Image capture and selection.
- Analysis notices and consent collection.
- Image validation and preprocessing.
- On-device visual feature extraction.
- On-device personal color analysis.
- On-device facial characteristic analysis.
- On-device body-shape analysis.
- Temporary analysis-data management.
- Analysis progress, retry, and cancellation.
- Displaying styling results and recommendations.

Original photographs, raw landmark coordinates, and prohibited intermediate image-analysis data will remain on the user's device under the current processing architecture.

### Modular Monolithic Backend

The backend will organize server-side functionality into modules within a unified application codebase.

The backend will support:

- Authentication integration.
- Authorization and session management.
- User profile management.
- Authorized persistent data storage and retrieval.
- Saved analysis and recommendation management.
- Account and personal-data deletion.
- External service integration.
- Server-side recommendation generation, if selected.

Recommendation generation may occur on the mobile device, through backend modules, or through a combination of both approaches.

The final recommendation-processing location will be determined through feasibility, performance, privacy, and compatibility evaluation.

### Database

The database will provide persistent storage for authorized account information, profile preferences, and intentionally saved styling results.

Original photographs, raw facial or body landmarks, and unnecessary intermediate image-analysis data will not be stored in the persistent backend database.

Anonymous analysis results and authenticated results for which Save is disabled will not be persistently stored as saved styling records.

### External Services

External services may support authentication, weather information, and other approved functionality.

The system will restrict information shared with external services to the approved information necessary for the requested operation.

### Architectural Rationale

The selected architecture is intended to:

- Reduce unnecessary transmission of sensitive image data.
- Separate local analysis from backend data-management responsibilities.
- Support modular development and testing.
- Reduce backend image-processing resource requirements.
- Support independent evaluation of analysis and recommendation components.
- Reduce deployment and maintenance complexity compared with a microservice architecture.
- Accommodate the project's limited funding and development timeline.

On-device image analysis represents the team's current design direction and remains subject to feasibility evaluation.

Any proposed transition to off-device image processing will require review and approval through the requirements change-management procedures established in the SRS.


## 2.2 High-Level Architecture Diagram

The high-level architecture diagram is based on the client-server/modular monolithic architecture that the team chose. The diagram divides the system into four components: the frontend, modular monolith backend, databases, and external services.

[View High-Level Architecture Diagram — Appendix A](#appendix-a--architecture-diagram)

## 2.3 Component Communication

The mobile application, local analysis components, backend modules, database, and external services will communicate through defined interfaces.

Communication between local components will occur through application-defined data structures and function interfaces.

Communication between the mobile application and backend will use secure network requests containing only information authorized for the requested operation.

### 2.3.1 Image Analysis Workflow

1. The user selects a supported analysis and provides relevant preferences or measurements.

2. The application displays the applicable analysis notice and obtains affirmative consent.

3. The user captures or selects a photograph when image-based analysis is requested.

4. The mobile application validates the image format, size, quality, and supported framing conditions.

5. The image-processing component prepares the image for the requested analysis.

6. The feature-extraction component identifies relevant visual features.

7. The appropriate analysis components perform personal color, facial, or body-shape analysis locally.

8. The analysis components convert extracted features into generalized styling attributes.

9. The style profile component combines finalized analysis results with relevant user preferences.

10. The application releases temporary photographs, landmarks, and intermediate data when they are no longer required.

11. Finalized results are made available to the recommendation components and user interface.

### 2.3.2 Recommendation Workflow

1. The recommendation component receives available finalized styling attributes and relevant user preferences.

2. The component identifies the supported recommendation categories associated with the user's request.

3. Additional contextual information, such as occasion or weather, is obtained when required and available.

4. The recommendation component applies the selected rules, machine-learning models, or combination of methods.

5. Generated recommendations are associated with relevant explanations and limitations.

6. The application displays the recommendations and available analysis results.

If recommendation generation requires backend processing, the mobile application will transmit only approved derived styling attributes and information necessary to complete the request.

Original photographs and raw image-analysis data will not be included in recommendation requests.

### 2.3.3 Anonymous Access Workflow

Anonymous users will be permitted to complete supported analyses and receive recommendations without creating an account.

Profile inputs, finalized analysis results, and generated recommendations will be retained temporarily for the active application session.

Anonymous requests requiring backend functionality will be associated with a temporary authorized session.

Anonymous analysis results will not be written to persistent saved-result records.

Applicable temporary information will be discarded when the session expires, terminates, or is otherwise no longer required.

### 2.3.4 Authenticated Access Workflow

Authenticated users will be able to access account-related functionality and authorized profile information.

The application will distinguish between authenticated access and authorization to persistently save analysis results.

The Save selection will determine whether finalized analysis results and recommendations are persistently retained.

| Access Type | Save Selection | Result Handling |
|---|---|---|
| Anonymous | Not available | Results remain temporary during the active session. |
| Authenticated | Disabled | Results remain temporary during the active session. |
| Authenticated | Enabled | Approved finalized results may be stored in association with the authorized account. |

When a user selects Save, the backend will verify authentication, authorization, and the requested data before creating a persistent record.

The application will communicate whether the save operation succeeds or fails.

The user's account identifier will be determined from the authenticated session rather than trusting an account identifier supplied by the client.

### 2.3.5 External Service Communication

External service requests will be initiated only when required for authorized application functionality.

The backend will manage applicable service credentials and external communication.

For weather-aware recommendations, only relevant location and forecast request information will be provided to the selected weather service.

External service failures will be handled without unnecessarily preventing unrelated application functionality.

### 2.3.6 Component Communication Constraints

- Original photographs and raw landmark coordinates will remain on the mobile device.
- Temporary analysis information will not be included in backend requests.
- Backend communication containing sensitive information will use encrypted connections.
- Persistent database operations will require appropriate authorization.
- Component interfaces will validate received information before processing it.
- Error responses will not expose sensitive personal information or internal implementation details.
- Data shared between components will be limited to information necessary for their responsibilities.

## 2.4 Architectural Constraints

The design and implementation of Personalized Style AI will be influenced by the project's development timeline, available resources, technical limitations, privacy requirements, accessibility requirements, and committed feature scope.

| Constraint | Architectural Impact |
|---|---|
| Development Timeline | Development is planned from August 2026 through April 2027. The architecture must support incremental implementation and testing. |
| Limited Funding | Technology selections will prioritize affordable, free, and open-source alternatives where feasible. |
| MVP Scope | Core functionality will be developed before advanced styling features and stretch goals. |
| Mobile Compatibility | Selected frameworks and libraries must support the intended mobile operating systems and device configurations. |
| On-Device Processing | Image-analysis models must be evaluated for mobile inference compatibility and performance. |
| Memory and Storage | Image processing and model execution must account for mobile device resource limitations. |
| Battery Consumption | Analysis operations must be evaluated for excessive processing and battery usage. |
| Image Quality | Analysis reliability may be affected by lighting, camera angle, resolution, positioning, and obstructions. |
| Privacy | Original photographs and raw landmarks must remain on-device under the current processing requirements. |
| Data Retention | Temporary analysis information must be discarded according to approved cleanup and retention procedures. |
| Network Availability | Backend-dependent features must handle unavailable or unreliable network connections. |
| Backend Resources | Available hosting and computing resources may limit concurrent requests and server-side model complexity. |
| External Services | External integrations may introduce rate limits, usage costs, licensing restrictions, or downtime. |
| Accessibility | Component interfaces and user workflows must support the applicable accessibility requirements established in the SRS. |
| Training Data | Model development and evaluation depend on the availability of appropriate and authorized datasets. |

### Architectural Feasibility

The team will evaluate whether selected on-device analysis components can satisfy functional, performance, compatibility, and privacy requirements.

Prototype evaluation will consider:

- Model compatibility with supported mobile platforms.
- Analysis execution time.
- Memory and storage consumption.
- Image-processing reliability.
- Model accuracy and recommendation quality.
- Battery and computing resource usage.
- Supported device capabilities.

If on-device processing cannot satisfy the approved requirements, alternative architectural approaches may be evaluated.

Any proposed off-device processing approach must undergo documented technical, security, privacy, and applicable regulatory review before implementation.

Approved architectural changes will be reflected in the SRS, SDD, associated diagrams, and verification documentation.

---

# 3. Technology Stack

## 3.1 Frontend

**Selected Technology:** Flutter

**Programming Language:** Dart

**Selection Status:** Selected for initial development; subject to feasibility evaluation.

Flutter will be used to develop the mobile application and provide a consistent user interface across supported mobile platforms.

The frontend will be responsible for:

- User interface and navigation.
- Account access and profile management.
- Camera access and photograph selection.
- Local image validation and preprocessing.
- Integration with on-device computer vision and machine-learning components.
- Analysis progress, retry, and cancellation.
- Displaying analysis results and styling recommendations.
- Secure communication with backend services.
- Accessibility and mobile device compatibility.

### Selection Rationale

Flutter was selected for the following reasons:

- Free and open-source framework.
- Support for Android and iOS development using a shared codebase.
- Reduced development and maintenance effort compared to separate native applications.
- Customizable user interface components.
- Support for mobile accessibility features.
- Integration with native platform functionality through plugins and platform channels.
- Compatibility with REST APIs and backend application services.
- Support for asynchronous operations.

### Technical Considerations

The team will evaluate Flutter's compatibility with the selected image-processing libraries, computer vision models, and on-device inference technologies.

Native platform integrations may be necessary if required analysis functionality is not directly supported through existing Flutter packages.

### Alternatives Considered

| Technology | Reason Not Currently Selected |
|---|---|
| React Native | Remains a viable alternative, but Flutter is currently preferred for cross-platform development and interface customization. |
| Native Android Development | Would require additional development effort to support iOS. |
| Native iOS Development | Would require additional development effort to support Android. |

Flutter represents the team's current frontend technology selection. This decision may be reconsidered if prototype development identifies significant compatibility, performance, or implementation limitations.

## 3.2 Backend

**Proposed stack.** Use Python with FastAPI to receive uploads, verify account and job access, report progress, and return results. Use Redis Queue (RQ) with Redis to queue job IDs for a Python worker. Start with one worker that shares the backend codebase. Additional workers can process independent jobs if testing shows a need.

The server worker runs the vision and styling modules. The phone submits requests and displays results. Queue entries contain job IDs, while image bytes are kept in an access-controlled temporary workspace with an expiration.

## 3.3 Database

**Proposed database.** Use PostgreSQL as the project backend's database for accounts or account references, profile settings, and saved advice. The backend is responsible for all saved-recommendation writes. It derives the owner from the authenticated session and checks the per-request Save choice. Signing in alone does not save a result.

Guest requests and signed-in requests with Save off use the temporary job workflow. The phone needs no styling database for this design. PostgreSQL deployment and the authentication provider are implementation choices for the team.

## 3.4 AI and Computer Vision

| Backend module | Prototype system | What it does |
|---|---|---|
| Image preparation | Pillow with pillow-heif and OpenCV, proposed | Decode JPG/JPEG, PNG, and HEIC/HEIF phone images. Correct orientation and check size, lighting, framing, and blur. |
| Facial mapping | Google MediaPipe Face Landmarker, selected for the prototype | Find facial points in the worker so the analysis module can locate regions such as the cheeks and eyes. |
| Personal color | OpenCV and a scikit-learn classifier, proposed | Sample usable pixels and estimate a seasonal palette from color features. |
| Body analysis | MediaPipe Pose Landmarker or measurement calculations, proposed | Estimate styling-related proportions from a full-body photo or user-entered measurements. |
| Styling advice | scikit-learn logistic regression with one classifier per advice tag, proposed | Learn suggested swatches and metals from reviewer-labeled examples. Use reviewed styling rules for a category if the model lacks sufficient labels or fails evaluation. |

Train the classifiers offline on a separate authorized dataset. Load the reviewed model version into the backend worker for live analysis. The mobile client does not run inference.

## 3.5 External Services

| System | Proposed use | Information involved |
|---|---|---|
| Supabase Auth | Optional account registration and sign-in | The backend verifies the user before saving or retrieving advice. |
| MediaPipe Tasks | Installed dependency in the project worker | Run facial mapping on the backend host. Review SDK network behavior and metrics for that deployment. Uploading a photo to the project API does not authorize sending it to another AI provider. |
| Open-Meteo | Tier 3 weather-aware recommendations | When the user requests weather-aware advice, send the selected location and forecast time. The core analysis can proceed when the weather service is unavailable. |

The core trained recommendation model runs on the project backend. Keep external service credentials on the backend.

## 3.6 Version Control and Collaboration

Use the team's StyleAnalyst-AI GitHub repository. Make small commits by topic so the architecture, data design, API, and AI changes can each be reviewed independently. For review, the team can use a short-lived feature branch, link the work to a GitHub issue, and request a teammate's review before merging.

Version the model's feature definitions, label guide, rule set, and evaluation results alongside the code. Keep credentials, user photos, personal measurements, and restricted training examples outside the repository. Update the SDD version, date, and Appendix E when integrating a document revision.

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

PostgreSQL is the proposed database for accounts, profile settings and saved style advice. The mobile app sends requests to FastAPI. The backend verifies the account through the proposed Supabase Auth service and uses the verified identity to decide which records the user can read, change or delete.

A guest can upload a photo and receive advice. Save starts off for every request, including signed-in requests. If a signed-in user selects **Save this advice**, the backend writes the recommendation and its items together before returning the advice and save status. If the write fails, the user still receives the advice. Saving profile preferences is a separate choice.

```mermaid
erDiagram
    ACCOUNT ||--o| PROFILE_SETTINGS : has
    ACCOUNT ||--o{ SAVED_RECOMMENDATION : owns
    SAVED_RECOMMENDATION ||--|{ SAVED_ADVICE_ITEM : contains
```

An account can have one settings record and any number of saved recommendations. Each saved recommendation contains at least one ordered item, such as a swatch or metal suggestion. Deleting one recommendation removes its items. Deleting an account removes its active settings and saved recommendations.

Photos, crops, landmarks, sampled colors and body measurements stay in the temporary backend workspace or worker memory. Redis/RQ queues the job ID. Section 5.3 describes cleanup of the working data and the separate window for retrieving a result.

## 5.2 Data Dictionary

**Persistent account data.** All fields listed below are required when their row exists. A user can have an account without saving settings or advice.

| Table | Field | PostgreSQL type | Purpose and rules |
|---|---|---|---|
| `account` | `account_id` | UUID | Primary key generated by the backend. |
| `account` | `auth_subject` | Text | Unique identifier from the verified sign-in provider. The provider manages credentials. |
| `profile_settings` | `account_id` | UUID | Primary key and foreign key to `account`. Allows one settings row per owner. |
| `profile_settings` | `preferences` | JSONB | Validated choices the user explicitly saves, such as preferred fit, clothing size, favorite colors or enabled categories. |
| `profile_settings` | `updated_at` | Timestamp with time zone | Server time of the last saved profile change. |
| `saved_recommendation` | `result_id` | UUID | Primary key. Reuse the same result ID on a retry to prevent a duplicate save. |
| `saved_recommendation` | `account_id` | UUID | Foreign key to the owner’s account, taken from the verified session. |
| `saved_recommendation` | `category` | Text | Supported type of advice, such as a color palette. |
| `saved_recommendation` | `catalog_version` | Text | Identifies the reviewed catalog used to display the original labels and swatch values. Keep referenced versions available. |
| `saved_recommendation` | `saved_at` | Timestamp with time zone | Server time of the successful save. Index with `account_id` for history. |
| `saved_advice_item` | `result_id` | UUID | Foreign key to the saved recommendation. |
| `saved_advice_item` | `position` | Integer | Display order starting at 1. Together with `result_id`, forms the primary key. |
| `saved_advice_item` | `advice_code` | Text | Code in the parent’s catalog version, such as `swatch_dusty_rose` or `metal_silver`. |

Individual preference keys are optional. All styles preserves explicit exclusions. A user-selected clothing size can be saved. Measurements entered for an analysis expire with the job. For the planned weather feature, a named location becomes a profile preference only if the user chooses to keep it.

**Temporary analysis job.** The backend uses these fields to run the job and deliver the result to its owner.

| Fields | Type | When used |
|---|---|---|
| `job_id`, `owner_kind`, `owner_ref` | UUID, enum, opaque identifier | Required at submission. Bind the job to a guest session or verified account. |
| `idempotency_key` | Text | Identifies a submission within its owner’s session or account. Reusing the key during the job lifetime returns the same job. |
| `notice_version`, `consented_at` | Text, timestamp | Required before a photo upload. Record which notice the user accepted and when. See Section 8.4 for separately required release records. |
| `status`, `expires_at` | Enum, timestamp | Track queued, running, completed, failed, cancelled or expired work and enforce the working-data deadline. |
| `workspace_ref` | Private storage reference | Locates working files while they exist. Clear the reference during cleanup. |
| `save_requested`, `save_status` | Boolean, nullable enum | The choice defaults to false. On successful analysis, report `not_requested`, `saved` or `failed`. |
| `result_id`, `result_payload`, `pickup_expires_at` | UUID, structured advice, timestamp | Available after successful analysis. The owner can retrieve the advice and save status until the pickup deadline. |

## 5.3 Image Storage

**Storage approach.** After the user consents, the mobile app sends the selected photo to the backend over HTTPS. The proposed FastAPI service writes the upload under a generated filename in a private directory for that job. Redis/RQ queues only the job ID. The backend worker reads the photo from the directory to run the analysis.

**Supported formats and size.** The backend accepts JPG/JPEG, PNG and HEIC/HEIF. The proposed limit is 10 MB (10,000,000 bytes) per image. The API enforces the limit during upload and validates the actual file type and decoded image dimensions before analysis.

**Retention and deletion.** When a job succeeds, fails, is cancelled or expires, the backend deletes the uploaded photo and crops and clears the working landmarks, color samples and measurements. It removes partial uploads and runs a scheduled cleanup for abandoned jobs. These inputs stay out of PostgreSQL, logs, analytics and backups. The user keeps the original photo in their camera roll. Before public uploads begin, the team will test and publish the maximum image lifetime and the separate window for retrieving results.

**Optional saving.** Save is off by default. If a signed-in user selects **Save this advice**, the backend attempts to write the generated recommendation to PostgreSQL before returning the advice and save status. Guests and users who leave Save off receive their advice without creating a saved record. All three paths use the same image cleanup rules.

## 5.4 Recommendation Data

The system will generate recommendations based on the user's profile, analysis results, preferences, and any additional context provided during the request. Recommendation data may be stored to allow users to view previous suggestions, save recommendations they like, provide feedback, and receive more personalized suggestions in the future.
Each recommendation should be associated with the user who requested it and contain enough information to identify what was recommended, why it was recommended, and what information was used to generate it.

**Potential data fields**
| Field | Description |
|---|---|
| `Recommendation ID` | Unique identifier for each recommendation |
| `User ID` | Identifies the user associated with the recommendation |
| `Recommendation Category` | Identifies the type of recommendation, such as makeup, hair, clothing, or outfit |
| `Recommendation Content` | The actual suggestions provided to the user |
| `Explanation` | Reasoning or explanation for why the recommendation was generated |
| `Color Analysis Data` | Relevant color palette or seasonal analysis used |
| `Facial Analysis Data` | Relevant facial characteristics used, if applicable |
| `Body Analysis Data` | Relevant body proportions or measurements used, if applicable |
| `Style Preferences` | User's preferences considered when generating the recommendation |
| `Occasion` | 	Event or activity the recommendation was intended for, if provided |
| `Weather Context` | Weather information considered for the recommendation, if applicable |
| `Budget` | User's budget considered during recommendation generation, if applicable |
| `Wardrobe Items` | User-owned clothing items used to generate an outfit, if applicable |
| `Date Created` | Date and time the recommendation was generated |
| `Saved Status` | Indicates whether the user saved the recommendation for later |
| `User Feedback` | Feedback provided by the user, such as liking, disliking, or requesting alternatives|

**Data handling**
- Recommendations should be associated with the correct user account.
- Only relevant information should be included for each recommendation category. For example, makeup recommendations may use color and facial analysis data, while outfit recommendations may use color, body proportions, occasion, weather, and clothing preferences.
- Optional information should not be required if the user has not provided it.
- If implemented, saved recommendations and feedback may be used to improve future recommendations and better match the user's preferences.
- Recommendations should be stored in a format that allows them to be retrieved, updated, or deleted as appropriate.

---

# 6. Interface Design

## 6.1 User Interface Overview

The Personalized Style AI mobile application will use a simple, user-friendly interface that guides users through creating a personalized style profile and viewing their recommendations. The MVP will prioritize the core functionality of the application, including anonymous access, account creation, profile information, image uploads, on-device image analysis, personal color analysis, body shape analysis, and personalized styling results.

The application will support two access options:

- **Anonymous Access:** Users can use the application's analysis features without creating an account. Their analysis results and finalized styling attributes will only be available during the active session and will not be saved persistently.
- **Account Access:** Users can create an account or sign in to an existing account. Their finalized styling attributes and analysis results can be saved and accessed in future sessions.

### 6.1.1 Welcome and Access Selection Screen

The Welcome Screen will introduce the application and allow users to select how they want to access its features.

**Primary elements:**
- Brief introduction to the application's purpose.
- Option to continue anonymously.
- Option to create an account.
- Option to sign in to an existing account.

The user will be able to access the application's core analysis features through either anonymous or account access.

### 6.1.2 Profile and Preferences Screen

This screen will collect the information needed to personalize the user's analysis and recommendations.

**Primary elements:**
- Relevant profile information.
- Style preferences.
- Additional information required by the selected analysis features.
- Option to review and update previously entered information.

For anonymous users, profile information and preferences will only be retained temporarily during the active session. For account users, permitted profile information and preferences may be saved for future sessions.

### 6.1.3 Image Upload and Review Screen

This screen will allow users to provide the images needed for their style analysis.

**Primary elements:**
- Option to upload or capture a facial photograph.
- Option to upload or capture a full-body photograph for body shape analysis.
- Instructions for taking suitable photographs, including lighting, positioning, and visibility.
- Image preview before analysis.
- Option to replace or retake an image.
- Image-quality validation and feedback.

Images will be processed on the user's device. Original photographs and temporary image-analysis data will not be intentionally saved as persistent application data.

### 6.1.4 Analysis Progress Screen

This screen will appear while the application processes the user's submitted information and photographs.

**Primary elements:**
- Processing status or progress indicator.
- Explanation that image analysis is performed on the device.
- Notification when analysis is completed.
- Appropriate error messages and options to retry when analysis cannot be completed.

### 6.1.5 My Style and Results Screen

This screen will display the user's finalized styling analysis. It will act as the central location for reviewing the results of the MVP analysis features.

**Primary elements:**
- Personal color analysis results.
- Assigned seasonal color classification.
- Recommended color palette.
- Recommended jewelry metals.
- Body shape analysis results.
- Summary of the user's finalized style attributes.

For account users, the finalized styling attributes and analysis results will be saved so they can revisit them in future sessions.

For anonymous users, results will only be available during the active session. They will not be saved persistently and will be discarded when the session ends.

### 6.1.6 Recommendations Screen

This screen will present styling recommendations generated using the user's finalized style attributes.

**Primary elements:**
- Color-based styling recommendations.
- Suggestions based on the user's seasonal color palette.
- Recommendations involving compatible colors and metals.
- Explanations of how the recommendations relate to the user's analysis.

Recommendations will be available to both anonymous and account users during their sessions. Account users may revisit saved results and associated recommendations in future sessions. Anonymous users will lose access to their recommendations when their session ends.

Additional recommendation categories, such as detailed makeup, hairstyle, and clothing recommendations, may be added as later development tiers are implemented.

### 6.1.7 Profile, Settings, and Privacy Screen

This screen will allow account users to manage their profile and saved styling information. It will also provide privacy information to all users.

**Primary elements:**
- View and update account profile information.
- Review saved styling attributes and analysis results.
- Option to update or repeat an analysis.
- Option to delete saved profile and styling data.
- Access to privacy information describing how photographs, temporary analysis data, and finalized styling attributes are handled.
- Option to sign out for account users.

Anonymous users will have access to relevant privacy information but will not have saved analysis data or a persistent profile to manage.

### 6.1.8 Home Screen

The Home Page will serve as the main navigation hub for the application. It will allow users to access the primary features of the MVP and return to their analysis results.

**Primary elements:**
- Option to begin a new style analysis.
- Option to access previously completed analysis results, when available.
- Navigation to the user's profile and preferences.
- Navigation to saved styling recommendations for account users.
- Access to application settings and privacy information.

The primary navigation will include:

- **Home:** Start a new analysis or return to the main dashboard.
- **My Style:** View completed analysis results and styling recommendations.
- **Profile:** Manage account information and preferences, when applicable.

The available features will depend on the user's access type. Account users can revisit saved analysis results, while anonymous users can only access results during their active session.

### 6.1.9 Analysis Retry State Screen

The Analysis Retry State Page will be displayed when the application cannot successfully complete an image analysis. It will inform users that an issue occurred and allow them to correct the problem or attempt the analysis again.

**Primary elements:**
- Clear notification that the analysis was unsuccessful.
- Explanation of the issue, when the application can identify the cause.
- Instructions for correcting common problems, such as poor lighting, incorrect positioning, or insufficient image quality.
- Option to return to the image upload screen and replace or retake the photograph.
- Option to retry the analysis using the existing photograph, when appropriate.
- Option to return to the Home Page.

The application will not display incomplete or unsuccessful analysis results as finalized recommendations. Temporary image-analysis data will be discarded when no longer needed, including when the user abandons or restarts the analysis.

These screens represent the proposed MVP interface. Additional screens and navigation options may be introduced as enhanced personalization and advanced styling features are developed.

## 6.2 Backend API Design

The backend API will provide a communication interface between the Flutter mobile application and the proposed FastAPI backend.

The API will follow a REST-based architecture and primarily use JSON for exchanging structured information.

Under the current processing architecture, original photographs, raw landmark coordinates, and prohibited intermediate image-analysis data will not be transmitted to the backend.

Image validation, preprocessing, feature extraction, and image-based analysis will occur locally on the mobile device.

### 6.2.1 Proposed API Endpoints

The following endpoints represent the proposed backend interface. Endpoint names and request structures may be refined during implementation.

| Endpoint | Method | Access | Purpose |
|---|---|---|---|
| `/api/v1/health` | GET | Public | Check backend availability. |
| `/api/v1/sessions/anonymous` | POST | Public | Establish a temporary anonymous session when backend functionality is needed. |
| `/api/v1/sessions/anonymous` | DELETE | Anonymous | Terminate the current anonymous session and initiate applicable cleanup. |
| `/api/v1/profile` | GET | Authenticated | Retrieve the user's profile and preferences. |
| `/api/v1/profile` | PUT | Authenticated | Update the user's profile and preferences. |
| `/api/v1/analyses` | POST | Authenticated | Save approved finalized analysis results following an affirmative Save selection. |
| `/api/v1/analyses` | GET | Authenticated | Retrieve the user's saved analysis results. |
| `/api/v1/analyses/{analysis_id}` | GET | Authenticated | Retrieve a specific saved analysis. |
| `/api/v1/analyses/{analysis_id}` | DELETE | Authenticated | Delete a specific saved analysis. |
| `/api/v1/recommendations` | POST | Anonymous or Authenticated | Generate recommendations using approved styling attributes if backend recommendation generation is selected. |
| `/api/v1/recommendations` | GET | Authenticated | Retrieve authorized saved recommendations. |
| `/api/v1/recommendations/{recommendation_id}` | DELETE | Authenticated | Delete a specific saved recommendation. |
| `/api/v1/account` | DELETE | Authenticated | Request deletion of the user's account and associated personal information. |
| `/api/v1/weather` | GET | Anonymous or Authenticated | Retrieve weather information for supported contextual recommendations. |

Weather integration and advanced recommendation history will be implemented according to their assigned development tiers in the SRS.

Account registration, sign-in, password recovery, and session refresh may be handled through the selected authentication provider rather than through custom backend endpoints.

### 6.2.2 Request and Response Design

Requests and responses will use structured JSON data where applicable.

Backend requests may contain:

- Approved derived styling attributes.
- User preferences.
- Authorized profile information.
- Relevant user-provided measurements.
- Recommendation categories.
- Applicable occasion and weather context.
- Explicit Save selections.
- Authorized record identifiers.

Backend requests shall not contain:

- Original facial or full-body photographs.
- Raw facial or body landmark coordinates.
- Temporary image crops.
- Prohibited intermediate image-analysis data.
- Unnecessary sensitive personal information.

Authentication credentials and session tokens will be transmitted using the appropriate authentication mechanism rather than being included in recommendation request bodies.

#### Example Recommendation Request

The following example represents a possible request for clothing recommendations generated through the backend.

{
    "recommendation_category": "clothing",
    "style_attributes": {
        "color_season": "Soft Summer",
        "body_shape": "Rectangle"
    },
    "preferences": {
        "preferred_styles": ["casual", "minimalist"],
        "preferred_colors": ["blue", "gray"]
    }
}

#### Example Recommendation Response

{
    "status": "success",
    "recommendations": [
        {
            "category": "clothing",
            "suggestion": "Muted blue clothing with a relaxed fit.",
            "explanation": "The suggested color aligns with the estimated seasonal palette and stated style preferences."
        }
    ],
    "limitations": []
}

These examples represent proposed data structures. Final field names, supported values, validation rules, and required fields will be established during implementation.

### 6.2.3 Authentication and Authorization

Protected backend operations will require a valid authenticated session.

The mobile application will include the appropriate access token when communicating with protected endpoints.

The backend will:

- Validate authentication tokens and session credentials.
- Determine account identity from the verified session.
- Verify ownership of requested records.
- Reject unauthorized operations.
- Restrict anonymous sessions to permitted functionality.
- Validate authorization before saving or deleting information.

The backend will not rely solely on restrictions implemented within the mobile application.

Anonymous sessions will not be authorized to create persistent saved analysis or recommendation records.

### 6.2.4 Data Validation and Security

The backend will validate incoming requests before processing them.

Validation will include:

- Required fields and supported data types.
- Permitted field values and data ranges.
- Authorized recommendation categories.
- Maximum request sizes.
- Authentication and authorization requirements.
- Ownership of requested records.
- Eligibility of information for persistent storage.

Requests containing prohibited or unexpected information will be rejected.

Sensitive communication will use HTTPS/TLS. Confidential credentials and privileged service keys will remain protected within approved backend environments.

Rate limiting and request-size restrictions will be evaluated to reduce resource exhaustion and unauthorized service usage.

### 6.2.5 API Error Handling

The backend will return appropriate HTTP status codes and structured error information.

| HTTP Status Code | Meaning | Expected Application Behavior |
|---|---|---|
| 200 | OK | Display the requested information or successful operation. |
| 201 | Created | Confirm successful record creation. |
| 202 | Accepted | Indicate that an asynchronous operation has been accepted for processing. |
| 204 | No Content | Confirm successful completion without a response body. |
| 400 | Bad Request | Inform the user that the request contains invalid information. |
| 401 | Unauthorized | Request authentication or session renewal. |
| 403 | Forbidden | Deny access to the requested functionality or information. |
| 404 | Not Found | Explain that the requested resource is unavailable. |
| 413 | Content Too Large | Reject requests exceeding approved size limits. |
| 422 | Unprocessable Content | Provide appropriate input-validation feedback. |
| 429 | Too Many Requests | Inform the user that the request limit has been reached. |
| 500 | Internal Server Error | Display a general error without exposing implementation details. |
| 503 | Service Unavailable | Communicate temporary service unavailability. |

Error responses will not expose authentication secrets, private user information, database details, or sensitive implementation information.

Detailed error-handling behavior is described in Section 9.

### 6.2.6 API Documentation and Versioning

The backend API will use versioned endpoint paths to support controlled interface changes.

FastAPI's OpenAPI documentation capabilities may be used to maintain endpoint specifications, supported parameters, request and response schemas, authentication requirements, and error responses.

API documentation will be maintained alongside the backend implementation.

Changes to API interfaces will be reviewed for compatibility with the Flutter application, security requirements, database design, and associated verification procedures.

### Related SRS Requirements

FR-01, FR-02, FR-29, FR-33, FR-34, FR-35, FR-46, FR-47, FR-48, FR-49, FR-50, NFR-02, NFR-03, NFR-09, NFR-18, NFR-29, NFR-31, NFR-32.

## 6.3 External API Interfaces

Personalized Style AI may communicate with approved external services to support authentication, weather-aware recommendations, and other authorized functionality.

External integrations will be evaluated based on functionality, compatibility, security, privacy, reliability, licensing requirements, usage limitations, and available project funding.

### 6.3.1 External Service Overview

| Service | Purpose | Integration Location | Development Scope | Status |
|---|---|---|---|---|
| Supabase Auth | Account registration, authentication, and session management. | Flutter application and backend | MVP | Proposed |
| Open-Meteo Forecast API | Weather information for contextual styling recommendations. | Backend | Tier 3 | Proposed |
| Open-Meteo Geocoding API | Convert user-entered locations into geographic coordinates. | Backend | Tier 3 | Proposed |
| External AI Services | Potential enhancement of recommendation functionality. | Backend, if approved | Future enhancement | Not currently required |

External services will not be responsible for processing original user photographs under the current architecture.

### 6.3.2 Supabase Auth Integration

**Proposed Service:** Supabase Auth

**Purpose:** Provide account registration, authentication, session management, and account-related authentication functionality.

**Documentation:** https://supabase.com/docs/guides/auth

**Flutter Integration:** https://supabase.com/docs/reference/dart/

The Flutter application may use the Supabase Flutter SDK to communicate with the authentication service.

#### Supported Operations

- Account registration.
- User sign-in.
- User sign-out.
- Session management and renewal.
- Password recovery.
- Applicable account verification.
- Authorized authentication-account deletion.

#### Information Transmitted

| Information | Purpose |
|---|---|
| Email Address | Account identification and applicable verification. |
| Password or Supported Authentication Credential | User authentication. |
| Access Token | Authorization of protected requests. |
| Refresh Token | Renewal of authenticated sessions. |
| Account Identifier | Association of authorized application records with the authenticated user. |

Only information necessary for the applicable authentication operation will be transmitted.

Original photographs, analysis results, body measurements, and styling attributes will not be included in authentication requests.

#### Authentication Workflow

1. The user selects account registration or sign-in through the Flutter application.
2. The application communicates with Supabase Auth.
3. The authentication service validates the submitted authentication information.
4. Following successful authentication, the application receives the applicable session information.
5. The mobile application protects authentication tokens using an approved secure-storage mechanism.
6. The application includes the access token when requesting protected backend functionality.
7. The backend verifies the token and determines the authenticated account identity.
8. The backend performs the appropriate authorization checks before accessing protected application information.

Privileged account-management operations, including authentication-account deletion, will be performed through authorized backend operations.

#### Failure Handling

If the authentication service is unavailable or authentication fails, the application will:

- Display an appropriate error message.
- Prevent unauthorized access to protected information.
- Allow the user to retry authentication where appropriate.
- Preserve unrelated anonymous functionality where available.

#### Usage and Cost Considerations

The team will evaluate the available Supabase service plans, authentication limits, supported security features, and applicable costs before finalizing the integration.

### 6.3.3 Open-Meteo Weather Integration

**Proposed Service:** Open-Meteo Forecast API

**Purpose:** Retrieve weather information for weather-aware outfit and styling recommendations.

**Documentation:** https://open-meteo.com/en/docs

**Proposed Endpoint:**

https://api.open-meteo.com/v1/forecast

**Request Method:** GET

The weather integration module will retrieve forecast information when a user requests a supported weather-aware recommendation.

#### Proposed Request Parameters

| Parameter | Description |
|---|---|
| `latitude` | Latitude of the selected weather location. |
| `longitude` | Longitude of the selected weather location. |
| `hourly` | Requested hourly forecast variables. |
| `timezone` | Time zone used to interpret forecast times. |
| `forecast_days` | Number of forecast days requested. |
| `temperature_unit` | Preferred temperature measurement unit. |

The application will select the relevant forecast time based on the user's requested date and time.

#### Proposed Weather Variables

| Response Field | Purpose |
|---|---|
| `temperature_2m` | Determine appropriate clothing for expected temperatures. |
| `apparent_temperature` | Consider how warm or cold conditions may feel. |
| `precipitation_probability` | Consider the likelihood of precipitation. |
| `precipitation` | Consider expected precipitation amounts. |
| `wind_speed_10m` | Consider wind conditions when recommending clothing. |
| `relative_humidity_2m` | Consider humidity when generating relevant recommendations. |
| `weather_code` | Identify general weather conditions. |
| `time` | Associate weather information with the requested forecast time. |

Only the weather variables relevant to supported styling functionality will be requested.

#### Weather Integration Workflow

1. The user provides or selects a location and applicable date and time.
2. The weather integration module obtains the geographic coordinates of the selected location.
3. The backend submits a forecast request to Open-Meteo.
4. The returned weather information is validated and normalized.
5. Relevant weather conditions are selected for the requested time.
6. Weather information is provided to the recommendation component.
7. The application displays styling recommendations that account for available weather conditions.

The weather service will not receive original photographs, styling attributes, account identifiers, or other unnecessary personal information.

#### Failure Handling

If weather information is unavailable, the application will:

- Inform the user that weather information could not be retrieved.
- Avoid presenting unavailable weather information as known.
- Continue generating recommendations using other available information where practical.
- Allow the user to retry the request.

Requests outside the supported forecast range will be handled by explaining that forecast information is not yet available.

#### Usage and Cost Considerations

Open-Meteo provides a free API option for eligible noncommercial use, subject to its applicable usage limits and terms.

The team will review rate limits, licensing conditions, attribution requirements, and applicable costs before implementing the integration.

Weather integration will not be required for MVP completion.

### 6.3.4 Location Resolution

**Proposed Service:** Open-Meteo Geocoding API

**Purpose:** Convert user-entered location names into geographic coordinates for weather requests.

**Documentation:** https://open-meteo.com/en/docs/geocoding-api

**Proposed Endpoint:**

https://geocoding-api.open-meteo.com/v1/search

**Request Method:** GET

| Parameter | Description |
|---|---|
| `name` | User-entered location name. |
| `count` | Maximum number of location matches requested. |
| `language` | Preferred language for location results. |
| `format` | Requested response format. |

The application will use relevant returned information, including location names, geographic coordinates, administrative regions, and time zones.

If multiple locations match the user's input, the application will allow the user to select the intended location.

Precise device location will not be required when a manually entered location is sufficient.

Location information will only be transmitted when necessary for authorized weather-related functionality.

### 6.3.5 External AI and Computer Vision Services

External AI services are not required for the current MVP.

The application currently intends to perform image-based analysis locally using compatible computer vision libraries and on-device inference technologies.

MediaPipe and other on-device analysis technologies will be treated as software dependencies rather than remote image-analysis APIs.

If an external recommendation service is considered in the future, the team will document:

- The purpose of the integration.
- Information transmitted to the service.
- Authentication and request requirements.
- Expected responses.
- Data collection and retention practices.
- Security and privacy implications.
- Usage limitations and costs.
- Failure-handling behavior.

Any external recommendation integration will be restricted to approved derived styling attributes and necessary contextual information.

Original photographs, raw landmarks, and prohibited intermediate analysis data will remain on-device unless an alternative architecture is formally approved.

### 6.3.6 External Service Security and Reliability

External service integrations will follow the security and privacy design established in Section 8.

The application will:

- Use HTTPS/TLS for external communication.
- Protect confidential credentials and privileged service keys.
- Limit transmitted information to necessary and authorized fields.
- Validate external service responses.
- Establish appropriate request timeouts.
- Handle rate limits and service failures.
- Avoid unnecessary repeated requests.
- Review third-party privacy and data-retention practices.
- Evaluate dependency and API changes before deployment.

External service configuration, usage limitations, and integration behavior will be documented and maintained throughout development.

### Related SRS Requirements

FR-33, FR-34, FR-35, FR-47, FR-48, FR-50, NFR-01, NFR-02, NFR-09, NFR-18, NFR-21, NFR-29, NFR-32.

---

# 7. AI and Recommendation Design

## 7.1 Analysis Pipeline

`Photo upload → Image validation → Feature extraction → Color or body analysis → Working style profile → Recommendations`

After consent, the mobile app sends the photo to FastAPI. Redis/RQ queues the job ID for a backend worker. The proposed worker uses Pillow with pillow-heif to read and orient the image and OpenCV to check lighting, blur and framing.

For a portrait, the selected pretrained Google MediaPipe Face Landmarker locates the cheeks. OpenCV samples color from those regions, and a proposed scikit-learn classifier estimates a seasonal palette. For body guidance, the proposed worker uses MediaPipe Pose Landmarker on a full-body photo or calculates proportions from measurements the user enters. If the input is unreliable, the app explains the problem and offers a retake, manual palette selection or entered measurements as appropriate.

The backend combines usable estimates and the user’s choices into a temporary style profile for that request. Guests and signed-in users receive advice. If a signed-in user selected Save, the backend attempts to save the generated advice before returning it with the save status. Photos and raw features follow the cleanup rules in Section 5.3.

## 7.2 Recommendation Logic

The proposed design is **hybrid**. Machine learning estimates the palette and ranks color and metal suggestions. Reviewed rules enforce user choices and apply context. The core workflow requires no large language model (LLM). A conversational assistant is a stretch goal.

For the prototype, the team will train one scikit-learn logistic regression classifier per advice tag using a separate, authorized set of reviewer-labeled examples. Several tags can fit one example. If a category has too few labels or its trained model fails evaluation, the backend uses reviewed rules for that category. Routine user uploads are excluded from training.

For planned outfit recommendations, the palette guides colors, available body proportions inform fit, and the user’s preferences determine eligible styles. Occasion guides formality. If the user requests weather-aware advice, the proposed Open-Meteo integration supplies forecast conditions. For example, a user who prefers navy and relaxed fits might receive a relaxed navy blazer for an interview. Rain could add a water-resistant outer layer. If the forecast is unavailable, the app can still use the occasion and preferences. **All styles** keeps explicit exclusions in effect. The system does not infer gender or interest in makeup from appearance.

## 7.3 Makeup Recommendation Logic

The user chooses which makeup categories to explore. The module uses the estimated or manually selected palette for color families, the desired look and intensity for finish, and the occasion when relevant. Budget applies when suggesting priced products. Facial landmarks are used only for supported shape or placement guidance.

| Scope | Proposed outputs |
|---|---|
| Tier 2 | Eyebrow and eyelash styles based on the requested look and supported facial features. |
| Tier 3 | Blush, bronzer and eyeshadow color families, eyeliner and lip colors, finish options, and occasion-based alternatives. Foundation and concealer suggestions give a starting shade family to try. |
| Tier 4 | General placement guidance, such as where to apply blush. The user may save an approved instruction. Facial coordinates expire with the job. |

## 7.4 Explainability

Show each suggestion with a plain-language reason tied to an input the system actually used. For example, “Soft taupe fits your muted palette. The matte finish matches the subtle daytime look you selected for your interview.” If the user chose the palette manually, identify it as their selection.

Describe palette and body results as estimates. When a photo is unreliable, explain what the user can change: “One cheek is in shadow. Face a window with indirect light and try again.” Basic uncertainty messages belong in the core workflow. Detailed explanations and alternatives follow under FR-38.

## 7.5 AI Evaluation

| Check | Planned test |
|---|---|
| Classification quality | Keep each person’s photos in one data split. Set thresholds on validation data, then test the frozen model on unseen people. Report recall and sample counts for each season, macro-F1 across seasons, and retake rates. |
| Recommendation relevance | Have reviewers rate the top three suggestions from the trained model and the rules baseline without knowing which produced them. Compare the proportion they approve. Use reviewed rules for a category if the model ties or falls below the baseline or has too few examples. |
| Consistency and image conditions | Repeat curated cases with the same inputs and model version. Compare results and retake rates across lighting, cameras and represented skin tones. Compare photo-based body guidance with measurement-based cases. |
| Context and user choice | Hold palette and preferences fixed. Change an interview to a casual outing and check formality. Change dry weather to rain and check the outer layer. Disable makeup and verify it stays excluded in every case. |
| User feedback | Ask test users which suggestions they would try and whether the reasons match their stated preferences. Record why they reject a suggestion to distinguish poor advice from an unclear explanation. |
| End-to-end behavior | Test guest, Save off, Save on, retry and failed-save paths. Verify owner access, cleanup after interruption and delivery of advice after a save failure. Measure typical response time against the proposed 10-second SRS target and report external-service delays separately. |

# 8. Security and Privacy Design

The security and privacy design of Personalized Style AI will prioritize data minimization, on-device image analysis, secure communication, restricted access, and authorized storage of personal information.

The design will follow the applicable security, privacy, consent, data-retention, and regulatory requirements established in the SRS.

## 8.1 Authentication and Authorization

The application will support anonymous and authenticated access while restricting protected information and functionality to authorized users.

### Authentication

- The application will use an established authentication solution rather than developing a custom authentication mechanism.
- Supabase Auth is currently proposed for account registration and authentication.
- Passwords will not be stored in plaintext.
- Authentication tokens and other sensitive session information will be protected using appropriate mobile platform secure-storage mechanisms.
- Authenticated sessions will be validated before protected operations are performed.
- Users will be able to sign out and terminate their authenticated session.

### Authorization

The backend will enforce authorization independently of restrictions implemented within the mobile interface.

Authorization checks will include:

- Verification of authenticated sessions.
- Verification of ownership before retrieving or modifying protected records.
- Verification of permissions before saving or deleting information.
- Denial of unauthorized requests.
- Restriction of administrative and application-level permissions according to the principle of least privilege.

The backend will determine the account owner from the validated authenticated session rather than trusting user identifiers supplied in client requests.

### Anonymous Session Management

Anonymous users will be able to access supported core analysis and recommendation functionality without creating an account.

Temporary anonymous sessions may use an application-generated session identifier and an appropriate session credential when backend communication is required.

Anonymous sessions will:

- Be restricted to their authorized temporary information.
- Not provide access to protected account records.
- Not create persistent saved styling records.
- Expire or terminate according to the approved session-management policy.

Session expiration periods and associated cleanup procedures will be established during implementation and testing.

### Related SRS Requirements

FR-01, FR-47, FR-48, FR-49, NFR-02, NFR-03.

## 8.2 Data Protection

The application will minimize the collection, transmission, and retention of personal information.

Information will be categorized according to its purpose, sensitivity, processing location, and retention requirements.

### 8.2.1 Data Classification

| Data Category | Storage Approach |
|---|---|
| Original Photographs | Temporary on-device processing only. |
| Raw Facial and Body Landmarks | Temporary on-device processing only. |
| Intermediate Image Features | Temporary on-device processing only. |
| Authentication Information | Managed through the approved authentication solution and appropriate secure storage. |
| User Profile Information | Temporary for anonymous users or authorized persistent storage for account users. |
| Derived Styling Attributes | Temporary unless approved for persistent storage by an authenticated user. |
| Finalized Analysis Results | Temporary unless an authenticated user selects Save. |
| Styling Recommendations | Temporary or intentionally saved according to applicable requirements. |
| Consent Records | Limited to information necessary to document applicable consent obligations. |
| Application Logs | Limited to authorized operational and security information. |

### 8.2.2 Data Protection Measures

The application will use the following proposed security controls:

- HTTPS/TLS for sensitive network communication.
- Backend authentication and authorization checks.
- Approved database access controls.
- Encryption at rest for sensitive persistent information where applicable.
- Mobile platform secure storage for authentication secrets.
- Restricted access to temporary application-managed information.
- Input validation before processing or storing information.
- Secure management of confidential API keys and service credentials.
- Restrictions on the collection of unnecessary personal information.
- Controlled retention and deletion procedures.

Confidential backend credentials will not be hardcoded into the mobile application or committed to the project repository.

### 8.2.3 Optional Result Storage

Persistent storage of finalized analysis results will require both authenticated access and an affirmative Save selection.

| Access Type | Save Selection | Persistent Storage |
|---|---|---|
| Anonymous | Not available | Not permitted |
| Authenticated | Disabled | Not permitted for the analysis results |
| Authenticated | Enabled | Permitted for approved finalized results |

Account authentication alone will not authorize persistent storage of analysis results.

The backend will validate the authenticated session, requested operation, and information eligible for storage before creating a saved record.

The mobile application will distinguish successful saving from failed storage requests.

### Related SRS Requirements

FR-49, NFR-01, NFR-03, NFR-18, NFR-29, NFR-31.

## 8.3 Image Privacy and On-Device Analysis

Personalized Style AI will perform supported image analyses directly on the user's mobile device under the current processing architecture.

This approach is intended to reduce unnecessary transmission and retention of sensitive personal and potentially biometric information.

### 8.3.1 Image Processing Workflow

1. The application presents the applicable image-analysis notice and obtains affirmative consent.

2. The user selects or captures a photograph for a supported analysis.

3. The application validates the photograph locally.

4. The image-processing component prepares the photograph for analysis.

5. The appropriate analysis components extract relevant visual features, landmarks, or proportions.

6. Extracted information is converted into generalized styling attributes.

7. Temporary photographs, landmarks, and intermediate information are released when they are no longer required.

8. Finalized styling attributes are used to generate or request styling recommendations.

9. Approved derived attributes may be transmitted securely when required for authorized backend functionality.

10. Finalized results remain temporary unless an authenticated user affirmatively selects Save.

### 8.3.2 Image Transmission Restrictions

Under the current processing architecture, the following information will not be transmitted off the user's device:

- Original facial photographs.
- Original full-body photographs.
- Raw facial landmark coordinates.
- Raw body landmark coordinates.
- Temporary image crops.
- Prohibited intermediate image features.
- Unnecessary image-analysis data.

These restrictions apply to project backend requests, external AI services, analytics services, remote logging systems, and third-party SDK communication.

The application will use explicitly defined request-data structures to limit backend requests to approved fields.

### 8.3.3 Temporary Data Management

The mobile application will retain temporary image-analysis information only for the duration necessary to complete authorized processing.

Where feasible, temporary image data will be maintained in memory.

If temporary application-managed files are necessary, they will use appropriately protected temporary storage and will be excluded from persistent backups where supported.

Cleanup procedures will address:

- Successful analysis.
- Failed analysis.
- Analysis cancellation.
- Analysis restart.
- Abandoned requests.
- Expired application sessions.

Temporary image-analysis data will not be intentionally retained in persistent styling records, application logs, analytics records, or unnecessary caches.

The application will not intentionally save temporary analysis photographs to the user's personal photo gallery.

Original photographs selected from the user's personal photo library will not be deleted solely because they were used for analysis.

The application cannot guarantee that every physical copy of a temporary value in device memory is immediately overwritten. Cleanup will instead focus on preventing unnecessary persistence and releasing application-managed resources.

Maximum retention periods and cleanup procedures will be established through implementation and verification.

### 8.3.4 Derived Styling Attributes

Generalized styling attributes may include:

- Estimated seasonal color classifications.
- Recommended color palettes.
- Face-shape classifications.
- Eye and eyelid characteristics.
- Eyebrow characteristics.
- Styling-related body-shape classifications.

These attributes will be treated as potentially sensitive personal information.

The application will restrict their transmission and storage according to the user's consent, requested functionality, account access, and Save selection.

Facial information will not be used for facial recognition, identity verification, or biometric authentication.

### Related SRS Requirements

FR-03, FR-05, FR-06, FR-07, FR-12, FR-26, FR-49, NFR-18, NFR-20, NFR-30.

## 8.4 External Service Security

External services may support authentication, weather integration, and other approved application functionality.

### External Service Controls

The application will:

- Restrict external requests to authorized operations.
- Transmit only information necessary for the requested functionality.
- Use encrypted network communication.
- Protect confidential service credentials.
- Validate received service responses.
- Handle service failures without exposing sensitive information.
- Evaluate third-party data collection, usage, sharing, and retention practices before integration.

Original photographs, raw landmarks, and prohibited intermediate analysis information will not be transmitted to external services under the current processing architecture.

### Recommendation Services

If an external recommendation service is introduced, its data-handling practices will be reviewed before integration.

Only approved derived styling attributes, user preferences, and necessary contextual information may be transmitted.

External recommendation services will not be permitted to receive original photographs under the current requirements.

### Library and SDK Evaluation

Third-party libraries and SDKs will be evaluated for:

- Information accessed during operation.
- Network communication behavior.
- Telemetry and analytics collection.
- Temporary and persistent storage behavior.
- Applicable data-sharing practices.
- Security updates and known vulnerabilities.
- Licensing and usage restrictions.

MediaPipe and other proposed image-analysis dependencies will undergo this evaluation before their use is approved.

The team will verify actual library behavior rather than assuming that on-device inference automatically eliminates all network communication or privacy obligations.

### Related SRS Requirements

NFR-01, NFR-18, NFR-21, NFR-22, NFR-29, NFR-31.

## 8.5 User Data Deletion

The application will support authorized deletion of saved styling information, profile data, and associated account information.

### Deletion Workflow

1. The authenticated user selects the applicable deletion option.

2. The application explains the requested operation and its consequences.

3. The backend validates authentication and authorization.

4. The backend identifies records associated with the authorized account and requested deletion scope.

5. Applicable records are removed from active application storage.

6. Associated temporary or locally cached information is removed where applicable.

7. The application communicates the status or outcome of the deletion request.

### Account Deletion

Account deletion will address:

- Account information maintained by the application.
- Associated authentication-provider records.
- User profile information and preferences.
- Saved styling attributes.
- Saved analysis results.
- Saved recommendations.
- Applicable cached information and authentication tokens.

Deletion operations will account for applicable legal retention exceptions and documented backup-retention procedures.

Any required external account-deletion mechanism will be implemented before distribution through an applicable mobile application store.

Backup and retention policies will establish how deleted information is prevented from being unintentionally restored into active user records.

Detailed deletion operations and database relationships will be documented in Section 5.

### Related SRS Requirements

FR-50, NFR-04, NFR-20, NFR-21, NFR-30.

## 8.6 Consent Management

The application will separate analysis consent, operating system permissions, approved information transmission, and authorization to persistently save results.

### Consent Workflow

1. The application presents a clear description of the requested analysis.

2. The notice identifies the information accessed, processing location, purpose, applicable transmission, and retention practices.

3. The user provides an affirmative consent selection.

4. The application verifies that applicable consent has been obtained before beginning analysis.

5. The application permits the user to decline or withdraw applicable consent.

6. The application prevents unauthorized future processing when consent is declined or withdrawn.

Where applicable, withdrawal during active analysis will terminate further unauthorized processing and initiate appropriate temporary-data cleanup.

Previously saved information will remain subject to the applicable consent, retention, and deletion requirements.

### Consent Separation

| User Action | Authorization Provided |
|---|---|
| Camera Permission | Allows the application to access the device camera. |
| Analysis Consent | Allows the disclosed image-analysis operation. |
| Authorized Information Transmission | Allows applicable disclosed information to be transmitted for the requested functionality. |
| Save Selection | Authorizes persistent storage of eligible finalized results. |

One authorization will not automatically substitute for another.

The application will record only the information necessary to document applicable consent obligations.

Consent-record requirements and retention procedures will be determined through privacy and regulatory review.

If image-processing locations or data-handling practices change, the associated notices and consent procedures will be reviewed and updated before the changes are implemented.

### Related SRS Requirements

FR-51, FR-49, NFR-19, NFR-21, NFR-22, NFR-24.

## 8.7 Threat Modeling

The team will evaluate potential security and privacy threats associated with the mobile application, backend, database, authentication provider, and external services.

The following table identifies preliminary threats and proposed mitigation measures.

| Threat | Potential Impact | Proposed Mitigation |
|---|---|---|
| Unauthorized account access | Exposure of personal styling information. | Established authentication and secure session handling. |
| Cross-user data access | Exposure, modification, or deletion of another user's records. | Backend ownership and authorization checks. |
| Unauthorized persistent storage | Retention of information without user approval. | Explicit Save selection and backend storage validation. |
| Unintended image transmission | Exposure of sensitive photographs or raw facial information. | Restricted request schemas, dependency review, and network verification. |
| Malformed image input | Application instability or unexpected processing behavior. | Image format, size, and input validation. |
| Resource exhaustion | Device instability or backend service interruption. | Processing timeouts, request limits, and resource management. |
| Credential exposure | Unauthorized access to protected services or accounts. | Secure storage and controlled secret management. |
| Sensitive application logs | Exposure of personal information. | Restricted logging and sensitive-data filtering. |
| Incomplete temporary-data cleanup | Unnecessary retention of sensitive information. | Cleanup procedures, retention limits, and failure-path testing. |
| Insecure communication | Unauthorized interception or modification of information. | HTTPS/TLS and appropriate certificate validation. |
| Vulnerable dependencies | Security or privacy compromise. | Dependency review, updates, and vulnerability monitoring. |
| Third-party service data collection | Unauthorized sharing or retention of personal information. | Service and SDK privacy review before integration. |
| Unapproved model or architecture changes | Unexpected processing behavior or privacy violations. | Version control, evaluation, and formal change management. |

Threats and mitigation strategies will be reviewed as the architecture and technology stack evolve.

---

# 9. Error Handling

Personalized Style AI will implement consistent error-handling procedures across the mobile application, on-device analysis components, backend services, database, and external service integrations.

Error handling will prioritize application reliability, user understanding, accessibility, security, privacy, and recovery from unsuccessful operations.

## 9.1 Error Handling Approach

Errors will be handled by the component responsible for the affected operation and communicated to other components through defined interfaces when necessary.

The application will:

- Validate user input before processing.
- Detect and handle expected processing failures.
- Provide clear, understandable, and accessible error messages.
- Provide corrective instructions when the cause of an error can be identified.
- Allow users to retry or cancel unsuccessful operations where appropriate.
- Preserve unaffected application functionality.
- Avoid presenting incomplete or unreliable analysis results as finalized results.
- Prevent disclosure of sensitive information and internal implementation details.
- Release temporary data and processing resources when they are no longer required.

The Flutter application will present user-facing error messages, while local analysis components and backend services will provide structured error information.

Backend API errors will follow the response conventions established in Section 6.2.5.

## 9.2 Error Scenarios and Responses

### 9.2.1 User Input and Image Analysis Errors

| Error Scenario | Expected System Response |
|---|---|
| Unsupported image format | Reject the image and identify supported formats. |
| Image exceeds supported file size | Reject the image or offer an appropriate resizing option. |
| Corrupted or unreadable image | Inform the user and request another photograph. |
| Insufficient lighting | Explain the image-quality issue and provide corrective guidance. |
| Blurry or obstructed image | Request a clearer or unobstructed photograph. |
| Incorrect facial or body positioning | Provide positioning instructions and allow another attempt. |
| Multiple faces detected | Request a photograph containing only the intended individual. |
| Missing required measurements | Identify missing information or offer an alternative input method. |
| Invalid measurements | Identify invalid values and allow the user to correct them. |
| Camera permission denied | Explain the permission requirement and offer existing photo selection where available. |
| Analysis consent declined | Prevent image analysis while preserving unrelated functionality. |
| Unsupported device capabilities | Explain the limitation and provide alternative input methods where available. |
| Insufficient memory or processing resources | Safely terminate the affected operation and release unnecessary resources. |
| Analysis timeout | Notify the user and provide retry or cancellation options. |
| Model inference failure | Prevent invalid results from being finalized and provide appropriate recovery options. |
| Uncertain classification | Communicate uncertainty and offer another analysis attempt or supported alternative input. |
| Analysis cancelled | Terminate the affected operation and perform applicable temporary-data cleanup. |

### 9.2.2 Authentication and Data Management Errors

| Error Scenario | Expected System Response |
|---|---|
| Invalid login credentials | Display an appropriate authentication error without exposing sensitive account information. |
| Authentication service unavailable | Explain temporary unavailability and preserve supported anonymous functionality. |
| Expired authenticated session | Require session renewal or sign-in before protected operations continue. |
| Expired anonymous session | Terminate access to the expired session and discard applicable temporary information. |
| Unauthorized data access | Reject the request without exposing protected information. |
| Database connection failure | Communicate temporary service unavailability without exposing database details. |
| Save operation unsuccessful | Inform the user that the results were not saved and provide an appropriate retry option. |
| Profile update unsuccessful | Inform the user and prevent incomplete or invalid persistent updates. |
| Data deletion unsuccessful | Communicate the deletion status and provide an appropriate recovery procedure. |
| Requested record unavailable | Inform the authorized user that the requested information is unavailable. |

### 9.2.3 Network and External Service Errors

| Error Scenario | Expected System Response |
|---|---|
| Network connection unavailable | Preserve supported on-device functionality and identify unavailable backend-dependent features. |
| Backend request timeout | Inform the user and allow an appropriate retry. |
| Backend service unavailable | Communicate temporary unavailability without unnecessarily interrupting local analysis. |
| Invalid API response | Reject the invalid response and prevent unreliable information from being displayed. |
| API request limit exceeded | Inform the user and restrict repeated requests according to the applicable rate limit. |
| Weather service unavailable | Continue generating recommendations without weather information where practical. |
| Location cannot be resolved | Request clarification or allow the user to select another location. |
| Requested forecast unavailable | Explain that weather information is unavailable for the requested date or time. |
| External recommendation service failure | Use an approved fallback method where available or communicate the limitation. |

External service error handling will apply when the corresponding integrations are implemented.

### 9.2.4 Recommendation Errors

| Error Scenario | Expected System Response |
|---|---|
| Insufficient analysis information | Request necessary information or generate supported recommendations using available attributes. |
| Conflicting user preferences | Request clarification or provide appropriate alternatives. |
| Unsupported recommendation category | Explain that the requested functionality is unavailable. |
| No suitable recommendations generated | Communicate the limitation and provide alternative suggestions where supported. |
| Low-confidence recommendation | Communicate relevant uncertainty and limitations. |
| Recommendation generation failure | Prevent unsupported suggestions from being presented as valid results and provide recovery options. |

## 9.3 Error Recovery and Resource Cleanup

### 9.3.1 Retry and Cancellation

The application will provide recovery options appropriate to the unsuccessful operation.

Available recovery options may include:

- Correcting invalid input.
- Replacing or retaking a photograph.
- Retrying an analysis.
- Retrying a backend request.
- Selecting an alternative input method.
- Cancelling the current operation.
- Returning to the Home Screen.

Automatic retries may be used for temporary network or external service failures when repeating the request is safe.

Retry attempts will be limited to avoid excessive resource consumption and unnecessary service requests.

Operations involving persistent storage or data deletion will be designed to prevent unintended duplicate records or repeated side effects during retries.

### 9.3.2 Temporary Data Cleanup

Temporary data and processing resources will be released when an operation completes, fails, is cancelled, or is abandoned.

Cleanup procedures will address:

- Temporary photographs.
- Intermediate image-processing data.
- Raw facial and body landmark coordinates.
- Temporary model inputs and outputs.
- Unnecessary application-managed files.
- Expired session information.
- Associated memory and processing resources.

Temporary photographs may remain available for an explicitly requested retry when necessary and permitted by the approved retention policy.

Original photographs, raw landmarks, and prohibited intermediate analysis information will remain on-device under the current processing architecture.

Cleanup operations will not delete original photographs from the user's personal photo library solely because they were selected for analysis.

### 9.3.3 Application State Recovery

The application will maintain a consistent state following unsuccessful operations.

If an operation fails:

- Previously completed valid results will not be unintentionally overwritten.
- Incomplete analysis results will not be presented as finalized results.
- Failed storage operations will not be reported as successful.
- Unauthorized or incomplete database updates will be prevented.
- Unaffected application components will remain available where practical.

Interrupted operations and abandoned temporary data will be addressed when the application resumes or restarts.

## 9.4 Error Logging

Application components will record appropriate error information to support troubleshooting, maintenance, performance evaluation, and security monitoring.

Error records may include:

- Date and time of the error.
- Affected application component.
- Error category or identifier.
- Severity level.
- Operation status.
- Non-sensitive diagnostic information.
- A request or correlation identifier where appropriate.

Error records will not contain:

- Plaintext passwords.
- Authentication tokens.
- Confidential API keys.
- Original user photographs.
- Raw facial or body landmark coordinates.
- Unnecessary personal measurements.
- Unnecessary sensitive personal information.

User-facing error messages will not expose stack traces, database connection information, internal file paths, or confidential implementation details.

Access to diagnostic information will be restricted to authorized personnel and application processes.

Detailed logging and monitoring procedures will be documented in Section 11.3.

Error-handling behavior will be evaluated through the testing procedures established in Section 10.

### Related SRS Requirements

FR-03, FR-04, FR-05, FR-26, FR-35, FR-48, FR-49, FR-50, FR-51, FR-52, FR-53, NFR-03, NFR-05, NFR-06, NFR-09, NFR-13, NFR-18, NFR-19, NFR-20, NFR-26, NFR-30, NFR-31, NFR-32.

---

# 10. Testing Strategy

## 10.1 Unit Testing

Unit testing will be conducted across all components of the application to ensure that every feature works as it is intended to, producing expected results and outcomes.
Unit testing will occur with the following features:

Input validation will be tested by uploading different image types. Accepted file types such as JPG/JPEG, PNG, and HEIC/HEIF should be accepted and unaccepted file types should be rejected and prompt for a retry. Incorrectly entering user measurements should result in rejection or retry and the same is to be expected with incorrect or inappropriate occasion input.

Image processing will be tested using many uploaded images of varying quality, lighting, user face positioning, and number of people present in the photo. This will ensure that images can be properly processed if quality, lighting, and all other requirements are sufficient and that images that can't be process are rejected.

Personal color analysis will be tested to ensure that color values can correctly be extracted from an image and that analysis results and color classification logic is valid.

Facial and body analysis will both be tested using photos but the body analysis specifically must also be tested by manually entering measurements as well. Proportions and measurements need to be accurately extracted from images and proportions need to be accurately transferred to styling recommendations. Incomplete or illegitimate measurements should be flagged and the user needs to be prompted to retry.

The recommendation module will be tested to ensure that recommendation filters respect analysis results and user preferences. Style recommendations for all features clothing, hair, makeup, and glasses will be tested. Recommendation explanations need to be valid and accurate to ensure to AI does not generate unsupported advice.

Account and profile module will be tested to ensure that profile creation and updates can occur successfully. It will need to be verified that the app can function the same for users that choose not to have an account and users that do want to have an account.

Weather integration will need to be tested to ensure that recommendations can cater to the current weather conditions if properly implemented. Temperature, precipitation, wind, humidity, and sun exposure should all be considered when making style recommendations but also the app should still be able to function if weather information is unavailable. 

## 10.2 Integration Testing

Integration testing will be conducted to ensure that the components of the app are able to successfully communicate information with each other and work together to complete tasks.
Integration testing will be conducted between the following componenets:

The image processing and analysis need to be tested to ensure that images are being sent to the correct analysis module, for instance a face image should not be sent to the body analysis module or an unacceptable or low quality image should not be sent to any analysis module and should be rejected. It also needs to be verified that the image data acquired from processing to be used in the analysis is properly deleted.

The analysis component needs to be tested with the recommendation module to ensure that the analysis information is correctly reflected in the recommendations and explained in detail. Color, face, and body analysis results as well as user preferences need to be factored into the recommendations.

The frontend needs to be tested with the backend to ensure that all user inputs and uploads are transferred to the backend to be processed. The backend must also be able to communicate the analysis progress as well as any errors that come up.

The backend and database needs to be tested together to ensure that users with accounts can successfully save their user profile, personal preferences, and recommendations. Also saved information from the databases needs to be associated with the correct user. It needs to be verified that users without accounts do not have their information stored or saved in any way.

The integrated weather module needs to be tested with the recommendation module to verify that external weather information is correctly used to influence clothing recommendations. It needs to be tested that the app can still function and produce recommendations even when the weather information is not provided.

## 10.3 System Testing

User workflows from opening the app to displaying recommendations.

User workflow without an account:
1. User opens the app and selects option to get started without an account.
2. User selects style preferences and optional personal information.
3. User has to accept the facial analysis/biometric laws agreements.
4. User uploads a face image and optional full-body image.
5. User selects analyze my style option.
6. Analysis results are displayed to the user.
7. User selects explore my recommendations
8. Recommendations are displayed to the user.

User workflow with an account:
1. User opens the app and selects option to sign in.
2. User enters account credentials and signs in.
3. User's style preferences and optional personal information is saved from last session but can be updated if necessary.
4. User only has to accept the facial analysis/biometric laws agreements if they hadn't before.
5. User can upload a new face image and optional full-body image or use a previous one.
6. User selects analyze my style option.
7. Analysis results are displayed to the user.
8. User selects explore my recommendations.
9. Recommendations are displayed to the user and saved.

## 10.4 Security and Privacy Testing

Security and privacy testing will be conducted to ensure that user's information is protected while using the app. With the app handling the information  and images of potentially vulnerable users, security and privacy needs to be the primary focus of the development team.

User Authentication will need to be verified for users that choose to own an account. Only authenticated users can view, update, or delete their account information and accounts should not be accessible by using the same style preferences. The only way to access an account should be through the use of the correct credentials.

Data protection will need to be tested to ensure that data is correctly communicated between the backend and the databases, and sensitive information is not unprotected in some way. Information stored in user's profiles needs to be protected using database access controls. External service requests should contain only the information that is necessary, for instance the recommendation module should only call the external weather service for the current weather conditions and nothing more.

Error handling will be tested to ensure that invalid or unaccepted requests are rejected and that the entry of an invalid request does not create vulnerabilities. Repeated failed authentication attempts are to be considered suspicious and may result in a warning message or the account being locked.

Data deletion will be tested to verify that users have the options to delete their profile information, analysis results, uploaded images, and recommendations. An account could also be deleted and this would result in the deletion of all the account information as well as the deletion of access to the account. It will need to be tested that deletion requests will only work and delete the information of the user that makes the request.

## 10.5 Acceptance Criteria

| SRS Requirement | Test/Verification | Expected Result |
|---|---|---|
| FR-01 | Use app without signing in | User can use app anonymously |
| FR-02 | Create and update profile information | Profile is accepted or updated successfully |
| FR-03 | Upload a valid image | Image is accepted |
| FR-04 | Upload images with poor quality | Quality problems can be identified and explained |
| FR-05 | Upload images that need to be resized or adjusted in someway | Images are correctly preprocessed and discarded afterwards |
| FR-06 | Upload face and full body images | Face and body features are correctly identified |
| FR-07 | Upload face image | Facial features are correctly identified |
| FR-08 | Complete analysis and request hair style recommendations | Hair recommendations are provided using analysis results |
| FR-09-FR10 | Complete analysis and request eyelash or eyebrow recommendations | Eyelash and eyebrow recommendations are provided |
| FR-11 | Request eyewear recommendations | Eyewear recommendations are provided |
| FR-12 | Upload an acceptable face image | App can perform a successful color analysis using the image |
| FR-13 | Upload several images of the the faces of different people | App can successfully perform seasonal color classification |
| FR-14 | Generate a personal color palette and request metal-tone recommendations | Recommended colors and supported jewelry metal suggestions are displayed. |
| FR-15 | Generate recommendations using a color palette | Palette affects relevant suggestions |
| FR-16–FR-25 | Request makeup recommendations | Supported makeup categories and explanations are returned |
| FR-26 | Upload a full-body image or enter body measurements | Supported full-body photographs or measurements produce styling-related body-shape estimates without transmitting original photographs off-device. |
| FR-27 | Request clothing recommendations and upload full-body image or enter body measurements | Clothing recommendations consider available body-shape information and user preferences. |
| FR-28 | Request to view alternative clothing recommendations | Supported clothing alternatives are provided using respectful and preference-oriented language. |
| FR-29 | Complete an analysis and save profile preferences | Available analysis results and user preferences are combined into a unified style profile. |
| FR-30 | Requests recommendations using multiple attributes | Integrated recommendations consider multiple relevant styling attributes when available. |
| FR-31 | Enter a variety of different occasions | Users can specify an occasion or context for supported recommendations. |
| FR-32 | Request outfits of different occasions | Outfit recommendations consider the requested occasion and relevant available styling information. |
| FR-33 | Enter a location | Users can enter or select a location for supported weather-aware recommendations. |
| FR-34 | Request weather information for specific locations and times | Relevant weather information is retrieved from the selected weather service when available. |
| FR-35 | Simulate weather service failure | System handles the failure gracefully |
| FR-36 | Enter natural-language styling questions | Users can submit supported natural-language styling requests. |
| FR-37 | Submit a styling request with incomplete information | Relevant follow-up questions are provided when required information is missing or ambiguous. |
| FR-38 | Request recommendations | Supported detailed recommendation explanations identify relevant analysis results, preferences, contextual information, and limitations. |
| FR-39 | Request clothing attributes | If implemented, the clothing catalog stores and retrieves the required clothing item attributes. |
| FR-40 | Generate an outfit using available clothing | If implemented, outfit generation combines supported clothing items into coordinated outfit suggestions. |
| FR-41 | User enters clothes they already own | If implemented, users can manage supported wardrobe items and use them in outfit recommendations. |
| FR-42 | User selects feedback option after receiving recommendations | Users can provide supported feedback on recommendations. |
| FR-43 | User feedback is accepted | If implemented, preference adaptation appropriately incorporates previously provided user feedback. |
| FR-44 | User sign into account and views their profile | Authenticated users can retrieve previously saved recommendation history when this functionality is implemented. |
| FR-45 | User selects save or remove options on their profile style preferences | Authenticated users can individually save and remove supported favorite styles when this functionality is implemented. |
| FR-46 | User updates their profile | Updated user preferences and profile information are reflected in subsequent recommendations. |
| FR-47 | Create an account using valid and invalid registration information. | Users can create an optional account without account creation being required for anonymous access. |
| FR-48 | Sign in and sign out using valid and invalid credentials. | Registered users can sign in and sign out securely, and protected information requires authentication. |
| FR-49 | Attempt to save results with an account and without an account | Anonymous users cannot persistently save analysis results. Authenticated users can save approved finalized results only after affirmatively selecting Save. |
| FR-50 | Submit account deletion and saved-data deletion requests | Authorized users can request deletion of their account and associated personal information. |
| FR-51 | Attempt to begin image analysis without providing consent, then repeat after affirmatively consenting | Applicable image analysis cannot begin without affirmative user consent. Declining consent does not prevent access to unrelated functionality where available. |
| FR-52 | Monitor analysis preparation, validation, processing, recommendation generation, completion, failure, and cancellation | The application communicates local analysis progress, completion, failure, and applicable recommendation request status. |
| FR-53 | Retry, replace, retake, and cancel an analysis | Users can retry or cancel supported analyses and return to the main interface without completing an analysis. |
| NFR-01 | Review privacy policy and monitor data access | Privacy disclosures accurately describe on-device processing, derived information transmission, optional storage, retention, and deletion practices. |
| NFR-02 | Review authentication implementation | Passwords are not stored in plaintext, authentication secrets are protected, and authentication information is excluded from logs and analytics. |
| NFR-03 | Attempt cross-user data access | Access is denied |
| NFR-04 | Request deletion of an account and associated personal information | Authorized deletion requests remove applicable persistent information according to documented retention and deletion requirements. |
| NFR-05 | Submit images with different quality levels and compare confidence of analysis | Unreliable or uncertain classifications are communicated as estimates rather than guaranteed facts. |
| NFR-06 | [TBD] | Supported image-quality problems produce understandable feedback and appropriate corrective instructions. |
| NFR-07 | [TBD] | Recommendations consistently consider relevant available analysis results, preferences, and contextual information. |
| NFR-08 | [TBD] | Local analysis and recommendation processing times are measured against approved targets under documented device, input, network, and workload conditions. |
| NFR-09 | [TBD] | External service failures produce appropriate messages or supported fallback behavior without unnecessarily preventing unrelated functionality. |
| NFR-10 | [TBD] | The system supports the approved concurrent-user workload and associated resource requirements. |
| NFR-11 | [TBD] | Supported mobile screen sizes, resolutions, orientations, and display settings provide usable interfaces without loss of essential functionality. |
| NFR-12 | [TBD] | Applicable text contrast, non-text contrast, color-independent communication, descriptive color labels, and text-resizing requirements are verified. |
| NFR-13 | [TBD] | Interface text and recommendations use clear, respectful, understandable, and inclusive language. |
| NFR-14 | [TBD] | Representative evaluation cases assess recommendation inclusion across varied appearances, body sizes, proportions, gender presentations, and personal preferences. |
| NFR-15 | [TBD] | The application does not produce numerical attractiveness scores or rank personal worth based on appearance. |
| NFR-16 | [TBD] | Supported recommendations identify the main available factors that influenced their generation. |
| NFR-17 | [TBD] | Users can express preferences that differ from conventional styling guidance. |
| NFR-18 | [TBD] | Network traffic and application behavior are inspected to verify that original photographs, raw landmarks, and prohibited intermediate image data are not transmitted off-device. |
| NFR-19 | [TBD] | Analysis notices are displayed before applicable image analysis, affirmative consent is required, and operating system camera permissions are handled separately. |
| NFR-20 | [TBD] | Device storage, caches, logs, and application behavior are evaluated to verify that temporary image-analysis data is discarded following successful, failed, cancelled, and abandoned analyses. |
| NFR-21 | [TBD] | Applicable platform privacy disclosures, permissions, account-deletion mechanisms, and data-handling practices are verified. |
| NFR-22 | [TBD] | Applicable biometric privacy requirements are evaluated against the current on-device processing workflow, with qualified legal review obtained before public release. |
| NFR-23 | [TBD] | Statements about local processing, information transmission, accuracy, storage, and deletion accurately reflect application behavior. |
| NFR-24 | [TBD] | Children's privacy applicability is evaluated and applicable obligations are addressed before public release. |
| NFR-25 | [TBD] | Health information privacy, breach notification, and other identified regulatory applicability are evaluated and documented. |
| NFR-26 | [TBD] | Supported screen readers and assistive technologies can identify and navigate essential application content and controls. |
| NFR-27 | [TBD] | Touch-target dimensions, spacing, alternative interactions, and supported motor-accessibility controls satisfy approved criteria. |
| NFR-28 | [TBD] | Clothing recommendations consider varied body sizes, respect user preferences, and avoid body-shaming language. |
| NFR-29 | [TBD] | Approved derived styling attributes, authentication information, recommendations, and other sensitive information are transmitted through approved encrypted connections. |
| NFR-30 | [TBD] | Temporary device-side analysis data and applicable backend session data are removed according to approved retention and cleanup requirements. |
| NFR-31 | [TBD] | Application logs do not contain prohibited personal information, original photographs, raw landmarks, passwords, or authentication secrets. |
| NFR-32 | [TBD] | Approved mobile processing, memory, image-size, backend request, and resource limits are evaluated and enforced. |
| NFR-33 | [TBD] | Component responsibilities, interfaces, and version-controlled project changes are documented. |
| NFR-34 | [TBD] | The application operates on supported mobile devices and operating system versions. |
| NFR-35 | [TBD] | Selected analysis and recommendation models are evaluated against approved quality criteria, with documented limitations, authorized datasets, and evaluation results. |

---

# 11. Deployment and Maintenance

## 11.1 Development Environment

Personalized Style AI will be developed using a combination of mobile application development tools, backend development frameworks, computer vision libraries, database technologies, and version-control tools.

The development environment will prioritize affordability, compatibility, reproducibility, maintainability, and collaboration.

### 11.1.1 Development Technologies

| Category | Technology | Status |
|---|---|---|
| Development Operating System | Windows, macOS, or Linux, depending on development requirements | Supported as applicable |
| Mobile Framework | Flutter | Selected |
| Mobile Programming Language | Dart | Selected |
| Backend Programming Language | Python | Proposed |
| Backend Framework | FastAPI | Proposed |
| Backend Application Server | Uvicorn | Proposed |
| Database | PostgreSQL | Proposed |
| Authentication Provider | Supabase Auth | Proposed |
| Facial Landmark Detection | MediaPipe Face Landmarker | Prototype candidate |
| Body Landmark Detection | MediaPipe Pose Landmarker | Prototype candidate |
| Image Processing | OpenCV and compatible mobile libraries | Under evaluation |
| Machine Learning Development | Python and scikit-learn | Proposed |
| Mobile Inference Runtime | LiteRT, Core ML, ONNX Runtime Mobile, or compatible alternatives | Under evaluation |
| Version Control | Git | Selected |
| Repository Hosting | GitHub | Selected |
| Documentation | Markdown | Selected |
| Weather Integration | Open-Meteo | Proposed for a later development tier |

Final technology versions and dependency requirements will be established during implementation.

### 11.1.2 Development Tools

| Tool | Purpose |
|---|---|
| Visual Studio Code | Source-code development and debugging. |
| Android Studio | Android SDK management, emulator configuration, and mobile testing. |
| Xcode | iOS development, compilation, and testing where macOS resources are available. |
| Flutter DevTools | Mobile application debugging and performance evaluation. |
| Jupyter Notebook or Google Colab | Model development, experimentation, training, and evaluation. |
| Swagger UI | Backend API documentation and endpoint testing. |
| Postman or curl | API request testing and troubleshooting. |
| pgAdmin or PostgreSQL CLI | Database development and management. |
| GitHub Issues | Development tasks, defect tracking, and unresolved design decisions. |

The listed development tools represent proposed options. Individual team members may use alternative compatible tools.

### 11.1.3 Mobile Development and Testing

The Flutter application will be developed and tested using supported mobile emulators and physical devices.

Mobile development and testing will evaluate:

- User interface functionality.
- Navigation and application state management.
- Camera and photograph selection.
- Image validation and preprocessing.
- On-device computer vision and model inference.
- Memory and processing resource usage.
- Secure backend communication.
- Accessibility and mobile platform compatibility.

Physical devices will be used where available to evaluate camera behavior, inference performance, battery usage, and hardware-specific limitations.

iOS compilation and device testing will depend on access to the necessary Apple development hardware and software.

Supported operating system versions and minimum device requirements will be established through prototype testing.

### 11.1.4 Backend Development

The proposed FastAPI backend will initially be developed and tested within a local development environment.

Backend development will include:

- Local API execution.
- Authentication and authorization testing.
- Database communication.
- Request and response validation.
- Saved-result management.
- Account and data deletion.
- External service integration.
- Error handling and logging.

Python virtual environments and dependency-management files will be used to isolate backend dependencies and support reproducible development environments.

The backend may be accessed by mobile emulators or authorized physical test devices through appropriately configured development connections.

### 11.1.5 Database Development

PostgreSQL will be evaluated as the application's persistent database.

Database development will include:

- Entity and relationship implementation.
- Database schema creation.
- Field and relationship validation.
- Access-control testing.
- Authorized record creation, retrieval, modification, and deletion.
- Database migration management.
- Backup and recovery testing.

Development and testing databases will use synthetic or appropriately authorized test information.

Sensitive production information will not be copied into development environments without appropriate authorization and safeguards.

### 11.1.6 Model Development Environment

Computer vision and machine-learning models may be developed, trained, and evaluated using local development computers or approved computing environments such as Google Colab.

Model development will include:

- Authorized dataset preparation.
- Feature extraction and preprocessing.
- Classification and recommendation model development.
- Model training and evaluation.
- Model conversion for compatible inference environments.
- Model accuracy and performance testing.
- Model version management.

Only authorized datasets will be used for training and evaluation.

Photographs submitted through normal application use will not automatically be collected or reused for model training.

Approved model artifacts will be integrated into the mobile application or backend according to their designated processing locations.

### 11.1.7 Development Configuration and Collaboration

Development configuration will be maintained to support consistent application setup across team members.

Configuration documentation will include:

- Required software and dependency versions.
- Mobile SDK requirements.
- Backend installation and execution procedures.
- Database configuration.
- Model dependencies and artifacts.
- Environment variable requirements.
- Testing procedures.

Sensitive credentials, authentication tokens, database passwords, and confidential API keys will not be committed to the project repository.

The team will use Git and GitHub to maintain source code, documentation, development tasks, and approved design decisions.

Development setup instructions will be maintained in the project README or associated development documentation.

### Related SRS Requirements

NFR-08, NFR-10, NFR-18, NFR-31, NFR-32, NFR-33, NFR-34, NFR-35.

## 11.2 Deployment Environment

Personalized Style AI will use a deployment approach that separates the mobile application, backend services, persistent database, and external service integrations.

The deployment environment will prioritize affordability, security, privacy, reliability, maintainability, and compatibility with the selected architecture.

Because the project currently has no dedicated funding, initial development and testing will primarily occur within local development environments.

A hosted deployment may be established after the core components have been implemented and evaluated.

### 11.2.1 Deployment Components

| Component | Proposed Deployment Location | Status |
|---|---|---|
| Flutter Mobile Application | Supported user mobile devices | Selected approach |
| Image Preprocessing | User's mobile device | Selected approach |
| Image Analysis Models | User's mobile device | Selected; subject to feasibility |
| Recommendation Engine | Mobile device, backend, or hybrid | Under evaluation |
| FastAPI Backend | Local development environment or approved hosting service | Proposed |
| PostgreSQL Database | Local database or approved managed database service | Proposed |
| Supabase Auth | Managed authentication service | Proposed |
| Open-Meteo | External weather service | Proposed for a later development tier |
| Model Training Environment | Local development computers or approved computing environment | Under evaluation |

Original photographs, raw landmark coordinates, and prohibited intermediate image-analysis data will remain on-device under the current architecture.

Backend and database deployment environments will only process information authorized for their respective responsibilities.

### 11.2.2 Deployment Stages

Deployment will occur incrementally as application components are implemented and verified.

| Stage | Purpose | Environment |
|---|---|---|
| Development | Implement and test individual components. | Local computers, emulators, and development databases. |
| Integration | Verify communication between application components. | Controlled local or shared testing environment. |
| Prototype | Evaluate core application workflows and technical feasibility. | Physical test devices and approved backend environments. |
| Capstone Demonstration | Demonstrate completed MVP functionality. | Controlled demonstration environment. |
| Production | Provide application access to intended users if approved. | Approved mobile distribution and hosted services. |

Progression between deployment stages will depend on the completion of applicable functional, security, privacy, accessibility, performance, and verification requirements.

Public application distribution is not automatically required for completion of the capstone MVP.

### 11.2.3 Mobile Application Deployment

The Flutter mobile application will be compiled into platform-compatible application builds.

During development, the application may be installed on supported emulators and authorized physical devices.

Potential mobile distribution methods include:

- Android application packages for controlled testing.
- Android development and testing distribution channels.
- Apple development and testing distribution channels, subject to available resources.
- Official mobile application stores if public release is approved.

Platform-specific signing, distribution, developer account, and application-store requirements will be evaluated before public deployment.

Mobile application builds will include the approved on-device image-analysis components and model artifacts required for supported functionality.

Application updates will be evaluated for compatibility with existing backend interfaces, model versions, and supported device configurations.

### 11.2.4 Backend and Database Hosting

The proposed FastAPI backend and PostgreSQL database will initially be developed and tested locally.

Hosted deployment alternatives will be evaluated when remote backend access becomes necessary.

| Hosting Alternative | Potential Advantages | Considerations |
|---|---|---|
| Local Development Computer | Minimal hosting costs and direct development control. | Limited availability and unsuitable for unrestricted public access. |
| University-Provided Infrastructure | May provide computing resources within the academic environment. | Availability, authorization, and institutional restrictions must be evaluated. |
| Free-Tier Cloud Hosting | May support remote testing and prototype deployment with limited costs. | Resource limits, service availability, and usage restrictions must be evaluated. |
| Managed Database Hosting | Reduces database administration and maintenance responsibilities. | Storage limits, access controls, backup availability, and costs must be evaluated. |
| Virtual Private Server | Provides greater control over deployment and configuration. | Introduces hosting costs and additional security and maintenance responsibilities. |

A final hosting provider has not been selected.

Hosting selection will consider:

- Available funding.
- Backend computing requirements.
- Database storage requirements.
- Network availability.
- Secure communication support.
- Access-control capabilities.
- Backup and recovery functionality.
- Data-handling and retention practices.
- Service reliability.
- Maintenance requirements.

### 11.2.5 Environment Configuration

Development, testing, and deployed environments will use appropriately separated configuration settings.

Environment variables or approved configuration-management mechanisms will be used for backend and service configuration.

Potential configuration values include:

| Configuration Variable | Purpose |
|---|---|
| `APP_ENV` | Identifies the development, testing, or production environment. |
| `DATABASE_URL` | Provides the authorized database connection configuration. |
| `SUPABASE_URL` | Identifies the configured authentication service. |
| `SUPABASE_PUBLISHABLE_KEY` | Provides the client-compatible authentication service configuration. |
| `SUPABASE_SECRET_KEY` | Supports privileged backend operations where required. |
| `WEATHER_API_BASE_URL` | Identifies the configured weather service endpoint. |
| `LOG_LEVEL` | Controls the application logging severity threshold. |
| `API_REQUEST_TIMEOUT` | Defines applicable backend request timeout behavior. |
| `SESSION_EXPIRATION` | Defines applicable temporary session expiration behavior. |

Configuration variable names are preliminary and may change during implementation.

Confidential configuration values will be excluded from version control and protected using environment-specific secret-management mechanisms.

Privileged service keys and database credentials will not be included in distributed mobile application builds.

A sanitized configuration template may be maintained within the repository to document required configuration values without exposing actual credentials.

### 11.2.6 Proposed Deployment Procedure

The following procedure represents the anticipated deployment workflow.

1. Verify that the application source code and dependencies are current.

2. Run applicable unit, integration, system, security, and performance tests.

3. Review and approve required model versions and artifacts.

4. Configure the selected deployment environment.

5. Configure authentication and authorized external services.

6. Configure the persistent database and apply approved schema migrations.

7. Deploy the backend services.

8. Verify backend availability, secure communication, and authorization behavior.

9. Configure and build the Flutter mobile application.

10. Install the mobile application on authorized test devices or distribute it through an approved channel.

11. Verify communication between the mobile application, backend, database, and external services.

12. Evaluate complete user workflows, including anonymous access, local image analysis, recommendation generation, optional saving, and data deletion.

13. Document the deployed application, backend, database, and model versions.

Detailed deployment commands and environment-specific procedures will be established after the technology stack and hosting environment are finalized.

### 11.2.7 Deployment Security

Deployment environments will follow the security and privacy controls established in Section 8.

Deployment security measures will include:

- HTTPS/TLS for deployed network communication.
- Restricted database access.
- Secure management of authentication and service credentials.
- Appropriate network and application access controls.
- Separation of development and production information.
- Controlled access to administrative functionality.
- Dependency and vulnerability review.
- Secure logging and monitoring.
- Backup and recovery procedures.
- Verification of on-device image-processing restrictions.

Development-only debugging features will be restricted or disabled in production environments.

Before public distribution, the team will evaluate applicable security, privacy, biometric data-handling, accessibility, and mobile platform requirements.

### 11.2.8 Updates and Recovery

Application and backend updates will be managed through version-controlled release procedures.

Before deploying significant updates, the team will evaluate:

- Compatibility with existing application components.
- Database schema changes.
- Model accuracy and inference compatibility.
- Security and privacy implications.
- API compatibility.
- Regression testing results.

Where feasible, previous approved application versions, backend configurations, and compatible model artifacts will be retained to support recovery from unsuccessful deployments.

Database backup, migration recovery, and restoration procedures will account for data-retention and deletion requirements.

Detailed maintenance procedures will be established in Section 11.4.

### Related SRS Requirements

FR-49, FR-50, NFR-02, NFR-03, NFR-04, NFR-08, NFR-09, NFR-10, NFR-18, NFR-20, NFR-21, NFR-29, NFR-30, NFR-31, NFR-32, NFR-33, NFR-34, NFR-35.

## 11.3 Logging and Monitoring

## 11.3 Logging and Monitoring

Personalized Style AI will implement logging and monitoring mechanisms to support application reliability, security, troubleshooting, performance evaluation, and maintenance.

Logging will occur within the Flutter mobile application and backend services where appropriate. The collection of diagnostic information will follow the security and privacy requirements established in Section 8 and the error-logging restrictions established in Section 9.4.

### 11.3.1 Application Logging

Application logs will record relevant operational events without collecting unnecessary personal information.

| Log Category | Information Recorded | Purpose |
|---|---|---|
| Application Events | Application startup, shutdown, and component initialization. | Monitor application behavior. |
| Authentication Events | Successful and failed authentication attempts and session expiration. | Identify authentication issues and potential security concerns. |
| Authorization Events | Denied access attempts and unauthorized operations. | Identify potential access-control violations. |
| Analysis Events | Analysis type, execution status, duration, and non-sensitive error identifiers. | Evaluate analysis reliability and performance. |
| API Events | Request method, endpoint template, response status, and execution time. | Monitor backend communication. |
| Database Events | Connection failures, unsuccessful transactions, and operation status. | Identify database reliability issues. |
| Data Management Events | Save and deletion operation status. | Verify successful execution of authorized data operations. |
| External Service Events | Service availability, request failures, and response times. | Monitor external integration reliability. |
| Security Events | Suspicious requests, rate-limit violations, and input-validation failures. | Identify potential security threats. |
| Model Events | Model version, inference duration, and execution status. | Monitor model compatibility and performance. |

Logging will exclude request bodies, sensitive URL parameters, authentication secrets, and prohibited personal information.

### 11.3.2 Logging Severity Levels

The application will use severity levels to distinguish routine operational events from significant failures.

| Severity Level | Purpose |
|---|---|
| DEBUG | Detailed diagnostic information used during development and troubleshooting. |
| INFO | Normal application operations and successful events. |
| WARNING | Unexpected conditions that do not immediately prevent operation. |
| ERROR | Failures affecting individual operations or components. |
| CRITICAL | Significant failures affecting application availability, security, privacy, or data integrity. |

Detailed debug logging will be restricted or disabled in production environments.

Privacy and sensitive-data restrictions will apply to all severity levels, including development and debugging logs.

### 11.3.3 Monitoring

Monitoring will focus on identifying application failures, performance limitations, security concerns, and resource-management issues.

The following areas will be monitored where applicable:

| Monitoring Area | Proposed Metrics |
|---|---|
| Application Reliability | Application crashes, failed operations, and error frequency. |
| On-Device Analysis | Analysis duration, successful and failed analyses, and resource consumption. |
| Model Performance | Inference time, model version, and unsuccessful inference operations. |
| Backend Performance | API response times, request volume, and error rates. |
| Backend Availability | Health-check responses and service availability. |
| Resource Usage | CPU usage, memory consumption, storage usage, and battery impact where measurable. |
| Database Reliability | Connection availability, transaction failures, and query performance. |
| External Services | Availability, request failures, response times, and rate-limit violations. |
| Security | Failed authentication attempts, denied access requests, and unusual request patterns. |
| Data Management | Successful and unsuccessful save, deletion, and cleanup operations. |

On-device performance measurements will be evaluated locally during development and testing.

Remote collection of mobile diagnostic information will not be enabled without an appropriate security and privacy review.

Performance thresholds and monitoring criteria will be established through prototype testing.

### 11.3.4 Proposed Logging and Monitoring Technologies

The team will prioritize built-in, free, and open-source logging and monitoring solutions where feasible.

| Technology | Proposed Use | Status |
|---|---|---|
| Dart Logging and Developer Tools | Mobile application logging and debugging. | Proposed |
| Flutter DevTools | Mobile performance profiling, memory analysis, and troubleshooting. | Proposed |
| Python Logging Module | Structured backend application logging. | Proposed |
| Uvicorn Access and Error Logs | Backend request and server error monitoring if Uvicorn is selected. | Proposed |
| PostgreSQL Logging | Database error and performance monitoring. | Proposed |
| Backend Health-Check Endpoint | Basic backend availability monitoring. | Proposed |

Additional monitoring platforms may be evaluated if built-in tools do not satisfy the application's operational requirements.

External monitoring and crash-reporting services will require review of their data collection, transmission, retention, security, privacy, and cost implications before integration.

### 11.3.5 Log Security and Retention

Application logs will be treated as potentially sensitive operational information.

Log-management procedures will include:

- Restricting log access to authorized personnel and application processes.
- Excluding prohibited personal information and authentication secrets.
- Sanitizing diagnostic information before recording it.
- Preventing sensitive information from appearing in stack traces and error messages.
- Establishing maximum log-retention periods.
- Rotating or removing older logs to prevent unnecessary storage consumption.
- Protecting logs against unauthorized access, modification, and disclosure.
- Reviewing third-party diagnostic tools for unintended data collection.

Original photographs, raw landmark coordinates, temporary image crops, and prohibited intermediate image-analysis data will not be included in logs or transmitted to remote monitoring services.

Finalized styling attributes and personal measurements will not be collected for routine monitoring.

Log-retention periods, storage limits, access permissions, and disposal procedures will be established before deployment.

### 11.3.6 Monitoring and Incident Response

When monitoring identifies a significant application failure or potential security concern, the development team will:

1. Identify the affected application component.
2. Review available authorized diagnostic information.
3. Determine the severity and potential impact of the issue.
4. Restrict affected functionality when necessary to prevent further harm.
5. Document the issue through the project's issue-tracking system.
6. Implement and test an appropriate corrective action.
7. Verify that the issue has been resolved.
8. Update affected documentation and verification procedures where necessary.

Potential privacy or security incidents will be evaluated according to applicable response and reporting obligations.

Monitoring and incident-response procedures will be reviewed throughout development and updated as the system approaches deployment.

### Related SRS Requirements

NFR-01, NFR-02, NFR-03, NFR-08, NFR-09, NFR-10, NFR-18, NFR-20, NFR-29, NFR-30, NFR-31, NFR-32, NFR-33, NFR-35.
## 11.4 Maintenance

The development team will be responsible for the maintenance of the application, focusing on app dependencies, AI model, recommendation rules, and API integrations. User feedback may also be used to bring light to any issues that need to be fixed or any poor design choices that need to be reconsidered. 

App dependencies used by the backend and databases along with external services such as the weather and authentication services will be constantly monitored to ensure that they work as intended. App dependency may be faced with occasional updates or rebranding/renaming which should all be taken note of. 

The AI model too is something that will need to be closely monitored and updated or replaced when necessary. The model may grow obsolete and become replaceable by another model that is better suite for performing the tasks needed for the app.

Recommendation rules will likely change as time goes on and style and fashion trends change. The same styles and appearances that are in the picture now may be a thing of the past 10 years from now. This is why it is important to keep the rules for the style recommendation maintained and up-to-date.

API integrations will need to be maintained on the backend to ensure the modules remain properly functioning. Image processing, user authentication, color analysis, facial analysis, body analysis, and recommendations all need to the maintained or replaced with better tools for the job for the core functionality of the app.

---

# 12. Design Decisions and Risks

This section documents the architectural decisions, technology selections, unresolved design decisions, and technical risks associated with Personalized Style AI.

Design decisions will be evaluated based on functional requirements, technical feasibility, security, privacy, accessibility, maintainability, performance, available resources, and the capstone development schedule.

## 12.1 Design Decision Log

The following table documents the current design decisions and proposed implementation approaches.

| ID | Decision Area | Alternatives Considered | Current Approach | Status | Rationale |
|---|---|---|---|---|---|
| DD-01 | Application Type | Web application, desktop application, mobile application | Mobile application | Selected | Provides convenient access to personal styling recommendations, device cameras, and mobile functionality. |
| DD-02 | System Architecture | Monolithic, modular monolithic, microservices | Client-server architecture with a modular monolithic backend | Selected | Separates client and server responsibilities while reducing deployment and maintenance complexity. |
| DD-03 | Frontend Framework | Flutter, React Native, native mobile development | Flutter with Dart | Selected for initial development | Supports cross-platform development through a shared codebase and reduces development overhead. |
| DD-04 | Backend Language | Python, JavaScript/TypeScript | Python | Proposed | Provides access to machine-learning libraries, backend frameworks, and development tools. |
| DD-05 | Backend Framework | FastAPI, Flask, Django | FastAPI | Proposed | Supports structured API development, request validation, and integration with Python components. |
| DD-06 | Database | PostgreSQL, MySQL, SQLite, document databases | PostgreSQL | Proposed | Supports relational data, structured queries, constraints, and relationships between user-associated records. |
| DD-07 | Authentication | Custom authentication, managed authentication services | Supabase Auth | Proposed | Reduces the need to develop and maintain a custom authentication system. |
| DD-08 | Image Processing Location | On-device processing, backend processing, hybrid processing | On-device processing | Selected; subject to feasibility evaluation | Reduces the transmission and exposure of sensitive photographs and raw image-analysis information. |
| DD-09 | Facial Landmark Detection | MediaPipe Face Landmarker, alternative compatible computer vision models | MediaPipe Face Landmarker | Prototype candidate | Provides facial landmark information that may support styling-related feature extraction. |
| DD-10 | Body Analysis | Image-based analysis, measurement-based analysis, combined approach | Image-based and measurement-based analysis | Current design direction | Supports multiple input methods and reduces dependence on photographs. |
| DD-11 | Recommendation Generation | Rule-based systems, machine-learning models, large language models, hybrid systems | Reviewed styling rules combined with machine learning where appropriate | Proposed | Supports explainability while allowing more advanced personalization when sufficient data is available. |
| DD-12 | Recommendation Processing Location | On-device, backend, hybrid | TBD | Under evaluation | Selection depends on model complexity, mobile performance, privacy, and available backend resources. |
| DD-13 | Image Storage | Persistent storage, temporary backend storage, temporary on-device processing | Temporary on-device processing | Current design constraint | Minimizes unnecessary retention and transmission of sensitive image information. |
| DD-14 | User Access | Required account, anonymous access, combined access | Anonymous access with optional accounts | Selected | Allows users to access core functionality without requiring account creation. |
| DD-15 | Analysis Result Storage | Automatic storage, no persistent storage, optional storage | Explicit Save selection for authenticated users | Current design requirement | Provides users with control over persistent storage of personal styling information. |
| DD-16 | Weather Integration | Open-Meteo, alternative weather APIs | Open-Meteo | Proposed for a later development tier | Supports contextual outfit recommendations while accounting for project funding constraints. |
| DD-17 | Background Processing | Synchronous processing, local asynchronous processing, backend job queues | Local asynchronous processing for image analysis; backend queues deferred | Proposed | Prevents unnecessary backend infrastructure while supporting responsive application behavior. |
| DD-18 | Version Control | GitHub, GitLab, other repository services | GitHub | Established | Supports team collaboration, version control, issue tracking, and project documentation. |
| DD-19 | Development Approach | Complete feature implementation, incremental development | Tier-based incremental development | Selected | Prioritizes MVP completion within the available development timeline and resources. |

Technology selections identified as proposed or under evaluation are not considered finalized.

The design decision log will be updated as prototype development, technical evaluation, and team review are completed.

## 12.2 Technical Risks

Technical risks will be evaluated throughout development to identify conditions that could affect application functionality, performance, security, privacy, accessibility, or project completion.

### 12.2.1 Risk Evaluation

Risks will be evaluated using the following qualitative classifications.

| Classification | Likelihood | Impact |
|---|---|---|
| Low | Unlikely to occur. | Limited effect on functionality or development. |
| Medium | May occur during development or operation. | May require additional development effort or changes to individual components. |
| High | Likely to occur or represents a significant unresolved concern. | May affect core functionality, privacy, security, or MVP completion. |

Risk classifications are preliminary and will be reviewed as additional technical information becomes available.

### 12.2.2 Risk Register

| ID | Risk | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|---|
| R-01 | Project scope exceeds available development time. | High | High | Prioritize Tier 1 requirements and defer advanced features until the MVP is complete. |
| R-02 | Flutter integration with selected computer vision libraries is difficult. | Medium | High | Develop early prototypes and evaluate native plugins, platform channels, and compatible alternative libraries. |
| R-03 | On-device image analysis exceeds mobile processing capabilities. | Medium | High | Evaluate inference performance, optimize models, limit image sizes, and consider alternative local implementations. |
| R-04 | Selected models are incompatible with mobile inference environments. | Medium | High | Evaluate model conversion, compatible runtimes, alternative models, and simpler analysis methods. |
| R-05 | Mobile device memory or battery limitations affect analysis. | Medium | Medium | Optimize resource usage, release temporary data, and evaluate performance across supported devices. |
| R-06 | Inconsistent lighting or image quality produces unreliable color analysis. | High | High | Provide image-quality validation, capture instructions, uncertainty communication, and retry options. |
| R-07 | Camera angles, clothing, or positioning affect body-shape analysis. | High | Medium | Provide positioning guidance, validate inputs, and support measurement-based alternatives. |
| R-08 | Insufficient authorized training or evaluation data. | High | High | Evaluate available datasets, obtain appropriate permissions, document limitations, and use reviewed styling rules where necessary. |
| R-09 | Models produce inconsistent or inaccurate classifications. | Medium | High | Establish reference cases, evaluate model performance, and communicate uncertainty. |
| R-10 | Recommendations do not adequately represent diverse users. | Medium | High | Evaluate representative appearances, skin tones, body sizes, proportions, and styling preferences. |
| R-11 | Sensitive photographs or raw landmarks are unintentionally transmitted off-device. | Medium | High | Restrict request schemas, review SDK behavior, and inspect network communication. |
| R-12 | Temporary image-analysis data is not properly discarded. | Medium | High | Implement cleanup procedures and verify successful, failed, cancelled, and abandoned analysis workflows. |
| R-13 | Unauthorized access to user information or saved results. | Medium | High | Use established authentication, secure session management, and backend authorization checks. |
| R-14 | Analysis results are persistently stored without user authorization. | Medium | High | Require an affirmative Save selection and verify storage authorization before database writes. |
| R-15 | Applicable biometric privacy or data protection obligations are not adequately addressed. | Medium | High | Conduct appropriate privacy and regulatory reviews, minimize sensitive-data processing, and update disclosures and safeguards as necessary. |
| R-16 | Third-party libraries collect unexpected telemetry or personal information. | Medium | High | Review dependency privacy practices and verify actual network and storage behavior. |
| R-17 | External services become unavailable or introduce usage restrictions. | Medium | Medium | Provide fallback behavior, evaluate service limitations, and avoid unnecessary dependencies. |
| R-18 | Hosting or external service costs exceed available project resources. | Medium | Medium | Prioritize local development, affordable hosting, and free or open-source technologies where appropriate. |
| R-19 | Backend resource limitations affect application performance. | Medium | Medium | Establish request limits, evaluate workload requirements, and optimize backend operations. |
| R-20 | Application functionality is inaccessible to users with disabilities. | Medium | High | Incorporate accessibility requirements during interface development and perform assistive technology testing. |
| R-21 | Changes to dependencies introduce compatibility or security issues. | Medium | Medium | Manage dependency versions, review updates, and perform regression testing. |
| R-22 | Requirements and design documentation become inconsistent. | Medium | High | Maintain requirements traceability and update affected documentation following approved changes. |
| R-23 | Component integration issues delay development. | Medium | High | Define component interfaces, conduct incremental integration testing, and coordinate development through GitHub. |

Risks affecting core functionality, security, privacy, or MVP completion will receive priority during development.

Risk likelihood, impact, and mitigation effectiveness will be reevaluated following prototype development, testing, and significant architectural changes.

## 12.3 Pending Design Decisions

The following table identifies technical decisions that require additional research, prototype development, or team approval.

| ID | Pending Decision | Required Evaluation | Related Sections |
|---|---|---|---|
| PDD-01 | Supported mobile operating systems and versions | Device availability, operating system compatibility, and Flutter support. | 2, 3.1 |
| PDD-02 | Mobile inference runtime | Model compatibility, inference performance, memory usage, and Flutter integration. | 3.4, 7 |
| PDD-03 | Image-processing libraries | Supported image formats, preprocessing functionality, performance, and mobile compatibility. | 3.4, 4.2 |
| PDD-04 | Personal color classification method | Color features, classification algorithms, reference classifications, and evaluation results. | 4.4, 7 |
| PDD-05 | Facial feature classification methods | Landmark selection, proportion calculations, and supported styling attributes. | 4.3, 7 |
| PDD-06 | Body-shape classification method | Measurement definitions, landmark calculations, classification thresholds, and uncertainty. | 4.7, 7 |
| PDD-07 | Recommendation generation approach | Rule-based and machine-learning alternatives, explainability, and available training data. | 3.4, 7 |
| PDD-08 | Recommendation processing location | Mobile performance, backend resources, privacy, and implementation complexity. | 2, 3.4 |
| PDD-09 | Training and evaluation datasets | Availability, authorization, representativeness, and data quality. | 7 |
| PDD-10 | Persistent database schema | Required fields, relationships, validation constraints, and data sensitivity. | 5 |
| PDD-11 | Approved styling attributes for transmission and storage | Functional necessity, consent, data minimization, and privacy implications. | 5, 8 |
| PDD-12 | Authentication and session management implementation | Provider compatibility, secure storage, session expiration, and account deletion. | 3.5, 8.1 |
| PDD-13 | Temporary-data retention and cleanup limits | Processing requirements, retry behavior, session expiration, and privacy requirements. | 5.3, 8.3 |
| PDD-14 | Backend API specifications | Request and response schemas, authorization, validation, and error handling. | 6.2 |
| PDD-15 | Performance and resource limits | Supported image sizes, analysis execution time, memory usage, and backend workload. | 2.4, 10 |
| PDD-16 | Model evaluation thresholds | Classification quality, consistency, recommendation relevance, and representative evaluation cases. | 7, 10 |
| PDD-17 | Hosting and deployment environment | Available funding, resource requirements, security, and maintenance complexity. | 11 |
| PDD-18 | Regulatory and public release readiness | Applicable privacy obligations, intended user age, platform requirements, and security review. | 8, 11 |

Each pending decision will be assigned to a responsible team member and tracked through version-controlled project documentation or GitHub issues.

Pending decisions affecting the approved requirements baseline will also be tracked according to the requirements change-management procedures established in the SRS.

Decisions affecting the MVP architecture, on-device processing feasibility, security, privacy, or core analysis functionality will be prioritized.

Once a decision is approved, the associated design sections, diagrams, implementation tasks, and verification procedures will be updated.

## 12.4 Design Change Management

The software design may evolve throughout development as the team evaluates technologies, develops prototypes, and identifies implementation limitations.

Proposed design changes will be evaluated based on:

- Compatibility with the approved SRS.
- Impact on the current architecture.
- Technical feasibility.
- Security and privacy implications.
- Accessibility and usability implications.
- Model accuracy and recommendation quality.
- Performance and resource requirements.
- Development time and available funding.
- Impact on existing components and interfaces.
- Associated testing and verification requirements.

Approved design changes will be recorded in the design decision log and revision history.

Affected architecture diagrams, component descriptions, data structures, interface specifications, implementation tasks, and testing documentation will be updated accordingly.

### 12.4.1 Changes to the Image Processing Architecture

On-device image analysis represents the current design direction for Personalized Style AI.

If prototype development identifies significant compatibility, performance, accuracy, or resource limitations, the team may evaluate alternative approaches.

Before considering off-device image processing, the team will evaluate alternatives such as:

- More efficient computer vision models.
- Reduced image resolutions.
- Compatible mobile inference runtimes.
- Optimized image-processing operations.
- Simpler classification methods.
- Reviewed rule-based analysis methods.
- Changes to supported device requirements.

Any proposed transition to partial or complete backend image processing will require:

- Documented technical justification.
- Evaluation of alternative approaches.
- Security and privacy risk assessment.
- Applicable biometric privacy and regulatory review.
- Evaluation of data transmission, storage, retention, and deletion practices.
- Review of applicable third-party data-handling practices.
- Updates to user notices and consent procedures.
- Updates to the SRS, SDD, architecture diagrams, and verification documentation.
- Project team approval.

The current on-device processing requirements will remain applicable until an alternative approach has been formally reviewed and approved.

Changes affecting committed software requirements will follow the requirements change-management procedures established in Section 6.7 of the SRS.

---

# 13. Appendices

## Appendix A — Architecture Diagram

The high-level architecture diagram illustrates the proposed system architecture, component responsibilities, communication pathways, and data-processing boundaries for Personalized Style AI.

[View High-Level Architecture Diagram (PDF)](../../Images/Diagrams/High-level-architecture-diagram.pdf)

The architectural approach and component interactions are described in Section 2.

The architecture diagram will be maintained alongside the SDD and updated as architectural decisions are approved throughout development.

## Appendix B — Database Diagram

```mermaid
erDiagram
    ACCOUNT ||--o| PROFILE_SETTINGS : has
    ACCOUNT ||--o{ SAVED_RECOMMENDATION : owns
    SAVED_RECOMMENDATION ||--|{ SAVED_ADVICE_ITEM : contains
```

## Appendix C — UI Wireframes

The following wireframes illustrate the proposed mobile application interface for the Minimum Viable Product (MVP). Screen functionality and navigation are described in Section 6.1.

### C.1 Welcome and Access Selection Screen

<img src="../../Images/UI_Wireframes/6.1.1%20-%20Welcome.png" alt="Welcome and Access Selection Screen" width="300" />

### C.2 Profile and Preferences Screen

<img src="../../Images/UI_Wireframes/6.1.2%20-%20Profile%20and%20preferences.png" alt="Profile and Preferences Screen" width="300" />

### C.3 Image Input and Review Screen

<img src="../../Images/UI_Wireframes/6.1.3%20-%20Photo%20upload%20and%20review.png" alt="Image Input and Review Screen" width="300" />

### C.4 Analysis Progress Screen

<img src="../../Images/UI_Wireframes/6.1.4%20-%20Analysis%20progress.png" alt="Analysis Progress Screen" width="300" />

### C.5 My Style and Results Screen

<img src="../../Images/UI_Wireframes/6.1.5%20-%20My%20style%20and%20results.png" alt="My Style and Results Screen" width="300" />

### C.6 Recommendations Screen

<img src="../../Images/UI_Wireframes/6.1.6%20-%20Recommendations.png" alt="Recommendations Screen" width="300" />

### C.7 Profile, Settings, and Privacy Screen

<img src="../../Images/UI_Wireframes/6.1.7%20-%20Profile%2C%20settings%20and%20privacy.png" alt="Profile, Settings, and Privacy Screen" width="300" />

### C.8 Home Screen

<img src="../../Images/UI_Wireframes/6.1.8%20-%20Home.png" alt="Home Screen" width="300" />

### C.9 Analysis Retry State Screen

<img src="../../Images/UI_Wireframes/6.1.9%20-%20Analysis%20retry%20state.png" alt="Analysis Retry State Screen" width="300" />

The wireframes represent preliminary interface designs and may be revised during Flutter development to accommodate usability, accessibility, technical feasibility, and approved requirements changes.

## Appendix D — API Specifications

## Appendix D — API Specifications

This appendix identifies the API specifications and supporting documentation for communication between the Flutter mobile application, backend services, and approved external services.

### D.1 Internal API Specifications

The proposed backend API design is documented in [Section 6.2](#62-backend-api-design).

Detailed API specifications will be maintained alongside the backend implementation using FastAPI's OpenAPI documentation capabilities.

The specifications will include:

- API endpoints and HTTP methods.
- Authentication and authorization requirements.
- Request parameters and data schemas.
- Response schemas.
- Input validation requirements.
- HTTP status codes and error responses.
- API versioning.
- Example requests and responses.

Once the backend is implemented, the generated API documentation will be accessible through the configured documentation endpoints.

| Documentation | Proposed Location |
|---|---|
| Swagger UI | `/docs` |
| ReDoc | `/redoc` |
| OpenAPI Specification | `/openapi.json` |

The final API documentation location will be established during backend development and deployment.

### D.2 External API Specifications

External service integrations are described in [Section 6.3](#63-external-api-interfaces).

| External Service | Official Documentation | Status |
|---|---|---|
| Supabase Auth | [Authentication Documentation](https://supabase.com/docs/guides/auth) | Proposed |
| Supabase Flutter SDK | [Dart and Flutter API Reference](https://supabase.com/docs/reference/dart/) | Proposed |
| Open-Meteo Forecast API | [Weather API Documentation](https://open-meteo.com/en/docs) | Proposed |
| Open-Meteo Geocoding API | [Geocoding API Documentation](https://open-meteo.com/en/docs/geocoding-api) | Proposed |

### D.3 API Documentation Maintenance

API specifications will be updated as endpoints, data schemas, authentication mechanisms, and external integrations are implemented or modified.

API changes will be reviewed for compatibility with the mobile application, security and privacy requirements, database design, and associated SRS requirements.

Access to deployed API documentation will be configured according to the application's security requirements.

All API specifications and associated documentation will be maintained through the project's version-control system.

## Appendix E — Revision History

| Version | Date | Changes |
|---|---|---|
| 0.1 | 2026-10-29 | Initial SDD template. |
| 0.2 | 2026-11-23 | Updated Sections 2 and 5. |
| 0.5 | 2026-12-02 | Updated Section 1.4 with security and privacy references. Revised Section 8 to document on-device image analysis, temporary image-data disposal, storage of finalized styling attributes, data protection, external service security, and user data deletion. |
| 0.6 | 2026-12-03 | Updated Section 3. |
| 0.6.1 | 2026-12-03 | Updated Section 6.1 with MVP wireframe explanations. |
| 0.7 | 2026-12-06 | Aligned the SDD with SRS Version 1.4. Revised MVP scope, architectural responsibilities, and component communication to reflect on-device image analysis. Selected Flutter and Dart for initial mobile development. Updated proposed backend, database, AI, and computer vision technologies. Expanded backend API design and external service interfaces. Revised security and privacy design to address anonymous sessions, optional result storage, consent management, temporary-data cleanup, authorization, and threat modeling. Expanded the design decision log, technical risk register, pending design decisions, and change-management procedures. Updated Appendices A and C to reference the architecture diagram and UI wireframes. |
| 0.8 | 2026-12-06 | Updated error handling section |
| 0.8.2 | 2026-12-06 | Updated logging and monitoring section and appendix D|
| 0.9 | 2026-12-06 | Expanded Sections 11.1 and 11.2 to document development technologies, local development environments, mobile testing, model development, deployment stages, hosting alternatives, environment configuration, deployment security, and recovery procedures. |
|1.0 | 2026-12-06 | Finished version of SDD|
