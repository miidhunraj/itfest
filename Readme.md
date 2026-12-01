# BATTLEAX 3.0 — Round Suggestion Form

A themed, responsive web form created for **BATTLEAX 3.0**, inspired by the survival-game atmosphere of *Alice in Borderland*. It allows participants to submit new round concepts, event ideas, gameplay improvements, and rule-change suggestions to the organizing team.

## About the Project

Every game needs a new rule. This website provides a dedicated platform for participants to share their ideas and help shape the challenges of BATTLEAX 3.0.

The form collects player details, proposed round information, gameplay concepts, required skills, player format, and additional suggestions. Submissions are sent to a Google Apps Script Web App endpoint for processing.

## Features

- **Player Information:** Collects participant name and class/semester.
- **Round Proposals:** Allows participants to specify an event or round and suggest a round name.
- **Suggestion Categories:** Supports new round ideas, existing-round improvements, new event ideas, and rule-change suggestions.
- **Detailed Concept Submission:** Collects explanations and proposed round-conduct instructions.
- **Skill Selection:** Includes Logic, Coding, Communication, Teamwork, Creativity, and Strategy.
- **Player Format:** Supports individual and team-based rounds, including suggested team size.
- **Additional Comments:** Provides space for participants to share further details.
- **Form Validation:** Checks required fields before submission.
- **Submission Feedback:** Displays a success screen after a successful response.
- **Responsive Design:** Adapts to mobile and desktop screens.
- **Custom Branding:** Uses a dark, red, and gold visual theme with playing-card suit elements.

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and form elements |
| CSS3 | Styling, layout, animations, and responsiveness |
| JavaScript | Form validation and submission handling |
| Google Apps Script | Form submission endpoint |
| Google Fonts | Typography |

### Typography

- Bebas Neue
- Oswald
- JetBrains Mono

## Design

The interface follows a dark, game-inspired visual style:

- Black backgrounds and dark panels
- Deep red accents
- Gold highlights
- Playing-card suit symbols
- Custom form sections and interactive selection fields

The visual direction reflects the competitive and survival-game atmosphere of BATTLEAX 3.0.

## Form Submission Workflow

1. A participant opens the suggestion form.
2. They enter their personal and academic details.
3. They select the event or round and suggestion category.
4. They describe their concept and how the round should work.
5. They select the skills involved and player format.
6. They submit the completed form.
7. JavaScript validates the required fields.
8. The form sends the submission as JSON to a Google Apps Script Web App endpoint.
9. If the endpoint returns a successful response, the website displays the confirmation screen.

## Project Structure

```text
battleax-suggestion-form/
│
├── index.html
│
└── icons/
    ├── favicon.ico
    ├── favicon-32x32.png
    ├── android-chrome-192x192.png
    ├── apple-touch-icon.png
    └── site.webmanifest
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/miidhunraj/battleax-suggestion-form.git
```

### 2. Navigate to the Project

```bash
cd battleax-suggestion-form
```

### 3. Run the Website

Open `index.html` in your browser.

You can also use the VS Code Live Server extension for local development.

## Backend Configuration

The website uses a Google Apps Script Web App URL to process form submissions.

In `index.html`, locate:

```javascript
const SCRIPT_URL = "YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL";
```

Replace the placeholder with your deployed Google Apps Script Web App URL.

The website sends the following information:

- Full name
- Class / Semester
- Event or round
- Suggested round name
- Suggestion type
- Idea description
- Round-conduct instructions
- Selected skills
- Player format
- Suggested team size
- Reason for suitability
- Additional comments
- Submission timestamp

**Note:** Successful submission depends on the Google Apps Script endpoint being deployed and configured correctly.

## Deployment

This is a static frontend website and can be hosted using services such as:

- GitHub Pages
- Netlify
- Cloudflare Pages

Make sure the Google Apps Script endpoint is configured before using the live form.

## Project Purpose

The project was developed to make collecting and organizing participant suggestions easier for BATTLEAX 3.0. It gives students an accessible way to contribute creative ideas and propose new challenges for the event.

---

**BATTLEAX 3.0**  
Department of Computer Applications · Srinivas University ICIS

*Every game needs a new rule. Make yours count.*
