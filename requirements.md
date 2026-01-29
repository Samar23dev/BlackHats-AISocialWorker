# Requirements Document: Voice First Social Worker AI

## Executive Summary

The Voice First Social Worker AI is a voice-first conversational agent designed to bridge the critical information gap between underprivileged citizens in India and government welfare schemes. This system addresses the fundamental problem of information asymmetry where citizens lack awareness of their eligibility for various government benefits due to language barriers, low literacy rates, and complex application processes.

### Problem Statement

Millions of eligible citizens in India remain unaware of government welfare schemes due to:
- **Language Barriers**: Government information primarily available in English
- **Low Digital Literacy**: Complex online portals and forms
- **Information Fragmentation**: Schemes scattered across multiple departments
- **Lack of Personalized Guidance**: No system to match individual circumstances with relevant schemes

### Solution Overview

The system enables citizens to interact through voice in their native languages (Hindi, Marathi, Tamil) via accessible channels like WhatsApp voice messages and IVR calls. Through intelligent interviews, the system determines scheme eligibility and provides personalized guidance, making government benefits accessible to those who need them most.

## Glossary of Terms

| Term | Definition |
|------|------------|
| **Voice_Transcription_Service** | AWS Lambda-based component that converts regional language audio to English text using Bhashini AI |
| **Voice_Synthesis_Service** | AWS Lambda-based component that converts English text responses to regional language audio using AI4Bharat TTS |
| **Conversation_Manager** | Core orchestration service that maintains dialogue state and manages multi-turn conversations |
| **Eligibility_Engine** | Rule-based system that applies Boolean logic to determine scheme eligibility based on user profiles |
| **Scheme_Knowledge_Base** | S3-based repository containing government scheme information, eligibility criteria, and documentation |
| **Interview_Engine** | AI-powered component that dynamically generates contextual questions to gather missing eligibility information |
| **RAG_System** | Retrieval-Augmented Generation system using OpenSearch for accurate scheme information retrieval |
| **Session_State_Manager** | DynamoDB-based service that persists conversation context across multiple interactions |
| **Channel_Adapter** | Integration layer that handles WhatsApp Business API and Twilio Voice IVR systems |
| **BPL Card** | Below Poverty Line card - government identification for economically disadvantaged families |
| **AAY** | Antyodaya Anna Yojana - government food security scheme for the poorest families |

## Requirements

### Requirement 1: Multilingual Voice Processing

**User Story:** As an underprivileged citizen who speaks Hindi, Marathi, or Tamil, I want to communicate with the system using voice in my native language, so that I can access government scheme information without language barriers.

#### Acceptance Criteria

1. WHEN a user sends voice input in Hindi, Marathi, or Tamil, THE Voice_Transcription_Service SHALL convert it to English text with 95% accuracy
2. WHEN the system generates a response, THE Voice_Synthesis_Service SHALL convert English text to natural-sounding audio in the user's preferred language
3. WHEN voice processing occurs, THE System SHALL complete transcription within 2 seconds and synthesis within 1 second
4. WHEN audio quality is poor or unclear, THE System SHALL request clarification in the user's language
5. THE System SHALL support audio input from WhatsApp voice messages and IVR phone calls

### Requirement 2: Adaptive Conversational Interviewing

**User Story:** As a citizen with limited knowledge of government schemes, I want the system to ask me relevant questions to understand my situation, so that I can discover schemes I'm eligible for without knowing specific search terms.

#### Acceptance Criteria

1. WHEN a user expresses a general need (e.g., "I need financial help"), THE Interview_Engine SHALL generate contextual follow-up questions to gather eligibility criteria
2. WHEN the system detects missing information for eligibility determination, THE Interview_Engine SHALL ask specific questions (e.g., "Do you have a BPL card?", "What is your annual income?")
3. WHEN a user provides an answer, THE Conversation_Manager SHALL update the user profile and determine the next most relevant question
4. WHEN sufficient information is gathered, THE System SHALL proceed to eligibility determination without asking unnecessary questions
5. THE System SHALL maintain conversation flow that feels natural and not like a rigid form-filling process

### Requirement 3: Government Scheme Knowledge Management

**User Story:** As a user seeking government benefits, I want accurate and up-to-date information about schemes, deadlines, and required documents, so that I can apply successfully without misinformation.

#### Acceptance Criteria

1. WHEN the system retrieves scheme information, THE RAG_System SHALL search the Scheme_Knowledge_Base containing government PDFs and official documentation
2. WHEN providing scheme details, THE System SHALL include accurate information about deadlines, monetary amounts, and required documents
3. WHEN scheme information is not available in the knowledge base, THE System SHALL clearly state the limitation and suggest alternative resources
4. THE System SHALL never hallucinate or fabricate scheme details, deadlines, or monetary amounts
5. THE Scheme_Knowledge_Base SHALL be updated regularly with latest government notifications and scheme modifications

### Requirement 4: Eligibility Determination Engine

**User Story:** As a citizen, I want to know definitively whether I am eligible for specific government schemes, so that I can focus my efforts on applicable programs.

#### Acceptance Criteria

1. WHEN sufficient user information is collected, THE Eligibility_Engine SHALL apply Boolean logic rules to determine scheme eligibility
2. WHEN eligibility is determined, THE System SHALL provide a clear "Eligible" or "Not Eligible" status with specific reasoning
3. WHEN a user is eligible, THE System SHALL provide next steps including required documents and application procedures
4. WHEN a user is not eligible, THE System SHALL explain the specific criteria that are not met and suggest alternative schemes if available
5. THE Eligibility_Engine SHALL support complex eligibility rules involving multiple criteria (age, income, location, family composition, etc.)

### Requirement 5: Session State Management

**User Story:** As a user who may need multiple interactions to complete my inquiry, I want the system to remember our previous conversation, so that I don't have to repeat information.

#### Acceptance Criteria

1. WHEN a user starts a new interaction within 24 hours, THE Session_State_Manager SHALL retrieve and restore previous conversation context
2. WHEN user information is collected, THE System SHALL persist it across multiple voice messages or calls within a session
3. WHEN a session expires after 24 hours of inactivity, THE System SHALL start fresh but offer to recall previous interactions if the user requests
4. WHEN a user explicitly asks to start over, THE System SHALL clear session state and begin a new conversation
5. THE Session_State_Manager SHALL securely store user data and automatically purge it after 30 days for privacy protection

### Requirement 6: Multi-Channel Integration

**User Story:** As a citizen with limited technology access, I want to interact with the system through WhatsApp voice messages or phone calls, so that I can use whatever communication method is available to me.

#### Acceptance Criteria

1. WHEN a user sends a WhatsApp voice message, THE Channel_Adapter SHALL process it and respond with a voice message in the same conversation
2. WHEN a user calls the IVR number, THE Channel_Adapter SHALL handle the voice call and provide interactive voice responses
3. WHEN switching between channels, THE System SHALL maintain session continuity if the user can be identified
4. THE System SHALL handle low-bandwidth scenarios gracefully with compressed audio that maintains intelligibility
5. THE Channel_Adapter SHALL support both push-to-talk and continuous conversation modes based on the channel capabilities

### Requirement 7: Performance and Scalability

**User Story:** As a system administrator, I want the system to handle high concurrent usage while maintaining fast response times, so that citizens can access help when they need it.

#### Acceptance Criteria

1. WHEN processing voice input, THE System SHALL complete the full voice-to-voice response cycle within 4 seconds
2. WHEN under load, THE System SHALL handle 1000+ simultaneous conversations without degradation
3. WHEN deployed, THE System SHALL use serverless architecture to automatically scale based on demand
4. WHEN system resources are constrained, THE System SHALL prioritize active conversations over new requests
5. THE System SHALL maintain 99.5% uptime during business hours (9 AM to 6 PM IST)

### Requirement 8: Data Privacy and Security

**User Story:** As a citizen sharing personal information, I want my data to be protected and used only for determining scheme eligibility, so that my privacy is maintained.

#### Acceptance Criteria

1. WHEN collecting user information, THE System SHALL encrypt all personal data in transit and at rest
2. WHEN storing conversation data, THE System SHALL automatically purge user information after 30 days
3. WHEN processing requests, THE System SHALL not log or store sensitive information like income details beyond the session duration
4. THE System SHALL comply with Indian data protection regulations and government data handling guidelines
5. WHEN a user requests data deletion, THE System SHALL immediately remove all associated personal information

### Requirement 9: Audio Processing and Quality

**User Story:** As a user with a basic phone or poor network connection, I want the system to understand my voice input despite audio quality issues, so that I can still access the service.

#### Acceptance Criteria

1. WHEN audio input has background noise, THE Voice_Transcription_Service SHALL filter noise and extract clear speech
2. WHEN network bandwidth is limited, THE System SHALL use adaptive audio compression while maintaining speech intelligibility
3. WHEN transcription confidence is low, THE System SHALL ask for clarification rather than proceeding with uncertain information
4. THE System SHALL support various audio formats and automatically convert them for processing
5. WHEN generating voice responses, THE System SHALL optimize audio quality for the user's channel and device capabilities

### Requirement 10: Scheme Information Accuracy and Updates

**User Story:** As a system administrator, I want to ensure that scheme information remains current and accurate, so that citizens receive reliable guidance.

#### Acceptance Criteria

1. WHEN new government schemes are announced, THE System SHALL support adding them to the Scheme_Knowledge_Base within 48 hours
2. WHEN scheme details change, THE System SHALL update eligibility rules and information without system downtime
3. WHEN providing scheme information, THE System SHALL include the last updated date and source reference
4. THE System SHALL validate scheme information against official government sources before making it available
5. WHEN scheme deadlines approach, THE System SHALL proactively inform eligible users who have previously inquired about those schemes