# Portfolio

<div>Hi, I'm Clare - Full-stack web developer.</div>

</br>
<p>My work focuses on creating accessible, scalable, and maintainable solutions using React, Typescript and Next.js. Across the projects featured here, you'll find examples of component-driven frontend development, API design and integration, authentication, data modelling, validation strategies, and robust backend architecture built with PHP, Laravel and PostgreSQL to create engaging full stack applications.</p>

</br>
<p>This portfolio highlights a selection of projects that demonstrate both my frontend expertise and growing full stack capabilities.</p>

</br>

<h1>Featured projects</h1>

</br>
<h2>Chirper - Full stack social media application</h2>

<p>Chirper is a full-stack web application inspired by social media platforms, allowing users to register, log in and create, view, edit and delete short-form posts (Chirps). The application uses a decoupled architecture, with a Next.js frontend communicating with a separate Laravel REST API backend. It incorporates session-based authentication, database-driven CRUD functionality, server-side rendering and interactive client-side features, with a strong emphasis on responsive design, accessibility, validation and user experience.</p>

</br>
<img src="./assets/chirper.gif" width="450" alt="Example of Chirper social media application">
</br>

<h3>Project repository links:</h3> 
<p>Frontend: https://github.com/NorthernWolf22/chirper-fe.git</p>
<p>Backend: https://github.com/NorthernWolf22/chirper-be.git</p>

<h3>Tech stack:</h3>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?logo=framer&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?logo=neon&logoColor=black)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

<h3>Frontend skills demonstrated:</h3> 
<ul>
  <li><p><strong>App Router and Dynamic Routing - </strong>Implemented file-system routing, dynamic Chirp pages and nested edit routes using the Next.js App Router.</p></li> 
  <li><p><strong>Server and Client Components - </strong>Used Server Components for server-side data fetching and rendering, alongside Client Components for interactive features and browser-side functionality.</p></li> 
  <li><p><strong>REST API Integration - </strong>Integrated the Laravel backend using asynchronous fetch requests, handling API responses, authentication and CRUD operations.</p></li> 
  <li><p><strong>Authentication State Management - </strong>Implemented React Context to manage and share authenticated user information and authentication methods throughout the application.</p></li> 
  <li><p><strong>Cookie-Based Authentication - </strong>Integrated Laravel Sanctum session authentication, including CSRF cookie retrieval and secure credential handling for state-changing requests.</p></li> 
  <li><p><strong>Form Handling and Validation - </strong>Developed controlled forms with Zod schemas for runtime validation, field-specific error feedback and TypeScript type inference.</p></li> 
  <li><p><strong>Error and Loading States - </strong>Implemented global and route-specific error boundaries, loading interfaces and contextual not-found pages to handle different application states.</p></li> 
  <li><p><strong>Pagination - </strong>Implemented paginated Chirp feeds with numbered navigation, including handling invalid page requests.</p></li> 
  <li><p><strong>Accessibility - </strong>Incorporated keyboard navigation, focus management, focus trapping, focus restoration and appropriate accessibility attributes across interactive components. Accessible colour contrasting and semantic markup are used throughout and all forms provide accessible feedback for unsuccessful submissions.</p></li> 
  <li><p><strong>Animations and Transitions - </strong>Used Motion to introduce animations, image transitions and staggered Chirp feed animations.</p></li> 
  <li><p><strong>Responsive Design - </strong>Created responsive layouts and navigation, adapting the interface for desktop and mobile devices.</p></li>
</ul>

<h3>Backend skills demonstrated</h3>
<ul>
  <li><p><strong>RESTful API Development - </strong>Designed and implemented API endpoints for user registration, login, logout and Chirp CRUD operations.</p></li>
  <li><p><strong>Session-Based Authentication - </strong>Integrated Laravel Sanctum to provide cookie-based authentication, session management and protection for authenticated API endpoints.</p></li>
  <li><p><strong>CSRF and CORS Configuration - </strong>Configured stateful API requests, CSRF protection and cross-origin resource sharing to support secure communication with the separate Next.js frontend.</p></li>
  <li><p><strong>Eloquent ORM - </strong>Used Laravel's Eloquent ORM to retrieve, create, update and delete database records.</p></li>
  <li><p><strong>Database Relationships - </strong>Implemented one-to-many relationships between users and Chirps, ensuring each Chirp is associated with its author.</p></li>
  <li><p><strong>Database Migrations - </strong>Defined database schemas, foreign key constraints and cascading deletes using Laravel migrations.</p></li>
  <li><p><strong>Request Validation - </strong>Implemented server-side validation for authentication and Chirp requests, returning structured validation errors and appropriate HTTP status codes.</p></li>
  <li><p><strong>Authorisation and Policies - </strong>Used Laravel policies and Gate authorisation to ensure users can only edit or delete their own Chirps.</p></li>
  <li><p><strong>API Resources - </strong>Created Laravel API resources to transform Eloquent models into structured JSON responses and control the data exposed to the frontend.</p></li>
  <li><p><strong>Pagination and Eager Loading - </strong>Implemented paginated Chirp collections and eager loading of associated user data to reduce unnecessary database queries.</p></li>
  <li><p><strong>HTTP Responses and Error Handling - </strong>Handled successful requests, validation failures, unauthorised access and missing resources using appropriate JSON responses and HTTP status codes.</p></li>
</ul>

<!-- <h2>Task manager</h2>

<p>This repository contains a full-stack task management application built with Next.js, React and TypeScript, with a Node.js and Express REST API backed by PostgreSQL via Prisma ORM and Neon. The application features user registration, JWT authentication and secure, user-specific task management through a responsive, component-based UI. It demonstrates type-safe API integration, Zod form validation, reusable React components, and structured backend architecture with protected routes, middleware and consistent error handling.</p>

</br>
<img src="./assets/task-manager.gif" width="450" alt="Example of task manager registration">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/task-manager.git</p>

<h3>Tech stack:</h3>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?logo=neon&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

<h3>Skills demonstrated:</h3> 
<ul>
  <li>Built a task management application using Next.js, React, TypeScript, Node.js, Express and PostgreSQL, with a separate frontend and backend</li>
  <li>Developed configurable React components, including a shared authentication form for registration and login, using typed props, callback functions and controlled inputs</li>
  <li>Implemented user registration and login with password hashing and JWT authentication, using protected API routes and middleware to restrict task access to the authenticated user</li>
  <li>Developed an Express REST API for task creation, retrieval, updating and deletion, integrating frontend requests with backend controllers and database operations</li>
  <li>Used TypeScript types, discriminated unions, type narrowing and utility types to model form data, component props, application state and validation errors across the frontend and backend</li>
  <li>Implemented Zod schemas for form validation, with inferred TypeScript types, runtime validation and field-specific error handling</li>
  <li>Designed a PostgreSQL database schema using Prisma ORM, with primary and foreign keys, relationships, unique constraints and Prisma-generated TypeScript types</li>
  <li>Built form fields using semantic HTML, appropriate ARIA attributes, colour contrast considerations and clear validation and submission feedback</li>
  <li>Implemented dynamic routes, client-side navigation with `Link`, page metadata and custom not-found handling</li>
</ul> -->

</br>
</br>

<h2>Sequoia landing page</h2>

<p>Sequoia is a Next.js landing page for a fictional B2B marketing agency, built to showcase modern frontend practices with Tailwind CSS v4 and dynamic Motion animations. Its React components follow a modular, reusable architecture, with data served from a PostgreSQL database via Prisma for fully dynamic content. TypeScript provides strong type safety throughout, and the interface is designed with accessibility in mind, including semantic HTML, responsive layouts, clear contrast, and full keyboard support.</p>

</br>
<img src="./assets/Sequoia-landing-page.gif" width="450" alt="Example of Sequoia landing page">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/Sequoia.git</p>

<h3>Tech stack:</h3>

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?logo=framer&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

<h3>Skills demonstrated:</h3> 
<ul>
  <li>Next.js with typescript full stack landing page</li>
  <li>Prisma, a type-safe object relational mapper which maps TypeScript models to PostgreSQL tables</li>
  <li>Dynamic animations using Motion (formally framer motion)</li>
  <li>Design‑system thinking translated from Figma to code</li>
  <li>Professional layout composition using a grid system</li>
  <li>Responsive, modular, scalable UI architecture</li>
  <li>Uses modern Tailwind (version 4) utility framework</li>
  <li>Effective defensive UI design / resiliant rendering techniques</li>
</ul>

</br>
</br>

<h2>NCOA example Website</h2>

<p>NCOA is a fictional full‑stack sports club website built with Next.js and TypeScript, showcasing modern UI patterns, accessibility, and scalable component architecture. All site data is stored in a PostgreSQL database and accessed through Prisma ORM, enabling dynamic content rendering across multiple pages. The project uses Zod for both client‑ and server‑side validation, ensuring safe, structured data before it reaches the database. A modular React component system, atomic spacing scale, and strong TypeScript typing support maintainability, consistency, and long‑term scalability. Accessibility is integrated throughout, with semantic HTML, responsive layouts, keyboard support, clear validation feedback, and appropriate colour contrast.</p>

</br>
<img src="./assets/archery-club-website.gif" width="450" alt="Example of NCOA website">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/NCOA-website.git</p>

<h3>Tech stack:</h3>

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)
![BEM](https://img.shields.io/badge/BEM-000000?logo=buffer&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)


<h3>Skills demonstrated:</h3> 
<ul>
  <li>Next.js and typescript full stack website</li>
  <li>Dynamic routing using an id parameter</li>
  <li>Server side API route handling</li>
  <li>Client and server components</li>
  <li>Zod validation client and server side</li>
  <li>Prisma, a type-safe object relational mapper which maps TypeScript models to PostgreSQL tables</li>
  <li>Design‑system thinking translated from Figma to code</li>
  <li>Professional layout composition using a grid system</li>
  <li>Responsive, modular, scalable UI architecture</li>
  <li>Clean SCSS structure utilising primitive and semantic variables and BEM methodology</li>
  <li>Effective defensive UI design / resiliant rendering techniques</li>
</ul>

</br>
</br>

<h2>Leaf - example e-commerce website</h2>
<p>A fully‑designed and engineered multi‑page website for a fictional houseplant retailer, built to demonstrate modular UI architecture, design‑system thinking, and scalable front‑end engineering. This project is based on a detailed Figma design system and implemented using React, Vite, SCSS (BEM), and React Router v6.</p>

</br>
<img src="./assets/homepage.gif" width="450" alt="Leaf homepage">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/Leaf-example-website</p>

<h3>Tech stack:</h3>

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)
![BEM](https://img.shields.io/badge/BEM-000000?logo=buffer&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![JSON Server](https://img.shields.io/badge/JSON--Server-333333?logo=nodedotjs&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)


<h3>Skills demonstrated:</h3> 
<ul>
  <li>Design‑system thinking translated from Figma to code</li>
  <li>Professional layout composition using a grid system</li>
  <li>Realistic multi‑page routing with dynamic data</li>
  <li>Modular, scalable UI architecture</li>
  <li>Clean SCSS structure utilising primitive and semantic variables and BEM methodology</li>
  <li>API integration using react router loaders and fetch</li>
  <li>Effective error handling</li>
</ul>

</br>
</br>

<!-- <h2>Example React / Typescript form</h2>

<p>I have developed a responsive React and TypeScript CRUD application using a modular structure with reusable components and state management. Custom type aliases, prop type aliases, function parameter and event type checks ensure application wide type safety.</p>

</br>
<img src="./assets/example-react-ts-form.gif" width="450" alt="Example react typescript app">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/Example-react-ts-form</p>

<h3>Tech stack:</h3>

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-CC6699?logo=sass&logoColor=white)
![BEM](https://img.shields.io/badge/BEM-000000?logo=buffer&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)



<h3>Skills demonstrated:</h3> 
<ul>
  <li>Modular, scalable component based UI architecture</li>
  <li>Developed a React and TypeScript CRUD application using strongly typed components and state management</li>
  <li>Created custom TypeScript type aliases and reusable prop types to enforce type safety across the application.</li>
  <li>Implemented typed React event handling (ChangeEvent, SubmitEvent) and callback props.</li>
  <li>Used generic types with React Hooks (useState< Student[]>) to manage strongly typed collections.</li>
  <li>Built reusable form and button components by extending native React HTML attribute types.</li>
  <li>Applied TypeScript features including type inference, intersection types, optional properties, typed arrays, function typing and compile-time prop validation</li>
  <li>Implemented dynamic list rendering, state updates, filtering, form handling and UUID-based record creation.</li>
  <li>Clean SCSS structure utilising primitive and semantic variables and BEM methodology</li>
  <li>Accessibility considerations such as colour contrast and form label to input association</li>
</ul>

</br>
</br>

<h2>Wordle game</h2>

<p>This project is a Wordle-inspired word guessing game built with React and Vite. The application retrieves a random five-letter word from a local API and challenges users to guess it within six attempts with colour-coded feedback. State management is handled using React Hooks, with a custom hook encapsulating the game's core logic. The application also demonstrates asynchronous data fetching, component-based architecture, event handling, conditional rendering, and reusable UI design patterns.</p>

</br>
<img src="./assets/wordle-gameplay.gif" width="450" alt="Example of wordle gameplay">
</br>

<h3>Project repository link:</h3> 
<p>https://github.com/NorthernWolf22/wordle.git</p>

<h3>Tech stack:</h3>

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)


<h3>Skills demonstrated:</h3> 
<ul>
  <li><p>React & Vite application development.</p></li>
  <li><p>Custom Hooks and state management with React.</p></li>
  <li><p>Component-based architecture and reusable UI design.</p></li>
  <li><p>Asynchronous API integration using the Fetch API.</p></li>
  <li><p>Keyboard event handling and DOM event listener management.</p></li>
  <li><p>Conditional rendering and dynamic user feedback.</p></li>
  <li><p>Game logic implementation and input validation.</p></li>
</ul> -->