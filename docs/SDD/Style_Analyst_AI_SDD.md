# Software Design Document (SDD)

## Personalized Style AI

| Document Information | Details |
|---|---|
| Document Version | 0.6 |
| Status | Draft |
| Project Name | Personalized Style AI |
| Course | Senior Software Engineering Capstone (SWEG) |
| Authors | Jalyn Thompson, Will Miller, Cole Milam |
| Last Updated | 2026-12-03 |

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

[High-Level Architecture Diagram](../../Images/Diagrams/High-level-architecture-diagram.pdf)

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
- - Recommendations should be stored in a format that allows them to be retrieved, updated, or deleted as appropriate.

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

<img src="../../UI_Wireframes/6.1.1 - Welcome.png" alt="Welcome Screen" width="300" />

### 6.1.2 Profile and Preferences Screen

This screen will collect the information needed to personalize the user's analysis and recommendations.

**Primary elements:**
- Relevant profile information.
- Style preferences.
- Additional information required by the selected analysis features.
- Option to review and update previously entered information.

For anonymous users, profile information and preferences will only be retained temporarily during the active session. For account users, permitted profile information and preferences may be saved for future sessions.

<img src="../../UI_Wireframes/6.1.2 - Profile and preferences.png" alt="Profile and preferences" width="300" />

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

<img src="../../UI_Wireframes/6.1.3 - Photo upload and review.png" alt="Photo upload and review" width="300" />

### 6.1.4 Analysis Progress Screen

This screen will appear while the application processes the user's submitted information and photographs.

**Primary elements:**
- Processing status or progress indicator.
- Explanation that image analysis is performed on the device.
- Notification when analysis is completed.
- Appropriate error messages and options to retry when analysis cannot be completed.

<img src="../../UI_Wireframes/6.1.4 - Analysis progress.png" alt="Analysis progress" width="300" />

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

<img src="../../UI_Wireframes/6.1.5 - My style and results.png" alt="My style and results" width="300" />

### 6.1.6 Recommendations Screen

This screen will present styling recommendations generated using the user's finalized style attributes.

**Primary elements:**
- Color-based styling recommendations.
- Suggestions based on the user's seasonal color palette.
- Recommendations involving compatible colors and metals.
- Explanations of how the recommendations relate to the user's analysis.

Recommendations will be available to both anonymous and account users during their sessions. Account users may revisit saved results and associated recommendations in future sessions. Anonymous users will lose access to their recommendations when their session ends.

Additional recommendation categories, such as detailed makeup, hairstyle, and clothing recommendations, may be added as later development tiers are implemented.

<img src="../../UI_Wireframes/6.1.6 - Recommendations.png" alt="Recommendations" width="300" />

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

<img src="../../UI_Wireframes/6.1.7 - Profile, settings and privacy.png" alt="Profile, settings and privacy" width="300" />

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

<img src="../../UI_Wireframes/6.1.8 - Home.png" alt="Home" width="300" />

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

<img src="../../UI_Wireframes/6.1.9 - Analysis retry state.png" alt="Analysis retry state" width="300" />

These screens represent the proposed MVP interface. Additional screens and navigation options may be introduced as enhanced personalization and advanced styling features are developed.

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

*Test interactions between components.*

Examples:
- Image processing to color analysis.
- Color analysis to makeup recommendations.
- Profile data to outfit recommendations.
- Weather API to outfit generation.
- Backend to database.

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

*Verify authentication, access controls, image deletion, and protection of sensitive data.*

## 10.5 Acceptance Criteria

*Link each requirement in the SRS to a test or other verification method.*

| SRS Requirement | Test/Verification | Expected Result |
|---|---|---|
| FR-01 | Use app without signing in | User can use app anonymously |
| FR-02 | Create and update profile information | Profile is accepted or updated successfully |
| FR-03 | Upload a valid image | Image is accepted |
| FR-04 | Upload images with poor quality | Quality problems can be identified and explained |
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

| Version | Date | Changes |
|---|---|---|
| 0.1 | 2026-10-29 | Initial SDD template |
| 0.2 | 2026-11-23 | Updated Sections 2 and 5 |
| 0.5 | 2026-12-02 | Updated Section 1.4 with security and privacy references. Revised Section 8 to document on-device image analysis, temporary image-data disposal, storage of finalized styling attributes, data protection, external service security, and user data deletion. |
| 0.6 | 2026-12-03 | Updated Section 3 |
| 0.6.1 | 2026-12-03 | Updated Section 6.1 with MVP wireframe explanations |
