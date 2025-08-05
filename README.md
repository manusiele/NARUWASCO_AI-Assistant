NARUWASCO AI Assistant

A lightweight, client-side chatbot for NARUWASCO (Nakuru Rural Water and Sanitation Company), designed to assist users with queries about water and sanitation services in Nakuru County. Built with HTML, CSS, and JavaScript, it features a responsive floating chat bubble and secure, predefined responses for common inquiries.
Features

Interactive Chat Bubble: A floating 💬 button toggles a chat window for user queries.
Responsive Design: Adapts to mobile screens (90% width on devices ≤400px).
Predefined Responses: Handles 30+ queries about billing, contacts, services, and issues.
Security: Sanitizes input to prevent XSS attacks and rejects suspicious content like <script> tags.
Real-Time Interaction: Supports Enter key and Send button for quick messaging.
Exit Handling: Closes the chat window on "bye" or "exit" commands.
Styling: Modern dark-themed bubble (#0054A6) with a clean chat window.

Demo
(TBD: Add a screenshot or GIF of the chatbot in action)
Installation
Prerequisites

A modern web browser (Chrome, Firefox, Edge, etc.)
No backend or external dependencies required—runs entirely client-side

Setup

Clone the repository:
git clone https://github.com/manusiele/NARUWASCO_AI-Assistant.git
cd NARUWASCO_AI-Assistant


Host the files:

Use a local server (e.g., npx http-server) or any web server (Apache, Nginx).
Alternatively, open index.html directly in a browser for testing.


Integrate into a website:

Copy the HTML, CSS, and JavaScript code into your project’s <body> tag.
Ensure the code is placed where the chat bubble should appear.



Project Structure
NARUWASCO_AI-Assistant/
├── index.html       # Contains the chatbot HTML, CSS, and JavaScript
└── README.md        # This file

Usage

Click the chat bubble (💬) in the bottom-right corner to open the chat window.
Type a query (e.g., "pay bill," "contact," "leak") and press Enter or click Send.
Receive instant responses for common NARUWASCO queries.
Type "bye" or "exit" to close the chat window.

Example Queries

Billing: "How do I pay my bill?" → "Pay your bill with M-Pesa Paybill 111444 or at Co-op Bank or Equity Bank."
Contact: "What's your phone number?" → "Give us a ring at +254 774 389 372 or drop an email to info@naruwasco.co.ke."
Services: "What areas do you cover?" → "We cover Nakuru County, excluding Nakuru Town and Naivasha."
Issues: "I have a leak!" → "Oh no, a leak? Report it right away by calling +254 774 389 372."

Code Details

HTML:
Floating chat bubble and chat window with a close button (✕).
Chat area for message display and an input area with a text field and Send button.


CSS:
Dark blue (#0054A6) chat bubble with a circular design.
Responsive chat window (300px wide, 400px max height) with a scrollable chat area.
User messages (right-aligned, light blue) and bot messages (left-aligned, gray).


JavaScript:
responses object with 30+ predefined query-response pairs.
sanitizeInput: Escapes < and > to prevent XSS attacks.
isSuspiciousInput: Detects <script> tags for additional security.
getResponse: Matches user input to keywords (e.g., "bill," "contact") with priority handling.
Event listeners for Enter key and Send button.
Auto-scrolls chat area to the latest message.



Security

Input Validation: Limits input to 100 characters and checks for script tags.
Sanitization: Converts user input to plain text to prevent injection attacks.
Client-Side Logic: Eliminates server-side vulnerabilities by running entirely in the browser.

Customization

Add Responses: Update the responses object in the JavaScript to include new keywords and replies.
Styling: Modify CSS properties (e.g., colors, sizes) in the <style> section.
Integration: Embed into any HTML page by including the provided code snippet.

Future Enhancements

Add a Flask backend for dynamic responses or API integration.
Support multilingual responses (e.g., Swahili).
Include animations for smoother message transitions.
Log user queries for analytics (with user consent).

Contributing

Fork the repository.
Create a feature branch (git checkout -b feature-name).
Commit changes (git commit -m 'Add feature').
Push to the branch (git push origin feature-name).
Open a Pull Request.

Credits

Developer: Manu Siele
Organization: NARUWASCO (Nakuru Rural Water and Sanitation Company)
Technologies: HTML, CSS, JavaScript

License
This project is licensed under the MIT License - see the LICENSE file for details.
Links

GitHub Repository
NARUWASCO Website (TBD)
Report Issues
