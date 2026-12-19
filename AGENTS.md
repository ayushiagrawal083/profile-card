# AGENTS.md
# Project Instructions

## 1. Project Objective

Build a polished, responsive personal developer profile webpage.

The goal is to demonstrate strong frontend fundamentals, problem-solving, attention to detail, accessibility, and the ability to translate requirements into a functional solution.

## 2. Technical Constraints

- Use HTML5, CSS3, and Vanilla JavaScript.
- Keep the complete application in one `index.html` file.
- Do not introduce React, Next.js, build tools, or unnecessary dependencies.
- Avoid external libraries unless absolutely necessary.
- Ensure the application works by opening `index.html` directly in a browser.
- Keep additional assets local to the project.

## 3. Design Direction

Create a modern, premium developer portfolio aesthetic.

- Use a clean visual hierarchy and consistent spacing.
- Choose a sophisticated and cohesive color palette.
- Support both light and dark themes.
- Include subtle transitions and interaction feedback.
- Use polished typography and carefully designed components.
- Ensure the interface looks professional on desktop, tablet, and mobile.
- Avoid excessive animations and unnecessary visual elements.
- Prioritize usability over decorative effects.

## 4. Required Features

1. Display a professional name.
2. Display a professional role or designation.
3. Include a short professional introduction.
4. Display exactly three technical skills.
5. Implement a functional light/dark theme toggle.
6. Persist the selected theme using `localStorage`.
7. Detect the operating system's preferred theme when no saved preference exists.
8. Ensure responsive behavior across mobile, tablet, and desktop.

## 5. Additional Features

### Copy Email
- Implement a functional Copy Email button.
- Use the Clipboard API where available.
- Handle clipboard permission failures gracefully.
- Provide clear success or error feedback.
- Ensure keyboard accessibility.

### Download Resume
- Implement a functional Download Resume button.
- Reference a local PDF file named `resume.pdf`.
- Use a semantic anchor element with the `download` attribute.
- Include an appropriate download icon.
- Ensure the button works on desktop and mobile.
- Do not generate a fake or empty resume.
- If the PDF is missing, do not claim the download functionality works.
- Verify the actual file exists before considering this feature complete.

### Social Links
- Include appropriate professional social links, such as GitHub and LinkedIn.
- Use meaningful accessible labels.
- Open external profiles safely in a new tab where appropriate.
- Use editable placeholder URLs until real profile links are provided.

### Availability Indicator
- Include a subtle professional availability indicator.
- Keep it visually consistent with the overall design.

## 6. Code Quality

- Use semantic HTML5 elements.
- Use CSS custom properties for reusable design tokens.
- Organize CSS into logical sections.
- Keep JavaScript modular and readable.
- Avoid unnecessary global variables.
- Use `addEventListener` instead of inline JavaScript handlers.
- Use descriptive naming conventions.
- Avoid duplicated code.
- Handle browser API failures gracefully.
- Keep the code maintainable and easy to understand.
- Avoid unnecessary complexity and premature optimization.

## 7. Accessibility

- Use appropriate ARIA attributes where necessary.
- Ensure keyboard accessibility.
- Provide visible focus indicators.
- Maintain sufficient color contrast in both themes.
- Respect `prefers-reduced-motion`.
- Ensure controls have meaningful accessible names.
- Use appropriate semantic elements for buttons and links.
- Do not rely on color alone to communicate important information.

## 8. Responsive Design

Use a mobile-first approach.

Verify the layout at:
- Mobile: 375px
- Tablet: 768px
- Desktop: 1440px

Ensure:
- No horizontal overflow.
- Text remains readable.
- Buttons remain easy to interact with.

Components resize and reposition naturally.

Spacing remains consistent across viewport sizes.

9. Testing Requirements

Verify the following:

Functionality

Theme switching works correctly.

Theme preference persists after refresh.

System theme detection works when no preference is saved.

Copy Email functionality works.

Copy Email provides appropriate feedback.

Download Resume downloads the actual PDF.

Social links navigate to the correct destinations.

Responsive Design

Mobile layout works correctly.

Tablet layout works correctly.

Desktop layout works correctly.

No horizontal overflow exists.

Quality Assurance

No JavaScript errors occur.

Interactive elements support keyboard navigation.

Focus indicators are visible.

Color contrast is appropriate.

Reduced-motion preferences are respected.

Missing files and browser API failures are handled appropriately.

10. Development Workflow

Follow this development process:

Understand and analyze the assignment requirements.

Identify mandatory features and acceptance criteria.

Plan the interface and implementation approach.

Implement the complete working solution.

Review the generated code.

Identify usability, accessibility, and functionality issues.

Improve the design without breaking existing functionality.

Test the implementation in a real browser.

Fix any discovered issues.

Provide a concise implementation and testing report.

11. Important Instructions

Do not claim a feature has been tested unless it has actually been tested.

Do not sacrifice functionality for visual appearance.

Do not add unnecessary features or dependencies.

Do not fabricate personal information, social links, or resume content.

Preserve all assignment requirements during improvements.

Explain important technical decisions when requested.

Distinguish actual browser testing from static code inspection.

Keep the implementation simple, maintainable, and production-conscious.

Final Goal

Deliver a professional, visually polished, fully functional, and responsive developer profile webpage that satisfies every AveFold assignment requirement and demonstrates good frontend engineering practices.