# Lab 3: Microsoft 365 End-User Support (Outlook & Teams)

![Outlook](https://img.shields.io/badge/Microsoft%20Outlook-0078D4?logo=microsoftoutlook&logoColor=white)
![Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?logo=microsoftteams&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows%2011-0078D4?logo=windows11&logoColor=white)
![Help Desk](https://img.shields.io/badge/Focus-End--User%20Support-2E7D32)

## Objective

Practice the Outlook and Microsoft Teams tasks that Help Desk and IT Support staff are asked about every day: organizing email, setting up signatures, scheduling and joining meetings, checking audio/video devices, and using in-meeting chat and screen sharing.

## Environment and Tools

| Item | Details |
|---|---|
| Operating system | Windows 11 |
| Applications | New Outlook for Windows, Microsoft Teams |
| Account | An existing personal user account in a practice environment |
| Lab identity | Fictional "Alex Carter / IT Support \| Help Desk" persona with a `lab.example` address |

> **Scope:** This lab covers **end-user application support**. It does not include Microsoft 365 admin center work, licensing, mailbox provisioning or tenant administration.

---

## Part 1: Outlook Configuration

### 1.1 Create a folder for lab mail
Right-clicked the mailbox and chose **Create new folder** to make a **Lab Notifications** folder.

![Create folder](Screenshots/01-Outlook-Folder-Creation.png)

### 1.2 Inbox rule setup
Created a rule named **Lab Notification** under **Settings → Mail → Rules**:
- **Condition:** Subject includes `LAB`
- **Action:** Move to the **Lab Notifications** folder
- **Option:** Stop processing more rules

![Rule configuration](Screenshots/02-Outlook-Rule-Configuration.png)

### 1.3 Rule test result
Sent a test email with the subject **"Lab - Outlook Rule Test"**. The rule moved it straight into **Lab Notifications** instead of leaving it in the Inbox.

![Rule test](Screenshots/03-Outlook-Rule-Test.png)

### 1.4 Email signature
Created a professional signature under **Settings → Accounts → Signatures**, then opened a new message to check that it appeared.

| Signature editor | Signature in a new message |
|---|---|
| ![Signature](Screenshots/04-Outlook-Email-Signature.png) | ![Signature in message](Screenshots/05-Outlook-Signature-in-New-Message.png) |

---

## Part 2: Teams Messaging and Meeting Setup

### 2.1 Chat message test
Sent a one-to-one chat message to a contact to confirm that Teams messaging works.

![Teams chat](Screenshots/06-Teams-Chat-Message-Test.png)

### 2.2 Schedule a meeting
Created **Lab 3 - Teams Meeting Test** (Saturday, 7:00–7:30 PM) with a description, and opened the **Share meeting invite** option that lets you send the join link to attendees.

![Meeting invite](Screenshots/07-Teams-Meeting-Invite.png)

### 2.3 Calendar verification
Confirmed the meeting was saved to the Teams calendar with a **Join** button.

![Calendar](Screenshots/08-Teams-Meeting-Saved-to-Calendar.png)

### 2.4 Pre-join audio/video device checks
Before joining, checked the device settings on the pre-join screen:
- Camera: **off**
- Audio: **Computer audio**
- Microphone: **Microphone Array (Intel Smart Sound)**
- Speakers: **Realtek Audio**

This is the screen to walk a user through when they report "nobody can hear me" or "I can't hear anyone."

![Pre-join](Screenshots/09-Teams-Meeting-PreJoin-Settings.png)

### 2.5 Join the meeting
Joined the meeting and confirmed the meeting controls loaded (Mic, Camera, Share, React, Chat, People, Record, Leave). *"Waiting for others to join"* is expected, because no other attendee was invited for this test.

![Joined](Screenshots/10-Teams-Meeting-Joined.png)

---

## Part 3: Teams Collaboration Features

### 3.1 In-meeting chat
Sent **"LAB 3 - Testing Teams in-meeting chat functionality."** in the meeting chat panel.

![Meeting chat](Screenshots/11-Teams-In-Meeting-Chat-Test.png)

### 3.2 Share an application window
Shared a single application window (Notepad) instead of the whole screen. The red border Teams draws around the window shows exactly what attendees can see. Sharing one window instead of the full desktop keeps notifications and private content from being exposed.

![Window sharing](Screenshots/12-Teams-Window-Sharing-Test.png)

### 3.3 Participant panel
Opened the **People** panel. It shows who is in the meeting, their role (Organizer) and mic status, and has a **Share invite** button.

![Participants](Screenshots/13-Teams-Participant-Panel.png)

---

## Skills Demonstrated

- **Email organization:** creating folders and Inbox rules with conditions and actions
- **Rule testing:** checking that a rule fires on a real message
- **Signature setup:** building and checking a professional email signature
- **Teams messaging:** one-to-one chat and in-meeting chat
- **Meeting scheduling:** creating, saving and sharing a Teams meeting invite
- **Audio/video troubleshooting:** checking camera, microphone and speaker selection before joining
- **Screen sharing:** sharing a single app window safely and using the participant panel

## Common Help Desk Tickets This Lab Prepares Me For

| User says... | Where to look |
|---|---|
| "My emails keep disappearing from my inbox" | Check Outlook **Rules** for a rule moving or deleting messages |
| "How do I add a signature?" | **Settings → Accounts → Signatures** |
| "People can't hear me in Teams" | Pre-join screen or **Device settings**: check the mic selection and mute toggle |
| "I don't want everyone to see my whole screen" | Share a **Window** instead of the **Screen** |
| "How do I invite someone to my meeting?" | **Share meeting invite** or **People → Share invite** |

## Outcome

I set up and tested Outlook email organization and a signature, then scheduled, joined and tested a Teams meeting, including device checks, chat, window sharing and the participant panel. This README reports only what the screenshots show.

---

> **Disclaimer:** Personal practice lab. The lab identity (Alex Carter, `lab.example`) is fictional, and personal email addresses have been blurred in the screenshots.
