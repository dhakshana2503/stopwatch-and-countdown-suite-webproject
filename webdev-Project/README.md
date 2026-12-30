# Stopwatch and Countdown Suite

> Web Development Individual Project | Batch 2025–28

## Live Demo

- **Netlify:** [Paste your Timer Suite Netlify URL]
- **Vercel:** [Paste your Timer Suite Vercel URL]

## Problem Statement

Students and individuals often need separate applications to measure elapsed time, set countdowns and manage work and rest sessions. Switching between different timer applications can be inconvenient.

The Stopwatch and Countdown Suite combines three essential timer tools into one web application, helping users manage their time efficiently.

## Features

-  Stopwatch with Start, Pause, Resume and Reset options
-  Record and display lap times
-  Calculate fastest, slowest and average lap times
-  Export lap data as a CSV file
-  Countdown timer with hours, minutes and seconds
-  Quick countdown presets
-  Create, save, reuse and delete custom presets
-  Alarm when the countdown finishes
-  Interval timer with work and rest sessions
-  Configure the number of rounds
-  Automatically switch between work and rest sessions
-  Save labelled timer sessions
-  View previous session history
-  Projector mode for a larger timer display
-  Keyboard shortcuts
-  Responsive design for different screen sizes
-  Save settings, presets and session history using Local Storage

## Tech Stack

- **HTML5** – Structure of the web application
- **CSS3** – Styling, layouts, Grid, Flexbox and responsive design
- **JavaScript (ES6)** – Timer functionality and user interactions
- **Local Storage** – Saving settings, presets and session history
- **Visual Studio Code** – Development environment
- **Google Chrome / Microsoft Edge** – Browser testing

## Screenshots

### Home Page
![Home Page](assets/images/home.png)

### Stopwatch
![Stopwatch](assets/images/stopwatch.png)

### Countdown Timer
![Countdown Timer](assets/images/countdown.png)

### Interval Timer
![Interval Timer](assets/images/interval.png)

### Projector Mode
![Projector Mode](assets/images/projector.png)

### Mobile View
![Mobile View](assets/images/mobile.png)

## Folder Structure

```text
webdev-project/
│
├── index.html
│
├── pages/
│   ├── stopwatch.html
│   ├── countdown.html
│   └── interval.html
│
├── css/
│   ├── style.css
│   └── responsive.css
│
├── js/
│   ├── app.js
│   ├── storage.js
│   └── ui.js
│
├── assets/
│   └── images/
│       ├── home.png
│       ├── stopwatch.png
│       ├── countdown.png
│       ├── interval.png
│       ├── projector.png
│       └── mobile.png
│
├── docs/
│
├── data/
│   └── seed.json
│
├── README.md
├── .gitignore
├── netlify.toml
└── vercel.json
```

## How to Run Locally

1. Clone the project repository:

   ```bash
   git clone <your-github-repository-url>
   ```

2. Open the downloaded project folder in Visual Studio Code.
3. Install the Live Server extension in VS Code.
4. Right-click on `index.html`.
5. Select **Open with Live Server**.
6. The application will open in your default web browser.

## API Used

This project does not use any external API.

- JavaScript handles all timer calculations and operations.
- Browser Local Storage saves timer settings, custom presets and session history.
- No API authentication or rate limits are required.

## Known Limitations

- Data is stored in the browser's Local Storage and is not automatically synced across devices.
- Saved data may be lost if browser storage is cleared.
- Alarm sounds depend on browser audio permissions and settings.
- The application does not currently support user accounts or cloud-based data storage.

## AI Tool Usage Declaration

AI tools were used as learning and development assistance during the project.

- **Tool Used:** ChatGPT
- **Areas of Assistance:** Understanding JavaScript concepts, debugging errors, improving code structure and receiving suggestions for responsive design.
- **Developer Contribution:** The code was reviewed, tested, modified and integrated into the application. The final implementation and changes were checked to ensure the features worked correctly.

## Acknowledgements

- **MDN Web Docs** – HTML, CSS and JavaScript documentation.
- **W3Schools** – Web development learning references.
- **Visual Studio Code** – Development environment.
- **Netlify** – Application hosting platform.
- **Vercel** – Application hosting platform.

We acknowledge the learning resources and tools that supported the development of this project.