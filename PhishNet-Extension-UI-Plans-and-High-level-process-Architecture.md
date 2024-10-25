

---

# PhishNet Extension UI Plans and High level process Architecture 

## Overview

PhishNet is a Chrome browser extension that provides real-time detection of malicious URLs, adding a layer of security for users while browsing. By leveraging a third-party API, PhishNet analyzes each URL and flags sites that may be harmful, offering a simple, responsive experience for safe browsing.

## System Architecture

![image](https://github.com/user-attachments/assets/47dbed6b-323a-4e23-a8d4-15fc8e9850c8)


### High-Level Flow

This flow diagram includes one primary actor, the user, and four key sections that describe the interaction between the user, browser, website, PhishNet plug-in, and secure service.

1. **User Interaction**:
   - The user begins by navigating websites within the Chrome browser.
   - When a new website is accessed, the PhishNet extension automatically initiates a URL analysis.

2. **Browser & Open Loop State**:
   - Within the browser, the PhishNet extension first checks the user’s authentication status.
   - If the user is not logged in, an “open loop” is created, where the user remains in the browser but cannot access PhishNet functionalities. Here, the extension prompts the user to log in to proceed with URL analysis.

3. **Website Interaction**:
   - Once the user logs in successfully, PhishNet is activated.
   - The extension then captures the website's URL and prepares it for a security analysis by the plug-in and secure backend services.

4. **PhishNet Plug-In & Secure Service Activation**:
   - The PhishNet plug-in securely sends the URL to the third-party API for malicious URL detection.
   - At the same time, the secure service validates the login credentials and maintains real-time communication with the third-party API to request URL analysis and handle responses.

5. **URL Analysis Results Display**:
   - The third-party API returns the results of the URL check.
   - Within the browser, an in-browser notification displays the analysis outcome. If flagged as malicious, the extension provides users with options: they can view more “Details” for additional information or select “Done” to close the notification.



### Sequence Diagram Overview

The flow involves four main components:
- **Browser**: Where the user interacts with PhishNet.
- **Website**: The site being checked by the extension.
- **Plug-In (PhishNet)**: The Chrome extension conducting real-time URL analysis.
- **Secure Service**: Handles login authentication and third-party API requests.

Each time a URL is visited, the browser sends the information to the PhishNet plug-in. After successful user authentication, PhishNet sends the URL to the third-party API and receives the analysis results, which are then displayed to the user.

---

## Dependencies

- **Chrome Browser**: The extension requires Chrome or any Chromium-based browser for compatibility.
- **Third-Party Malicious URL Detection API**: Core functionality depends on an external API to assess URLs and return a risk evaluation.
- **Secure Authentication Service (Ziataldel)**: Users must authenticate for secure plugin access and to ensure compliance with API rate limits.
- **Backend Web Server**: Manages authentication, API requests, and secure communications between the extension and the third-party API.

---

## User Interface (UI) Commentary

![image (4)](https://github.com/user-attachments/assets/0a3f34f2-bc22-48c5-bc17-6d2162442242)


Here’s the updated UI Commentary section with added context:

---

## User Interface (UI) Commentary

The PhishNet UI is designed as a simple and user-friendly Chrome extension interface, guiding users through authentication, URL analysis, and results in a clear and structured flow. Here’s a breakdown of each page and its functionality:

### Login and Authentication Flow
- **Chrome Extension Access**: Users initiate PhishNet by clicking on the Chrome extension icon, which opens the login interface.
- **Login Page**: Only authenticated users can access PhishNet’s analysis features. This step ensures secure API usage and maintains user privacy.
- **Confirmation Prompt**: After logging in, users see a message: "You are in! Please press activate," allowing them to start URL analysis at their discretion.

### Results

![image (1)](https://github.com/user-attachments/assets/41d46edc-e1ff-4711-95cf-3fa538940ca3)
 
- **Results Tab**: The Pricing Plans page is included as a placeholder for potential future subscription models. It outlines potential pricing options, but for now, the extension remains free.

### URL Analysis - In Progress & Results Pages
- **In Progress Page**: When a URL is being analyzed, an "In Progress" screen with a loading indicator appears, letting users know the analysis is active.
- **Results Page**: Once the URL analysis completes, a summary is displayed. Users can choose to view "Details" to dive into the analysis or select "Done" to close the alert.
  - **Theme Options**: The Results page supports both light and dark mode, adapting to system settings for a seamless experience.

### FAQ Section
- **Frequently Asked Questions**: The FAQ section answers common questions about PhishNet’s functionality, security, and behavior. This provides quick support, allowing users to better understand the extension's operations.


The PhishNet extension UI aligns with standard Chrome extension design, making it intuitive for users to access features such as login, URL scanning, results display, and the FAQ page, all within a familiar plugin format.
![image (2)](https://github.com/user-attachments/assets/36057fe0-40b5-498a-b541-5fbc6c861f5c)


---

## Conclusion

PhishNet is crafted to empower users with a secure browsing experience, flagging potentially harmful sites to prevent unwanted risks. The extension’s intuitive UI and robust backend prioritize user safety, control, and transparency. Future updates may include advanced features, as indicated on the Pricing page, but the extension’s primary focus remains on safe browsing for all users.

--- 

