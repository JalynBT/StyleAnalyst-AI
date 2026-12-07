# Software Requirements Specification (SRS)
## Personalized Style AI

**Document Version:** 1.4

**Status:** Draft for Capstone Review

**Prepared By:** Jalyn Thompson, Will Miller, Cole Milam

**Course:** Senior Software Engineering Capstone (SWEG)

**Last Updated:** 2026-12-06

**Reference Standard:** ISO/IEC/IEEE 29148:2018

---

## Document Purpose

This Software Requirements Specification (SRS) defines the intended functional and nonfunctional requirements for Personalized Style AI. It is intended to guide design, implementation, testing, and evaluation. Requirements marked as stretch goals are optional unless the project team formally moves them into the committed scope.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Functional Requirements](#3-functional-requirements)
4. [Nonfunctional Requirements](#4-nonfunctional-requirements)
5. [Stretch Goals](#5-stretch-goals)
6. [Acceptance and Verification Notes](#6-acceptance-and-verification-notes)
7. [References](#7-references)
---

## 1. Introduction

### 1.1 Purpose

This document specifies the requirements for Personalized Style AI, an application that provides personalized style, clothing, hair, and makeup recommendations. The SRS establishes a shared understanding of expected system behavior and provides a basis for implementation and testing.

### 1.2 Scope

Personalized Style AI is intended to help users explore personal style recommendations using optional photographs, body measurements, user preferences, occasion details, and location-based weather information. The system may combine computer vision, color analysis, recommendation logic, and conversational AI to provide context-aware suggestions.

The system is intended to offer styling guidance, not medical advice or objective judgments about a person's attractiveness. Analysis results are estimates and may vary with image quality, lighting, camera angle, and other factors.

### 1.3 Intended Users

- Users seeking personalized clothing, hair, color, and makeup suggestions.
- Users seeking outfit recommendations for a particular occasion or weather condition.
- Project developers, testers, and maintainers responsible for implementing and evaluating the application.

### 1.4 Definitions and Acronyms

| Term | Definition |
|---|---|
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| CV | Computer Vision |
| FR | Functional Requirement |
| NFR | Nonfunctional Requirement |
| SRS | Software Requirements Specification |
| Seasonal color analysis | A styling framework that groups color characteristics into seasonal palettes and subsets |
| Style profile | A collection of user-provided preferences and analysis results used to personalize recommendations |
| MVP | Minimum Viable Product |
| Biometric Identifier | A physical or behavioral characteristic that can be used to identify an individual. Under Illinois BIPA, examples include scans of face geometry. |
| Biometric Information | Information based on an individual's biometric identifier, subject to the definition and conditions established by applicable law. |
| BIPA | Illinois Biometric Information Privacy Act (740 ILCS 14), a state law regulating the collection, use, storage, and disclosure of covered biometric identifiers and information. |
| COPPA | Children's Online Privacy Protection Act, a federal law governing the collection of personal information from children under 13 by covered online services. |
| Facial Landmark | A computer-generated coordinate representing a specific location on a face, such as an eye corner, nose tip, or chin. |
| Facial Geometry | The spatial arrangement and proportions of facial features, which may be estimated using facial landmarks. |
| On-Device Processing | Processing information locally on the user's device instead of transmitting the raw information to a remote server. |
| Derived Styling Attributes | Generalized styling-related characteristics obtained from image analysis or user-provided information, such as face shape, seasonal color classification, eyelid type, eyebrow characteristics, and body-shape classification. |
| Data Minimization | Limiting the collection, processing, transmission, and storage of information to what is necessary for the application's functionality. |
| MediaPipe | A Google AI Edge framework that provides machine-learning solutions, including facial landmark detection. |
| HIPAA | Health Insurance Portability and Accountability Act, a federal law whose privacy and security requirements apply to covered entities and business associates. |
| HBNR | Federal Trade Commission Health Breach Notification Rule (16 CFR Part 318), which establishes breach notification requirements for covered personal health record vendors and related entities. |
| FTC Act | Federal Trade Commission Act, particularly Section 5, which prohibits unfair or deceptive acts or practices in or affecting commerce. |
| App Privacy Details | Apple's required privacy disclosures in App Store Connect describing an application's data collection and usage practices. |
| Data Safety | Google Play's required disclosure describing an application's data collection, use, sharing, and security practices. |
| SDD | Software Design Document |
| RTM | Requirements Traceability Matrix |
| TBD | To Be Determined |
| SDK | Software Development Kit |
| UI | User Interface |
| WCAG | Web Content Accessibility Guidelines |
| IEEE | Institute of Electrical and Electronics Engineers |
| SG | Stretch Goal |
| Requirements Baseline | A reviewed and approved set of requirements subject to controlled changes. |
| Verification | Evaluation of whether specified requirements have been satisfied. |
| Validation | Evaluation of whether requirements or software address intended user needs and project objectives. |
| Anonymous Session | Temporary application access without requiring a registered user account. |
| Finalized Analysis Results | Styling-related estimates produced after successful analysis, excluding original photographs and raw landmark data. |
| Acceptance Criteria | Observable or measurable conditions used to determine whether a requirement has been satisfied. |
| Data Retention | The duration for which information is maintained before deletion or disposal. |

### 1.5 Requirement Language

The following terminology shall be used throughout this Software Requirements Specification:

- **Shall:** Indicates a mandatory requirement for its assigned release or approved development scope.
- **Should:** Indicates a recommended behavior that is desirable but not mandatory.
- **May:** Indicates an optional capability or permitted behavior.
- **TBD:** Indicates an unresolved requirement, value, or decision that must be resolved before the affected functionality can be approved or verified.

Each functional requirement (FR), nonfunctional requirement (NFR), and stretch goal (SG) shall have a unique identifier.

Requirements shall be necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct, and conforming to the established requirement format.

Requirements shall describe expected system behavior and constraints. Detailed implementation decisions shall be documented in the Software Design Document (SDD), unless an implementation constraint is explicitly required.

Each committed requirement shall be associated with a development priority and an appropriate verification method.

Existing requirement identifiers shall be preserved wherever practical to maintain traceability between the SRS, SDD, implementation, and verification documentation.

Requirements assigned to later development tiers are not mandatory MVP requirements unless formally approved for inclusion.

Stretch goals identified in Section 5 and Tier 4 are optional unless formally approved for inclusion in a committed release.

### 1.6 Style Language

The following are terms that are commonly used when discussing the physical characteristics of one’s features or appearance, as well as how these terms are defined:

Personal Color Terminology
- Undertone: Underlying color tone that can be seen through surface colors, can be either warm, cool, or neutral which would be somewhere in the middle.
- Value: The lightness or darkness of a color.
- Chroma: How intense or dull a color is. Bright, vivid colors are considered high chroma while softer, muted colors are low chroma.
- Warm colors: Shades of(or any color with strong hints of) red, orange, or yellow.
- Cool colors: Shades of(or any color with strong hints of) blue, purple, or green.
- Neutral colors: Shades of black, white, or gray.

Body Analysis Terminology
- Rectangle: A body type where the shoulders, waist, and hips are roughly the same width.
- Triangle/Pear: Body type where the hips are wider than the shoulders.
- Inverted Triangle: Body type where the shoulders are wider than the hips.
- Hourglass: A body type where the shoulders and hips are roughly equal in width and noticeably wider than the waist.
- Oval/Apple: Body type where waist/midsection is wider than the shoulders and hips.

Hair/Facial Hair Terminology
- Wispy: Thin and loosely scattered hair 
- Natural: A person’s hair as it is, unassisted by extensions or dyes.
- Voluminous: Thick and full hair, the opposite of wispy.
- Curled: Curved hairs as opposed to straightened.

Makeup Terminology
- Subtle: Makeup is softly/barely applied and less noticeable.
- Dramatic: Makeup is heavily applied and far more noticeable.
- Matte: Makeup that does not shine or give off a glossy appearance.
- Dewy: Makeup that gives off a shiny glossy look, the opposite of matte makeup.

Clothing Terminology
- Silhouette: The shape or outline that a piece of clothing or outfit forms while being worn by someone. 
- Neckline: The shape of the collar of a top, shirt, blouse, etc. 
- Layering: How people wear multiple pieces of clothing especially for colder weather to maintain body heat.
- Fit: How tightly or loosely a piece of clothing is on your body. Slim fit clothes are more tight than loose fit clothes.

### 1.7 Standards Alignment

This Software Requirements Specification is developed with reference to ISO/IEC/IEEE 29148:2018, Systems and software engineering — Life cycle processes — Requirements engineering.

The project team will use the standard to guide the organization, documentation, review, verification, validation, and management of software requirements.

The requirements engineering process will emphasize:

- Clear and consistent requirement identification.
- Defined functional and nonfunctional requirements.
- Understandable and verifiable requirements.
- Requirements prioritization and release allocation.
- Traceability between requirements, system design, and verification.
- Documentation of assumptions, dependencies, limitations, and constraints.
- Identification of external interface and logical data requirements.
- Controlled requirements changes.
- Review and validation of requirements against stakeholder needs and project objectives.

The project will also consider applicable security, accessibility, privacy, regulatory, and mobile platform requirements identified throughout this document and its references in Section 7.

This SRS is intended to align with relevant requirements engineering guidance. Formal conformance with ISO/IEC/IEEE 29148:2018 has not yet been established.
---

## 2. Overall Description

### 2.1 Product Perspective

Personalized Style AI is a mobile application that provides personalized styling recommendations through image analysis, user-provided information, and recommendation generation.

The system will consist of a mobile application, backend application services, data storage, image-analysis components, recommendation components, and applicable external service integrations.

The current design approach prioritizes on-device image analysis to minimize the transmission, collection, and retention of sensitive personal and potentially biometric information.

Under the current design:

- Facial image analysis and facial landmark detection shall occur directly on the user's device.
- Personal color analysis and supported body-shape analysis shall occur on the user's device.
- Original photographs, raw landmark coordinates, and unnecessary intermediate image-analysis data shall not be transmitted to the project backend or external recommendation services.
- Approved derived styling attributes and relevant user preferences may be transmitted securely when necessary to generate recommendations.
- Temporary image-analysis data shall be discarded when it is no longer required for authorized processing.

The system shall support both anonymous and authenticated access:

- Anonymous users may receive analysis results and recommendations without creating an account.
- Anonymous analysis results shall not be persistently saved.
- Authenticated users may choose whether to save their finalized styling attributes and analysis results.
- Authentication alone shall not authorize persistent storage of analysis results.

The backend will support applicable authentication, profile management, authorized data storage, and external service integrations.

Recommendation generation may occur locally, through the project backend, or through a combination of both approaches, subject to feasibility evaluation and applicable data-handling requirements.

Image analysis shall remain on-device under the current requirements baseline unless an alternative processing approach is formally approved through the requirements change-management procedures established in Section 6.7.

The on-device processing approach represents the team's current design direction. Alternative processing architectures may be evaluated based on technical feasibility, performance, device compatibility, and available computing resources.

Any proposed change involving off-device image processing shall undergo a documented requirements review, security and privacy assessment, and applicable regulatory review before implementation.

Detailed architecture, technologies, and implementation methods shall be documented in the Software Design Document (SDD).

### 2.2 Product Functions

At a high level, the system is expected to:
- Create and maintain user profiles.
- Accept facial and full-body images and/or user-entered measurements.
- Estimate color characteristics, facial features, and styling-related body proportions.
- Recommend hairstyles, hair colors, makeup, clothing, and complete outfits.
- Use occasion, preferences, and weather information to contextualize recommendations.
- Explain recommendations and communicate uncertainty.
- Protect personal information and uploaded images.

### 2.3 User Characteristics

The application is intended for users seeking personalized guidance related to clothing, personal color palettes, hairstyles, makeup, grooming, and other styling preferences.

Users may have different:

- Levels of technical experience.
- Levels of familiarity with styling terminology.
- Gender identities and gender presentations.
- Body shapes, sizes, and physical proportions.
- Skin tones, hair characteristics, and facial characteristics.
- Clothing preferences, budgets, and comfort requirements.
- Visual, motor, cognitive, and other accessibility needs.
- Privacy preferences regarding account creation and information storage.

The system shall support users without requiring them to conform to a particular appearance, gender identity, body type, or personal style.

The application shall provide understandable terminology, clear instructions, accessible navigation, and appropriate explanations of analysis results.

Styling recommendations shall be presented as optional guidance rather than objective judgments about appearance or personal worth.

### 2.4 Assumptions and Constraints

#### Assumptions

- Users will voluntarily provide photographs, measurements, and personal preferences.
- Users may choose to access the application anonymously or through an account.
- Image-based analysis requires suitable input quality to produce reliable estimates.
- Users may have different accessibility requirements, personal styles, and privacy preferences.
- Users will have access to a supported mobile device.
- Network connectivity may be required for account management, recommendation generation, data synchronization, and external service integrations.

#### Dependencies

- Image-analysis functionality depends on the availability and compatibility of selected computer vision models and libraries.
- On-device processing depends on mobile device capabilities, operating system compatibility, available memory, and processing resources.
- Recommendation quality depends on available styling information, model performance, and authorized training or reference data.
- Account functionality depends on the selected authentication and data-storage services.
- Weather-aware recommendations depend on an available weather information service.
- External services and software dependencies may have usage restrictions, costs, licensing requirements, or availability limitations.

#### Design and Implementation Constraints

- The application shall be designed as a mobile application.
- Development shall account for the capstone schedule, available computing resources, and limited project funding.
- The application shall prioritize the core MVP requirements before implementing additional development tiers.
- Under the current requirements baseline, image analysis shall occur on the user's device.
- Original photographs and raw landmark coordinates shall not be transmitted to the project backend or external recommendation services.
- Original photographs and temporary image-analysis data shall not be retained as permanent styling records.
- Persistent storage of finalized analysis results shall require authenticated access and an affirmative Save choice.
- Facial information shall not be used for facial recognition, identity verification, or biometric authentication.
- The system shall comply with applicable privacy, security, accessibility, and platform requirements.
- The intended minimum user age and applicable regulatory obligations shall be evaluated before public release.

The team may reconsider the selected image-processing architecture if technical limitations prevent the current approach from satisfying project requirements.

Any proposed architectural change shall be evaluated for its technical, security, privacy, regulatory, performance, and accessibility implications. Associated requirements, design documentation, privacy disclosures, and verification procedures shall be updated before the change is implemented.

#### Product Limitations

- Image-based classifications may be affected by lighting, camera settings, image resolution, positioning, clothing, makeup, hair dye, and other environmental factors.
- Seasonal color and body-shape classifications represent styling estimates rather than definitive scientific or medical classifications.
- Photographs may not reliably provide exact physical measurements or cosmetic product shade matches.
- On-device processing performance may vary depending on mobile device capabilities.
- Recommendations may be limited by the availability and quality of reference data, clothing information, and supported models.
- The application shall communicate relevant uncertainty and limitations rather than presenting unreliable results as established facts.
- The application is not intended to provide medical advice, health assessments, or attractiveness scoring.

### 2.5 Minimum Viable Product

The Minimum Viable Product (MVP) for Personalized Style AI represents the initial functional version of the application that provides the essential capabilities necessary to deliver personalized styling guidance.

The MVP shall prioritize:

- Anonymous access and optional account creation.
- User profile information and style preferences.
- Image capture, selection, validation, and preprocessing.
- On-device image analysis under the current processing requirements.
- Personal color analysis.
- Seasonal color palette classification.
- Color palette and jewelry metal suggestions.
- Color-based styling recommendations.
- Body-shape analysis using photographs or supported measurements.
- Clothing recommendations based on available analysis results and preferences.
- A unified style profile.
- Optional storage of finalized results for authenticated users.
- Account and data-management functionality.
- Analysis consent, status information, retry, and cancellation.
- Accessible navigation and error recovery.
- Applicable security, privacy, accessibility, and reliability requirements.

#### Requirement Prioritization

Functional requirements are organized into four development tiers based on their importance, dependencies, implementation complexity, and available project resources.

| Tier | Name | Description |
|---|---|---|
| Tier 1 | Core Functionality | Essential capabilities required for the MVP. |
| Tier 2 | Enhanced Personalization | Additional analysis and styling recommendations that build on the core functionality. |
| Tier 3 | Advanced Styling and Contextual Features | Expanded styling categories, contextual recommendations, and additional saved recommendation tools. |
| Tier 4 | Stretch Goals | Optional capabilities dependent on available development time and resources. |

#### Functional Requirement Allocation

| Tier | Requirement Identifiers | Total |
|---|---|---:|
| Tier 1 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-12, FR-13, FR-14, FR-15, FR-26, FR-27, FR-29, FR-46, FR-47, FR-48, FR-49, FR-50, FR-51, FR-52, FR-53 | 20 |
| Tier 2 | FR-06, FR-07, FR-08, FR-09, FR-10, FR-28, FR-30, FR-38 | 8 |
| Tier 3 | FR-11, FR-16, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-24, FR-25, FR-31, FR-32, FR-33, FR-34, FR-35, FR-44, FR-45 | 17 |
| Tier 4 | FR-23, FR-36, FR-37, FR-39, FR-40, FR-41, FR-42, FR-43 | 8 |

Applicable nonfunctional requirements shall be implemented and verified alongside the functional requirements they govern.

Security, privacy, accessibility, and regulatory requirements shall not be deferred solely because they do not directly provide styling functionality.

Dependencies necessary to implement Tier 1 requirements shall be included in the MVP to the extent required, even when the complete dependent feature is assigned to a later development tier.

Basic recommendation transparency shall be provided in accordance with applicable nonfunctional requirements, even when advanced recommendation explanations are assigned to a later tier.

Changes to requirement priorities shall follow the requirements change-management procedures established in Section 6.7.

### 2.6 External Interface Requirements

#### 2.6.1 User Interfaces

The system shall provide a mobile user interface that allows users to access supported application features, enter information, submit analysis inputs, and view results.

The MVP interface shall support:

- Welcome and access selection.
- Profile and preferences.
- Image input and review.
- Analysis progress and status information.
- Personal style and analysis results.
- Styling recommendations.
- Profile, settings, and privacy controls.
- Home navigation.
- Analysis retry and error recovery.

The interface shall provide clear navigation, understandable instructions, accessible controls, and meaningful feedback.

Detailed screen layouts, navigation workflows, and wireframes shall be documented in the SDD.

#### 2.6.2 Hardware Interfaces

The application shall support applicable hardware capabilities of compatible mobile devices, including:

- Touchscreen input.
- Camera access for supported image capture.
- Local processing resources for on-device analysis.
- Network communication capabilities.
- Device-supported accessibility technologies.

The application shall support access to user-selected photographs through appropriate operating system interfaces.

The system shall request applicable operating system permissions before accessing restricted hardware or device resources.

Alternative input methods shall be provided where supported.

#### 2.6.3 Software Interfaces

The system shall support communication between the mobile application, local image-analysis components, backend application services, authentication services, data-storage components, and applicable external services.

Software interfaces shall support:

- Authentication and session management.
- Profile information retrieval and updates.
- Local image-analysis requests and results.
- Secure transmission of approved derived styling attributes.
- Recommendation requests and responses.
- Authorized storage and retrieval of saved information.
- Applicable contextual information.
- Error handling and data deletion requests.

Original photographs, raw landmark coordinates, and prohibited intermediate image-analysis data shall not be transmitted through backend or external service interfaces under the current processing requirements.

Detailed software interfaces, API specifications, data formats, and authentication mechanisms shall be documented in the SDD.

#### 2.6.4 Communication Interfaces

The system shall use encrypted communication mechanisms when transmitting sensitive information.

The system shall detect and appropriately handle communication failures, including unavailable network connections, request timeouts, and unavailable external services.

The system shall communicate relevant transmission failures without exposing sensitive personal information or implementation details.

Information transmitted between components shall be limited to the data necessary for the authorized operation.

### 2.7 Logical Database and Data Requirements

#### 2.7.1 Data Categories

The system shall manage applicable information associated with the following logical data categories:

| Data Category | Description |
|---|---|
| User Account | Information necessary to identify and authenticate registered users. |
| User Profile | Authorized user-provided preferences, clothing sizes, budget, and other profile information. |
| Style Profile | A collection of finalized styling attributes and relevant preferences. |
| Analysis Results | Estimated personal color, body-shape, and other supported styling classifications. |
| Recommendations | Styling suggestions generated using available analysis results and preferences. |
| Temporary Image Data | Photographs, raw landmarks, and intermediate information used during local image analysis. |
| Temporary Session Data | Information required to support active application sessions and unsaved results. |
| Analysis Consent | Information necessary to document applicable user consent. |

#### 2.7.2 Data Relationships and Ownership

Persistent user profiles, saved analysis results, and saved recommendations shall be associated with the authorized account owner.

Temporary analysis and recommendation information shall be associated with an authorized user or application session.

The system shall prevent unauthorized access to another user's private information or analysis results.

#### 2.7.3 Data Integrity

The system shall validate information before storing or updating persistent records.

The system shall maintain consistent relationships between user accounts, profiles, saved results, and recommendations.

Updates to user preferences shall be reflected in subsequent recommendations where applicable.

#### 2.7.4 Data Storage and Retention

Anonymous analysis results and recommendations shall not be retained as persistent saved styling records.

Authenticated users shall be able to choose whether approved finalized analysis results and recommendations are saved.

Authentication alone shall not authorize persistent storage of analysis results.

Original photographs, raw landmark coordinates, and unnecessary intermediate image-analysis data shall remain on the user's device under the current processing requirements.

Temporary information shall be retained only for the duration necessary to complete authorized processing, deliver results, support permitted retries, and satisfy applicable documented obligations.

Maximum retention periods and cleanup procedures shall be documented before the associated functionality is approved for release.

#### 2.7.5 Data Deletion

The system shall support authorized deletion of saved user information and associated account data.

Deletion procedures shall address associated records, temporary information, backups, and applicable retention exceptions.

Detailed database structures, data types, storage technologies, access controls, and deletion mechanisms shall be documented in the SDD.

### 2.8 Operating Environment

The application is intended to operate on supported mobile devices and communicate with applicable backend application services.

The operating environment will include:

- A supported mobile operating system.
- Applicable camera and photo-selection capabilities.
- Sufficient local processing and memory resources for supported on-device analyses.
- Compatible mobile image-analysis models and libraries.
- Network connectivity for backend-dependent functionality.
- Authentication and data-storage services.
- Applicable external service integrations.
- Supported device-level accessibility features.

Supported operating system versions, minimum device specifications, image-size limitations, local processing requirements, and backend resource requirements shall be established through prototype development and compatibility testing.

The final operating environment and technology selections shall be documented in the SDD.
---

## 3. Functional Requirements

### 3.1 Accounts and User Profiles

#### FR-01 — Anonymous Access

The system shall allow users to access supported core analysis and recommendation functionality without creating an account.

Anonymous users shall be able to provide applicable profile information, complete supported analyses, and view their results during an active application session.

Anonymous analysis results and recommendations shall not be persistently saved.

#### FR-02 — User Profile
The system shall allow users to provide and update optional profile information, including:
- Age range, if needed for the intended features.
- Gender or style preferences, if the user chooses to provide them.
- Height and body measurements.
- Preferred clothing sizes.
- Preferred styles and clothing preferences.
- Budget.
- Favorite colors.
- Location or preferred weather location.

The system shall not require optional profile information that is not necessary for the requested feature.

### 3.2 Image Input and Processing

#### FR-03 — Image Input and Submission

The system shall allow users to capture or select facial photographs and full-body photographs for supported analyses.

The system shall support the following image formats:

- JPG/JPEG
- PNG
- HEIC/HEIF

The system shall notify users when an unsupported image format is submitted.

The system shall provide instructions for suitable image positioning, lighting, framing, and visibility.

The system shall allow users to preview, replace, or retake selected photographs before beginning analysis.

The system shall obtain affirmative consent before beginning applicable image analysis.

Under the current processing requirements, submitted photographs shall be analyzed directly on the user's device and shall not be transmitted to the project backend or external recommendation services.

#### FR-04 — Image Quality Validation

The system shall check submitted images for supported file type, size, and applicable image-quality requirements directly on the user's device.

For facial geometry analysis, the system shall provide guidance to help users position their face appropriately.

The system shall identify image-quality issues where supported, including:

- Insufficient lighting.
- Blurry images.
- Extreme camera angles.
- Obstructed facial features.
- Incomplete facial framing.
- Multiple faces appearing in an image when only one face is supported.

If an image is unsuitable for a requested analysis, the system shall explain the issue and ask the user to provide another image or use an alternative input method where available.

#### FR-05 — Image Preprocessing

The system shall preprocess accepted images as necessary for the requested analysis.

Supported preprocessing operations may include:

- Image orientation correction.
- Resizing and cropping.
- Lighting and blur assessment.
- Facial region detection.
- Body or pose detection.
- Preparation of relevant image regions for analysis.

Image preprocessing shall occur directly on the user's device under the current processing requirements.

Temporary images and intermediate preprocessing data shall not be intentionally retained as persistent application data.

Temporary preprocessing data shall be discarded when it is no longer required for authorized analysis.

#### FR-06 — Visual Feature Detection

The system shall extract relevant visual features required for supported styling-related analyses.

Supported visual features may include:

- Facial landmarks and proportions.
- Hair regions.
- Skin color characteristics.
- Eye and eyebrow characteristics.
- Body landmarks and proportions.

Visual feature detection shall occur directly on the user's device under the current processing requirements.

The system shall convert relevant extracted features into generalized styling attributes where supported.

Raw landmark coordinates shall not be transmitted to the project backend or external recommendation services.

The system shall not use facial landmarks for facial recognition, identity verification, or biometric authentication.

The selected models, libraries, feature definitions, and calculation methods shall be documented in the SDD.

### 3.3 Facial and Hair Recommendations

#### FR-07 — Facial Feature Analysis

The system shall estimate relevant facial characteristics for supported styling recommendations.

Supported characteristics may include:

- Overall face shape.
- Eye shape.
- Eyelid characteristics.
- Canthal tilt.
- Eyebrow shape and arch.
- Other styling-related facial proportions.

Facial proportion calculations shall occur directly on the user's device under the current processing requirements.

The system shall convert supported facial measurements into generalized styling attributes.

Only approved derived styling attributes may be transmitted to the recommendation backend when necessary and authorized.

The system shall distinguish estimated facial characteristics from styling recommendations.

The system shall communicate uncertainty when facial characteristics cannot be estimated reliably.

Original photographs and raw landmark coordinates shall be handled according to applicable privacy and temporary-data disposal requirements.

#### FR-08 — Hair Recommendations
The system shall recommend hair colors and haircuts/styles based on available analysis results, the user's color palette, and stated preferences.

#### FR-09 — Eyebrow Recommendations
The system shall recommend eyebrow shapes or grooming styles based on estimated facial characteristics and user preferences. Recommendations may describe features such as arch, thickness, length, and overall shape.

#### FR-10 — Eyelash Recommendations
The system shall recommend eyelash styles based on the user's preferences and, where supported, estimated eye shape. Suggestions may include natural, wispy, curled, voluminous, or length-focused styles.

#### FR-11 — Eyewear Recommendations
The system should recommend glasses or frame shapes based on estimated facial characteristics and user preferences.

### 3.4 Personal Color Analysis

#### FR-12 — Personal Color Analysis

The system shall analyze suitable facial photographs to estimate personal color characteristics.

The analysis shall consider supported characteristics, including:

- Undertone or hue.
- Value or relative lightness and depth.
- Chroma or relative intensity and mutedness.
- Contrast between relevant visible features.

Personal color image analysis shall occur directly on the user's device under the current processing requirements.

The system shall generate an estimated personal color classification using the available analysis information.

Approved finalized color attributes and seasonal classifications may be transmitted to the recommendation backend when necessary and authorized.

The system shall communicate when image quality or other limitations may affect the reliability of the result.

The system shall present personal color analysis as a styling estimate rather than a definitive scientific or medical classification.

The classification method, feature extraction approach, and evaluation criteria shall be documented in the SDD.

#### FR-13 — Seasonal Palette Classification
The system shall support seasonal color analysis using the following seasons and subsets, subject to the selected analysis method:

- **Spring:** Light, Warm/True, Bright/Clear
- **Summer:** Light, Cool/True, Soft
- **Autumn:** Soft, Warm/True, Deep/Dark
- **Winter:** Deep/Dark, Cool/True, Bright/Clear

The system shall communicate that seasonal classification is a styling estimate rather than a definitive measurement.

#### FR-14 — Color Palette and Metal Suggestions
The system shall present recommended colors and may identify colors that are less likely to harmonize with the estimated palette. It shall provide guidance on silver, gold, or other metal tones when supported by the analysis method.

#### FR-15 — Color-Based Recommendations

The system shall use the user's estimated personal color palette when generating relevant styling recommendations.

The MVP shall support color-based clothing and general styling recommendations.

Color-based hair, makeup, outfit, and other recommendation categories shall be supported when their associated functional requirements are implemented.

The system shall consider user preferences when generating color-based recommendations.

### 3.5 Makeup Recommendations

#### FR-16 — Personalized Makeup Recommendations
The system shall provide optional makeup recommendations based on the user's estimated color palette, stated preferences, and relevant facial characteristics. Users shall be able to skip makeup recommendations.

#### FR-17 — Foundation and Concealer Color Guidance
The system should provide general foundation and concealer shade guidance based on available image analysis and user-provided information. The system shall communicate that photographs may not reliably determine an exact commercial product shade, especially when lighting or camera processing affects color.

#### FR-18 — Blush and Bronzer Recommendations
The system shall recommend blush and bronzer color families based on the user's estimated palette and preferences. Suggestions may include peach, coral, rose, mauve, berry, terracotta, or other relevant color families. The system may also suggest placement or finish when supported by the design.

#### FR-19 — Eyeshadow Color Recommendations
The system shall recommend eyeshadow color families and combinations based on the user's estimated palette, eye color if provided or reliably supported, occasion, and preferences. Suggestions may include neutral, warm, cool, muted, bright, or deeper shades.

#### FR-20 — Eyeliner Recommendations
The system should recommend eyeliner colors and styles based on the user's palette, preferences, and intended look. Suggestions may include brown or black liner, colored liner, and subtle or dramatic application styles.

#### FR-21 — Lip Color Recommendations
The system shall recommend lipstick, lip gloss, or lip tint color families based on the user's estimated palette, preferences, and occasion. Recommendations may include nude, pink, rose, coral, red, berry, mauve, or brown tones as appropriate.

#### FR-22 — Makeup Finish and Intensity
The system should recommend makeup finishes or intensity levels where relevant, such as matte, satin, shimmer, dewy, natural, soft glam, or dramatic. Recommendations shall take the requested occasion and user preferences into account.

#### FR-23 — Makeup Shape and Placement Guidance
Where supported, the system should provide optional guidance for makeup shape or placement, such as eyeshadow placement, eyeliner shape, blush placement, contour placement, and highlight placement. The system shall present these as optional styling suggestions rather than rules users must follow.

#### FR-24 — Occasion-Aware Makeup
The system shall consider the requested occasion when generating makeup recommendations. For example, the system may suggest different levels of intensity for everyday wear, professional settings, parties, weddings, or formal events.

#### FR-25 — Makeup Explanation and Alternatives
The system shall explain the main factors behind a makeup recommendation and, where practical, offer alternatives for different preferences, intensity levels, or budgets.

### 3.6 Body Analysis and Clothing Recommendations

#### FR-26 — Body Shape Analysis

The system shall allow users to provide a full-body photograph or supported body measurements for styling-related body-shape analysis.

The system shall estimate a body-shape classification based on available and relevant body proportions.

Supported classification categories may include:

- Rectangle.
- Triangle or Pear.
- Inverted Triangle.
- Hourglass.
- Oval or Apple.

Image-based body analysis shall occur directly on the user's device under the current processing requirements.

Approved finalized body-shape classifications and relevant styling attributes may be transmitted to the recommendation backend when necessary and authorized.

The system shall communicate uncertainty when available photographs or measurements are insufficient for a reliable classification.

Body-shape classifications shall be described as styling-related estimates rather than objective judgments about appearance, health, fitness, or personal worth.

The system shall not infer a user's gender identity from body-shape classifications.

#### FR-27 — Clothing Recommendations
The system shall recommend clothing characteristics based on available body-shape information and preferences, including cuts, silhouettes, necklines, pant styles, skirt/dress styles, jacket styles, patterns, layering, and proportions.

#### FR-28 — Clothing Alternatives
The system should offer alternatives rather than presenting clothing styles as universally unsuitable. Recommendations shall be phrased in a respectful, preference-oriented manner.

### 3.7 Integrated Personalization

#### FR-29 — Unified Style Profile
The system shall combine available analysis results and user preferences into a unified style profile. This may include color palette, estimated face shape, styling-related body shape, hair preferences, makeup preferences, clothing preferences, budget, and feedback.

#### FR-30 — Cross-Feature Recommendations
The system shall use multiple relevant attributes when generating recommendations. For example, outfit recommendations should consider available color analysis, body-shape information, style preferences, occasion, and weather rather than relying on only one attribute.

### 3.8 Occasion and Weather

#### FR-31 — Occasion Input
The system shall allow users to specify an occasion or context, such as a job interview, business meeting, wedding, date, party, casual day, school, gym, vacation, outdoor event, or formal event.

#### FR-32 — Occasion-Aware Outfit Recommendations
The system shall adjust outfit recommendations based on the requested occasion, including relevant formality, user preferences, available color analysis, body-shape information, and available clothing items.

#### FR-33 — Location Input
The system shall allow users to enter a location or select a saved location for weather-based recommendations.

#### FR-34 — Weather Integration
The system shall retrieve relevant weather information for the selected location and requested date/time when a suitable weather service is available. Relevant information may include temperature, feels-like temperature, precipitation probability, wind, humidity, and general conditions.

#### FR-35 — Weather-Aware Recommendations
The system shall consider available weather information when generating outfit recommendations. If weather information cannot be retrieved, the system shall indicate that weather data is unavailable and continue without it when practical.

### 3.9 Conversational Assistant and Explanations

#### FR-36 — Natural-Language Style Assistant
The system shall allow users to request styling recommendations using natural language, such as asking what to wear to an event or which hair or makeup colors may suit their preferences.

#### FR-37 — Follow-Up Questions
When required information is missing or ambiguous, the system should ask a relevant follow-up question rather than making an unsupported assumption.

#### FR-38 — Recommendation Explanations

The system shall provide explanations describing how relevant analysis results, personal preferences, and contextual information contributed to a styling recommendation.

Explanations shall use understandable language and identify applicable limitations.

Basic recommendation transparency required by NFR-16 shall be provided within the MVP.

Additional detailed recommendation explanations may be introduced as part of enhanced personalization functionality.

### 3.10 Clothing Catalog and Outfits

#### FR-39 — Clothing Item Database
If a clothing catalog is implemented, the system shall store relevant item attributes such as category, color, pattern, material, style, formality, season, price, brand, and sizing or gender/unisex information where available.

#### FR-40 — Outfit Generation
If outfit generation from catalog items is implemented, the system shall combine compatible items into a complete outfit, such as a top, bottom, shoes, outerwear, and accessories.

#### FR-41 — User Wardrobe
As a , the system may allow users to upload images of clothing they own and use recognized wardrobe items to generate outfit suggestions.

### 3.11 Feedback, History, and Saved Styles

#### FR-42 — User Feedback
The system should allow users to provide feedback on recommendations, such as like, dislike, save, not my style, too expensive, too formal, or too casual.

#### FR-43 — Preference Adaptation
As a , the system may use user feedback to adjust future recommendations.

#### FR-44 — Recommendation History

The system should allow authenticated users to view a history of previously saved recommendations, subject to user authorization and applicable data-retention requirements.

Access to intentionally saved finalized analysis results under FR-49 shall not depend on implementation of advanced recommendation history functionality.

#### FR-45 — Saved Styles

The system should allow authenticated users to individually save and remove selected outfits, hairstyles, makeup looks, color palettes, and other supported styling recommendations.

Saved styles shall be associated with the authorized account owner.

This functionality represents an additional personalization feature and is distinct from optional storage of finalized analysis results under FR-49.

#### FR-46 — Profile Updates
The system shall allow users to update their profile, measurements, and preferences. New recommendations shall use the latest available profile information.

### 3.12 Account and Analysis Management

#### FR-47 — Account Creation

The system shall allow users to create an optional user account.

Account creation shall not be required to access supported anonymous analysis and recommendation functionality.

The system shall notify users when account creation is unsuccessful and provide appropriate corrective instructions.

#### FR-48 — User Authentication

The system shall allow registered users to securely sign in to and sign out of their accounts.

The system shall require authentication before granting access to protected account information, saved styling attributes, analysis results, or recommendations.

The system shall prevent unauthorized access to authenticated user sessions.

#### FR-49 — Optional Analysis Storage

The system shall allow authenticated users to choose whether their approved finalized styling attributes, analysis results, and recommendations are persistently saved.

The system shall require an affirmative Save selection before persistently storing analysis results.

Authentication alone shall not constitute authorization to save analysis results.

Anonymous users shall not have their analysis results or recommendations persistently saved.

Authenticated users who decline persistent storage shall still be able to access their analysis results during the active session.

Original photographs, raw landmark coordinates, and unnecessary intermediate image-analysis data shall not be included in saved styling records.

#### FR-50 — Account and Data Deletion

The system shall allow authenticated users to request deletion of their account and associated personal information.

The system shall allow authorized users to request deletion of saved styling attributes, analysis results, and recommendations.

The system shall communicate applicable deletion procedures, retention periods, and legally permitted retention exceptions.

The system shall notify the user of the status or outcome of a deletion request.

#### FR-51 — Analysis Consent

The system shall obtain affirmative user consent before beginning applicable image analysis.

The system shall provide users with information regarding the purpose of analysis, processing location, information transmission, storage, and deletion practices before requesting consent.

The system shall allow users to decline analysis consent without preventing access to unrelated application functionality where available.

Analysis consent shall be handled separately from operating system camera permissions and authorization to persistently save analysis results.

#### FR-52 — Analysis Status

The system shall communicate the current status of supported image-analysis and recommendation requests.

Supported status information shall include:

- Analysis preparation.
- Image validation.
- On-device analysis in progress.
- Recommendation generation, where applicable.
- Successful completion.
- Analysis failure.
- Analysis cancellation.

Status information shall be presented in an understandable and accessible manner.

The system shall not present incomplete or unsuccessful analysis results as finalized results.

#### FR-53 — Analysis Retry and Cancellation

The system shall allow users to retry or cancel supported analysis requests.

When an analysis fails, the system shall provide an understandable error message and corrective instructions where the cause can be identified.

The system shall allow users to:

- Retry analysis using the existing photograph when appropriate.
- Replace or retake a photograph.
- Return to the image input and review screen.
- Cancel the analysis.
- Return to the Home Screen without completing the analysis.

Temporary image-analysis data that is no longer required shall be discarded according to applicable privacy and data-retention requirements.
---

## 4. Nonfunctional Requirements

### 4.1 Privacy and Security

#### NFR-01 — Data Privacy

The system shall explain how user-provided images, facial analysis information, measurements, and personal preferences are accessed, processed, transmitted, stored, and used.

The system shall clearly distinguish between information processed locally on the device and information transmitted to the backend or external services.

The system shall disclose applicable third-party data sharing, including sharing with external AI services.

#### NFR-02 — Secure Credential Storage

The system shall use an established secure authentication approach for registered user accounts.

The system shall not store passwords in plaintext.

Authentication credentials, access tokens, and other authentication secrets shall be protected against unauthorized access, disclosure, and modification.

Authentication information shall not be included in application logs or analytics records.

#### NFR-03 — Access Control

The system shall restrict access to private profile information, saved styling attributes, analysis results, recommendations, temporary session information, and other personal data to authorized users and application processes.

The system shall verify authorization before allowing access to protected information.

The system shall prevent users from accessing, modifying, or deleting another user's private information without authorization.

Persistent personal information shall be protected against unauthorized access and disclosure.

Sensitive persistent personal information shall be protected using approved storage security controls, including encryption at rest where applicable.

Access permissions shall follow the principle of least privilege.

Temporary application sessions shall be protected against unauthorized access.

#### NFR-04 — Data Deletion

The system shall provide authorized users with a mechanism to request deletion of persistent personal information.

Information eligible for deletion shall include, where applicable:

- User account information.
- User profile information.
- Saved measurements and preferences.
- Finalized styling attributes.
- Saved analysis results.
- Saved recommendations.

The system shall support account deletion in accordance with applicable mobile platform and regulatory requirements.

The system shall document its data-retention and deletion practices, including applicable retention periods, legally permitted retention exceptions, and backup-retention periods.

The system shall communicate the status or outcome of authorized deletion requests.

Temporary image-analysis data shall be discarded according to NFR-20 and NFR-30.

### 4.2 Accuracy and Limitations

#### NFR-05 — Uncertainty Communication
The system shall communicate uncertainty when an image-based classification or recommendation may be unreliable. It shall not present estimates as guaranteed facts.

#### NFR-06 — Input Quality
The system shall detect supported image-quality problems, such as severe blur, very low lighting, extreme angles, obstructed facial features, or incomplete body framing, and explain when a new image or alternative input is needed.

#### NFR-07 — Recommendation Consistency
The team shall define evaluation cases to assess whether recommendations use the available profile, color palette, occasion, and weather information consistently.

### 4.3 Performance and Reliability

#### NFR-08 — Response Time

The project team shall establish and evaluate response-time targets for supported on-device analyses and recommendation requests.

Performance measurements shall identify:

- Supported device configurations.
- Input image sizes and resolutions.
- Analysis or recommendation type.
- Network conditions, where applicable.
- Concurrent backend workload, where applicable.
- Measurement start and completion points.
- Applicable external service delays.

An initial proposed response-time target of 10 seconds shall be evaluated for typical recommendation requests under documented test conditions.

Separate response-time targets may be established for different analysis and recommendation operations.

Final performance targets and acceptance thresholds shall be established through prototype testing before the associated functionality is considered fully verified.
#### NFR-09 — External Service Failure Handling
The system shall handle unavailable or failed external services gracefully and provide a useful message or fallback where practical.

#### NFR-10 — Scalability
The system design should support multiple users without requiring a complete architectural redesign.

### 4.4 Accessibility and Usability

#### NFR-11 — Responsive Interface

The system shall provide a usable interface across supported mobile screen sizes, resolutions, and orientations.

Interface content and interactive controls shall remain accessible without unintended overlap, clipping, or loss of essential functionality.

The interface shall accommodate supported operating system display and text-size settings.

#### NFR-12 — Readability and Color Accessibility

The system shall provide sufficient contrast between text, icons, controls, and their backgrounds to support users with visual impairments.

The system shall:
- Provide sufficient contrast for important interface components and graphical information.
- Provide text labels for color palettes and color selections so users do not have to identify colors visually.
- Support text resizing and device accessibility settings without hiding important information or making features unusable.
- Support high-contrast or increased-contrast display settings where supported by the mobile platform.

#### NFR-13 — Understandable and Respectful Language

The system shall use clear, respectful, and understandable language throughout the application.

The system shall:
- Explain specialized styling and beauty terminology where practical.
- Avoid language that shames, criticizes, or negatively characterizes a user's appearance.
- Present styling recommendations as optional suggestions rather than requirements.
- Avoid making assumptions about a user's gender, body size, age, or personal preferences.
- Use neutral and inclusive descriptions when referring to users and their appearance.

### 4.5 Inclusion and Ethical Design

#### NFR-14 — Inclusive Recommendations

The system shall support users with varied appearances, body proportions, body sizes, gender identities, and personal styles to the extent supported by its data and models.

The system shall:
- Support users of all gender identities, including nonbinary users.
- Avoid assuming a user's gender based on facial features, body shape, photographs, or other appearance-related information.
- Avoid requiring users to identify as exclusively male or female to access styling recommendations.
- Support a range of body shapes and sizes, including fat and plus-size users.
- Avoid presenting particular body sizes or shapes as undesirable or in need of correction.
- Provide clothing recommendations based on user preferences, fit, comfort, and style rather than assuming clothing choices must correspond to gender.
- Test recommendations using representative examples of different appearances, body sizes, proportions, and gender presentations where feasible.

#### NFR-15 — No Attractiveness Scoring
The system shall not assign users numerical attractiveness scores or rank their worth based on appearance.

#### NFR-16 — Recommendation Transparency
The system shall identify the main user inputs or contextual factors that influenced a recommendation when those factors are available.

#### NFR-17 — User Choice
The system shall present styling suggestions as optional recommendations and shall allow users to specify preferences that differ from conventional styling guidance.

#### NFR-18 — Image and Facial Data Minimization

The system shall minimize the collection, processing, transmission, and retention of personal image and facial information.

Under the current processing requirements, image analysis, facial landmark detection, and facial proportion calculations shall occur directly on the user's device.

Original photographs, raw facial landmark coordinates, and unnecessary intermediate image-analysis data shall not be transmitted to:

- The project backend.
- External AI and recommendation services.
- Analytics services.
- Tracking systems.
- Remote logging services.

Only approved generalized styling attributes and relevant user-provided information shall be transmitted when necessary to provide authorized functionality.

Examples of approved derived styling attributes may include:

- Face shape.
- Eye shape.
- Eyelid type.
- Canthal tilt.
- Eyebrow characteristics.
- Seasonal color classification.
- Recommended color palette.
- Styling-related body-shape classification.

Derived styling attributes shall be treated as potentially sensitive personal information when associated with a user, account, or application session.

The system shall not use facial information for facial recognition, identification, or biometric authentication.

Any proposed changes to image transmission or processing locations shall require a documented security, privacy, and regulatory assessment before approval.

#### NFR-19 — Image Analysis Notice and Affirmative Consent

The system shall display a clear analysis notice before beginning applicable image analysis.

The notice shall explain:

- What personal information and photographs will be accessed.
- The purpose of the requested analysis.
- That image analysis is performed on the user's device under the current processing architecture.
- That original photographs and raw facial landmark coordinates are not transmitted to the recommendation backend.
- Which derived styling attributes may be transmitted.
- The purpose of transmitting those attributes.
- Applicable external service data-handling practices.
- Applicable storage, retention, and deletion practices.
- How users may decline or withdraw consent.

The system shall require an affirmative user action before beginning applicable image analysis.

The user shall be able to decline analysis and continue using unrelated application functionality where available.

Analysis consent shall be separate from operating system camera permissions.

Camera permission shall not automatically be treated as consent to image analysis, external data sharing, or persistent result storage.

Privacy notices and consent procedures shall be updated before implementing any approved change to the processing architecture.

#### NFR-20 — Temporary Image and Analysis Data Disposal

The system shall discard temporary photographs, raw landmark coordinates, and unnecessary intermediate image-analysis data when they are no longer required for authorized processing.

Under the current processing architecture, temporary image-analysis data shall remain on the user's device.

The system shall not intentionally retain temporary image-analysis data in:

- Persistent application storage.
- The user's photo gallery.
- Cloud storage.
- Application logs.
- Analytics or tracking systems.
- Unnecessary cached files.

The system shall provide appropriate cleanup procedures for:

- Successfully completed analyses.
- Failed analyses.
- Cancelled analyses.
- Abandoned or expired analyses.

The system shall release temporary processing resources as soon as practical after their authorized use.

The system shall use appropriate memory and resource-management practices.

The system shall not claim that every physical copy of temporary information is immediately overwritten unless that behavior can be technically verified.

Only authorized finalized styling attributes, analysis results, recommendations, and relevant profile information may be persistently retained according to the user's access type, Save selection, and documented retention requirements.

The application shall not delete original photographs from the user's personal photo library solely because they were selected for analysis.

#### NFR-21 — Platform Privacy Disclosures and Permissions

The system shall comply with applicable platform privacy, data collection, permission, and disclosure requirements when distributed through the Apple App Store or Google Play Store.

**Apple App Store Requirements**

- The iOS application shall include the `NSCameraUsageDescription` purpose string in its `Info.plist` file when camera access is used.
- The application shall provide a publicly accessible privacy policy within the application and through App Store Connect metadata.
- The team shall complete and maintain accurate App Privacy Details, also known as Privacy Nutrition Labels, in App Store Connect.
- Privacy disclosures shall account for the application's data practices and those of integrated third-party SDKs and services.
- The application shall clearly disclose applicable personal-data sharing with third-party services, including third-party AI providers, and obtain explicit permission before sharing where required by Apple's policies.
- The privacy policy shall explain data use, sharing, retention, deletion, and how users may withdraw consent.
- Facial information processed entirely on-device shall be distinguished from derived information transmitted off-device when determining privacy disclosures.
- If the application supports account creation, it shall allow users to initiate account deletion from within the application in accordance with applicable Apple App Store requirements.

Apple defines data collection for App Privacy Details in terms of data transmitted off-device that the developer or third-party partners can access beyond what is necessary to service the request in real time. The team shall evaluate actual data practices using Apple's current definitions rather than assuming that every data transmission is automatically classified the same way.

**Google Play Requirements**

- The application shall provide a comprehensive privacy policy accessible within the application and linked in Google Play Console.
- The team shall complete and maintain an accurate Google Play Data Safety section describing data collection, use, and sharing.
- Data handling by third-party libraries, SDKs, and AI services shall be included when determining the application's disclosures.
- The Android application shall request the appropriate camera runtime permission before accessing the camera.
- The application shall display a prominent in-app disclosure before accessing or collecting personal and sensitive data where required by Google's policy.
- The disclosure shall explain what information is accessed, how it is used, and whether it is shared.
- The application shall obtain affirmative user consent where required by Google's User Data policy.
- If the application supports account creation in a future version, it shall provide an in-app account-deletion process and an external web resource through which users can request account and associated data deletion.
- The application shall provide an in-app account-deletion process and an external web resource through which users can request account and associated data deletion, in accordance with applicable Google Play requirements.

The team shall verify that store disclosures, permission descriptions, privacy policies, and actual application behavior remain consistent.

#### NFR-22 — Biometric Privacy and Legal Review

Before public release, the team shall obtain qualified legal review of the facial geometry processing workflow under applicable biometric privacy and data protection laws.

The review shall include the Illinois Biometric Information Privacy Act (BIPA), 740 ILCS 14, where applicable, and other relevant state or national biometric privacy laws.

Under BIPA Section 10, a scan of face geometry is included in the definition of a biometric identifier. The definition of biometric information also addresses information based on an individual's biometric identifier that is used to identify the individual.

The legal classification of facial landmark coordinates and locally calculated facial geometry shall be reviewed rather than assuming that on-device processing or immediate data disposal removes applicable legal obligations.

If BIPA applies, the application and its privacy documentation shall address:

- **Written Notice and Consent:** Inform the individual in writing that covered biometric identifiers or information are being collected or stored, describe the specific purpose and length of time for collection, storage, and use, and obtain the required written release before collection.
- **Retention and Destruction:** Establish and make available a written retention schedule and destruction guidelines for covered biometric identifiers and information.
- **Restrictions on Sale:** Do not sell, lease, trade, or otherwise profit from covered biometric identifiers or information.
- **Disclosure Restrictions:** Do not disclose or disseminate covered biometric identifiers or information unless the individual consents or another statutory exception applies.
- **Data Protection:** Store, transmit, and protect covered biometric information using the reasonable standard of care within the relevant industry and at least the level of protection used for other confidential and sensitive information.

Where applicable, the consent process shall satisfy any required written or electronic release requirements. A general camera permission or ordinary camera-use notice shall not automatically be treated as a sufficient biometric consent release.

The application shall not assume that processing facial landmarks locally, deleting temporary data, or avoiding facial recognition automatically removes legal obligations.

#### NFR-23 — Federal Consumer Protection Requirements

The system shall be designed and operated in a manner consistent with applicable federal consumer protection requirements, including Section 5 of the Federal Trade Commission Act (15 U.S.C. § 45).

The system shall not make false, misleading, or deceptive statements about:

- Whether facial analysis occurs on the device.
- Whether facial images or landmark coordinates are transmitted.
- Whether derived styling attributes are transmitted to external services.
- Whether information is stored, retained, or deleted.
- The accuracy or reliability of facial analysis and styling recommendations.
- Whether the application uses facial information for identification or authentication.

The team shall evaluate foreseeable privacy, security, and consumer harms associated with facial analysis and third-party AI processing.

The team shall document the application's actual data collection, processing, use, sharing, and retention practices so that privacy disclosures accurately reflect the implemented system.

The FTC's 2023 Policy Statement on Biometric Information and Section 5 of the FTC Act may be considered as nonbinding enforcement guidance. It is not a separate federal biometric privacy statute or an independent regulation.

#### NFR-24 — Children's Privacy and COPPA Compliance

Before public release, the team shall determine whether the application is directed to children under 13 or has actual knowledge that it collects personal information from children under 13.

If the application falls within the scope of the Children's Online Privacy Protection Act (COPPA) and its implementing rule, the system shall comply with applicable requirements concerning:

- Notice to parents regarding collection and use of children's personal information.
- Verifiable parental consent before covered collection, use, or disclosure.
- Parental rights to review information, refuse further collection, and request deletion.
- Limits on collection, use, disclosure, and retention of children's personal information.
- Reasonable procedures to protect the confidentiality, security, and integrity of children's personal information.

The team shall evaluate whether facial information generated by the application qualifies as a biometric identifier under the COPPA Rule. The amended COPPA Rule includes biometric identifiers that can be used for automated or semi-automated recognition of an individual, with examples such as facial templates and faceprints.

Photographs, videos, or audio files containing a child's image or voice are also addressed in the COPPA Rule's definition of personal information.

The application shall not assume that local processing or immediate deletion automatically removes COPPA obligations when the rule otherwise applies.

#### NFR-25 — Health Information and Federal Agency Privacy Applicability

The current project is intended to provide styling, fashion, beauty, and personal appearance recommendations rather than healthcare services.

The team shall assess whether future features, integrations, or data sources could bring the application within the scope of federal health information privacy or breach notification requirements.

The assessment shall include:

- **HIPAA:** The team shall determine whether the application or its operators become a HIPAA covered entity or business associate through healthcare partnerships, services, or handling of protected health information on behalf of a covered entity.
- **Health Breach Notification Rule (HBNR):** The team shall determine whether the application becomes a vendor of personal health records, a personal health record related entity, or a service provider subject to 16 CFR Part 318.
- **Privacy Act of 1974:** The team shall recognize that the Privacy Act generally governs records systems maintained by federal agencies and does not ordinarily apply to an independently operated private mobile application.

If future functionality or partnerships bring the application within the scope of these laws, the team shall update the SRS, privacy policy, data-retention practices, and technical safeguards as required.

#### NFR-26 — Screen Reader and Assistive Technology Support

The system shall support commonly available assistive technologies to make application content and functionality accessible to users with disabilities.

The system shall:
- Provide accessible labels and descriptions for buttons, icons, images, and interactive elements.
- Support screen readers, including Apple VoiceOver and Android TalkBack.
- Maintain a logical reading and navigation order.
- Communicate selected options, errors, and status changes through accessible descriptions.
- Provide text descriptions of visual information when necessary, including seasonal color results and body shape recommendations.

#### NFR-27 — Motor Accessibility

The system shall support users with limited dexterity, mobility, coordination, or motor control.

The system shall:
- Provide sufficiently large buttons and interactive controls to reduce the need for precise tapping.
- Maintain adequate spacing between interactive elements to reduce accidental selections.
- Avoid requiring complex gestures, prolonged screen contact, or precise movements when an alternative interaction is practical.
- Provide alternatives to camera capture, such as selecting an existing photograph from the user's device.
- Support applicable device-level accessibility features, including voice control and switch-based navigation.
- Avoid unnecessary time limits for completing forms, uploading photographs, or viewing recommendations.

The initial interactive touch-target design targets are:

- A minimum touch-target size of 44 by 44 points for iOS interfaces.
- A minimum touch-target size of 48 by 48 density-independent pixels for Android interfaces.

Touch-target dimensions and spacing shall be evaluated according to applicable mobile platform accessibility guidance.

Alternative accessible interactions shall be provided when a required gesture or precise movement cannot be performed.

#### NFR-28 — Body-Size Representation and Clothing Availability

The system shall provide clothing recommendations that consider users across a range of body sizes and proportions.

The system shall:
- Avoid assuming that users want to hide, minimize, or change any particular body feature.
- Present clothing suggestions without implying that certain body shapes or sizes are undesirable.
- Consider extended and plus-size clothing options when supported by the available clothing data.
- Clearly communicate available clothing sizes when product or clothing inventory information is provided.
- Allow users to select preferred fits, clothing styles, and comfort preferences.

### 4.6 Additional Security and Data Protection Requirements

#### NFR-29 — Secure Data Transmission

The system shall protect sensitive information during network transmission using approved encrypted communication protocols.

Information requiring secure transmission shall include, where applicable:

- Authentication credentials and access tokens.
- Personal profile information.
- Approved derived styling attributes.
- Finalized analysis results.
- Styling recommendations.
- Account and data-management requests.

The system shall reject insecure network connections when transmitting sensitive information.

Under the current image-processing requirements, original photographs, raw landmark coordinates, and prohibited intermediate image-analysis data shall not be transmitted off the user's device.

Any approved future changes to image transmission requirements shall be subject to the requirements change-management procedures established in Section 6.7.

#### NFR-30 — Temporary Data Retention and Cleanup

The system shall retain temporary information only for the duration necessary to complete authorized processing and provide the requested functionality.

Temporary information may include:

- Photographs used for on-device analysis.
- Raw facial and body landmark coordinates.
- Intermediate image-processing data.
- Temporary analysis results.
- Anonymous session information.
- Authenticated analysis results that have not been approved for persistent storage.
- Temporary recommendation request information.

The system shall implement appropriate cleanup procedures for:

- Successfully completed analyses.
- Failed analyses.
- Cancelled analyses.
- Abandoned analyses.
- Expired application sessions.

The system shall establish documented maximum retention periods for applicable temporary information before the associated functionality is approved for release.

Temporary-data retention and cleanup procedures shall be verified through appropriate testing and inspection.

Original photographs and raw image-analysis data shall remain on the user's device under the current processing requirements.

#### NFR-31 — Secure Logging

The system shall restrict application logging to information necessary for authorized debugging, monitoring, maintenance, and security purposes.

Application logs shall not contain:

- Plaintext passwords.
- Authentication tokens or secrets.
- API keys or private cryptographic keys.
- Original user photographs.
- Raw facial or body landmark coordinates.
- Unnecessary personal measurements.
- Unnecessary personal or potentially biometric information.

The system shall restrict access to application logs to authorized personnel and processes.

Error messages presented to users shall not disclose sensitive implementation details, authentication information, or private information belonging to another user.

Log retention and disposal procedures shall be documented in the SDD.

#### NFR-32 — Resource Management

The system shall manage mobile device and backend resources to reduce the risk of application instability, resource exhaustion, and service abuse.

Resource management shall consider:

- Maximum supported image file sizes.
- Supported image resolutions.
- Mobile device memory usage.
- On-device processing requirements.
- Battery consumption.
- Analysis processing timeouts.
- Backend request limits.
- Concurrent request handling.
- External service usage limits.

The system shall communicate relevant resource or processing limitations to users when those limitations prevent successful analysis.

Applicable resource limits and performance thresholds shall be established through prototype development and testing.

The system shall release resources associated with completed, failed, cancelled, or abandoned operations when those resources are no longer required.

### 4.7 Maintainability and Compatibility

#### NFR-33 — Maintainability

The system shall maintain documented responsibilities and interfaces between application components.

The system shall support the independent development, testing, and maintenance of individual components where practical.

The project team shall maintain version-controlled documentation for:

- Source code.
- Application configuration.
- Software requirements.
- System design.
- Component interfaces.
- Model versions.
- Testing and verification procedures.
- Approved architectural decisions.

Changes to software components shall be evaluated for their effects on related functionality, security, privacy, accessibility, and verification requirements.

The project team shall maintain sufficient technical documentation to support future development, troubleshooting, testing, and maintenance.

#### NFR-34 — Mobile Compatibility

The system shall operate on mobile operating systems and device configurations identified within the approved project scope.

Compatibility requirements shall consider:

- Supported mobile operating system versions.
- Available processing capabilities.
- Available device memory and storage.
- Camera capabilities.
- Supported image formats.
- Network communication capabilities.
- Display sizes and screen orientations.
- Device-level accessibility features.
- Compatibility with selected on-device image-analysis models and libraries.

The system shall communicate when a device does not meet the requirements necessary to perform a requested analysis.

Where practical, the system shall provide alternative input methods or supported functionality when a particular device capability is unavailable.

Supported operating systems, minimum device specifications, and compatibility requirements shall be documented following prototype development and verified through compatibility testing.

### 4.8 Artificial Intelligence and Model Quality

#### NFR-35 — Model Evaluation and Responsible Data Use

The project team shall evaluate artificial intelligence, computer vision, and recommendation models before approving them for release.

Evaluation shall consider, where applicable:

- Personal color classification accuracy.
- Facial characteristic estimation accuracy.
- Body-shape classification accuracy or agreement with reviewed reference classifications.
- Consistency across suitable images of the same individual.
- Recommendation relevance and usefulness.
- Handling of unsuitable, incomplete, or uncertain inputs.
- Performance across representative skin tones and appearances.
- Performance across representative body sizes and proportions.
- Performance across varied gender presentations and styling preferences.
- On-device model compatibility.
- Processing time and resource consumption.

Training and evaluation datasets shall be obtained and used with appropriate authorization.

Consent to image analysis or styling recommendations shall not automatically authorize the use of submitted photographs or personal information for model training.

The project team shall document:

- Training and evaluation data sources.
- Applicable data usage permissions.
- Model versions.
- Evaluation methods.
- Reference classification criteria.
- Evaluation metrics.
- Acceptance thresholds.
- Evaluation results.
- Known model limitations.
- Unsupported input conditions.
- Identified limitations in dataset representation.

Models shall not be considered fully verified until their applicable evaluation criteria and acceptance thresholds have been established and satisfied.

The system shall communicate relevant uncertainty and limitations rather than presenting unreliable model outputs as established facts.

Model updates shall undergo appropriate evaluation before replacing an approved model.

Changes to model processing locations or data-handling practices shall follow the requirements change-management procedures established in Section 6.7.
---

## 5. Stretch Goals

Stretch goals represent optional functionality that is not required for the initial MVP.

These capabilities may be implemented following completion and verification of higher-priority requirements, subject to available development time, computing resources, project funding, and team approval.

Stretch goals shall not take priority over committed functional requirements or applicable security, privacy, accessibility, and reliability requirements.

| Identifier | Description | Related Requirements |
|---|---|---|
| SG-01 | Hairstyle previews or image-based hairstyle visualization. | FR-08 |
| SG-02 | Virtual makeup previews or makeup visualization. | FR-16 through FR-25 |
| SG-03 | Advanced virtual eyewear previews or image-based frame visualization. | FR-11 |
| SG-04 | Clothing image recognition and digital wardrobe functionality. | FR-41 |
| SG-05 | Outfit generation using clothing the user already owns. | FR-40, FR-41 |
| SG-06 | Adaptive recommendations based on likes, dislikes, and saved looks. | FR-42, FR-43 |
| SG-07 | Shopping catalog or product-link integration. | FR-39 |
| SG-08 | Advanced makeup placement visualization. | FR-23 |
| SG-09 | Outfit or style image generation. | FR-40 |
| SG-10 | Expanded recommendations for accessories, nails, and other styling details. | Future requirements |

Functional requirements assigned to Tier 4 are also considered stretch goals.

Related requirement identifiers are provided for traceability and do not automatically change the development priority of the associated functional requirement.

Any stretch goal involving photographs or other image-based inputs shall follow applicable privacy, security, consent, and image-processing requirements.

A stretch goal shall only become a committed requirement after review and approval through the requirements change-management procedures established in Section 6.7.

---

## 6. Acceptance and Verification Notes

### 6.1 Verification and Validation Approach

Each committed functional and nonfunctional requirement shall be associated with an appropriate verification method.

Verification shall establish whether the implemented software satisfies the requirements documented in this SRS.

Validation shall establish whether the software and its requirements address the intended needs of its users and the project objectives.

The project shall use the following verification methods:

- **Test:** Execute defined test cases to evaluate expected system behavior.
- **Inspection:** Review source code, documentation, configurations, interfaces, or stored information.
- **Demonstration:** Observe the system performing a required operation in a representative workflow.
- **Analysis:** Evaluate recorded results against defined metrics, reference information, or acceptance thresholds.

Verification activities shall document:

- Requirement identifier.
- Verification method.
- Test or evaluation conditions.
- Expected results.
- Actual results.
- Pass or fail status.
- Supporting evidence, where applicable.

Verification and validation activities shall consider the current approved requirements baseline. If a requirement or architectural decision changes, the associated acceptance criteria and verification procedures shall be reviewed and updated.

Requirements containing unresolved acceptance thresholds shall not be considered fully verified until those thresholds have been established and evaluated.

### 6.2 Requirements Traceability

The project team shall maintain traceability between the SRS, SDD, implementation, and verification documentation.

Each committed requirement shall have a unique identifier that remains consistent throughout the project.

Requirements traceability information shall identify:

- Requirement identifier and description.
- Requirement source or rationale.
- Development priority.
- Associated design component.
- Verification method.
- Associated test case or evaluation procedure.
- Current implementation status.
- Current verification status.

Each committed requirement shall be traceable to its associated project objective, stakeholder need, applicable constraint, or originating requirement, as well as its corresponding design and verification activities.

Requirements traceability shall be maintained throughout development to support impact analysis when requirements, design decisions, or implementation approaches change.

The Requirements Traceability Matrix (RTM) may be maintained as a separate version-controlled project document to reduce duplication within the SRS.

Changes to requirements shall be reflected in affected design components, implementation tasks, and verification procedures.

### 6.3 Functional Requirement Verification

The following verification criteria establish an initial foundation for evaluating the application's planned functionality.

| Requirement | Verification Method | Acceptance Criteria |
|---|---|---|
| FR-01 | Test | Anonymous users can complete supported core analyses and view their recommendations during an active session without creating an account or persistently saving results. |
| FR-02 | Test | Users can provide and update supported profile information without being required to enter unrelated optional information. |
| FR-03 | Test | Users can capture or select supported photographs for on-device analysis. Unsupported image formats produce an appropriate error message. |
| FR-04 | Inspection/Test | Image-quality validation occurs locally and provides appropriate corrective feedback for supported image-quality problems. |
| FR-05 | Inspection/Test | Image preprocessing occurs directly on the user's device without transmitting original photographs to the backend. |
| FR-06 | Inspection/Test | Required visual features and landmarks are extracted locally without transmitting raw landmark coordinates. |
| FR-07 | Analysis/Test | Supported facial characteristics are estimated locally, converted into generalized styling attributes, and presented with appropriate uncertainty information. |
| FR-08 | Test/Analysis | Hair recommendations consider available analysis results, personal color information, and user preferences. |
| FR-09 | Test/Analysis | Eyebrow recommendations consider supported facial characteristics and user preferences. |
| FR-10 | Test/Analysis | Eyelash recommendations consider available eye characteristics and user preferences. |
| FR-11 | Test/Analysis | Supported eyewear recommendations consider available facial characteristics and user preferences. |
| FR-12 | Analysis/Test | Personal color analysis occurs on the user's device and produces estimated color characteristics evaluated against reviewed reference cases. |
| FR-13 | Analysis/Test | Supported seasonal classifications are generated and presented as styling estimates. |
| FR-14 | Test | Recommended colors and supported jewelry metal suggestions are displayed. |
| FR-15 | Test | Personal color analysis results influence supported styling recommendations according to the applicable development tier. |
| FR-16 | Test | Users can receive or decline personalized makeup recommendations. |
| FR-17 | Test/Analysis | Supported foundation and concealer guidance communicates the limitations of determining exact cosmetic shades from photographs. |
| FR-18 | Test | Blush and bronzer recommendations consider the user's estimated color palette and preferences. |
| FR-19 | Test | Eyeshadow recommendations consider relevant color analysis results and available preferences. |
| FR-20 | Test | Supported eyeliner recommendations consider the user's color palette, preferences, and intended look. |
| FR-21 | Test | Lip color recommendations consider relevant color analysis results and preferences. |
| FR-22 | Test | Supported makeup finish and intensity recommendations consider user preferences and occasion information where available. |
| FR-23 | Test/Inspection | Supported makeup placement guidance is presented as optional styling guidance rather than mandatory rules. |
| FR-24 | Test | Makeup recommendations change appropriately when different occasion information is provided. |
| FR-25 | Test | Makeup recommendations include explanations and supported alternatives. |
| FR-26 | Analysis/Test | Supported full-body photographs or measurements produce styling-related body-shape estimates without transmitting original photographs off-device. |
| FR-27 | Test | Clothing recommendations consider available body-shape information and user preferences. |
| FR-28 | Test/Inspection | Supported clothing alternatives are provided using respectful and preference-oriented language. |
| FR-29 | Test | Available analysis results and user preferences are combined into a unified style profile. |
| FR-30 | Test | Integrated recommendations consider multiple relevant styling attributes when available. |
| FR-31 | Test | Users can specify an occasion or context for supported recommendations. |
| FR-32 | Test | Outfit recommendations consider the requested occasion and relevant available styling information. |
| FR-33 | Test | Users can enter or select a location for supported weather-aware recommendations. |
| FR-34 | Integration Test | Relevant weather information is retrieved from the selected weather service when available. |
| FR-35 | Test | Weather information influences supported outfit recommendations, and unavailable weather information is communicated appropriately. |
| FR-36 | Test | Users can submit supported natural-language styling requests. |
| FR-37 | Test | Relevant follow-up questions are provided when required information is missing or ambiguous. |
| FR-38 | Test | Supported detailed recommendation explanations identify relevant analysis results, preferences, contextual information, and limitations. |
| FR-39 | Inspection/Test | If implemented, the clothing catalog stores and retrieves the required clothing item attributes. |
| FR-40 | Test | If implemented, outfit generation combines supported clothing items into coordinated outfit suggestions. |
| FR-41 | Test | If implemented, users can manage supported wardrobe items and use them in outfit recommendations. |
| FR-42 | Test | Users can provide supported feedback on recommendations. |
| FR-43 | Analysis/Test | If implemented, preference adaptation appropriately incorporates previously provided user feedback. |
| FR-44 | Test | Authenticated users can retrieve previously saved recommendation history when this functionality is implemented. |
| FR-45 | Test | Authenticated users can individually save and remove supported favorite styles when this functionality is implemented. |
| FR-46 | Test | Updated user preferences and profile information are reflected in subsequent recommendations. |
| FR-47 | Test | Users can create an optional account without account creation being required for anonymous access. |
| FR-48 | Test | Registered users can sign in and sign out securely, and protected information requires authentication. |
| FR-49 | Test | Anonymous users cannot persistently save analysis results. Authenticated users can save approved finalized results only after affirmatively selecting Save. |
| FR-50 | Test | Authorized users can request deletion of their account and associated personal information. |
| FR-51 | Test | Applicable image analysis cannot begin without affirmative user consent. Declining consent does not prevent access to unrelated functionality where available. |
| FR-52 | Test | The application communicates local analysis progress, completion, failure, and applicable recommendation request status. |
| FR-53 | Test | Users can retry or cancel supported analyses and return to the main interface without completing an analysis. |

Verification shall be performed according to each requirement's assigned development tier.

Requirements assigned to later development tiers or stretch goals shall not be considered mandatory MVP acceptance criteria unless formally approved for inclusion in the MVP.

Detailed test cases, input conditions, expected results, and measurable acceptance thresholds shall be established before the associated functionality is considered verified.

### 6.4 Nonfunctional Requirement Verification

The following verification criteria establish an initial foundation for evaluating system quality, security, privacy, accessibility, reliability, and other nonfunctional requirements.

| Requirement | Verification Method | Acceptance Criteria |
|---|---|---|
| NFR-01 | Inspection | Privacy disclosures accurately describe on-device processing, derived information transmission, optional storage, retention, and deletion practices. |
| NFR-02 | Inspection/Test | Passwords are not stored in plaintext, authentication secrets are protected, and authentication information is excluded from logs and analytics. |
| NFR-03 | Inspection/Test | Authorization tests verify that users cannot access, modify, or delete another user's protected information. Stored personal information is protected according to approved storage security requirements. |
| NFR-04 | Test | Authorized deletion requests remove applicable persistent information according to documented retention and deletion requirements. |
| NFR-05 | Test/Analysis | Unreliable or uncertain classifications are communicated as estimates rather than guaranteed facts. |
| NFR-06 | Test | Supported image-quality problems produce understandable feedback and appropriate corrective instructions. |
| NFR-07 | Analysis | Recommendations consistently consider relevant available analysis results, preferences, and contextual information. |
| NFR-08 | Analysis | Local analysis and recommendation processing times are measured against approved targets under documented device, input, network, and workload conditions. |
| NFR-09 | Test | External service failures produce appropriate messages or supported fallback behavior without unnecessarily preventing unrelated functionality. |
| NFR-10 | Analysis/Test | The system supports the approved concurrent-user workload and associated resource requirements. |
| NFR-11 | Test | Supported mobile screen sizes, resolutions, orientations, and display settings provide usable interfaces without loss of essential functionality. |
| NFR-12 | Inspection/Test | Applicable text contrast, non-text contrast, color-independent communication, descriptive color labels, and text-resizing requirements are verified. |
| NFR-13 | Inspection | Interface text and recommendations use clear, respectful, understandable, and inclusive language. |
| NFR-14 | Analysis/Inspection | Representative evaluation cases assess recommendation inclusion across varied appearances, body sizes, proportions, gender presentations, and personal preferences. |
| NFR-15 | Inspection/Test | The application does not produce numerical attractiveness scores or rank personal worth based on appearance. |
| NFR-16 | Test | Supported recommendations identify the main available factors that influenced their generation. |
| NFR-17 | Test | Users can express preferences that differ from conventional styling guidance. |
| NFR-18 | Inspection/Test | Network traffic and application behavior are inspected to verify that original photographs, raw landmarks, and prohibited intermediate image data are not transmitted off-device. |
| NFR-19 | Test | Analysis notices are displayed before applicable image analysis, affirmative consent is required, and operating system camera permissions are handled separately. |
| NFR-20 | Inspection/Test | Device storage, caches, logs, and application behavior are evaluated to verify that temporary image-analysis data is discarded following successful, failed, cancelled, and abandoned analyses. |
| NFR-21 | Inspection/Test | Applicable platform privacy disclosures, permissions, account-deletion mechanisms, and data-handling practices are verified. |
| NFR-22 | Inspection | Applicable biometric privacy requirements are evaluated against the current on-device processing workflow, with qualified legal review obtained before public release. |
| NFR-23 | Inspection | Statements about local processing, information transmission, accuracy, storage, and deletion accurately reflect application behavior. |
| NFR-24 | Inspection | Children's privacy applicability is evaluated and applicable obligations are addressed before public release. |
| NFR-25 | Inspection | Health information privacy, breach notification, and other identified regulatory applicability are evaluated and documented. |
| NFR-26 | Test | Supported screen readers and assistive technologies can identify and navigate essential application content and controls. |
| NFR-27 | Inspection/Test | Touch-target dimensions, spacing, alternative interactions, and supported motor-accessibility controls satisfy approved criteria. |
| NFR-28 | Inspection/Analysis | Clothing recommendations consider varied body sizes, respect user preferences, and avoid body-shaming language. |
| NFR-29 | Inspection/Test | Approved derived styling attributes, authentication information, recommendations, and other sensitive information are transmitted through approved encrypted connections. |
| NFR-30 | Inspection/Test | Temporary device-side analysis data and applicable backend session data are removed according to approved retention and cleanup requirements. |
| NFR-31 | Inspection | Application logs do not contain prohibited personal information, original photographs, raw landmarks, passwords, or authentication secrets. |
| NFR-32 | Test/Analysis | Approved mobile processing, memory, image-size, backend request, and resource limits are evaluated and enforced. |
| NFR-33 | Inspection | Component responsibilities, interfaces, and version-controlled project changes are documented. |
| NFR-34 | Test | The application operates on supported mobile devices and operating system versions. |
| NFR-35 | Analysis/Inspection | Selected analysis and recommendation models are evaluated against approved quality criteria, with documented limitations, authorized datasets, and evaluation results. |

Applicable security, privacy, accessibility, and regulatory requirements shall be verified alongside the functionality they govern.

Nonfunctional requirements containing proposed or unresolved quantitative thresholds shall be finalized before the associated functionality is considered fully verified.

### 6.5 Artificial Intelligence and Recommendation Evaluation

The project team shall establish evaluation procedures for the artificial intelligence, computer vision, and recommendation components used by the application.

Evaluation shall consider the following areas:

| Evaluation Area | Proposed Evaluation Method |
|---|---|
| Personal Color Analysis | Compare estimated seasonal classifications against reviewed reference classifications. |
| Facial Feature Analysis | Evaluate supported facial characteristic estimates against reviewed reference examples. |
| Body Shape Analysis | Compare estimated styling-related classifications against reference measurements or reviewed classifications. |
| Recommendation Relevance | Review whether recommendations appropriately consider the user's analysis results and preferences. |
| Recommendation Consistency | Compare results obtained from multiple suitable inputs representing the same individual or styling preferences. |
| Uncertainty Handling | Evaluate how the system responds to unsuitable, ambiguous, incomplete, or unreliable inputs. |
| Inclusivity | Evaluate supported functionality using representative examples of varied skin tones, appearances, body sizes, proportions, and gender presentations. |
| Processing Performance | Measure analysis and recommendation processing times on supported devices and backend environments. |
| Training Data Authorization | Verify that training and evaluation datasets are obtained and used with appropriate authorization. |

Evaluation procedures shall account for the limitations of subjective styling classifications and recommendations.

Reference classifications shall be established using documented criteria rather than assuming that all styling categories have universally accepted objective classifications.

The team shall establish appropriate evaluation metrics, test conditions, reference datasets, and acceptance thresholds before approving the associated models for release.

Model limitations, evaluation results, and known unsupported input conditions shall be documented.

### 6.6 Requirements Review and Validation

The project team shall review requirements before establishing or modifying the committed requirements baseline.

In alignment with ISO/IEC/IEEE 29148:2018, individual requirements shall be reviewed to determine whether they are:

- **Necessary:** The requirement addresses an established stakeholder need, project objective, or applicable constraint.
- **Appropriate:** The requirement contains an appropriate level of detail without unnecessarily restricting implementation.
- **Unambiguous:** The requirement has a clear and consistent interpretation.
- **Complete:** The requirement provides sufficient information to understand its intended behavior or constraint.
- **Singular:** The requirement describes an individually identifiable capability, characteristic, or constraint.
- **Feasible:** The requirement can reasonably be satisfied within the project's technical and resource constraints.
- **Verifiable:** The requirement can be evaluated using an appropriate verification method.
- **Correct:** The requirement accurately represents the intended need or constraint.
- **Conforming:** The requirement follows the established requirement-writing conventions.

Requirements shall also be reviewed collectively for:

- Completeness.
- Consistency.
- Feasibility.
- Understandability.
- Alignment with stakeholder needs and project objectives.
- Ability to be validated.

Requirements containing multiple independently verifiable obligations may be separated into subordinate requirements while preserving their original identifiers for traceability.

Unresolved requirements, design decisions, and acceptance thresholds shall be identified and documented rather than treated as finalized decisions.

### 6.7 Requirements Change Management

Proposed requirement changes shall be reviewed by the project team before being incorporated into the committed project scope.

The review shall consider:

- Impact on the MVP and development priorities.
- Impact on existing functional and nonfunctional requirements.
- Technical feasibility.
- Security and privacy implications.
- Accessibility and inclusion implications.
- Applicable regulatory and platform requirements.
- Development resources and schedule.
- Impact on system architecture and component design.
- Impact on implementation and verification documentation.

Approved changes shall be documented in the revision history.

Affected requirements, design documentation, implementation tasks, and verification procedures shall be updated to maintain consistency and traceability.

Existing requirement identifiers shall be preserved wherever practical.

Unresolved requirements, acceptance thresholds, and pending project decisions shall be tracked through version-controlled project documentation or issue tracking.

Each unresolved requirements decision shall identify the affected requirements, responsible team member, target resolution milestone, and current resolution status.

Implementation-specific decisions, technology evaluations, and architectural alternatives shall be documented in the SDD.

Once approved, decisions affecting software requirements shall be incorporated into the SRS and associated verification documentation.

Requirements containing unresolved mandatory values or acceptance thresholds shall not be considered fully verified until the associated decisions have been resolved.

#### 6.7.1 Image Processing Architecture Changes

On-device image analysis represents the project's current requirements baseline.

Alternative processing architectures may be considered if the current approach cannot satisfy functional, performance, compatibility, or resource requirements.

Before approving a change involving partial or complete off-device image processing, the project team shall:

- Document the technical justification for the proposed change.
- Identify affected functional and nonfunctional requirements.
- Evaluate security and privacy risks.
- Evaluate applicable biometric privacy and data protection obligations.
- Review third-party data collection, processing, storage, sharing, and retention practices.
- Evaluate the effect on development resources and application performance.
- Update applicable consent procedures and privacy disclosures.
- Update the SRS and SDD.
- Update affected verification procedures and acceptance criteria.
- Document the team's approval and associated revision history.

The existing processing requirements shall remain applicable until a replacement approach has been formally reviewed and approved.

### 6.8 MVP Acceptance Criteria

The MVP shall be considered ready for project acceptance when:

- All committed Tier 1 functional requirements have been implemented and verified.
- Applicable nonfunctional requirements have been implemented and verified.
- Supported image-analysis features follow the approved processing architecture.
- Anonymous and authenticated access workflows function according to the approved requirements.
- Optional result storage operates according to the user's access type and Save selection.
- Original photographs, raw landmarks, and temporary analysis information are handled according to approved privacy and retention requirements.
- Supported accessibility and usability requirements have been evaluated.
- Analysis and recommendation components have been evaluated against approved acceptance criteria.
- Critical defects affecting core functionality, security, privacy, or data integrity have been resolved.
- Known limitations and unresolved noncritical issues have been documented.
- Requirements, design documentation, implementation, and verification evidence are consistent.
- The project team has reviewed and approved the completed MVP.

Features assigned to later development tiers or stretch goals shall not prevent MVP acceptance unless formally added to the committed MVP scope.

Capstone MVP acceptance shall be distinguished from approval for public distribution. Public release shall additionally require satisfaction of applicable legal, regulatory, security, privacy, and mobile platform requirements.
---

## 7. References

### Facial Analysis and Image Processing

[1] Google AI Edge. *MediaPipe Face Landmarker.*

Documentation describing facial landmark detection, including 478 estimated 3D facial landmarks per face.

https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker

### State Biometric Privacy Laws

[2] Illinois General Assembly. *740 ILCS 14/10 — Biometric Information Privacy Act: Definitions.*

Defines biometric identifiers, including scans of hand or face geometry, and defines biometric information.

https://www.ilga.gov/documents/legislation/ilcs/documents/074000140K10.htm

[3] Illinois General Assembly. *740 ILCS 14/15 — Retention; Collection; Disclosure; Destruction.*

Establishes requirements concerning written policies, notice, written release, retention, destruction, disclosure, and protection of biometric identifiers and information.

https://www.ilga.gov/legislation/ilcs/fulltext?DocName=074000140K15

### Federal Consumer Protection and Biometric Information

[4] United States Congress. *Federal Trade Commission Act, Section 5 — 15 U.S.C. § 45.*

Prohibits unfair or deceptive acts or practices in or affecting commerce.

https://uscode.house.gov/us/usc/119-118/t15/s45/

[5] Federal Trade Commission. *Policy Statement of the Federal Trade Commission on Biometric Information and Section 5 of the Federal Trade Commission Act* (May 18, 2023).

A nonbinding policy statement discussing consumer privacy, data security, accuracy, and potential unfair or deceptive practices involving biometric information.

https://www.ftc.gov/system/files/ftc_gov/pdf/p225402biometricpolicystatement.pdf

### Children's Online Privacy Protection

[6] United States Congress. *Children's Online Privacy Protection Act — 15 U.S.C. §§ 6501–6506.*

Establishes federal requirements concerning the collection and use of personal information from children under 13 by covered online services.

https://uscode.house.gov/us/usc/t15/chapter91.html

[7] Federal Trade Commission. *Children's Online Privacy Protection Rule; Final Rule — 90 Federal Register 16918* (April 22, 2025).

Amends the COPPA Rule, including the definition of personal information to include biometric identifiers that can be used for automated or semi-automated recognition. The amended rule became effective June 23, 2025, with the general compliance date of April 22, 2026.

https://www.govinfo.gov/content/pkg/FR-2025-04-22/html/2025-05904.htm

### Health Information and Breach Notification

[8] United States Department of Health and Human Services. *Covered Entities and Business Associates.*

Explains which organizations are subject to HIPAA, including health plans, healthcare clearinghouses, certain healthcare providers, and business associates.

https://www.hhs.gov/hipaa/for-professionals/covered-entities/index.html

[9] Federal Trade Commission. *Health Breach Notification Rule — 16 CFR Part 318.*

Establishes breach notification requirements for vendors of personal health records, personal health record related entities, and applicable third-party service providers.

https://www.govinfo.gov/content/pkg/CFR-2026-title16-vol1/xhtml/CFR-2026-title16-vol1-part318.html

### Federal Agency Privacy

[10] United States Department of Justice. *Privacy Act of 1974 — 5 U.S.C. § 552a.*

Explains federal agency requirements for the collection, maintenance, use, and disclosure of personal information in agency systems of records.

https://www.justice.gov/opcl/privacy-act-1974

### Apple App Store Requirements

[11] Apple Developer. *App Review Guidelines — Section 5.1: Privacy.*

Covers privacy policies, data collection, user consent, third-party data sharing, and sharing personal data with third-party AI services.

https://developer.apple.com/app-store/review/guidelines/

[12] Apple Developer. *App Privacy Details on the App Store.*

Explains App Store privacy disclosures, third-party SDK collection, on-device processing, and the definition of data collection.

https://developer.apple.com/app-store/app-privacy-details/

[13] Apple Developer. *NSCameraUsageDescription.*

Documents the required camera purpose-description key in the iOS Info.plist file when the application accesses the device camera.

https://developer.apple.com/documentation/BundleResources/Information-Property-List/NSCameraUsageDescription

### Google Play Store Requirements

[14] Google Play Console Help. *User Data Policy.*

Covers personal and sensitive user data, prominent in-app disclosures, affirmative consent, privacy policies, permissions, and third-party SDK requirements.

https://support.google.com/googleplay/android-developer/answer/10144311

[15] Google Play Console Help. *Provide Information for Google Play's Data Safety Section.*

Explains Data Safety declarations, data collection, sharing, third-party SDK disclosures, encryption, and data deletion.

https://support.google.com/googleplay/android-developer/answer/10787469

[16] Google Play Console Help. *Understanding Google Play's App Account Deletion Requirements.*

Explains in-app and external account-deletion requirements when an application allows users to create accounts.

https://support.google.com/googleplay/android-developer/answer/13327111

### Accessibility References

- **World Wide Web Consortium (W3C).** *Web Content Accessibility Guidelines (WCAG) 2.2.*  
  https://www.w3.org/TR/WCAG22/  
  Reference for text contrast, visual accessibility, keyboard accessibility, and other accessibility requirements.

- **Apple Developer.** *Accessibility — Human Interface Guidelines.*  
  https://developer.apple.com/design/human-interface-guidelines/accessibility  
  Reference for designing accessible iOS interfaces, supporting assistive technologies, and accommodating users with different abilities.

- **Google Android Developers.** *Make Apps More Accessible.*  
  https://developer.android.com/guide/topics/ui/accessibility/apps  
  Reference for Android accessibility implementation, including screen-reader support, accessible controls, and touch-target considerations.

### Software Engineering Standards

[17] ISO/IEC/IEEE. *ISO/IEC/IEEE 29148:2018 — Systems and software engineering — Life cycle processes — Requirements engineering.*

Reference for requirements engineering, software requirements specification content, requirement characteristics, verification, validation, traceability, and requirements management.

https://www.iso.org/standard/72089.html

### Software and Mobile Application Security

[18] Open Worldwide Application Security Project (OWASP). *Mobile Application Security Verification Standard (MASVS).*

Reference for mobile application security controls, including authentication, storage, cryptography, network communication, platform interaction, and privacy.

https://mas.owasp.org/MASVS/

[19] Open Worldwide Application Security Project (OWASP). *Mobile Application Security Testing Guide (MASTG).*

Reference for evaluating and verifying mobile application security controls.

https://mas.owasp.org/MASTG/

[20] Open Worldwide Application Security Project (OWASP). *Application Security Verification Standard (ASVS).*

Reference for application and backend security verification requirements.

https://asvs.owasp.org/

[21] Open Worldwide Application Security Project (OWASP). *OWASP API Security Top 10.*

Reference for identifying common API security risks, including authentication, authorization, and resource consumption risks.

https://owasp.org/www-project-api-security/

### Related Project Documentation

- Personalized Style AI Software Design Document (SDD).
- Personalized Style AI Project README.
- Senior Software Engineering Capstone course guidelines and project requirements.
---
## Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-10-29 | Initial SRS draft with makeup requirements |
| 1.1 | 2026-11-23 | Updated functional requirements and added explanations for definitions |
| 1.2 | 2026-12-02 | Added on-device facial analysis workflow, facial landmark processing, derived styling attributes, temporary data disposal, biometric privacy requirements, federal privacy and consumer protection applicability, COPPA considerations, Apple and Google platform privacy requirements, verification criteria, open questions, and official references. |
| 1.3 | 2026-12-03 | Updating SRS to reflect SDD changes (SDD section 3) |
| 1.3.1 | 2026-12-03 | Expanded nonfunctional requirements to address visual accessibility, screen-reader and assistive technology support, motor accessibility, inclusive language, gender identity, body-size representation, and inclusive clothing recommendations. |
| 1.4 | 2026-12-06 | Revised the SRS to improve alignment with ISO/IEC/IEEE 29148:2018. Updated requirement-writing conventions, product perspective, assumptions and constraints, MVP scope, and functional requirement prioritization. Added external interface requirements, logical database requirements, operating environment requirements, FR-47 through FR-53, and NFR-29 through NFR-35. Clarified on-device image analysis as the current design direction, subject to feasibility evaluation and formal change management. Expanded privacy, security, optional result storage, accessibility, and AI model evaluation requirements. Revised Section 6 to include comprehensive verification criteria, requirements traceability, validation, change management, and MVP acceptance criteria. Reorganized Section 7 to distinguish current decisions, proposed technologies, and unresolved questions. Updated supporting standards and security references. |
| 1.4 | 2026-12-06 | Revised the SRS to improve alignment with ISO/IEC/IEEE 29148:2018. Updated requirement-writing conventions, product perspective, assumptions and constraints, user characteristics, MVP scope, and requirement prioritization. Added external interface requirements, logical database requirements, operating environment requirements, FR-47 through FR-53, and NFR-29 through NFR-35. Clarified on-device image analysis as the current design direction, subject to feasibility evaluation and formal change management. Expanded privacy, security, accessibility, optional result storage, and AI model evaluation requirements. Revised Section 6 to include comprehensive verification criteria, requirements traceability, validation, change management, and MVP acceptance criteria. Removed the standalone Open Questions and Design Decisions section to maintain a requirements-focused specification and established separate tracking of unresolved decisions. Updated supporting standards and security references. |

