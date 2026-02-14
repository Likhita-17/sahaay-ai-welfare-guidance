# Requirements Document: Sahaay - AI-Powered Welfare Scheme Guidance System

## Introduction

Sahaay is a voice-first application designed to guide Indian citizens through the complete journey of accessing government welfare schemes. The system addresses critical barriers including low awareness, complex eligibility criteria, language barriers, and difficult application processes. Sahaay provides informational guidance while maintaining user control and privacy, without replacing official government channels.

The MVP focuses on one state with 3-5 high-impact schemes, demonstrating a complete end-to-end flow through one representative government form.

## MVP Implementation Boundaries

The MVP focuses on demonstrating:
- Scheme eligibility discovery based on user profile
- Document readiness guidance with plain-language explanations
- Voice-assisted form filling for one representative government form
- Step-by-step guidance through the 7-stage application journey

The MVP supports only:
- One selected Indian state
- 3–5 high-impact welfare schemes
- English and Hindi languages
- Primary online operation with graceful degradation under low connectivity

Advanced capabilities considered future enhancements (not required for prototype validation):
- Full offline synchronization and caching
- Extended session persistence across multiple devices
- Large-scale multi-language expansion beyond Hindi and English
- Deep integration with live government application systems
- Real-time document validation or verification
- Automated form submission to government portals

This prototype demonstrates feasibility, usability, and the core value proposition without requiring production-scale infrastructure.

## Glossary

- **Sahaay_System**: The complete AI-powered guidance application
- **User**: An Indian citizen seeking to access government welfare schemes
- **Scheme**: A government welfare program with specific eligibility criteria and benefits
- **Application_Journey**: The complete 7-stage process from discovery to completion
- **Voice_Interface**: The speech-to-text and text-to-speech interaction system
- **Eligibility_Engine**: The component that matches user profiles to scheme criteria
- **Form_Assistant**: The component that helps users understand and fill application forms
- **Document_Guide**: The component that explains required documents and alternatives
- **Status_Tracker**: The component that helps users understand application status
- **Session**: A temporary interaction period with ephemeral data storage
- **Official_Document**: Government-published scheme guidelines, forms, or eligibility criteria
- **OCR_Engine**: Optical Character Recognition system for extracting text from uploaded forms
- **Constrained_Chatbot**: A task-specific conversational interface limited to predefined queries
- **Grievance_Channel**: Official government mechanism for handling complaints or appeals

## Requirements

### Requirement 1: User Profile Collection and Scheme Discovery

**User Story:** As a citizen with limited scheme awareness, I want to provide basic information about myself, so that the system can suggest schemes I might be eligible for.

#### Acceptance Criteria

1. WHEN a User initiates a session, THE Sahaay_System SHALL collect basic profile information through voice or text input
2. THE Sahaay_System SHALL collect age range, state, occupation category, and income range as mandatory fields
3. WHEN profile information is incomplete, THE Sahaay_System SHALL prompt the User for missing mandatory fields
4. WHEN profile collection is complete, THE Eligibility_Engine SHALL identify potentially matching schemes from the configured scheme database
5. THE Sahaay_System SHALL present suggested schemes with benefit summaries in simple language
6. THE Sahaay_System SHALL explain eligibility criteria for each suggested scheme using plain language
7. WHEN explaining eligibility, THE Sahaay_System SHALL reference the specific Official_Document that defines the criteria
8. THE Sahaay_System SHALL NOT guarantee eligibility or approval for any scheme
9. THE Sahaay_System SHALL display a disclaimer that final eligibility is determined by government authorities

### Requirement 2: Voice-First Interaction Support

**User Story:** As a user with limited typing comfort, I want to interact primarily through voice, so that I can navigate the system without typing barriers.

#### Acceptance Criteria

1. THE Voice_Interface SHALL support speech-to-text conversion for user input
2. THE Voice_Interface SHALL support text-to-speech conversion for system responses
3. WHEN a User speaks, THE Voice_Interface SHALL convert speech to text within 3 seconds under normal network conditions
4. THE Voice_Interface SHALL support both Hindi and English languages
5. WHEN voice input fails or is unclear, THE Voice_Interface SHALL provide a fallback text input option
6. THE Sahaay_System SHALL allow users to switch between voice and text input at any point
7. THE Voice_Interface SHALL provide visual feedback indicating when it is listening for voice input
8. WHEN background noise interferes with recognition, THE Voice_Interface SHALL prompt the User to repeat their input

### Requirement 3: Document Readiness Guidance

**User Story:** As a user preparing to apply for a scheme, I want to understand what documents I need, so that I can gather them before starting the application.

#### Acceptance Criteria

1. WHEN a User selects a scheme, THE Document_Guide SHALL list all required documents for that scheme
2. THE Document_Guide SHALL explain each document type in plain language with examples
3. WHERE acceptable alternatives exist for a document, THE Document_Guide SHALL list those alternatives
4. THE Document_Guide SHALL display a prominent message that applications are free and do not require paid intermediaries
5. THE Sahaay_System SHALL NOT store uploaded documents beyond the current Session
6. THE Sahaay_System SHALL NOT validate or verify the authenticity of documents
7. THE Document_Guide SHALL provide information about where to obtain missing documents

### Requirement 4: Form Understanding and AI-Assisted Filling

**User Story:** As a user facing a complex government form, I want step-by-step guidance on filling it out, so that I can complete it correctly without making mistakes.

#### Acceptance Criteria

1. THE Form_Assistant SHALL support two filling modes: Upload & Review and Voice-Assisted Filling
2. WHEN a User uploads a form image, THE OCR_Engine SHALL extract text fields from the image
3. WHEN OCR extraction is complete, THE Form_Assistant SHALL highlight missing or inconsistent entries
4. WHEN a User selects Voice-Assisted Filling, THE Form_Assistant SHALL guide through each field sequentially
5. THE Form_Assistant SHALL explain each form field in simple language before requesting input
6. WHEN a User provides voice input for a field, THE Voice_Interface SHALL convert it to text and display it for confirmation
7. THE Form_Assistant SHALL require explicit User confirmation before finalizing any field entry
8. THE Form_Assistant SHALL highlight common mistakes that lead to application rejection
9. THE Sahaay_System SHALL NOT submit forms automatically or without explicit User consent
10. THE Sahaay_System SHALL NOT fill fields without User-provided information

### Requirement 5: Submission Guidance

**User Story:** As a user ready to submit my application, I want clear instructions on where and how to submit, so that I can complete the process correctly.

#### Acceptance Criteria

1. WHEN a User completes form filling, THE Sahaay_System SHALL provide submission instructions for both online and offline channels
2. THE Sahaay_System SHALL explain submission deadlines and acknowledgement requirements
3. THE Constrained_Chatbot SHALL answer submission-related queries using predefined responses
4. THE Constrained_Chatbot SHALL redirect queries outside its scope to official helplines
5. THE Sahaay_System SHALL NOT handle payment processing for any scheme
6. THE Sahaay_System SHALL NOT submit applications automatically on behalf of users
7. THE Sahaay_System SHALL provide contact information for official submission support channels

### Requirement 6: Application Status Awareness

**User Story:** As a user who has submitted an application, I want to understand status messages and timelines, so that I know what to expect and when to follow up.

#### Acceptance Criteria

1. THE Status_Tracker SHALL explain common application status messages in plain language
2. THE Status_Tracker SHALL provide guidance on where and how to check application status
3. THE Status_Tracker SHALL provide realistic processing timelines based on scheme-specific data
4. THE Sahaay_System SHALL NOT claim real-time access to government application systems
5. THE Status_Tracker SHALL display a disclaimer that status information is educational and not authoritative
6. WHEN processing exceeds typical timelines, THE Status_Tracker SHALL suggest contacting official channels

### Requirement 7: Rejection Explanation and Recovery Guidance

**User Story:** As a user whose application was rejected, I want to understand why and what I can do, so that I can correct issues and reapply if possible.

#### Acceptance Criteria

1. WHEN a User reports application rejection, THE Sahaay_System SHALL explain common rejection reasons
2. THE Sahaay_System SHALL suggest corrective actions for each rejection reason
3. THE Sahaay_System SHALL provide guidance on accessing official grievance channels
4. THE Sahaay_System SHALL NOT guarantee approval after corrections
5. THE Sahaay_System SHALL NOT replace official grievance or appeal processes
6. THE Sahaay_System SHALL provide contact information for official grievance redressal

### Requirement 8: Completion and Benefit Awareness

**User Story:** As a user whose application was approved, I want to understand when and how I'll receive benefits, so that I can plan accordingly and know when to follow up.

#### Acceptance Criteria

1. WHEN a User reports application approval, THE Sahaay_System SHALL indicate successful completion of the application journey
2. THE Sahaay_System SHALL explain benefit disbursement timelines specific to the approved scheme
3. THE Sahaay_System SHALL provide guidance on next steps if benefits are delayed beyond typical timelines
4. THE Sahaay_System SHALL provide contact information for benefit-related queries

### Requirement 9: Privacy and Data Handling

**User Story:** As a privacy-conscious user, I want my personal information to be handled securely and temporarily, so that my data is not misused or stored unnecessarily.

#### Acceptance Criteria

1. THE Sahaay_System SHALL store user data only for the duration of an active Session
2. WHEN a Session ends, THE Sahaay_System SHALL delete all user-provided personal information
3. THE Sahaay_System SHALL NOT permanently store uploaded documents or form data
4. THE Sahaay_System SHALL encrypt all data in transit using industry-standard encryption protocols
5. THE Sahaay_System SHALL NOT share user data with third parties
6. THE Sahaay_System SHALL display a privacy notice before collecting any personal information
7. WHEN a User explicitly requests data deletion, THE Sahaay_System SHALL immediately purge all associated data

### Requirement 10: Explainability and Trust

**User Story:** As a user seeking guidance, I want to understand why the system is making recommendations, so that I can trust the information provided.

#### Acceptance Criteria

1. WHEN suggesting schemes, THE Eligibility_Engine SHALL explain which user profile attributes matched which eligibility criteria
2. THE Sahaay_System SHALL cite specific Official_Documents when providing eligibility information
3. THE Sahaay_System SHALL provide links or references to official government sources for verification
4. THE Sahaay_System SHALL clearly distinguish between AI-generated guidance and official government information
5. THE Sahaay_System SHALL display disclaimers that it provides informational assistance only

### Requirement 11: Low-Connectivity Graceful Degradation

**User Story:** As a user in an area with inconsistent internet connectivity, I want the system to handle connectivity issues gracefully, so that I can still make progress when possible.

#### Acceptance Criteria

1. THE Sahaay_System SHALL operate primarily with an active internet connection
2. THE Sahaay_System SHALL display clear indicators of online/offline status
3. WHEN connectivity is lost during form filling, THE Sahaay_System SHALL preserve entered data temporarily in local browser storage
4. WHEN connectivity is restored, THE Sahaay_System SHALL allow the user to continue from where they left off
5. THE Sahaay_System SHALL gracefully degrade voice features when connectivity is insufficient, offering text input as fallback
6. WHEN offline, THE Sahaay_System SHALL inform users which features require connectivity
7. THE Sahaay_System SHALL display appropriate error messages when network requests fail

### Requirement 12: Multi-Language Support Architecture

**User Story:** As a user who speaks a regional language, I want the system to be designed for future language expansion, so that I can eventually use it in my preferred language.

#### Acceptance Criteria

1. THE Sahaay_System SHALL support English and Hindi in the MVP release
2. THE Sahaay_System SHALL use a language-agnostic architecture that supports adding new languages
3. THE Sahaay_System SHALL store all user-facing text in externalized language resource files
4. THE Voice_Interface SHALL use language-specific speech recognition models
5. WHEN a User selects a language, THE Sahaay_System SHALL apply that language to all interface elements and voice interactions

### Requirement 13: MVP Scope Constraints

**User Story:** As a product stakeholder, I want the MVP to focus on demonstrating feasibility with limited scope, so that we can validate the approach before scaling.

#### Acceptance Criteria

1. THE Sahaay_System SHALL support exactly one Indian state in the MVP release
2. THE Sahaay_System SHALL include between 3 and 5 high-impact welfare schemes in the MVP release
3. THE Sahaay_System SHALL implement one complete end-to-end journey through all 7 stages
4. THE Sahaay_System SHALL support one representative government form for demonstration
5. THE Sahaay_System SHALL prioritize demonstrating feasibility and usability over comprehensive coverage

### Requirement 14: Error Handling and User Guidance

**User Story:** As a user encountering errors or confusion, I want clear guidance on what went wrong and what to do next, so that I can continue my application journey.

#### Acceptance Criteria

1. WHEN an error occurs, THE Sahaay_System SHALL display an error message in plain language
2. THE Sahaay_System SHALL provide actionable next steps for common error scenarios
3. WHEN voice recognition fails repeatedly, THE Sahaay_System SHALL suggest switching to text input
4. WHEN the system cannot answer a query, THE Sahaay_System SHALL provide contact information for official support
5. THE Sahaay_System SHALL log errors for system improvement without storing personal user data
6. WHEN a User appears stuck on a step, THE Sahaay_System SHALL offer contextual help or examples

### Requirement 15: Session Management and Progress Tracking

**User Story:** As a user who cannot complete the journey in one sitting, I want to save my progress temporarily, so that I don't have to start over if I need to take a break.

#### Acceptance Criteria

1. THE Sahaay_System SHALL allow users to save their progress at any stage within a single session
2. THE Sahaay_System SHALL use browser-based session storage to maintain progress during active use
3. WHEN a User returns within the same browser session, THE Sahaay_System SHALL restore their progress
4. THE Sahaay_System SHALL expire saved sessions after 24 hours for privacy protection
5. THE Sahaay_System SHALL display progress indicators showing which stages are complete
6. WHEN resuming within a session, THE Sahaay_System SHALL summarize previously completed steps
