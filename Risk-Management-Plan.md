## Objective

The Risk Management Plan aims to proactively identify, analyze, and mitigate potential risks that could impact the successful completion of the browser extension project. By systematically managing risks, the team aims to maintain project timelines, quality, and stakeholder expectations while, in turn, keeping in mind the restriction of the simulated classroom environment.

## Risk Inventory
This section outlines the key risks associated with the project and categorizes them based on potential impact on project scope, quality, timeline, or resources. Key risks for this project include:

1. **Integration Issues with PhishNet API**
   - **ID:** 1
   - **Description:** Difficulty in integrating PhishNet for real-time URL analysis. As the extension is not wholly owned by us, we are dependent on its integration capabilities and also inherit the risks associated with the 3rd party.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Conduct early integration tests with the PhishNet API to verify compatibility and functionality. Prepare an alternative API plan if issues arise. Plan includes alternative hosts for malicious URL check.

2. **Browser Compatibility and Manifest V3 Compliance**
   - **ID:** 2
   - **Description:** Ensuring full compatibility with Chrome's Manifest V3.
   - **Impact:** Medium
   - **Likelihood:** Low
   - **Mitigation:** Strict adherence to Manifest V3 documentation. Conduct thorough testing on Chrome versions 126.0.6478.253 and above.

3. **Security Vulnerabilities**
   - **ID:** 3
   - **Description:** Potential security loopholes within the extension that could expose users to risks.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Implement strict security protocols, including code reviews and penetration testing.

4. **User Privacy Concerns**
   - **ID:** 4
   - **Description:** Risk of collecting or exposing sensitive user information.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Clearly outline privacy protocols in the extension’s documentation and ensure no personal data is collected.

5. **Timeline Management and Deadlines**
   - **ID:** 5
   - **Description:** Risk of team members missing deadlines due to other academic commitments such as exams and projects.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Develop a detailed project timeline with buffer periods for critical tasks. Regularly review progress in stand-up meetings and adjust timelines as necessary. Encourage open communication about potential conflicts.

## Risk Breakdown
Below is further details and breakdown of the risks listed above and summarized into the main categories.

- **Integration Issues**: May arise from limitations in PhishNet API’s documentation or changes in API policies.
   - **Issues affected:** Core functionality, user experience
- **Browser Compatibility**: Related to compliance with Chrome’s Manifest V3 guidelines, which could affect performance.
   - **Issues affected:** Performance, user experience
- **Security Vulnerabilities**: Result from potential vulnerabilities in the extension’s design.
   - **Issues affected:** User safety, data integrity
- **User Privacy Concerns**: Due to the nature of analyzing URLs, there may be user privacy apprehensions.
   - **Issues affected:** User trust, legal compliance
- **Timeline Management and Deadlines**: Risk of team members missing deadlines due to other academic commitments.
   - **Issues affected:** Project timeline, resource allocation

## Effort Estimates
Mitigation strategies will include specific time allocations:
- **Integration Testing (PhishNet API)**: Estimated 5-7 hours.
- **Manifest V3 Compliance Review**: Estimated 3-5 hours.
- **Security Audits**: Estimated 8-10 hours per cycle.
- **Privacy Policy Development**: Estimated 2-3 hours.
- **Timeline Management**: Estimated 2-3 hours per week for progress reviews and adjustments.

## Risk Owner Assignments
Each risk is assigned to a team member for ongoing monitoring and mitigation action and is being monitored by the Scrum Master:

| **Risk**                     | **Assigned Owner**          |
|-------------------------------|-----------------------------|
| Integration Issues            | Hagar Ashton                |
| Browser Compatibility         | Moreau Raymond              |
| Security Vulnerabilities      | Sanchez Garcia Juan Pablo   |
| User Privacy Concerns         | Andreev Daniel              |
| Timeline Management           | Sinha Arunav                |

## Risk Timeline
- **Weekly Review of High-Impact Risks**: Risk updates are included in weekly sprint retrospectives.
- **Scheduled API Testing**: Bi-weekly testing to validate PhishNet API integration.
- **Quarterly Security Audits**: Conduct security audits each quarter to detect and mitigate vulnerabilities.
- **Regular Timeline Reviews**: Weekly reviews of project timelines and deadlines to ensure alignment with academic commitments.

## Dependencies and Triggers
Identified dependencies between tasks and associated triggers:

- **PhishNet API Changes:**
  - **Description:** Any changes or updates to the PhishNet API could impact the extension's functionality.
  - **Trigger:** A trigger requiring re-evaluation of API compatibility.
  - **Action:** Regularly monitor PhishNet API updates and perform integration tests to ensure continued compatibility.

- **Chrome Version Updates:**
  - **Description:** Updates to the Chrome browser could affect the extension's compliance with Manifest V3.
  - **Trigger:** Monitor Chrome updates for any compatibility changes affecting Manifest V3.
  - **Action:** Conduct thorough testing on new Chrome versions to ensure the extension remains compliant and functional.

- **Academic Calendar:**
  - **Description:** Academic deadlines and exam schedules could impact team members' availability and project timelines.
  - **Trigger:** Monitor academic deadlines and exam schedules to adjust project timelines accordingly.
  - **Action:** Develop a detailed project timeline with buffer periods for critical tasks. Regularly review progress in stand-up meetings and adjust timelines as necessary.

- **User Privacy Compliance:**
  - **Description:** Ensuring that user privacy is maintained and no personal data is stored by the extension.
  - **Trigger:** Implement privacy protocols and provide clear communication to users.
  - **Action:** 
    - Ensure that the extension does not store any personal user data.
    - Provide a disclaimer informing users that their URL requests are submitted to the PhishNet API for analysis.
    - Include a link to PhishNet's privacy policy and disclaimers, advising users to read and understand them.

### Disclaimer
- **User Data Submission:**
  - **Description:** The extension submits URLs to the PhishNet API for analysis to detect malicious activity.
  - **Action:** Display a disclaimer within the extension's UI, informing users that their URL requests are submitted to the PhishNet API.
  - **Privacy Policy:** Include a link to PhishNet's privacy policy and disclaimers, advising users to read and understand them before using the extension.

By addressing these dependencies and triggers, we ensure that the project remains on track, compliant with user privacy standards, and adaptable to any changes in external factors.

## Resolution Criteria
Each risk is considered "resolved" when:
- Integration tests confirm API compatibility.
- Browser compatibility tests yield no issues.
- Security vulnerabilities are remediated, and no high-risk issues remain.
- Privacy policies are clear, and no user data is collected without consent.
- A disclaimer page is created and accessible, informing users about any data sharing and storage practices, including links to PhishNet's privacy policy and disclaimers.
- Project timelines are met without significant delays due to academic commitments.

## Review and Approval
This Risk Management Plan will undergo a structured review and approval process to ensure thorough evaluation and validation of all identified risks. The process will involve key team members as follows:

1. **Initial Review by Scrum Master (Arunav Sinha):**
   - **Objective:** Ensure that the risk management strategies align with the overall project timeline and Agile practices.
   - **Action:** Arunav will review the plan during sprint retrospectives and provide feedback on risk mitigation strategies, ensuring they are feasible within the project’s Agile framework.

2. **Technical Validation by Main Architect (Juan Pablo Sanchez Garcia):**
   - **Objective:** Validate the technical aspects of the risk management plan, particularly those related to integration, security, and technology choices.
   - **Action:** Juan Pablo will assess the proposed mitigation strategies for technical risks and advise on the appropriate technologies and methodologies to be used.

3. **Approval by Product Owner (Daniel Andreev):**
   - **Objective:** Ensure that the risk management plan aligns with the product vision and stakeholder expectations.
   - **Action:** Daniel will review the plan to confirm that all product-related risks are adequately addressed and that the mitigation strategies support the overall product goals. Any significant changes or high-priority risks will be validated and confirmed with him.

4. **Stakeholder Presentation:**
   - **Objective:** Communicate significant changes or high-priority risks to stakeholders for their input and approval.
   - **Action:** The team will present the updated risk management plan to stakeholders during scheduled review meetings, ensuring transparency and alignment with stakeholder expectations.

5. **Ongoing Monitoring and Updates:**
   - **Objective:** Continuously monitor and update the risk management plan to reflect new risks or changes in project scope.
   - **Action:** The Scrum Master will facilitate regular reviews of the risk management plan during sprint retrospectives, ensuring that it remains current and effective.

By involving key team members in the review and approval process, we ensure that the Risk Management Plan is comprehensive, technically sound, and aligned with the product vision and stakeholder expectations.


---