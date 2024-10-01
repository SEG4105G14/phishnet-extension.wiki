# PROJECT CHARTER
## SEG 4105

## Table of Contents
- [PROJECT VISION](#project-vision)
- [PROJECT OBJECTIVES](#project-objectives)
- [SCOPE](#scope)
  - [In Scope](#in-scope)
  - [Out of Scope](#out-of-scope)
- [TEAM ROLES](#team-roles)
- [INITIAL RISK ASSESSMENT](#initial-risk-assessment)
- [TIMELINE/RELEASE PLAN](#timelinerelease-plan)
  - [Phase 1: Planning and Requirement Gathering](#phase-1-planning-and-requirement-gathering)
  - [Phase 2: Basic Extension Development](#phase-2-basic-extension-development)
  - [Phase 3: Advanced Features and UI/UX Enhancements](#phase-3-advanced-features-and-uiux-enhancements)
  - [Phase 4: Testing, Deployment and Documentation](#phase-4-testing-deployment-and-documentation)
- [COMMUNICATION PLAN](#communication-plan)
  - [Internal Team Communication](#internal-team-communication) 
- [TOOLS & RESOURCES](#tools--resources)
- [REFERENCES](#references)

## Web Extension for Malicious URL Detection (Chrome Manifest v3)

### PROJECT VISION
This project aims to create a browser extension that integrates with the PhishNet machine-learning model to detect malicious URLs. The extension automatically or manually scans URLs based on the user’s current browser activity. If a URL is flagged as malicious, the extension will notify the user by indicating the percentage likelihood of the URL being harmful.

![image](https://github.com/user-attachments/assets/22e07361-f651-4e04-8d87-d879ed8f3166)
__Figure 1.0 Google’s Migrate to Manifest V3 Documentation __


### PROJECT OBJECTIVES
- Build a functional browser extension that interacts with PhishNet, an ML-based model for detecting malicious URLs.
- Provide real-time feedback to users by displaying the likelihood of a URL being malicious.
- Ensure the extension is easy to use, with an intuitive user interface for manual and automatic URL scanning modes.
- Ensure performance by minimizing the impact on browser speed and overall user experience.
- Comply with Chrome Manifest v3 standards for extension development and security protocols.
- Support running on at least Chrome version 126.0.6478.253.

### SCOPE
#### In Scope:
- Development of the Chrome extension following Manifest v3 requirements.
- Running on Chrome version 126.0.6478.253.
- Integration with PhishNet’s malicious URL detection model.
- Designing the UI for user notifications and controls.
- Conducting testing and automation for performance, accuracy, and stability.
- Providing essential user documentation for installing and using the extension.
- Support uses of a USA or Canadian market.

#### Out of Scope:
- Implementation for browsers other than Chrome.
- Backward capability support.
- Advanced user management or in-depth URL analytics.
- Development beyond malicious URL detection (e.g., malware or virus detection).
- Adherence to EU, OECD, Asian, Latin American, South American, or African standards.

### TEAM ROLES
- **Moreau Raymond – Testing:** In charge of testing the extension for functionality, performance, and security, ensuring the extension meets all quality standards before deployment.
- **Hagar Ashton – Developer:** Primarily responsible for writing code, developing the core functionalities of the extension, and ensuring it works as intended with PhishNet.
- **Sanchez Garcia Juan Pablo – Automation:** Focuses on automating key processes, including testing and deployment pipelines, to streamline project development and ensure continuous integration/delivery (CI/CD).
- **Andreev Daniel – Product Owner:** Responsible for maintaining the vision and ensuring the product aligns with user needs. Will work closely with stakeholders to define and prioritize features for development.
- **Sinha Arunav – Scrum Master:** Manages the Agile process, facilitating team communication, sprint planning, and resolving potential blockers during development.

### INITIAL RISK ASSESSMENT
#### Integration Issues with PhishNet:
- **Likelihood:** Medium
- **Impact:** High
- **Mitigation:** Early testing is needed to see if the PhishNet API is easily developable, if it is not secure and if an alternative service is required.

#### Browser Compatibility:
- **Likelihood:** Low
- **Impact:** Medium
- **Mitigation:** Strict adherence to Chrome Manifest v3 guidelines and proactive testing for compatibility issues.

#### Security Vulnerabilities:
- **Likelihood:** Medium
- **Impact:** High
- **Mitigation:** Implement robust security protocols in both extension design and testing.

#### User Privacy Concerns:
- **Likelihood:** Medium
- **Impact:** High
- **Mitigation:** Clear communication in the privacy policy ensures that the extension does not collect personal user data.

### TIMELINE/RELEASE PLAN
#### Phase 1: Planning and Requirement Gathering
- Analyze PhishNet's openAPI specification.
- Design wire frames for UI portion.
- Initial project environment for the Chrome extension development.
- Design the extension's architecture.

#### Phase 2: Basic Extension Development
- Develop core functionalities: Connection to PhishNet's machine-learning model via API.
- Build the browser action UI (icon, basic popup with manual scan option)
- Initial Unit & CI/CD configuration

#### Phase 3: Advanced Features and UI/UX Enhancements
- Implement automatic scanning based on user browsing activities.
- Enhance the notification system to display the likelihood of malicious activity in a more user-friendly manner (colored alerts, percentage indicators).
- Refine the UI for better user experience, making the extension more intuitive and interactive.

#### Phase 4: Testing, Deployment and Documentation
- Unit test core functionality (e.g., API calls to PhishNet, URL detection).
- Conduct performance testing to ensure minimal impact on browsing speed.
- Automate full linting, testing and deployment of the extension.
- Write detailed user documentation (how to use the extension, its features, and options).
- Write developer documentation (code structure, APIs used, how to contribute).

### COMMUNICATION PLAN
The team will use the following channels and frequency for effective communication throughout the project lifecycle:

#### Internal Team Communication:
- **Frequent Standups:** 15-minute meetings held on Wednesdays and Fridays in-person during lab/tutorial sessions or on Discord to discuss progress, address roadblocks, and set goals.
- **Sprint Planning and Review Meetings:** Held weekly on Discord to review backlog items, plan upcoming sprints, and reflect on sprint outcomes.

### TOOLS & RESOURCES
#### Development Tools:
- **Chrome Extension API:** To create the browser extension.
- **PhishNet API:** For URL analysis and detection.
- **JavaScript/HTML/CSS:** For core development and front-end design.

#### Collaboration Platforms:
- **Jira:** For tracking tasks, sprints, and bug 
- **GitHub:** Version control and collaboration on codebase.
- **Discord:** For meetings, file sharing, and standups.

#### Testing:
- **Github actions.**
- **Puppeteer and Jest:** For automated testing of the browser.
- **Chrome DevTools:** For debugging and performance testing.

### REFERENCES
- Google. (n.d.). Migrate to Manifest V3. developer.chrome.com. [https://developer.chrome.com/docs/extensions/develop/migrate](https://developer.chrome.com/docs/extensions/develop/migrate)
- Hamou-Lhadj, A. (2024). SEG4105 - F24 - Group Project - V1. Software Project Management. University of Ottawa.