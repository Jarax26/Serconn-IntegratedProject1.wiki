# Specific requirements

## Functions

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

## Usability Requirements 

1. UR01 - Quick Start: 90% of new users SHALL be able to perform a search and submit a service request in less than 5 minutes without external assistance. 

2. UR02 - Interface Consistency: The design SHALL be consistent across all screens and allow users to complete basic tasks in no more than 5 interactions. 

3. UR03 - Availability Update Efficiency: Providers SHALL be able to modify their calendar availability in less than 30 seconds. 

4. UR04 - Cross-Platform Compatibility: The platform SHALL be fully functional in Chrome, Firefox, and Safari browsers, as well as on mobile and desktop devices. 

5. UR05 - Immediate Feedback: The system SHALL display visual confirmations or messages within 1 second after critical actions, such as accepting a booking or submitting a review. 

## Logical Database Requirements 

1. DBR01 - User Entity: The database SHALL store user data (unique ID, email, encrypted password, name, profile picture, and role). 

2. DBR02 - Provider Profile Entity: Each provider SHALL have a profile linked to their user ID, including description, services, rates, and portfolio. 

3. DBR03 - Service and Category Entity: Each service SHALL be linked to a provider and associated with one or more registered categories. 

4. DBR04 - Booking Entity: Each booking SHALL store a unique ID, seeker, provider, date/time, status, and payment amount. 

5. DBR05 - Review Entity: Reviews SHALL be linked to a booking and restricted to one review per user involved in the transaction. 

## Constraints 

1. CR01 - Platform: The system SHALL be accessible from modern web browsers without the need for additional software installation. 

2. CR02 - Security: The system SHALL implement data encryption in transit and at rest, complying with international security standards. 

3. CR03 - Legal Compliance: The system SHALL comply with the Colombian Personal Data Protection Law and current financial transaction regulations. 

4. CR04 - Technical Compatibility: The solution SHALL use technologies compatible with Colombian payment gateways and allow scalability to support traffic peaks. 

5. CR05 - Performance: The system SHALL load search results in under 3 seconds with at least 10,000 active provider profiles. 