# Design Document: Sahaay - AI-Powered Welfare Scheme Guidance System

## 1. System Overview

Sahaay is an AI-powered, voice-first guidance system that helps Indian citizens navigate the complex process of accessing government welfare schemes. The system provides end-to-end informational assistance from eligibility discovery to application completion, prioritizing user control and completion over abandonment.

### Core Objective

Enable citizens—especially those with limited digital literacy—to understand their eligibility, prepare required documents, fill application forms correctly, and successfully submit applications for government welfare schemes without requiring paid intermediaries or abandoning the process midway.

### What Sahaay Is

- An informational guidance system that explains schemes, eligibility, and processes
- A voice-first assistant that reduces typing barriers
- A step-by-step companion through the 7-stage application journey
- A privacy-conscious tool with ephemeral data handling

### What Sahaay Is NOT

- Not an official government portal or authority
- Not a system that submits applications automatically
- Not a document verification or validation service
- Not a guarantee of scheme eligibility or approval
- Not a replacement for official government channels

### MVP Boundaries

The prototype demonstrates feasibility with:
- One selected Indian state
- 3-5 high-impact welfare schemes
- One representative government form
- English and Hindi language support
- Primarily online operation with graceful degradation

This scope allows validation of the core value proposition without requiring production-scale infrastructure.

## 2. High-Level Architecture

The system follows a simple three-tier architecture suitable for a student prototype:

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend Layer                        │
│              (Web App - Mobile-First)                    │
│  - Voice/Text Input Interface                           │
│  - Stage-Based Navigation                               │
│  - Progress Tracking                                    │
│  - Session Management (Browser Storage)                 │
└─────────────────────────────────────────────────────────┘
                          ↕ HTTPS
┌─────────────────────────────────────────────────────────┐
│                   Backend API Layer                      │
│              (Node.js/Python REST API)                   │
│  - Request Routing                                      │
│  - Session Validation                                   │
│  - Business Logic Orchestration                         │
│  - Response Formatting                                  │
└─────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────┐
│                  AI Services Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │ Speech-to-   │  │ Text-to-     │  │ LLM Service  │ │
│  │ Text API     │  │ Speech API   │  │ (RAG-based)  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │ OCR Service  │  │ Translation  │                   │
│  │              │  │ API          │                   │
│  └──────────────┘  └──────────────┘                   │
└─────────────────────────────────────────────────────────┘
                          ↕
┌─────────────────────────────────────────────────────────┐
│              Document Storage (Temporary)                │
│  - Session-based file storage (24-hour TTL)             │
│  - Scheme documents and forms (static)                  │
└─────────────────────────────────────────────────────────┘
```

### Architecture Characteristics

- **Modular**: Each stage is a separate module with clear interfaces
- **Lightweight**: No microservices complexity, single backend service
- **API-Driven**: Frontend communicates via REST APIs
- **Stateless Backend**: Session state maintained in frontend (browser storage)
- **External AI Services**: Leverages existing APIs (Google Speech, OpenAI, etc.)

## 3. Component Design (Stage-Based)

### 3.1 Eligibility Engine

**Purpose**: Match user profiles to scheme eligibility criteria and provide explainable recommendations.

**Implementation Approach**:
- **Rule-Based Matching**: Hard-coded eligibility rules extracted from official scheme documents
- **RAG-Based Explanation**: LLM retrieves relevant sections from scheme documents to explain eligibility
- **Scoring System**: Each scheme gets a match score based on user profile attributes

**Key Functions**:
- `collectUserProfile(voiceInput)`: Captures age, state, occupation, income via voice/text
- `matchSchemes(userProfile)`: Returns ranked list of potentially eligible schemes
- `explainEligibility(scheme, userProfile)`: Generates plain-language explanation with document references

**Data Sources**:
- Static JSON files containing scheme metadata (name, benefits, eligibility rules)
- Embedded scheme documents for RAG retrieval

**Output**:
- List of suggested schemes with match scores
- Plain-language eligibility explanations
- References to official documents
- Clear disclaimer about non-authoritative nature

### 3.2 Voice Interface

**Purpose**: Enable voice-first interaction with fallback to text input.

**Implementation Approach**:
- **Speech-to-Text**: Integration with Google Speech-to-Text API or Web Speech API
- **Text-to-Speech**: Integration with Google Text-to-Speech API or Web Speech API
- **Language Support**: Separate models for Hindi and English
- **Fallback Mechanism**: Automatic switch to text input on repeated failures

**Key Functions**:
- `startListening(language)`: Activates microphone and begins speech recognition
- `convertSpeechToText(audioStream, language)`: Returns transcribed text
- `speakText(text, language)`: Converts text to speech and plays audio
- `detectLanguage(input)`: Identifies user's preferred language

**User Experience**:
- Visual indicator when listening (animated microphone icon)
- Real-time transcription display for user confirmation
- Retry mechanism for unclear input
- One-tap switch between voice and text modes

**Error Handling**:
- Timeout after 5 seconds of silence
- Noise detection with prompt to retry
- Graceful degradation to text input after 3 failed attempts

### 3.3 Document Guide

**Purpose**: Help users understand required documents and prepare them before application.

**Implementation Approach**:
- **Static Document Lists**: Pre-configured lists per scheme stored in JSON
- **Plain-Language Explanations**: Simple descriptions with examples for each document type
- **Alternative Suggestions**: Acceptable substitutes where applicable

**Key Functions**:
- `getRequiredDocuments(schemeId)`: Returns list of required documents
- `explainDocument(documentType)`: Provides plain-language explanation with examples
- `suggestAlternatives(documentType)`: Lists acceptable alternatives
- `displayAntiExploitationMessage()`: Shows warning about free applications

**Data Structure** (per scheme):
```json
{
  "schemeId": "pm-kisan",
  "documents": [
    {
      "type": "identity_proof",
      "name": "Identity Proof",
      "explanation": "A document that proves who you are",
      "examples": ["Aadhaar Card", "Voter ID", "Passport"],
      "alternatives": ["Ration Card with photo", "Driving License"],
      "whereToGet": "Nearest Aadhaar center or government office"
    }
  ]
}
```

**Important Features**:
- Prominent anti-exploitation message: "Applications are FREE. You do not need to pay anyone."
- No document storage or validation
- Links to official sources for obtaining documents

### 3.4 Form Assistant

**Purpose**: Guide users through form filling with voice assistance and OCR support.

**Implementation Approach**:
- **Two Modes**:
  1. **Upload & Review**: OCR extracts fields from uploaded form image, highlights gaps
  2. **Voice-Assisted Filling**: Sequential field-by-field guidance with voice input

**Key Functions**:
- `uploadForm(imageFile)`: Accepts form image upload
- `extractFormFields(imageFile)`: Uses OCR to extract text and identify fields
- `highlightIssues(extractedData)`: Identifies missing or inconsistent entries
- `guideFieldByField(formSchema)`: Walks through each field sequentially
- `explainField(fieldName)`: Provides plain-language explanation of what's needed
- `captureFieldInput(fieldName, voiceInput)`: Converts voice to text for specific field
- `confirmEntry(fieldName, value)`: Requires explicit user confirmation
- `highlightCommonMistakes(fieldName)`: Shows typical errors for this field

**Form Schema** (pre-configured per form):
```json
{
  "formId": "pm-kisan-application",
  "fields": [
    {
      "id": "applicant_name",
      "label": "Applicant Name",
      "explanation": "Your full name as it appears on your Aadhaar card",
      "type": "text",
      "required": true,
      "commonMistakes": ["Using nicknames", "Spelling errors", "Missing middle name"]
    }
  ]
}
```

**User Flow**:
1. User chooses Upload & Review or Voice-Assisted mode
2. If Upload: OCR extracts data → highlights issues → user confirms/edits
3. If Voice: System explains field → user speaks answer → system confirms → next field
4. Final review before user manually submits to government portal

**Critical Safeguards**:
- No automatic submission
- Explicit confirmation required for each field
- Clear indication that user must submit manually

### 3.5 Constrained Submission Chatbot

**Purpose**: Answer submission-related queries using predefined responses.

**Implementation Approach**:
- **Intent Classification**: Simple keyword matching or lightweight NLP model
- **Predefined Response Library**: Pre-written answers to common submission questions
- **Scope Limitation**: Only handles submission-related queries

**Key Functions**:
- `classifyQuery(userQuery)`: Identifies query intent
- `retrieveResponse(intent)`: Returns predefined answer
- `redirectToOfficial(query)`: Provides official helpline info for out-of-scope queries

**Supported Query Types**:
- Where to submit (online portal URL, offline office address)
- Submission deadlines
- Acknowledgement receipt
- Required documents at submission
- Fees (always: "No fees required")

**Response Format**:
- Direct answer to query
- Link to official source
- Contact information for further help

**Out-of-Scope Handling**:
- "I can only help with submission-related questions. For other queries, please contact [official helpline]."

### 3.6 Status & Rejection Guidance Module

**Purpose**: Help users understand application status and handle rejections.

**Implementation Approach**:
- **Static Explanation Logic**: Pre-written explanations for common status messages
- **No Live Integration**: Does not connect to government databases
- **Educational Focus**: Explains what status means and what to do next

**Key Functions**:
- `explainStatus(statusMessage)`: Interprets common status messages
- `provideTimeline(schemeId, status)`: Shows typical processing times
- `explainRejectionReason(reason)`: Explains why application might be rejected
- `suggestCorrectiveAction(reason)`: Provides steps to fix issues
- `guideToGrievance(schemeId)`: Directs to official grievance channels

**Status Categories Covered**:
- Submitted / Under Review
- Pending Documents
- Approved
- Rejected
- On Hold

**Rejection Reasons Database**:
```json
{
  "incomplete_documents": {
    "explanation": "Your application was rejected because some required documents were missing or unclear",
    "correctiveActions": [
      "Check the rejection notice for specific missing documents",
      "Gather the missing documents",
      "Reapply with complete documentation"
    ],
    "grievanceInfo": "If you believe all documents were submitted, file a grievance at [portal]"
  }
}
```

**Important Disclaimers**:
- "This information is educational. Check official portal for your actual status."
- "Processing times are estimates based on typical cases."

## 4. Data Flow

### 4.1 User Profile to Scheme Recommendation Flow

```
User Voice Input
    ↓
[Frontend] Voice Interface captures audio
    ↓
[AI Service] Speech-to-Text converts to text
    ↓
[Frontend] Displays transcription for confirmation
    ↓
[Backend API] Receives user profile data
    ↓
[Eligibility Engine] Matches profile against scheme rules
    ↓
[AI Service] LLM generates explanations using RAG
    ↓
[Backend API] Returns ranked schemes with explanations
    ↓
[Frontend] Displays schemes + speaks via Text-to-Speech
```

### 4.2 Voice-Assisted Form Filling Flow

```
User selects Voice-Assisted mode
    ↓
[Frontend] Loads form schema for selected scheme
    ↓
[Frontend] Displays first field + explanation
    ↓
[AI Service] Text-to-Speech reads explanation
    ↓
[Frontend] Activates microphone for user response
    ↓
[AI Service] Speech-to-Text converts response
    ↓
[Frontend] Displays transcribed text for confirmation
    ↓
User confirms or corrects
    ↓
[Frontend] Saves field value in session storage
    ↓
Repeat for next field
    ↓
[Frontend] Shows completed form for final review
    ↓
User manually submits to government portal
```

### 4.3 OCR-Based Form Review Flow

```
User uploads form image
    ↓
[Frontend] Sends image to backend
    ↓
[Backend API] Forwards to OCR service
    ↓
[AI Service] OCR extracts text and field values
    ↓
[Backend API] Matches extracted data to form schema
    ↓
[Backend API] Identifies missing/inconsistent fields
    ↓
[Backend API] Returns structured data + issues
    ↓
[Frontend] Highlights issues on form preview
    ↓
User reviews and corrects
    ↓
[Frontend] Saves corrected data in session storage
```

### 4.4 Session Data Management

**Session Creation**:
- User starts journey → Frontend generates session ID → Stored in browser localStorage

**Data Storage During Session**:
- User profile: Stored in browser sessionStorage
- Form progress: Stored in browser sessionStorage
- Uploaded files: Sent to backend, stored with 24-hour TTL, deleted after session

**Session Expiry**:
- Automatic expiry after 24 hours of inactivity
- User can manually end session (triggers immediate data deletion)
- Browser close: sessionStorage cleared automatically

**Data Deletion**:
- Frontend: sessionStorage cleared on session end
- Backend: Temporary files deleted via scheduled cleanup job (runs hourly)

## 5. Privacy & Security Design

### 5.1 Data Minimization

- Collect only essential information (age range, not exact age; income range, not exact income)
- No collection of sensitive identifiers (Aadhaar, PAN) unless user voluntarily provides for form filling
- No tracking or analytics beyond basic error logging

### 5.2 Ephemeral Storage

- **Frontend**: sessionStorage (cleared on browser close)
- **Backend**: Temporary file storage with 24-hour TTL
- **No Database**: No permanent storage of user data
- **Automatic Cleanup**: Scheduled job deletes expired files every hour

### 5.3 Encryption

All data in transit is encrypted using HTTPS. Temporary files are securely stored and automatically deleted after 24 hours.

### 5.4 Access Control

- Session-based access: Each session ID is a random UUID
- No user accounts or authentication required
- Backend validates session ID before processing requests

### 5.5 Third-Party Services

- AI services (Speech, OCR, LLM) used via API calls
- No user data shared beyond what's necessary for processing
- Service providers: Google Cloud Speech, OpenAI API (or similar)
- Data processing agreements ensure no data retention by providers

### 5.6 Privacy Notice

Displayed before any data collection:
- What data is collected and why
- How long it's stored (session duration, max 24 hours)
- No sharing with third parties except AI service providers
- User's right to delete data anytime

### 5.7 Compliance Considerations

- Designed with Digital Personal Data Protection Act (DPDPA) principles
- No processing of children's data (age gate at entry)
- Clear consent mechanism before data collection

## 6. Scalability Considerations (Future Scope)

The MVP is designed with future scalability in mind, though these enhancements are not part of the prototype:

### 6.1 Geographic Expansion

**Current**: One state, 3-5 schemes
**Future**: Multi-state support

**Approach**:
- Scheme data stored in modular JSON files per state
- Add new state by creating new scheme data files
- Frontend allows state selection at start
- No architectural changes required

### 6.2 Scheme Coverage Expansion

**Current**: 3-5 high-impact schemes
**Future**: Comprehensive scheme coverage

**Approach**:
- Scheme data follows standardized schema
- Add new schemes by creating new JSON entries
- Eligibility engine rules are data-driven
- Form schemas follow consistent structure

### 6.3 Language Expansion

**Current**: English and Hindi
**Future**: Regional languages (Tamil, Telugu, Bengali, etc.)

**Approach**:
- All UI text externalized in language resource files
- Add new language by creating new resource file
- Voice services support language-specific models
- Translation API can assist with initial translations

### 6.4 Offline Capabilities

**Current**: Primarily online with graceful degradation
**Future**: Full offline mode with sync

**Approach**:
- Progressive Web App (PWA) with service workers
- Cache scheme data and form schemas locally
- Queue API calls when offline, sync when online
- Local speech recognition models for basic voice support

### 6.5 Advanced Features

**Future Enhancements** (not in MVP):
- Multi-device session sync (requires user accounts)
- SMS/WhatsApp integration for low-data users
- Community support forums
- Success story sharing
- Scheme comparison tools
- Benefit calculators

### 6.6 Infrastructure Scaling

**Current**: Single backend server
**Future**: Horizontal scaling

**Approach**:
- Stateless backend design enables load balancing
- Add more server instances behind load balancer
- Use CDN for static assets (scheme documents, forms)
- Implement caching layer (Redis) for frequently accessed data

## 7. Deployment Model (MVP-Level)

### 7.1 Hosting Infrastructure

**Frontend**:
- Static web app hosted on Vercel, Netlify, or GitHub Pages
- Mobile-first responsive design
- Progressive Web App (PWA) for offline capability

**Backend**:
- Single Node.js or Python server
- Hosted on cloud VM (AWS EC2, Google Compute Engine, or DigitalOcean Droplet)
- Alternative: Serverless functions (AWS Lambda, Google Cloud Functions) for cost efficiency

**File Storage**:
- Cloud storage bucket (AWS S3, Google Cloud Storage)
- Configured with 24-hour lifecycle policy for automatic deletion

### 7.2 AI Services Integration

**Speech-to-Text**: Google Cloud Speech-to-Text API or Web Speech API (browser-based)
**Text-to-Speech**: Google Cloud Text-to-Speech API or Web Speech API
**OCR**: Google Cloud Vision API or Tesseract.js (open-source)
**LLM**: OpenAI API (GPT-3.5/4) or open-source alternatives (Llama via Hugging Face)

### 7.3 Development & Deployment Workflow

**Development**:
- Local development environment with mock AI services
- Git-based version control (GitHub/GitLab)
- Separate development and production environments

**Deployment**:
- Frontend: Automatic deployment on git push (Vercel/Netlify)
- Backend: Manual deployment via SSH or CI/CD pipeline (GitHub Actions)
- Environment variables for API keys and configuration

### 7.4 Monitoring & Logging

**MVP-Level Monitoring**:
- Basic error logging (Winston for Node.js, Python logging)
- API request/response logging (no personal data)
- Uptime monitoring (UptimeRobot or similar free service)

**No Production-Grade Monitoring** (future scope):
- No distributed tracing
- No advanced analytics
- No real-time alerting

### 7.5 Cost Estimation (MVP)

**Hosting**:
- Frontend: Free (Vercel/Netlify free tier)
- Backend: $5-10/month (DigitalOcean Droplet or AWS free tier)
- Storage: $1-2/month (minimal usage with 24-hour TTL)

**AI Services** (pay-per-use):
- Speech-to-Text: ~$0.006 per 15 seconds (~$1-5/month for testing)
- Text-to-Speech: ~$4 per 1M characters (~$1-3/month)
- OCR: ~$1.50 per 1000 images (~$1-2/month)
- LLM: ~$0.002 per 1K tokens (~$5-10/month)

**Total Estimated Cost**: $15-30/month for MVP testing phase

### 7.6 Deployment Checklist

- [ ] Set up cloud hosting accounts (Vercel, AWS/GCP)
- [ ] Obtain API keys for AI services
- [ ] Configure environment variables
- [ ] Set up HTTPS certificates (Let's Encrypt)
- [ ] Configure CORS for frontend-backend communication
- [ ] Set up file storage with lifecycle policies
- [ ] Deploy frontend to static hosting
- [ ] Deploy backend to cloud VM or serverless
- [ ] Test end-to-end flow in production environment
- [ ] Set up basic monitoring and error logging

### 7.7 No Enterprise Infrastructure

The MVP explicitly avoids:
- Kubernetes or container orchestration
- Microservices architecture
- Message queues or event streaming
- Advanced caching layers
- Multi-region deployment
- Auto-scaling groups
- Advanced security infrastructure (WAF, DDoS protection)

These are future considerations if the prototype proves successful and requires production deployment.

---

## Summary

This design document outlines a feasible, student-friendly architecture for Sahaay that demonstrates the core value proposition without overengineering. The system is modular, privacy-conscious, and designed for incremental enhancement. The MVP focuses on proving that voice-first, AI-powered guidance can significantly improve the welfare scheme application experience for Indian citizens with limited digital literacy.

The architecture balances simplicity with extensibility, ensuring the prototype can be built within a 2-week hackathon timeframe while laying the groundwork for future scaling across states, schemes, and languages