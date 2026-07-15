1. DOCUMENT INFORMATION



| Field          | Value                        |

| -------------  | ---------------------------- |

| Document Name  | Test Plan                    |

| Project        | MediFlow EHR                 |

| Release        | 2.3.0                        |

| Version        | 1.0                          |

| Prepared By    | Nivedita Shetty (QA Analyst) |

| Reviewed By    | QA Lead                      |

| Approved By    | Product Owner                |

| Document Status| Approved                     |

| Date           | 06 June 2026                 |





2\. PURPOSE:



The purpose of this Test Plan is to define the testing strategy, scope, approach, resources, and activities required to validate the Patient Management features included in MediFlow EHR Release 2.3. The objective is to ensure that the application satisfies the approved functional, business, security, and non-functional requirements before release. This document serves as the roadmap for planning, executing, and tracking testing activities throughout the Software Testing Life Cycle (STLC).



3\. SCOPE:



In Scope

* User Authentication
* Patient Registration
* Mandatory Field Validation
* Optional Field Validation
* Patient ID Generation
* Patient Search
* Edit Patient Demographic Information
* Audit Logging
* Authorization
* Session Management



Out of Scope

* Billing
* Insurance Claims
* Clinical Notes
* Prescriptions
* Laboratory Orders
* Reporting
* Messaging
* Performance Testing
* Load Testing
* Stress Testing
* Accessibility Testing
* Penetration Testing



4\. REFERENCES:



* Requirements Document v1.1
* Requirements Review Report
* Requirements Clarification Log
* Requirements Traceability Matrix (RTM)



5\. TEST APPROACH:



Testing for MediFlow EHR Release 2.3 will be performed using a risk-based approach to verify that the Patient Management functionality meets the approved business, functional, security, and non-functional requirements.



The following testing activities are included within the scope of this release:



Functional Testing – Verify application behavior against approved requirements.

Exploratory Testing – Identify unexpected defects, usability issues, and edge cases through unscripted testing.

Integration Testing – Verify interaction between application components and the backend database.

SQL Validation – Validate database updates, patient records, and audit log entries using SQL queries.

Security Testing – Verify authentication, authorization, session management, audit logging, and selected OWASP Top 10 scenarios.

Regression Testing – Verify that previously tested functionality continues to work after defect fixes or application changes.



The following testing activities are out of scope for this release:



Performance Testing

Load Testing

Stress Testing

Accessibility Testing

Penetration Testing



6\. TEST ENVIRONMENT:



| Item             | Details                                                                                           |

| ---------------- | ------------------------------------------------------------------------------------------------- |

| Application      | OpenEMR                                                                                           |

| Deployment       | Docker Desktop                                                                                    |

| Environment      | Local Test Environment                                                                            |

| Database         | MariaDB                                                                                           |

| Operating System | Windows 11                                                                                        |

| Browser          | Google Chrome (Latest Stable Version)                                                             |

| IDE              | Visual Studio Code                                                                                |

| Version Control  | Git \& GitHub                                                                                      |

| SQL Client       | DBeaver                                                                          |





7\. TEST DATA:



Testing will be performed using representative healthcare test data designed to validate both expected workflows and edge cases.



Test data will include:



* Valid patient registration data
* Invalid patient registration data
* Boundary value test data
* Duplicate patient scenarios
* Role-based user accounts
* SQL validation records
* Audit log verification data



Detailed test data will be maintained separately in the project resources.



8\. ROLES AND RESPONSIBILITIES:



| Role          | Responsibilities                                                                                                                                                                                  | ---------------------------------------------------------------------------------------------------------------|

| Product Owner | Defines business requirements, clarifies requirements, accepts business risk, and approves              

&#x20;               | release decisions.                                                                             |                            

| QA Analyst    | Reviews requirements, prepares the RTM, creates the Test Plan, designs and executes test cases,     

&#x20;               | validates data using SQL, logs defects, performs regression testing, and prepares the Test 

&#x20;               | Summary Report.                                                                                |

| Developer     | Implements functionality, fixes defects, performs unit testing, and supports defect 

&#x20;               | investigation.                                                                                 |                                                                                                            

| QA Lead       | Reviews QA deliverables, provides testing guidance, and approves the testing approach.                                                                                                                     





9\. ENTRY CRITERIA:



Testing may begin when all of the following conditions have been met:

* Requirements Document has been reviewed and approved.
* Requirements Review and Clarification activities are complete.
* Requirements Traceability Matrix (RTM) has been completed.
* Test Plan has been reviewed and approved.
* Test environment is available and stable.
* Test data has been prepared.
* Application build has been deployed successfully.
* Smoke testing has passed.



10\. EXIT CRITERIA:



Testing will be considered complete when:

* All planned test cases have been executed.
* All Critical and High severity defects have been resolved and verified.
* Remaining Medium and Low severity defects have been reviewed, documented, and accepted by the Product Owner where applicable.
* Regression testing has been completed successfully.
* Test Summary Report has been prepared.
* QA recommends the release based on the testing results.



11\. RISKS:

| Risk                                     | Mitigation                                                       |

| ---------------------------------------- | ---------------------------------------------------------------- |

| Requirements may change during testing.  | Update RTM, Test Cases, and regression scope.                    |

| Test environment may become unavailable. | Coordinate with the development team to restore the environment. |

| Incomplete or inaccurate test data.      | Prepare representative test data before execution.               |

| High-priority defects may delay testing. | Re-prioritize testing and communicate impacts to stakeholders.   |



12\. ASSUMPTIONS:

* Approved requirements are available.
* Test environment remains stable during testing.
* Database access is available.
* Required user accounts are available.
* Test data is available before execution begins.



13\. DELIVERABLES:



* Requirements Review Report
* Requirements Clarification Log
* Requirements Traceability Matrix (RTM)
* Test Plan
* Manual Test Cases
* SQL Validation Scripts
* Defect Reports
* Regression Test Results
* Test Summary Report





14\. APPROVAL:



| Role        | Name                         |

| ----------- | ---------------------------- |

| Prepared By | Nivedita Shetty (QA Analyst) |

| Reviewed By | QA Lead                      |

| Approved By | Product Owner                |







