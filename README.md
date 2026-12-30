# Assignment-2-User-Stories
## Digital Visitor Management System -User Stories
1. US-01:visitor Registration

-Given: The visitor is on the registration page.

-when: The visitor enters their name, mobile number, and email.

-Then: The system validates the details and generates a unique visitor ID.

2. US-02: Visitor Pre-Registration

-Given: The employee is logged into the system.

-when: The employee enters visitor detailes and selects the visit date and time.

-Then: The system saves the details and sends a confirmation to the visitor.

3. US-03: QR Code Generation

-Given: The visitor is successfully registered.

-When: The system generates a QR code.

-Then: A unique QR code is generated, and invalid or expired codes are rejected.

4. US-04: Visitor Check-In

-Given: The visitor arrives at the organization.

-When: The security guard verifies the visitor details.

-Then: The system records the check-in time and updates the visitor status.

5. US-05: Host Notification

-Given: The visitor has checked in.

-When: The system identifies the assigned host.

-Then: The host receives an arrival notification, and the notification history is maintained.

6. US-06: Visitor Check-Out

-Given: The visitor is currently checked in.

-When: The security guard records the visitor's check-out.

-Then: The system records the check-out time, updates the status, and calculates visit duration.

7. US-07: Admin Dashboard

-Given: The administrator is logged into the system.

-When: The administrator opens the dashboard.

-Then: The system displays total visitors, active visitors, and daily and monthly statistics.

8. US-08: Visitor Reports

-Given: Visitor records are available.

-When: The administrator selects a date range and generates a report.

-Then: The system displays visitor history and allows PDF or Excel export.

9. US-09: Identity Verification

-Given: The visitor has submitted an identity document.

-When: The security guard verifies the document.

-Then: The system updates the verification status and restricts unauthorized entry.

10. US-10: Emergency Visitor Tracking

-Given: An emergency has been declared.

-When: The safety officer opens the emergency tracking dashboard.

-Then: The system displays active visitor and host details and generates an emergency report.
