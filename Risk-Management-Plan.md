# Risk Management Plan

## Objective

The purpose of the Risk Management Plan is to proactively identify, analyze, and mitigate potential risks that could impact the successful completion of the browser extension project. By systematically managing risks, the team aims to maintain project timelines, quality, and stakeholder expectations. While in turn keeping in mind teh restrction of the simulated classroom enviroemnt.

## Risk Inventory
This section outlines the key risks associated with the project and categorizes them based on potential impact on project scope, quality, timeline, or resources. Key risks for this project include:

1. **Integration Issues with PhishNet API**
   - **id:** 
   - **Description:** Difficulty in integrating PhishNet for real-time URL analysis. As the extention is not wholy owned by us we depedant on its intergation capabilities and we also inherit the risks assoted with the 3rd party.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Conduct early integration tests with the PhishNet API to verify compatibility and functionality. Prepare an alternative API plan if issues arise. Plan inclues alternative hosts for malusious url check.

2. **Browser Compatibility and Manifest V3 Compliance**
   - **id:** 
   - **Description:** Ensuring full compatibility with Chrome's Manifest V3.
   - **Impact:** Medium
   - **Likelihood:** Low
   - **Mitigation:** Strict adherence to Manifest V3 documentation. Conduct thorough testing on Chrome versions 126.0.6478.253 and above.

3. **Security Vulnerabilities**
   - **id:** 
   - **Description:** Potential security loopholes within the extension that could expose users to risks.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Implement strict security protocols, including code reviews and penetration testing.

4. **User Privacy Concerns**
   - **id:** 
   - **Description:** Risk of collecting or exposing sensitive user information.
   - **Impact:** High
   - **Likelihood:** Medium
   - **Mitigation:** Clearly outline privacy protocols in the extension’s documentation and ensure no personal data is collected.

## Risk Breakdown
Below is further details and breakdown of teh risks listed about and summerized into the main categories.

- **Integration Issues**: May arise from limitations in PhishNet API’s documentation or changes in API policies.
   - **Issues affected:** 
- **Browser Compatibility**: Related to compliance with Chrome’s Manifest V3 guidelines, which could affect performance.
   - **Issues affected:** 
- **Security Vulnerabilities**: Result from potential vulnerabilities in the extension’s design.
   - **Issues affected:** 
- **User Privacy Concerns**: Due to the nature of analyzing URLs, there may be user privacy apprehensions.
   - **Issues affected:** 

## Effort Estimates
Mitigation strategies will include specific time allocations:
- **Integration Testing (PhishNet API)**: Estimated 5-7 hours.
- **Manifest V3 Compliance Review**: Estimated 3-5 hours.
- **Security Audits**: Estimated 8-10 hours per cycle.
- **Privacy Policy Development**: Estimated 2-3 hours.

## Risk Owner Assignments
Each risk is assigned to a team member for ongoing monitoring and mitigation action:

| **Risk**                     | **Assigned Owner**          |
|-------------------------------|-----------------------------|
| Integration Issues            | Hagar Ashton                |
| Browser Compatibility         | Moreau Raymond              |
| Security Vulnerabilities      | Sanchez Garcia Juan Pablo   |
| User Privacy Concerns         | Andreev Daniel              |

## Risk Timeline
- **Weekly Review of High-Impact Risks**: Risk updates are included in weekly sprint retrospectives.
- **Scheduled API Testing**: Bi-weekly testing to validate PhishNet API integration.
- **Quarterly Security Audits**: Conduct security audits each quarter to detect and mitigate vulnerabilities.

## Dependencies and Triggers
Identified dependencies between tasks and associated triggers:
- **PhishNet API Changes**: A trigger requiring re-evaluation of API compatibility.
- **Chrome Version Updates**: Monitor Chrome updates for any compatibility changes affecting Manifest V3.

## Resolution Criteria
Each risk is considered "resolved" when:
- Integration tests confirm API compatibility.
- Browser compatibility tests yield no issues.
- Security vulnerabilities are remediated, and no high-risk issues remain.
- Privacy policies are clear, and no user data is collected without consent.

## Review and Approval
This Risk Management Plan will be reviewed and approved by the Product Owner and team during sprint retrospectives. Significant changes or high-priority risks will be presented to stakeholders for approval.

--- 
