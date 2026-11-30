# FIVE — Demo Experience

FIVE is a fictional, static, mobile-friendly social matching concept. **Everything is a demo.** It does not create accounts, contact other people, send real notifications, book venues, or integrate with a server.

## How to try it

Serve this directory using GitHub Pages or a local static web server. Open the homepage and choose **Log in to the demo**. The built-in fictional account shows **John Doe** and **demo123** for illustration; there is no authentication or real password. Answer five questions, use **Previous question** to navigate backward, view five ranked fictional profiles, open an example conversation, and send messages to receive scripted responses. Accept on both simulated sides to demonstrate mutual consent. You can also see a fictional date-idea screen.

## Demo settings

**Demo settings** includes a reminder-preview toggle and a reset button. Reminder previews appear *inside the web page only* at the 12-hour, 1-hour, and 15-minute thresholds while the page is open. There are no browser/device notifications, push messages, or background reminders.

Quiz answers, fictional chat messages and demo settings are saved only to this browser's localStorage. Incomplete chats expire after 24 hours, checked using the device clock while the app is active; completed simulated connections remain on that device until reset. Choose **Reset demo data** to clear the demonstration and sign out. Signing out does not delete local data; resetting does. This is not production security, authentication, dating, or messaging software.

## Manual review checklist

1. Check mobile and desktop layouts and navigation.
2. Log in as John Doe, answer the first question, advance and go back, then finish the five questions.
3. Verify five fictional matches, open chat, send a simulated message, and try both consent buttons.
4. Toggle demo reminders and verify no browser permission prompt is shown.
5. Verify fictional activity examples and the footer demo disclaimer.
6. Reset demo data and verify login, quiz, and chat return to their initial states.

No automated browser test suite is included in this static repository.
