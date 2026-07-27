# Frontend
This is a Vue.js with pinia and vue-router frontend. This repo is using playwright for e2e testing and 

## Procedures
- All UI development should be accessible, please ensure that all components are accessible to users with disabilities.
- All UI development should be mobile responsive and work for both desktop and mobile devices.
- npm v26.x is installed with nvm, use this version for development and any necessary node tasks
- The backend api base url is set in VITE_API_URL in .env file.
- Prefer native JavaScript APIs over third-party libraries when possible.
- For css prefer rem spacing to px.
- Single-card pages, such as log in and follow-on authenticated views, should sit below the navbar with standard page padding. Do not vertically center a lone card in the viewport.
- Use the Playwright Skill as needed for frontend testing and implementation
- Always stop the vite dev server when finished
