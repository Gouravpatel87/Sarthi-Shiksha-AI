# Sarthi Shiksha - Requirements Document

## Project Overview

Sarthi Shiksha is a voice-first AI assistant designed to help rural students and families in Madhya Pradesh access scholarships and government schemes. The system prioritizes accessibility, accuracy, and trust for low-literacy users in rural Bharat.

## Target User Persona

**Primary Users**: Low-literacy rural students and families in Madhya Pradesh
- Geographic Focus: Rural regions including Kolar and surrounding areas
- Language Preference: Hindi and Madhya Pradesh dialects
- Technology Access: Limited smartphone literacy, voice-first interaction preferred
- Primary Need: Simplified access to scholarship and government scheme information

## Functional Requirements

### FR1: Voice Input and Processing
- Support Hindi language voice input with high accuracy
- Support Madhya Pradesh regional dialect recognition
- Integration with Bhashini API for speech-to-text conversion
- Handle varying audio quality from rural network conditions
- Support voice input from basic smartphones

### FR2: Conversational Interface
- Multi-turn conversational flow for eligibility checks
- Context retention across conversation sessions
- Natural language understanding for informal queries
- Ability to ask clarifying questions to determine eligibility
- Support for interruptions and conversation restarts

### FR3: Eligibility Assessment
- Dynamic eligibility checking based on user responses
- Support for multiple criteria: age, income, caste, education level, location
- Progressive disclosure of requirements
- Personalized scheme recommendations based on user profile
- Explanation of why schemes match or don't match user criteria

### FR4: Government Data Retrieval
- Real-time retrieval of scholarship and scheme information
- Integration with official government portals (myScheme.gov.in, NSP, etc.)
- RAG (Retrieval-Augmented Generation) implementation for accurate information
- Regular data synchronization with government sources
- Support for scheme updates and new program additions

### FR5: Information Transparency
- 100% citation transparency for all government information
- Source attribution for every claim or requirement
- Direct links to official government documentation
- Verification indicators for data freshness
- Clear distinction between AI-generated explanations and official text

### FR6: Application Guidance
- Step-by-step application process instructions
- Document checklist generation
- Deadline tracking and reminders
- Common pitfall warnings
- Contact information for scheme administrators

## Non-Functional Requirements

### NFR1: Performance
- Response latency under 8 seconds for voice queries
- Speech-to-text processing under 3 seconds
- RAG retrieval under 2 seconds
- End-to-end conversation turn under 8 seconds
- Support for concurrent users during peak hours

### NFR2: Accuracy and Reliability
- High accuracy in eligibility determination (>95%)
- Zero tolerance for AI hallucinations on government data
- Fallback to "I don't know" rather than generating uncertain information
- Regular validation against official sources
- Confidence scoring for AI responses

### NFR3: Data Privacy and Security
- No storage of personally identifiable information without consent
- Secure handling of sensitive user data (income, caste certificates)
- Compliance with Indian data protection regulations
- Anonymous usage analytics only
- Clear privacy policy in Hindi

### NFR4: Accessibility
- Voice-first design for low-literacy users
- Simple language explanations (avoiding bureaucratic jargon)
- Support for slow speech and pauses
- Error tolerance in voice recognition
- Fallback to SMS/text for critical information

### NFR5: Scalability
- Support for 10,000+ concurrent users
- Horizontal scaling capability
- Efficient caching of frequently accessed schemes
- Load balancing across regions
- Graceful degradation under high load

### NFR6: Availability
- 99.5% uptime during business hours (9 AM - 6 PM IST)
- Offline capability for cached scheme information
- Quick recovery from failures
- Monitoring and alerting for system health

### NFR7: Maintainability
- Modular architecture for easy updates
- Automated testing for government data accuracy
- Version control for scheme information
- Audit logs for troubleshooting
- Documentation for system administrators

## Technical Requirements

### TR1: API Integrations
- Bhashini API for speech recognition and synthesis
- myScheme.gov.in API integration
- National Scholarship Portal (NSP) data access
- State government portal integrations (MP-specific)

### TR2: AI/ML Components
- Large Language Model for conversational AI
- RAG system with vector database for scheme retrieval
- Hallucination detection and prevention mechanisms
- Citation extraction and verification

### TR3: Data Management
- Structured database for scheme metadata
- Vector embeddings for semantic search
- Regular ETL pipelines for government data updates
- Data versioning and change tracking

### TR4: Infrastructure
- Cloud hosting with India-based data centers
- CDN for static content delivery
- Message queue for asynchronous processing
- Caching layer (Redis/Memcached)

## Compliance and Legal Requirements

### CR1: Government Regulations
- Compliance with IT Act 2000
- Adherence to Digital India guidelines
- Alignment with National e-Governance Plan (NeGP)

### CR2: Data Protection
- Compliance with Digital Personal Data Protection Act 2023
- User consent management
- Right to data deletion

### CR3: Accessibility Standards
- Alignment with GIGW (Government of India Guidelines for Websites)
- Support for assistive technologies where applicable

## Success Metrics

- User satisfaction score > 4.0/5.0
- Eligibility determination accuracy > 95%
- Average response time < 8 seconds
- Zero critical hallucination incidents
- Citation coverage: 100% of government information
- User retention rate > 60% after first use
- Successful application submissions tracked

## Out of Scope (Phase 1)

- Direct application submission through the platform
- Payment processing
- Document upload and verification
- Multi-language support beyond Hindi and MP dialects
- Mobile app (web-based voice interface only)

## Future Enhancements (Phase 2+)

- Support for additional Indian languages
- Integration with Aadhaar for auto-filled applications
- Document scanning and verification
- Community forum for peer support
- SMS-based fallback interface
- Expansion to other states beyond Madhya Pradesh

---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Status**: Draft
