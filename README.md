 Front-end Team README

 

This README is specifically prepared for the **Front-end team** working on the Shipping Project. Your responsibility is to convert the UI/UX designs into functional, high-quality interfaces and integrate them smoothly with the back-end API.

 Your Role in the Project

The Front-end team is responsible for:

* Implementing all UI/UX designs accurately
* Building responsive and clean user interfaces
* Calling and integrating with the API endpoints
* Handling data display, forms, validation, and user interactions
* Communicating clearly about any missing API requirements

You work closely with:

 UI/UX Team (to receive final designs)
Back-end/API Team** (to connect your pages to real data)
Project Management** (for timeline and task updates)

 Repository Structure

This repository contains only the **Front-end part** of the shipping system.

Expected structure:

shipping-frontend/
│
├── src/
│   ├── pages/
│   ├── components/
│   ├── services/   ← API calls
│   ├── assets/
│   └── utils/
│
├── public/
├── package.json
└── README.md


 Integration with API

All communication between the front-end and back-end happens through HTTP Requests

Example flow:

User fills a shipment form
 The front-end sends a POST request to:
  /api/shipments
 The back-end saves data and returns a response
 The front-end updates the UI based on the result


A separate file called  API-SPEC.md  will be shared. It contains:

 All endpoints
 Methods (GET, POST, PUT, DELETE)
 Request body examples
 Response JSON formats

You must follow the API documentation exactly to avoid integration issues.

Branch Strategy for Front-end Team

Work ONLY on your assigned branch.


Rules:

No one commits to `main` directly
Work in your branch
Create Pull Request to `dev`
 After approval, PM or lead merges to `main`

Weekly Tasks & Updates

Every front-end member must send a weekly update that includes:

* What pages/components you completed
* What API calls you implemented
* Any UI issues or missing designs
* Any API problems you found

This helps the entire team stay synchronized.

 Contribution Rules for Front-end Team

* Follow the official UI/UX designs strictly
* No changing colors, buttons, or layouts without designer approval
* Write clean and consistent code
* Use clear naming conventions
* Test your pages before sending a pull request

Tools & Technologies (Front-end)

The front-end stack may include:


Framework                           Next.js (React) with SSR support 
 Programming Language     TypeScript                       
 Design                                   TailwindCSS                      
 SEO Optimization                   Built-in SSR support             


Make sure the required dependencies are installed using:


npm install



## Final Deliverables from Front-end

The front-end team must deliver:

* Complete implementation of all screens
* API integration for all features
* Error handling + loading states
* Responsive layout
* Clean folder structure
* Final test with back-end team


## Contact & Support

For questions, issues, or unclear API details, contact:


Work professionally, communicate clearly, and keep the project organized.
