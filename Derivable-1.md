## Team:
1. Juan Sebastián Rave
2. Mariana Hincapié
3. Tomás Jaramillo

## 1. Introduction
This section provides a comprehensive overview of the SERCONN platform requirements specification and defines the scope of the system. SERCONN is positioned as a transformative digital solution for Medellín's service marketplace, addressing the fundamental disconnect between service seekers and qualified service providers in a city of 2.6 million inhabitants.

The platform emerges from the identified need to modernize how people discover, evaluate, and engage with local service providers. Currently, residents and businesses in Medellín face significant challenges in finding reliable services, often depending on informal word-of-mouth recommendations or consulting outdated directories that lack verification mechanisms. Simultaneously, skilled individuals struggle to effectively market their capabilities and establish sustainable income streams from their talents.

SERCONN's scope encompasses the complete service transaction lifecycle, from initial service discovery through secure payment completion. The system integrates user verification, service matching, communication facilitation, scheduling coordination, and financial transaction processing within a unified, locally-focused platform. This comprehensive approach differentiates SERCONN from fragmented solutions and traditional informal methods.

The platform targets two primary user segments: service seekers (individuals, households, and small businesses requiring reliable services) and service providers (skilled individuals seeking to monetize their capabilities through a trusted digital marketplace). The system design prioritizes security, usability, and local market adaptation while maintaining scalability for future expansion beyond Medellín.

This requirements specification defines the technical and functional foundation necessary to achieve the vision of becoming the dominant service marketplace platform in Medellín, with measurable objectives including 10,000 active users and 5,000 successful transactions in the long term, and expansion capabilities to other major Colombian cities in the medium term.

## 1.1. Product perspective
SERCONN is a comprehensive digital platform that addresses the critical gap in Medellín's service marketplace. While many people in the city still rely on outdated word-of-mouth methods or obsolete directories to find reliable services, SERCONN creates a secure, verified ecosystem that connects service seekers with skilled service providers.

**What SERCONN does:**

SERCONN facilitates secure connections between individuals, households, and small businesses needing services with qualified providers who can deliver them. The platform operates as a trusted intermediary, ensuring peace of mind, efficiency, and new economic opportunities through verified profiles, integrated scheduling, secure payments, and a comprehensive rating system.

**Our differential advantage:**

Unlike traditional directories or informal referral systems, SERCONN offers an integrated system that combines user verification, communication, scheduling, and secure payments within an intuitive, locally focused platform. This comprehensive approach eliminates the uncertainty and risk associated with finding reliable service providers while creating sustainable income opportunities for skilled workers.

**System interfaces:**

* Django web framework serving as the core application server
* SQLite database for development and lightweight data storage
* Google Calendar API integration for scheduling management.

**User interfaces:**

* HTML-based responsive web interface optimized for desktop and mobile browsers
* Django templating system for dynamic content rendering.

**Hardware interfaces:**

* Standard web server hardware running Python/Django environment
* Compatible with standard desktop computers, laptops, tablets, and smartphones
* No specialized hardware requirements for end users
* Server infrastructure capable of handling concurrent database operations

**Software interfaces:**

* Django ORM interfacing with SQLite database
* Google Calendar API for appointment and scheduling management
* Integration with payment processing services through Django packages
* Email service integration for notifications and user verification
* Python libraries for enhanced functionality (authentication, security, etc.)

**Memory:**

* SQLite database for efficient data storage and retrieval

**Operations:**

* Django development server for testing and development phases
* Production deployment on web hosting infrastructure
* Automated database migrations through Django management commands

## 1.2. Product functions

SERCONN provides the following core functionalities that directly address the needs identified in our vision board:

**For Service Seekers:**

* Reliable Service Discovery: Search and filter service providers by category, location, and availability
* Verified Provider Access: Access to authenticated and verified service provider profiles with skills, and pricing information
* Secure Booking System: Schedule services through integrated Google Calendar functionality
* Safe Payment Processing: Secure transaction handling with dispute protection
* Quality Assurance: Access to rating and review system for informed decision-making

**For Service Providers:**

* Profile Creation and Management: Build comprehensive profiles showcasing skills, experience, portfolio, and availability
* Client Access: Connect with potential clients seeking their specific services
* Calendar Integration: Manage bookings and availability through Google Calendar synchronization
* Payment Management: Receive payments securely through the platform
* Reputation Building: Build trust through customer ratings and reviews

**Platform Features:**

* User Verification System: Identity and skill verification for providers, contact verification for seekers
* Matching Engine: Algorithm to connect appropriate providers with service requests
* Communication Tools: In-app messaging for seamless provider-seeker interaction
* Transaction Management: End-to-end booking and payment processing
* Quality Control: Rating system, dispute resolution, and feedback mechanisms

## 1.3. User characteristics

**Service Seekers:**

* Demographics: Adults (18+), households, and small business owners in Medellín
* Technical Expertise: Basic to intermediate computer and smartphone usage
* Income Level: Middle-class individuals with disposable income for services
* Experience: Limited experience with formal service booking platforms
* Characteristics: Time-constrained individuals seeking reliable, verified service providers
* Needs: Require trustworthy services without the uncertainty of traditional word-of-mouth referrals

**Service Providers:**

* Demographics: Skilled adults (18+) including freelancers, independent contractors, and craftspeople
* Educational Level: Varied from technical training to professional degrees
* Technical Expertise: Entrepreneurial individuals with skills or expertise in one or more specific areas.
* Income Goals: Seeking primary or supplementary income through skill monetization
* Characteristics: Entrepreneurial individuals with marketable skills looking for consistent client access
* Challenges: Difficulty in reaching potential clients and establishing trust without this platform.

## 1.4. Limitations

### a. Regulatory policies:

* Compliance with Colombian Law 1581 of 2012 (Personal Data Protection)
* Adherence to Colombian consumer protection regulations
* Tax reporting obligations for service transactions

### b. Hardware limitations:

* Minimum internet connection speed of 1 Mbps for optimal platform performance
* Mobile device compatibility limited by browser capabilities

### c. Interfaces to other applications:

* Google Calendar API rate limits and quota restrictions
* Payment gateway integration limitations based on available Colombian services
* Email service provider limitations for notification delivery
* Third-party verification service availability and reliability

### d. Parallel operation:

* SQLite database limitations for concurrent write operations
* Django session management for simultaneous user interactions
* Google Calendar API concurrent request handling

### e. Audit functions:

* Transaction logging requirements for financial compliance
* User activity monitoring for platform security
* Data retention policies per Colombian regulations
* Service quality monitoring and reporting mechanisms

### f. Control functions:

* Administrative content moderation capabilities
* User account suspension and termination procedures
* Service provider verification and re-verification processes
* Fraud detection and prevention systems

### g. Signal handshake protocols:

* Database transaction commit/rollback procedures
* Session management and timeout handling

## 2. References

* https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981

* https://poderlegislativo.camara.gov.co/2024/11/25/nueva-propuesta-que-regula-el-uso-de-plataformas-digitales/

* https://infinitum.com.co/como-cumplir-con-la-ley-1581-de-proteccion-de-datos-en-colombia-guia-practica-para-empresas/

* https://www.mincit.gov.co/minindustria/estrategia-transversal/regulacion/proteccion-de-datos-personales

* https://sedeelectronica.sic.gov.co/boletin-juridico/conceptos/ambito-de-aplicacion-de-la-ley-1581-de-2012-en-datos-corporativos

## 3. Specific requirements

## 3.1. Functions

1. FR01 - Account Registration (Seeker): WHEN a new user with the seeker role accesses the platform, THEN the system SHALL allow them to create an account with a valid email and password, ensuring encrypted credential storage. 

2. FR02 - Account Registration (Provider): WHEN a new user with the provider role accesses the platform, THEN the system SHALL allow them to create an account with a valid email, password, and verifiable identity data. 

3. FR03 - User Authentication: WHEN a user enters their credentials, THEN the system SHALL validate their identity and grant access only if the credentials are correct. 

4. FR04 - Category Search: WHEN a seeker accesses the search function, THEN the system SHALL allow filtering of providers according to service categories stored in the database. 

5. FR05 - Keyword Search: WHEN a seeker enters text in the search field, THEN the system SHALL display only providers whose data matches the entered keywords. 

6. FR06 - Location Search: WHEN a seeker specifies a geographic location, THEN the system SHALL display only providers offering services in that location. 

7. FR07 - Availability Filter: WHEN a seeker selects a date and time range, THEN the system SHALL display only providers available during that period. 

8. FR08 - Profile Viewing: WHEN a seeker selects a provider, THEN the system SHALL display a profile including at least: service description, rates, experience, and ratings. 

9. FR09 - Profile Creation (Provider): WHEN a provider first accesses their profile, THEN the system SHALL allow registering service information, rates, and availability. 

10. FR10 - Profile Editing (Provider): WHEN a provider accesses their profile, THEN the system SHALL allow updating their registered information at any time. 

11. FR11 - Availability Management: WHEN a provider accesses their calendar, THEN the system SHALL allow defining and modifying available schedules in real time. 

12. FR12 - Request Notification: WHEN a seeker sends a booking request, THEN the system SHALL immediately notify the associated provider. 

13. FR13 - Booking Management: WHEN a provider receives a booking request, THEN the system SHALL allow accepting or rejecting it with a single action. 

14. FR14 - Rating System: WHEN a service is completed, THEN the system SHALL allow both parties to submit a rating and review of each other. 

15. FR15 - Verification Badges: WHEN a provider completes the identity verification process, THEN the system SHALL display a visible verification badge on their profile. 

16. FR16 - Payment Processing: WHEN a seeker confirms a booking, THEN the system SHALL process the payment securely and retain it in an escrow mechanism. 

17. FR17 - Payment Release: WHEN a seeker confirms service completion, THEN the system SHALL release the retained payment to the provider. 

18. FR18 - Support Chat: WHEN a user reports an issue, THEN the system SHALL allow opening a chat channel with the support team. 

19. FR19 - User-to-User Communication: WHEN a booking is accepted, THEN the system SHALL enable an internal chat between the seeker and provider linked to the booking. 

20. FR20 - Payment History: WHEN a provider accesses their dashboard, THEN the system SHALL display a detailed history of received transactions. 

21. FR21 - Seeker Dashboard: WHEN a seeker logs in, THEN the system SHALL display a dashboard with the status of all their service requests. 

22. FR22 - Service Confirmation: WHEN a service is concluded, THEN the system SHALL allow both parties to confirm its completion. 

## 3.2. Usability requirements

1. UR01 - Quick Start: 90% of new users SHALL be able to perform a search and submit a service request in less than 5 minutes without external assistance. 
  
2. UR02 - Interface Consistency: The design SHALL be consistent across all screens and allow users to complete basic tasks in no more than 5 interactions. 
  
3. UR03 - Availability Update Efficiency: Providers SHALL be able to modify their calendar availability in less than 30 seconds. 
  
4. UR04 - Cross-Platform Compatibility: The platform SHALL be fully functional in Chrome, Firefox, and Safari browsers, as well as on mobile and desktop devices. 
  
5. UR05 - Immediate Feedback: The system SHALL display visual confirmations or messages within 1 second after critical actions, such as accepting a booking or submitting a review. 

## 3.3. Logical database requirements

1. DBR01 - User Entity: The database SHALL store user data (unique ID, email, encrypted password, name, profile picture, and role). 
  
2. DBR02 - Provider Profile Entity: Each provider SHALL have a profile linked to their user ID, including description, services, rates, and portfolio. 
  
3. DBR03 - Service and Category Entity: Each service SHALL be linked to a provider and associated with one or more registered categories. 
  
4. DBR04 - Booking Entity: Each booking SHALL store a unique ID, seeker, provider, date/time, status, and payment amount. 

5. DBR05 - Review Entity: Reviews SHALL be linked to a booking and restricted to one review per user involved in the transaction. 

## 3.4. Constraints

1. CR01 - Platform: The system SHALL be accessible from modern web browsers without the need for additional software installation. 
  
2. CR02 - Security: The system SHALL implement data encryption in transit and at rest, complying with international security standards. 
  
3. CR03 - Legal Compliance: The system SHALL comply with the Colombian Personal Data Protection Law and current financial transaction regulations. 
  
4. CR04 - Technical Compatibility: The solution SHALL use technologies compatible with Colombian payment gateways and allow scalability to support traffic peaks. 
  
5. CR05 - Performance: The system SHALL load search results in under 3 seconds with at least 10,000 active provider profiles. 

## 4. Video
* Presentation video link: https://youtu.be/TLza2aUAtNE

## 5. Project management
* Repository: https://github.com/Jarax26/Serconn-IntegratedProject1.git

* Repository wiki: https://github.com/Jarax26/Serconn-IntegratedProject1.wiki.git
