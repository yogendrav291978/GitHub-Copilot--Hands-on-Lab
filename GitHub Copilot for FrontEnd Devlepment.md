# Hands-on Lab: Build a Responsive Login Form with Validation Using GitHub Copilot

| Course | Duration | Level | Approach |
|---|---:|---|---|
| GitHub Copilot for Developers | 75–90 minutes | Beginner to Intermediate | Instructor-led demonstration followed by hands-on pair coding |

## Lab scenario

You are a front-end developer building a modern, responsive login page for an employee portal. In this lab, you will use GitHub Copilot to generate and improve the interface, add client-side validation, build an equivalent React component, and review AI-generated code.

> **Security reminder:** This lab demonstrates client-side form validation, not real authentication. Do not send credentials to a server, log them, or store passwords. Production applications require secure server-side validation, identity integration, and appropriate session management.

## Learning objectives

By completing this lab, you will be able to:

- Generate semantic, accessible HTML forms with GitHub Copilot.
- Create responsive layouts using custom CSS or Bootstrap.
- Generate and improve JavaScript form validation.
- Build interactive React components with Copilot assistance.
- Use GitHub Copilot CLI for command-line development assistance.
- Use PowerShell to automate development tasks.
- Review, test, and improve AI-generated code.

## Lab agenda

| Part | Activity | Time |
|---|---|---:|
| 1 | Environment setup | 10 minutes |
| 2 | Generate the login form | 15 minutes |
| 3 | Create a responsive layout | 15 minutes |
| 4 | Implement JavaScript validation | 15 minutes |
| 5 | Pair coding with PowerShell and Copilot CLI | 10 minutes |
| 6 | Build a React login component | 15 minutes |
| 7 | Testing and code review | 10 minutes |
|  | **Core activities total** | **90 minutes** |

The final challenge (5–10 minutes) and instructor debrief (3–5 minutes) are additional activities if run after the core agenda; include them in the schedule as time allows.

## Part 1: Environment setup (10 minutes)

### Prerequisites

- Visual Studio Code
- GitHub account with Copilot access
- GitHub Copilot extension
- GitHub Copilot Chat extension, where applicable
- Node.js and npm
- PowerShell
- GitHub CLI, if using CLI-based Copilot workflows

### Step 1: Create the project folder

Open PowerShell in VS Code and run:

```powershell
mkdir Copilot-Login-Lab
cd Copilot-Login-Lab

New-Item index.html -ItemType File
New-Item style.css -ItemType File
New-Item script.js -ItemType File

code .
```

Expected project structure:

```text
Copilot-Login-Lab/
├── index.html
├── style.css
└── script.js
```

### Step 2: Open GitHub Copilot Chat

1. Open GitHub Copilot Chat in VS Code.
2. Select Agent mode if available.
3. Confirm Copilot can access the project files.
4. Generate the application incrementally, reviewing each change.

## Part 2: Generate the login form using Copilot (15 minutes)

### Activity 1: Generate the HTML form structure

Open `index.html` and ask Copilot Chat:

> Create a modern employee portal login page using HTML5. Include an email input, password input, Remember Me checkbox, Forgot Password link, and Login button. Use semantic HTML, accessible labels, and proper form structure. Link external style.css and script.js files. Do not implement authentication.

The generated form should include:

- Email input
- Password input
- Remember Me checkbox
- Forgot Password link
- Login button

Then ask Copilot:

> Improve the generated HTML by adding appropriate input attributes, autocomplete support, required fields, and accessibility improvements.

**Checkpoint:** Open `index.html` in a browser and verify the form elements appear correctly.

## Part 3: Create a responsive layout (15 minutes)

### Activity 2: Generate responsive CSS

Open `style.css` and ask Copilot:

> Generate modern CSS for the employee login page. Center the login card vertically and horizontally. Use a professional blue-and-white theme, rounded corners, subtle shadows, and responsive styling for mobile, tablet, and desktop screens. Use Flexbox and media queries.

The page should have a centered login card, responsive input fields, mobile-friendly layout, consistent spacing, and professional styling.

### Activity 3: Use Bootstrap

Ask Copilot:

> Refactor the login page using Bootstrap 5. Use Bootstrap form controls, grid utilities, responsive spacing, and a centered card layout. Preserve accessibility and existing functionality.

Compare the custom CSS approach with Bootstrap:

- Which approach required less code?
- How did Copilot generate responsive classes?
- What changes were required to improve the generated design?

**Checkpoint:** Use browser developer tools to test the page at widths of 375 px, 768 px, and 1440 px.

## Part 4: Implement JavaScript form validation (15 minutes)

### Activity 4: Generate validation logic

Open `script.js` and ask Copilot:

> Write JavaScript to validate the employee login form. Validate that the email address is correctly formatted and the password contains at least eight characters. Display user-friendly inline error messages. Prevent submission when validation fails. Display a demo success message when validation passes. Do not send credentials to a server or store passwords.

Expected behavior:

| Test scenario | Expected result |
|---|---|
| Empty email | Show required-field error |
| Invalid email format | Show invalid-email error |
| Empty password | Show required-field error |
| Password shorter than 8 characters | Show password-length error |
| Valid email and password | Show demo validation-success message |

### Activity 5: Improve validation with Copilot

Ask Copilot:

> Refactor the validation code into reusable functions. Add real-time validation on input or blur, clear errors when corrected, and use accessible error messages. Ensure the form works with keyboard navigation.

Optional learner challenge: ask Copilot to add a Show/Hide Password toggle, password length indicator, loading indicator for a simulated login, and disabled submit button during the simulated operation.

**Checkpoint:** Execute all five validation scenarios and confirm the behavior.

## Part 5: Pair coding with PowerShell and GitHub Copilot CLI (10 minutes)

### Activity 6: Use PowerShell with Copilot

Ask Copilot Chat:

> Generate a PowerShell script that checks whether index.html, style.css, and script.js exist in the current directory. Display a success message for each file found and a warning for each missing file.

Review the generated script for correctness and safety before executing it.

### GitHub Copilot CLI activity

For environments with the supported GitHub Copilot CLI installed, launch it with:

```powershell
copilot
```

Example prompt in the interactive CLI:

> Review the structure of this login form project and suggest improvements for accessibility, responsiveness, and JavaScript validation. Do not modify files without asking.

> **Note:** The standalone GitHub Copilot CLI and older `gh copilot` extension workflows differ. This lab assumes the newer interactive `copilot` command is installed and authenticated.

### Pair coding exercise

Work in pairs and switch roles after five minutes:

| Developer | Responsibility |
|---|---|
| A | Use Copilot to improve the PowerShell file-validation script and explain the generated commands. |
| B | Review the script for correctness and safety, execute it, and verify the output. |

## Part 6: Build a React login component (15 minutes)

### Activity 7: Convert the login form to React

Create a separate React project using Vite:

```powershell
npm create vite@latest react-login -- --template react
cd react-login
npm install
npm run dev
```

Open the React project in VS Code and ask Copilot:

> Create a responsive React LoginForm component using functional components and hooks. Include email, password, Remember Me, Show Password, inline validation, and a submit button. Use useState for form state and validation errors. Implement accessible labels and error messages. Do not connect to a real authentication service.

Look for these React concepts in the generated code:

- Functional components
- `useState` hooks
- Event handlers
- Controlled inputs
- Conditional rendering
- Form validation

### Activity 8: Improve the React component

Ask Copilot:

> Refactor the LoginForm component to accept a configurable title and an onSubmit prop. Extract reusable input components where appropriate. Explain how props, state, and event handlers work together.

Optional learner challenge: implement a reusable `FormInput` component, password visibility toggle, inline validation, and responsive styling.

**Checkpoint:** Confirm the React application runs and validation behaves as expected.

## Part 7: Testing and code review (10 minutes)

### Activity 9: Review AI-generated code

Open Copilot Chat and ask:

> Review the login form implementation for accessibility, responsive design, validation correctness, maintainability, and security. Identify potential bugs and suggest improvements. Do not implement changes until I review your recommendations.

### Learner checklist

- [ ] Login form renders correctly.
- [ ] Form is responsive on mobile.
- [ ] Form is responsive on desktop.
- [ ] Email validation works.
- [ ] Password validation works.
- [ ] Show/Hide Password works.
- [ ] Accessible labels are present.
- [ ] React state updates correctly.
- [ ] No credentials are logged or stored.
- [ ] Copilot-generated code has been reviewed.

## Final challenge: Extend the application (5–10 minutes)

Choose one enhancement and implement it using GitHub Copilot.

| Level | Challenge |
|---|---|
| Beginner | Add a Show/Hide Password feature. |
| Intermediate | Add real-time form validation. |
| Intermediate | Create a reusable React input component. |
| Advanced | Add automated validation tests. |
| Advanced | Implement a light/dark theme toggle. |

Suggested Copilot prompt:

> Act as my pair programmer. Help me implement [selected feature] in the login application. First explain your approach, then generate the required changes. Keep the implementation accessible, responsive, and maintainable.

## Instructor debrief (3–5 minutes)

Discuss:

- How did GitHub Copilot accelerate HTML form creation?
- How did Copilot help generate responsive CSS?
- What advantages did React hooks provide?
- How did PowerShell and Copilot CLI support development?
- Why should developers review AI-generated code?

### Key takeaway

GitHub Copilot is more than a code-completion tool. It can help developers generate UI components, implement validation, improve responsive layouts, automate development tasks, and review code. Developers remain responsible for validating correctness, accessibility, and security.

## Lab deliverables

By the end of the session, each learner should have:

- An HTML/CSS login form with responsive styling.
- JavaScript validation for email and password.
- A PowerShell script for project-file verification.
- A React login component using hooks, props, and event handlers.
- Test results demonstrating successful and unsuccessful validation scenarios.

This lab progresses from basic AI-assisted code generation to interactive React development, command-line assistance, pair programming, and responsible code review.