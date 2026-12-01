# career-launch-project
CMPE 131 Term Project - FALL 26
CareerLaunch - Career Preparation & Progress tracker for CS/SWE/DS students.

## Run it
1. Change directory to the */cmpe131-starter-ready* folder by entering in the terminal:  

    ```bash 
    cd cmpe131-starter-ready
     ```

2. Install **Node.js (LTS)**.

3. In the folder *.../cmpe131-starter-ready*:

   ```bash
   npm install
   npm start
   ```

3. Open in a browser:

   - http://localhost:3000



-----------------
FOLDER STRUCTURE 
----------------
This shows a basic ROUGH format of the folders and files in the project with a brief ideas of what it MAY be used for. They can be subject to change or reorangized as needed. Devs may create or delete files or folders as needed. 
It is recommended to update README.md on current structure.

~~~bash
career-launch-project/
│
├── README.md                       # Main GitHub project documentation
│
│
└── cmpe131-starter-ready/            # provided by professor
    │
    ├── public/                     # PRESENTATION / UI LAYER
    │   │                           
    │   │
    │   ├── index.html              # Homepage (starter-folder provided)
    │   ├── create.html             # Create TimelineTask form ( starter-folder provided)
    │   ├── edit.html               # Edit TimelineTask form  (starter-folder provided)
    │   ├── timeline.html           # TimelineTask list and status controls
    │   ├── dashboard.html          # Dashboard Page
    │   ├── questions.html          # Coding questions organized by topic
    │   ├── careerResources.html    # Career Resources page
    │   ├── login.html              # Login page
    │   │
    │   ├── css/
    │   │   └── styles.css          # Shared page styling
    │   │
    │   └── js/
    │       ├── timeline.js         # TimelineTask browser actions and API calls
    │       ├── dashboard.js        # Display Timeline and progress summaries
    │       └── questions.js        # Question Map and completion controls
    │
    ├── routes/                     # APPLICATION LAYER — EXPRESS ROUTES
    │   │                           
    │   ├── timelineRoutes.js       # TimelineTask GET/POST/PUT/DELETE
    │   └── progressRoutes.js       # QuestionProgress GET/Update
    │
    ├── services/                   # APPLICATION / BUSINESS LOGIC
    │   │                          
    │   ├── timelineService.js      # Task validation, ownership, status rules
    │   └── progressService.js      # Progress validation and business rules
    │
    ├── repositories/               # DATA ACCESS / PERSISTENCE LAYER
    │   │                           
    │   ├── timelineRepository.js   # TimelineTask SQLite CRUD queries
    │   └── progressRepository.js   # QuestionProgress SQLite queries
    │
    ├── tests/                      # DEVELOPER / AUTOMATED TESTS
    │   │                           # Developers + QA (Cindy)
    │   ├── timeline.test.js        # TimelineTask tests
    │   └── progress.test.js        # QuestionProgress tests
    │
    ├── db.js                       # DATABASE LAYER — SQLite setup  (starter-folder provided)
    ├── database.sqlite             # Generated local SQLite database
    │
    ├── server.js                   # Express server entry point  (starter-folder provided)
    ├── package.json                # Node.js dependencies and npm scripts
    ├── package-lock.json           # Locked dependency versions
    ├── README.md                   # Application setup/run instructions
    ├── .gitignore                  # Optional application-specific Git rules
    │
    └── node_modules/               # Installed npm packages (DO NOT COMMIT)
~~~
