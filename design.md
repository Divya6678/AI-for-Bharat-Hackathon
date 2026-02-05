# Design Document: Government Schemes Chatbot

## Overview

The Government Schemes Chatbot is a voice-first, multilingual conversational AI system designed to help citizens discover, assess eligibility for, and apply to government schemes. The system operates across three channels (web chat, WhatsApp, IVR) with a focus on accessibility for low-bandwidth, low-literacy users.

The architecture follows a microservices approach with specialized components for voice processing, multilingual support, eligibility assessment, and multi-channel communication. The system leverages modern speech-to-text and text-to-speech technologies optimized for low-latency interactions while maintaining high accuracy across multiple Indian languages.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Channels"
        WEB[Web Chat Interface]
        WA[WhatsApp Business API]
        IVR[IVR Phone System]
    end
    
    subgraph "API Gateway Layer"
        GW[API Gateway]
        LB[Load Balancer]
    end
    
    subgraph "Core Services"
        CM[Channel Manager]
        CS[Conversation Service]
        VS[Voice Service]
        ES[Eligibility Service]
        AS[Application Service]
        NS[Notification Service]
    end
    
    subgraph "Processing Services"
        STT[Speech-to-Text]
        TTS[Text-to-Speech]
        NLU[Natural Language Understanding]
        OCR[Document OCR Service]
        TRANS[Translation Service]
    end
    
    subgraph "Data Layer"
        SCHEMES[Schemes Database]
        USER[User Sessions]
        DOCS[Document Store]
        CACHE[Redis Cache]
    end
    
    WEB --> GW
    WA --> GW
    IVR --> GW
    GW --> LB
    LB --> CM
    CM --> CS
    CS --> VS
    CS --> ES
    CS --> AS
    VS --> STT
    VS --> TTS
    VS --> NLU
    VS --> TRANS
    AS --> OCR
    CS --> NS
    ES --> SCHEMES
    CS --> USER
    OCR --> DOCS
    CS --> CACHE
```

### Technology Stack

**Core Framework**: Node.js with Express.js for API services
**Voice Processing**: 
- Speech-to-Text: Google Cloud Speech-to-Text API with multilingual models
- Text-to-Speech: Google Cloud Text-to-Speech with WaveNet voices
- Low-latency optimization using streaming APIs

**Multilingual Support**:
- Primary: Google Translate API for real-time translation
- Language detection: Google Cloud Translation API
- Supported languages: Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi

**Channel Integration**:
- WhatsApp: Twilio WhatsApp Business API with voice message support
- IVR: Twilio Programmable Voice with speech recognition
- Web: WebRTC for real-time voice communication

**Document Processing**: 
- OCR: Google Cloud Vision API with specialized models for Indian government documents
- Document types: Aadhaar, PAN, Income Certificate, Caste Certificate, Bank Passbook

**Database**: 
- Primary: PostgreSQL for schemes data and user sessions
- Cache: Redis for session management and frequently accessed data
- Document storage: Google Cloud Storage for uploaded documents

## Components and Interfaces

### Channel Manager

The Channel Manager serves as the unified entry point for all communication channels, handling protocol translation and maintaining conversation context across channels.

**Key Responsibilities**:
- Route incoming requests to appropriate services
- Maintain conversation state across channel switches
- Handle channel-specific message formatting
- Manage authentication and session persistence

**Interface**:
```typescript
interface ChannelManager {
  processMessage(channelType: ChannelType, message: IncomingMessage): Promise<Response>
  switchChannel(sessionId: string, newChannel: ChannelType): Promise<void>
  getConversationHistory(sessionId: string): Promise<ConversationHistory>
}

interface IncomingMessage {
  sessionId: string
  content: string | AudioBuffer
  messageType: 'text' | 'voice' | 'document'
  metadata: ChannelMetadata
}
```

### Voice Service

Handles all speech processing operations with optimization for low-bandwidth scenarios and multilingual support.

**Key Features**:
- Streaming speech recognition for real-time processing
- Voice activity detection to minimize bandwidth usage
- Automatic language detection and switching
- Compressed audio formats for low-bandwidth optimization

**Interface**:
```typescript
interface VoiceService {
  transcribeAudio(audioBuffer: AudioBuffer, language?: string): Promise<TranscriptionResult>
  synthesizeSpeech(text: string, language: string, voiceConfig: VoiceConfig): Promise<AudioBuffer>
  detectLanguage(audioBuffer: AudioBuffer): Promise<LanguageDetectionResult>
  compressAudio(audioBuffer: AudioBuffer, targetBandwidth: number): Promise<AudioBuffer>
}

interface VoiceConfig {
  gender: 'male' | 'female'
  speed: number
  pitch: number
  compressionLevel: 'low' | 'medium' | 'high'
}
```

### Eligibility Service

Implements the intelligent question flow for scheme eligibility assessment, optimized to ask the minimum number of questions while maximizing accuracy.

**Decision Tree Algorithm**:
The service uses a decision tree approach where each question is selected based on its information gain potential. Questions are prioritized by their ability to eliminate the largest number of ineligible schemes.

**Interface**:
```typescript
interface EligibilityService {
  startAssessment(schemeId: string, userProfile: UserProfile): Promise<AssessmentSession>
  processAnswer(sessionId: string, answer: Answer): Promise<NextQuestion | EligibilityResult>
  getEligibleSchemes(userProfile: UserProfile): Promise<SchemeMatch[]>
}

interface AssessmentSession {
  sessionId: string
  schemeId: string
  currentQuestion: Question
  questionsRemaining: number
  confidence: number
}

interface Question {
  id: string
  text: string
  type: 'single_choice' | 'multiple_choice' | 'numeric' | 'boolean'
  options?: string[]
  validationRules: ValidationRule[]
}
```

### Application Service

Provides step-by-step guidance for scheme applications with integration to government portals and document processing.

**Key Features**:
- Dynamic step generation based on scheme requirements
- Integration with government application portals
- Document requirement identification and guidance
- Progress tracking and resumption capabilities

**Interface**:
```typescript
interface ApplicationService {
  getApplicationSteps(schemeId: string, userProfile: UserProfile): Promise<ApplicationStep[]>
  processStep(sessionId: string, stepId: string, data: StepData): Promise<StepResult>
  generatePrefilledForm(schemeId: string, documents: Document[]): Promise<PrefilledForm>
  submitApplication(sessionId: string): Promise<SubmissionResult>
}

interface ApplicationStep {
  id: string
  title: string
  description: string
  type: 'information' | 'document_upload' | 'form_fill' | 'verification'
  requiredDocuments: DocumentType[]
  estimatedTime: number
}
```

### Document OCR Service

Specialized service for processing Indian government documents with high accuracy and security.

**Supported Documents**:
- Aadhaar Card (front and back)
- PAN Card
- Income Certificate
- Caste Certificate
- Bank Passbook/Statement
- Educational Certificates

**Interface**:
```typescript
interface DocumentOCRService {
  processDocument(documentImage: Buffer, documentType: DocumentType): Promise<ExtractedData>
  validateDocument(extractedData: ExtractedData, documentType: DocumentType): Promise<ValidationResult>
  detectDocumentType(documentImage: Buffer): Promise<DocumentType>
}

interface ExtractedData {
  documentType: DocumentType
  fields: Record<string, string>
  confidence: Record<string, number>
  maskedFields: string[]
  extractionTimestamp: Date
}
```

## Data Models

### User Session Model

```typescript
interface UserSession {
  sessionId: string
  userId?: string
  currentChannel: ChannelType
  preferredLanguage: string
  conversationState: ConversationState
  userProfile: UserProfile
  activeAssessments: AssessmentSession[]
  documentUploads: DocumentUpload[]
  createdAt: Date
  lastActivity: Date
  expiresAt: Date
}

interface UserProfile {
  age?: number
  gender?: 'male' | 'female' | 'other'
  state: string
  district?: string
  category?: 'general' | 'obc' | 'sc' | 'st'
  annualIncome?: number
  education?: string
  employment?: string
  familySize?: number
  hasDisability?: boolean
}
```

### Scheme Model

```typescript
interface GovernmentScheme {
  schemeId: string
  name: string
  description: string
  category: SchemeCategory
  eligibilityCriteria: EligibilityCriterion[]
  benefits: string[]
  applicationProcess: ApplicationStep[]
  requiredDocuments: DocumentType[]
  applicationDeadline?: Date
  contactInformation: ContactInfo
  officialWebsite: string
  isActive: boolean
  lastUpdated: Date
}

interface EligibilityCriterion {
  field: string
  operator: 'equals' | 'greater_than' | 'less_than' | 'in_range' | 'contains'
  value: any
  weight: number
  isRequired: boolean
}

enum SchemeCategory {
  EDUCATION = 'education',
  HEALTHCARE = 'healthcare',
  FINANCIAL_ASSISTANCE = 'financial_assistance',
  EMPLOYMENT = 'employment',
  HOUSING = 'housing',
  AGRICULTURE = 'agriculture',
  SOCIAL_WELFARE = 'social_welfare'
}
```

### Conversation Model

```typescript
interface ConversationHistory {
  sessionId: string
  messages: ConversationMessage[]
  currentIntent: string
  context: ConversationContext
}

interface ConversationMessage {
  messageId: string
  timestamp: Date
  sender: 'user' | 'system'
  content: string
  messageType: 'text' | 'voice' | 'document'
  language: string
  metadata: MessageMetadata
}

interface ConversationContext {
  currentScheme?: string
  assessmentProgress?: AssessmentProgress
  applicationProgress?: ApplicationProgress
  userIntents: string[]
  lastAction: string
}
```