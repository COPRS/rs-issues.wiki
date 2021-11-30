**User Story Generic Definition of Done  (DoD) for a  SPRINT => Definition of Ready for IVV Team**

Code committed in GIT with right tag or Analysis/Trade Off documentation up-to-date in reference-system-documentation repository
* Code is compliant with coding rules  (SONAR Report as evidence of the delivery of the Sprint)
* Unit tests & Continuous integration performed  - Test results available - Structural Test coverage reported by SONAR
* Functional acceptance criteria in user story are checked and PASSED :  limitations, restrictions of use, known bugs (with identifiers) possible documentation impacts
* Related COTS list (+ version & license) updated if necessary  (where ? in the release note ?) 
* Logs compliant to LOG Interface Control Document
* Traces compliant to TRACE interface Control Document
* Delivery/Installation compliant with the Non-Functional Requirements 

Once the IVV Team has started, they will create some bugs… 

Bug Generic Definition of Ready (DoR) 
* The affect version in which the bug has been found is mentioned
* The context and environment of the bug is detailed
* The description of the bug is clear and unambiguous
* The procedure (steps) to reproduce the bug is clearly detailed
* The failed tests is linked to the bug : failed result % expected result
* The tested User Story / features is linked to the bug
* Logs are attached if available 
* A data set attached if available


Bug Generic Definition of Done (DoD)
* the modification implemented (the solution to fix the bug) is described in the bug.
* Unit tests & Continuous integration performed  - Test results available - Structural Test coverage reported by SONAR
* Code committed in GIT with right tag or Analysis/Trade Off documentation up-to-date in reference-system-documentation repository
* Code is compliant with coding rules  (SONAR Report as evidence)
* Acceptance criteria of the related User story are checked and Passed

**Notes**

In addition we will have to manage the following reminder from the Customer : “For each component of the Reference System Software, the contributor shall retrieve the "dev environment" thanks to a README file describing the set-up of the component to contribute”.
Today each component already provides a POME file.
This README & POME file should be in the DOD of each component delivery. 
Please give me your feedbacks.

**Remark from Gregory** 

It is interesting to add as part of the DoD: the disk usage. As of today, our deliverables are mostly PODs with associated CPU/RAM limits. As we changed the way we access filesystems in Reference System, it should be a good idea to also include a disk usage footprint when delivering software. The idea is the same as for CPU/RAM: optimize the resource usage to what’s required. 