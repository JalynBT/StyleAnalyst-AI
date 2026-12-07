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

Style Analyst AI will use a client-server architecture with a modular monolithic backend. 

The client-server architecture will separate the mobile user interface from backend processing and data management, while the modular structure will organize backend functionality into components responsible for specific application features.
The mobile application will provide the user interface for account management, profile customization, image capture and uploads, requesting recommendations, and viewing results. The backend will handle application logic, coordinate analysis and recommendation components, manage communication with external services, and interact with the database.

The backend will be organized into modules based on their responsibilities, including image processing, facial analysis, personal color analysis, hair and makeup recommendations, body analysis, clothing recommendations, outfit generation, and weather integration. These modules will be designed to work together and share relevant information when generating personalized recommendations.
This architecture will allow team members to develop and test individual components while maintaining a unified application. It will also reduce the complexity of deploying and maintaining multiple independent services, making it appropriate for the project's development timeline and available resources. The application will prioritize free and open-source technologies and support local development and testing to minimize project costs.


## 2.2 High-Level Architecture Diagram

The high-level architecture diagram is based on the client-server/modular monolithic architecture that the team chose. The diagram divides the system into four components: the frontend, modular monolith backend, databases, and external services.

[High-Level Architecture Diagram](../../Images/Diagrams/High-level-architecture-diagram.pdf)

## 2.3 Component Communication

This section explains in further detail how the frontend, backend, databases, and external services communicate and share information in order to create personalized styling recommendations. The frontend will serve as the primary interface for users to upload images, enter preferences, request recommendations, and view results.
The backend will process these requests and coordinate with the appropriate analysis and recommendation components.
Depending on the user's request, the system may use one or more modules. This can depend on the user's color analysis, facial characteristics, body proportions, and weather information.

**General Workflow**
1. The user interacts with the frontend by entering information, uploading an image, or requesting a recommendation.
2. The frontend sends the request and relevant information to the backend.
3. The backend validates the input and determines which components are needed.
4. If image analysis is required, the image processing module prepares the image before sending it to the appropriate analysis component.
5. The analysis components return their results to the backend.
6. The backend pulls information from the external weather service to be used by the recommendation system.
7. The backend combines the analysis results with the user's saved profile, preferences, and any relevant context, such as occasion, budget, wardrobe items, or weather.
8. The recommendation system generates personalized suggestions based on the analysis results, user provided information such as occasion, and weather information.
9. The backend returns the recommendations to the frontend, where they are displayed to the user.
10. Users can view and interact with their results as they are displayed.
11. If implemented, the recommendation and user feedback may be saved to the database for future reference and personalization.

## 2.4 Architectural Constraints

The design and implementation of Personalized Style AI will be influenced by the project's development timeline, available resources, privacy requirements, technical limitations, and the scope of the features the team can complete. These constraints may affect the selection of frameworks, AI models, APIs, and the overall architecture.

- Development timeline: August 2026 – April 2027
- Project Scope: The application includes several complex features, including image analysis, color analysis, makeup recommendations, body-shape styling, clothing recommendations, and outfit generation. Not all features may be fully implemented in the initial version.
- AI and image-processing limitations: Image-based analysis may be affected by lighting, image quality, camera angles, obstructions, and differences in the images provided by users. The system must account for unreliable inputs and avoid presenting uncertain analysis as guaranteed results.
- External services: Weather services and AI-related APIs may have usage limits, subscription costs, rate limits, or downtime. The system should be designed to handle unavailable services without causing the entire application to fail.
- Privacy and security: The application may process personal profile information, facial photographs, full-body photographs, and body measurements. The architecture must account for secure data handling, restricted access, and image/data deletion requirements.
- User input: Some features may depend on information the user chooses to provide, such as measurements, preferred styles, budget, location, occasion, or wardrobe items. The system should still function when optional information is unavailable.
- Computing resources: The available hardware and hosting resources may limit the size or complexity of AI models, image processing, and the number of simultaneous requests the application can handle.

**Design considerations**
These constraints will be considered when selecting the technology stack and determining which features belong in the MVP. The team will aim to use technologies that are accessible, affordable, maintainable, and appropriate for the project's requirements. Features that require significant additional resources or are outside the initial scope may be considered future enhancements.

---

# 3. Technology Stack

## 3.1 Frontend

**Selected technology:** [TBD]

**Purpose:** Display analysis results, collect user input, and allow users to interact with the styling assistant.

**Alternatives considered:** [List alternatives]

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

# 8. Security and Privacy Design

## 8.1 Authentication and Authorization

The application will restrict access to user-specific profile information, saved styling attributes, and recommendation data.

**Authentication:**
- Users must be authenticated before accessing account-associated profile information and saved analysis results.
- The application will use an established authentication solution rather than implementing a custom authentication mechanism.
- Authentication credentials shall not be stored in plaintext.
- Session tokens and other sensitive authentication information shall be protected using secure storage mechanisms provided by the mobile platform.
- The selected authentication provider and implementation details are still to be determined.

**Authorization:**
- The backend shall verify that a user is authorized to access or modify the requested data.
- Users shall only be able to access their own profile information, finalized styling attributes, and saved recommendations.
- Authorization checks shall be performed by the backend rather than relying only on restrictions in the mobile interface.
- Requests attempting to access another user's information shall be denied.

## 8.2 Data Protection

The application will minimize the amount of sensitive information it stores and protect the information that must be retained.

**Data that will be stored:**
- User account and profile information, where applicable.
- User preferences and other information voluntarily provided by the user.
- All finalized styling attributes produced by the application's analysis features.
- Recommendations and other information needed to support the application's functionality.

**Data protection measures:**
- Communication between the mobile application and backend shall use HTTPS/TLS.
- Stored user information and finalized styling attributes shall be protected through appropriate access controls.
- The selected database and storage solution should support encryption at rest.
- Sensitive credentials, API keys, and other application secrets shall not be hardcoded into the mobile application.
- Sensitive user information shall not be included in application logs, debugging output, or unnecessary analytics.
- Access to stored information shall be limited to authorized users and application processes.

The specific database, authentication provider, and encryption implementation will be selected during development.

## 8.3 Image Privacy and On-Device Analysis

Personalized Style AI will perform image analysis directly on the user's device to reduce the exposure of personal photographs and extracted image information.

The application will use on-device processing for supported photo-based analyses, including personal color analysis, facial characteristic analysis, and body-related styling analysis.

**Image Processing Workflow:**

1. **Image Submission:** The user selects or captures an image and requests a supported analysis. The application will explain how the image is used before processing.
2. **On-Device Processing:** The image is processed locally on the user's device. The application will perform the required image validation, preprocessing, feature extraction, and analysis without uploading the original image to the backend or an external image-analysis service.
3. **Attribute Extraction:** The application may temporarily extract information such as facial landmarks, body landmarks, color characteristics, proportions, and other visual features needed to complete the analysis.
4. **Final Styling Analysis:** The application uses the extracted information to determine the final styling attributes for the user.
5. **Result Storage:** All finalized styling attributes will be saved to the user's associated analysis record or style profile. These may include color season and palette information, facial characteristics, eye-related attributes, eyebrow and eyelash characteristics, body-shape classifications, and other finalized styling attributes supported by the application.
6. **Temporary Data Disposal:** The original image and temporary analysis information, including extracted landmarks, intermediate measurements, and temporary image-processing data, will be discarded after the analysis is completed.

**Image Storage Rules:**

- Original facial and full-body images shall not be permanently stored by the application.
- Raw facial or body landmark coordinates shall not be saved as persistent user data.
- Intermediate calculations, temporary image crops, and extracted features used only to produce the final analysis shall not be retained.
- The application shall not intentionally write temporary images or intermediate analysis information to persistent storage, logs, analytics systems, or backups.
- Temporary application-managed files and data shall be released or discarded as soon as practical after processing is complete.
- Only finalized styling attributes and other necessary user information shall be retained for future recommendations and personalization.

The application cannot guarantee that every temporary value in device memory is physically overwritten immediately because memory management is controlled partly by the operating system. The design will therefore avoid intentionally persisting temporary image data and will release temporary application-managed data as soon as processing is complete.

## 8.4 External Service Security

External services may be used for features such as AI-assisted recommendations and weather integration. However, external services will not be responsible for processing the user's original photographs.

**External Service Requirements:**
- Original images, raw facial or body landmarks, and temporary image-analysis data shall not be sent to external AI services or other third parties.
- When an external recommendation service is used, it may receive only the finalized styling attributes and the additional preferences or contextual information necessary to generate the requested recommendation.
- External requests shall use HTTPS/TLS.
- API keys, access tokens, and other service credentials shall be stored securely on the backend or in an appropriate secret-management solution rather than embedded in the mobile application.
- The team shall review the privacy, data-retention, and security practices of external services before integrating them.
- External service failures shall not cause the application to expose private user information.

**Image-Processing Library Considerations:**

Any on-device image-processing library or SDK must be reviewed for its data handling and network behavior.

For example, Google's MediaPipe Tasks Privacy Notice states that input data is processed on the device and is not sent to Google's servers. However, MediaPipe also sends performance and usage metrics to Google. If MediaPipe Tasks is used, the team must review what metrics are transmitted and provide any required user disclosure or consent.

## 8.5 User Data Deletion

Users shall have a way to request deletion of their saved information.

**Deletion Requirements:**
- Users shall be able to request deletion of their saved finalized styling attributes.
- Users shall be able to request deletion of their associated profile information and saved recommendations.
- If account creation is implemented, users shall have a way to request deletion of their account and associated application data.
- Deletion shall remove the applicable information from the active application database and associated user records.
- Locally cached user information and authentication data shall also be removed when the applicable account or data is deleted.
- Any retained backup copies shall expire according to the documented backup-retention policy.
- The application shall not retain original images or temporary image-analysis data after the analysis process has completed.

The application will retain finalized styling attributes so that users can receive future personalized recommendations. These attributes will remain associated with the user's profile until the user removes them or requests deletion of the associated data.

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
