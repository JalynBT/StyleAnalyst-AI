# Software Requirements Specification (SRS)
## Personalized Style AI

**Document Version:** 1.3.1
**Status:** Draft for Capstone Review  
**Prepared By:** Jalyn Thompson, Will Miller, Cole Milam  
**Course:** Senior Software Engineering Capstone (SWEG)  
**Last Updated:** 2026-12-03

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
7. [Open Questions](#7-open-questions)
8. [References](#8-references)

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
| Derived Styling Attributes | Generalized characteristics calculated from facial landmarks, such as face shape, eyelid type, canthal tilt, and eyebrow arch. |
| Data Minimization | Limiting the collection, processing, transmission, and storage of information to what is necessary for the application's functionality. |
| MediaPipe | A Google AI Edge framework that provides machine-learning solutions, including facial landmark detection. |
| HIPAA | Health Insurance Portability and Accountability Act, a federal law whose privacy and security requirements apply to covered entities and business associates. |
| HBNR | Federal Trade Commission Health Breach Notification Rule (16 CFR Part 318), which establishes breach notification requirements for covered personal health record vendors and related entities. |
| FTC Act | Federal Trade Commission Act, particularly Section 5, which prohibits unfair or deceptive acts or practices in or affecting commerce. |
| App Privacy Details | Apple's required privacy disclosures in App Store Connect describing an application's data collection and usage practices. |
| Data Safety | Google Play's required disclosure describing an application's data collection, use, sharing, and security practices. |

### 1.5 Requirement Language

The word **shall** indicates a required behavior. The word **should** indicates a recommended behavior that may be prioritized based on scope. Items in Section 5 are stretch goals and are not committed MVP requirements unless approved by the project team.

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

The backend will support applicable authentication, profile management, recommendation generation, authorized data storage, and external service integrations.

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

Users may have different levels of familiarity with color analysis, clothing terminology, cosmetics, and styling. The interface should use understandable language and explain specialized terms when practical.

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

The Minimum Viable Product or MVP, is the most simple and raw version of a product to the point that said product is capable of performing only essential functions. It is a very barebone, yet acceptable version of a product with only features that are absolutely necessary. For instance the MVP of a cell phone would likely be a device capable of performing phone calls, and nothing else, because when a cell phone loses the ability to perform phone calls, can it still be accepted as a cell phone? The MVP for the Personalized Style AI would need the following capabilities:
- User Input: Users need to be able to upload images, enter measurements, and provide information to the AI
- Color Analysis: One of, if not, the main features of the app. The AI needs to be able to successfully process and perform personal color analysis on the images of users.
- Body Analysis/Style Recommendations: The AI needs to be capable of analyzing a user’s body either through an image or through entered measurements and then be able to provide clothing, hair, and makeup style recommendations based on the analysis.

---

## 3. Functional Requirements

### 3.1 Accounts and User Profiles

#### FR-01 — Anonymous Access
The system shall allow users to access the app without needing to create an account. 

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

The system shall check uploaded images for supported file type, size, and basic quality requirements.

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
The system shall use the user's estimated color palette when generating relevant clothing, outfit, hair-color, and makeup recommendations.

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
The system shall explain the main factors used to produce a recommendation, such as color palette, stated preferences, occasion, weather, or available measurements.

### 3.10 Clothing Catalog and Outfits

#### FR-39 — Clothing Item Database
If a clothing catalog is implemented, the system shall store relevant item attributes such as category, color, pattern, material, style, formality, season, price, brand, and sizing or gender/unisex information where available.

#### FR-40 — Outfit Generation
If outfit generation from catalog items is implemented, the system shall combine compatible items into a complete outfit, such as a top, bottom, shoes, outerwear, and accessories.

#### FR-41 — User Wardrobe
As a stretch goal, the system may allow users to upload images of clothing they own and use recognized wardrobe items to generate outfit suggestions.

### 3.11 Feedback, History, and Saved Styles

#### FR-42 — User Feedback
The system should allow users to provide feedback on recommendations, such as like, dislike, save, not my style, too expensive, too formal, or too casual.

#### FR-43 — Preference Adaptation
As a stretch goal, the system may use user feedback to adjust future recommendations.

#### FR-44 — Recommendation History
The system should allow users to view previous recommendations, subject to user settings and data-retention rules.

#### FR-45 — Saved Styles
The system should allow users to save and remove selected outfits, hairstyles, makeup looks, and color palettes.

#### FR-46 — Profile Updates
The system shall allow users to update their profile, measurements, and preferences. New recommendations shall use the latest available profile information.

---

## 4. Nonfunctional Requirements

### 4.1 Privacy and Security

#### NFR-01 — Data Privacy

The system shall explain how user-provided images, facial analysis information, measurements, and personal preferences are accessed, processed, transmitted, stored, and used.

The system shall clearly distinguish between information processed locally on the device and information transmitted to the backend or external services.

The system shall disclose applicable third-party data sharing, including sharing with external AI services.

#### NFR-02 — Secure Credential Storage
If account authentication is implemented, the system shall not store passwords in plaintext and shall use an established authentication and password-storage approach.

#### NFR-03 — Access Control

The system shall restrict private profile information, saved recommendations, stored images, and other persistent personal information to the authorized user or authorized application session and authorized system processes.

If information is stored in a cloud database, the system shall implement appropriate access controls to prevent unauthorized users from accessing another user's information.

#### NFR-04 — Data Deletion

The system shall provide a way for users to request deletion of persistent personal data, including stored images, profile information, measurements, analysis results, derived styling attributes, and saved recommendations.

The system shall document its data-retention and deletion practices, including any legally permitted retention exceptions and backup-retention periods.

If account creation is implemented in a future version, the system shall provide account deletion in accordance with applicable platform requirements.

### 4.2 Accuracy and Limitations

#### NFR-05 — Uncertainty Communication
The system shall communicate uncertainty when an image-based classification or recommendation may be unreliable. It shall not present estimates as guaranteed facts.

#### NFR-06 — Input Quality
The system shall detect supported image-quality problems, such as severe blur, very low lighting, extreme angles, obstructed facial features, or incomplete body framing, and explain when a new image or alternative input is needed.

#### NFR-07 — Recommendation Consistency
The team shall define evaluation cases to assess whether recommendations use the available profile, color palette, occasion, and weather information consistently.

### 4.3 Performance and Reliability

#### NFR-08 — Response Time
The team shall define and measure a response-time target for typical recommendation requests. A proposed initial target is 10 seconds under normal test conditions, excluding clearly identified external-service delays; the final target shall be confirmed after implementation testing.

#### NFR-09 — External Service Failure Handling
The system shall handle unavailable or failed external services gracefully and provide a useful message or fallback where practical.

#### NFR-10 — Scalability
The system design should support multiple users without requiring a complete architectural redesign.

### 4.4 Accessibility and Usability

#### NFR-11 — Responsive Interface
The interface shall support common desktop and mobile-sized viewports.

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

#### NFR-28 — Body-Size Representation and Clothing Availability

The system shall provide clothing recommendations that consider users across a range of body sizes and proportions.

The system shall:
- Avoid assuming that users want to hide, minimize, or change any particular body feature.
- Present clothing suggestions without implying that certain body shapes or sizes are undesirable.
- Consider extended and plus-size clothing options when supported by the available clothing data.
- Clearly communicate available clothing sizes when product or clothing inventory information is provided.
- Allow users to select preferred fits, clothing styles, and comfort preferences.
---

## 5. Stretch Goals

The following items are potential enhancements and are not required for the initial release unless the team approves them:

- **SG-01:** Hairstyle previews or image-based hairstyle visualization.
- **SG-02:** Virtual makeup previews or makeup visualization.
- **SG-03:** Eyewear/frame recommendations.
- **SG-04:** Clothing image recognition and digital wardrobe.
- **SG-05:** Outfit generation using clothing the user already owns.
- **SG-06:** Adaptive recommendations based on likes, dislikes, and saved looks.
- **SG-07:** Shopping catalog or product-link integration.
- **SG-08:** Advanced makeup placement visualization.
- **SG-09:** Outfit or style image generation.
- **SG-10:** Expanded recommendations for accessories, nails, and other styling details.

---

## 6. Acceptance and Verification Notes

Each committed requirement should be linked to at least one test or verification method before the project is considered complete.

Suggested verification methods:
- **Test:** Execute a defined test case and record the result.
- **Inspection:** Review the UI, code, configuration, or stored data.
- **Demonstration:** Show the feature working in a realistic workflow.
- **Analysis:** Evaluate recorded results against a defined metric or acceptance threshold.

Example requirement-to-test mapping:

| Requirement | Verification Example |
|---|---|
| FR-03 | Capture or select a facial image using the on-device facial analysis workflow and verify that supported image input is accepted. |
| FR-04 | Submit images with poor lighting, blur, obstructed features, or extreme angles and verify that the system provides appropriate guidance. |
| FR-05 | Inspect facial image preprocessing and verify that the facial geometry workflow operates locally on the device. |
| FR-06 | Run the selected facial landmark detection model and verify that supported facial landmarks are extracted locally. |
| FR-07 | Test facial proportion calculations and verify that supported styling attributes, such as face shape and eyelid type, are produced. |
| FR-12 | Verify that the personal color analysis image-processing approach follows its documented data transmission and retention practices. |
| NFR-04 | Request deletion of persistent user data and verify that stored images, profile information, analysis results, and saved recommendations are deleted according to the retention policy. |
| NFR-18 | Inspect application network traffic and verify that the facial image and raw landmark coordinates are not transmitted during facial geometry analysis. |
| NFR-19 | Inspect backend requests and verify that only approved derived styling attributes and relevant user preferences are transmitted. |
| NFR-20 | Attempt to begin facial analysis without affirmative consent and verify that the scan cannot begin. Verify that declining facial analysis does not prevent access to unrelated application features. |
| NFR-21 | Inspect device storage, application logs, caches, and analytics events to verify that temporary facial images and raw landmark coordinates are not intentionally persisted. |
| NFR-22 | Review iOS and Android camera permissions, privacy policies, App Privacy Details, Google Play Data Safety disclosures, and third-party SDK data practices. |
| NFR-23 | Obtain documented legal review of applicable biometric privacy requirements and verify that required notices, releases, retention policies, destruction procedures, and data protections are addressed. |
| NFR-24 | Review privacy notices, application behavior, AI provider disclosures, and data-handling documentation to verify that statements about data collection, processing, accuracy, and sharing are accurate. |
| NFR-25 | Determine whether COPPA applies based on the intended audience and actual user base. If applicable, verify parental notice, consent, retention, deletion, and security requirements. |
| NFR-26 | Review planned features, integrations, and data sources to determine whether HIPAA or the Health Breach Notification Rule applies. Document the applicability assessment. |

---

## 7. Open Questions

The project team should resolve and document these decisions during requirements review and design:

1. Which requirements are part of the MVP, and which remain stretch goals?
2. Which image-analysis and AI models or services will be used? - MediaPipe Face Landmarker 
3. Will photographs be stored, processed temporarily, or deleted after analysis?
4. Which database and backend framework will be used? - Python with FastAPI and PostgreSQL
5. Which weather service will be used, and what are its limits? - Open-Meteo for weather
6. Will the system provide general makeup color families or attempt to recommend specific commercial product shades?
7. How will color analysis and recommendation quality be evaluated?
8. What response-time and usability targets are achievable within the capstone schedule?
9. Will users be able to correct or override an estimated color season, face shape, or body-shape classification?
10. Which accessibility and privacy criteria will be used during testing?
11. Will MediaPipe Face Landmarker be the final facial landmark detection solution, or will other on-device solutions be evaluated?
12. Which facial characteristics and proportions will be calculated from the 478 estimated facial landmarks?
13. Which derived facial styling attributes will be transmitted to the backend, and will those attributes be associated with a user profile or temporary session?
14. Will personal color analysis process photographs entirely on-device, or will image information or derived color data be transmitted to an external AI service? - Transmitted with an optional Save
15. Will full-body images be processed on-device or through a backend service, and what information will be retained after analysis? - Images will be transmitted, but only Style advice optionally saved
16. What data-retention and deletion practices will apply to external AI services and other third-party providers?
17. What is the intended minimum age of application users, and will the application be directed to children under 13?
18. Which biometric privacy laws apply based on the locations where the application will be offered, and does the proposed facial geometry processing workflow fall within those laws?
19. How will the application record, manage, and withdraw facial-analysis consent?
20. Which AI provider or model will be used for generating makeup, eyelash, eyebrow, and eyewear recommendations?
21. Which third-party libraries and SDKs will be included, and how will their data collection and sharing practices be reviewed?
22. Will the application remain a styling and beauty recommendation service, or will any future features involve health-related information that could affect federal privacy requirements?
---
## 8. References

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

---
## Revision History

| Version | Date | Description |
|---|---|---|
| 1.0 | 2026-10-29 | Initial SRS draft with makeup requirements |
| 1.1 | 2026-11-23 | Updated functional requirements and added explanations for definitions |
| 1.2 | 2026-12-02 | Added on-device facial analysis workflow, facial landmark processing, derived styling attributes, temporary data disposal, biometric privacy requirements, federal privacy and consumer protection applicability, COPPA considerations, Apple and Google platform privacy requirements, verification criteria, open questions, and official references. |
| 1.3 | 2026-12-03 | Updating SRS to reflect SDD changes (SDD section 3) |
| 1.3.1 | 2026-12-03 | Expanded nonfunctional requirements to address visual accessibility, screen-reader and assistive technology support, motor accessibility, inclusive language, gender identity, body-size representation, and inclusive clothing recommendations. |

