# Codex Prompt — Vishal Kasotiya Profile Card Webpage

## Original Request

Build a modern, premium-looking and fully responsive personal profile card webpage for my Software Engineer profile.

My details:

- Name: Vishal Kasotiya
- Professional Role: Full Stack Software Engineer
- Experience: 3+ years
- Technical Skills: React.js, Node.js, Golang
- LinkedIn: Add a button with a placeholder URL that I can update.
- GitHub: Add a button with a placeholder URL that I can update.
- Email: kasotiyavishal221@gmail.com

Requirements:

1. Create everything in a single `index.html` file with HTML, CSS and JavaScript included.
2. Build a clean, modern and professional UI with attractive typography, subtle gradients and smooth animations.
3. Add a fully working Light/Dark mode toggle.
4. Make the layout responsive for desktop, tablet and mobile.
5. Display my name, role, experience and three technical skills.
6. Add an additional functional feature: a Copy Email button that copies my email address and displays a success notification.
7. Add functional LinkedIn and GitHub buttons.
8. Save the user's selected theme using `localStorage` so it remains selected after refreshing the page.
9. Add hover effects and smooth transitions.
10. Ensure accessibility, readable contrast and clean code.

After implementation:

- Review the complete code.
- Test all interactive features.
- Identify and fix any bugs.
- Check the mobile responsive layout.
- Explain how I can run and test the webpage locally.

Do not use any external backend. Keep the project simple and self-contained.

Design inspiration: https://avefold.vercel.app/

Keep the design sophisticated, minimal, editorial and professional. Do not make it look like a gaming dashboard or an overly futuristic template.

## 3D Profile Card Requirements

### Main 3D Profile Card

- Create a beautiful 3D profile card using CSS perspective and transform.
- Add realistic depth using multiple layered elements.
- Implement subtle mouse-follow 3D tilt interaction.
- Add dynamic lighting that follows the cursor.
- Create a premium glassmorphism effect with carefully controlled transparency.
- Add a subtle animated border or glow.
- Reset the card smoothly when the mouse leaves.
- On touch devices, avoid forced tilt and ensure usability.

### Floating 3D Elements

Create subtle floating technology elements around the profile card:

- React.js
- Node.js
- Golang
- Full Stack Developer

Use CSS transforms, keyframe animations and layered shadows. Ensure these elements don't obstruct text or buttons.

### Background Effects

- Add subtle animated gradient orbs.
- Create a soft ambient lighting effect.
- Add depth with layered background elements.
- Keep animations smooth and lightweight.

### Premium Micro-interactions

- Smooth button hover animations.
- Animated theme toggle.
- Subtle card entrance animation.
- Skill badges with interactive hover effects.
- Smooth transitions between light and dark modes.
- Elegant copy-email success notification.

### Technical Requirements

- Keep everything inside a single `index.html` file.
- Use HTML, CSS and vanilla JavaScript.
- Prefer CSS 3D transforms over heavy animation libraries.
- Use `requestAnimationFrame` for smooth pointer-driven animation if necessary.
- Respect `prefers-reduced-motion`.
- Ensure the design remains responsive across desktop, tablet and mobile.
- Maintain accessibility and readable contrast.
- Do not sacrifice performance for visual effects.

### Final Testing

Test the following:

- 3D tilt with mouse movement.
- Card reset on mouse leave.
- Mobile touch experience.
- Both light and dark themes.
- All buttons and interactions.
- Overflow, layout and animation issues.

Please inspect the existing implementation first, preserve working features and improve the actual webpage rather than creating an unrelated design.

## Visual Design Review Request

Review the webpage you created. Improve its visual design to make it look like a professional software engineer portfolio.

Improve:

- Spacing
- Typography
- Colors
- Alignment
- Responsive layout
- Animations

Keep the existing functionality working.

## Avatar Clarification

Inside the card, the avatar image is not showing properly. Check whether it should be hidden or replaced with the correct user image, and determine whether it is a webpage issue.

The existing avatar was identified as a CSS-generated placeholder illustration rather than a real user image. If using a real image, it should be integrated with an accessible `alt` attribute and responsive `object-fit: cover` styling.

## 3D Human Avatar Upgrade Request

Upgrade the existing 3D dummy human avatar inside my personal profile card.

Use my attached reference images as the primary visual inspiration, but create a complete 3D human character with realistic, visible eyes.

### 1. 3D Human Character

- Create a premium 3D human bust with head, neck and shoulders.
- Add two properly positioned, realistic but stylized human eyes.
- Include visible eyeballs, irises, pupils, eyelids and eyebrows.
- Use natural skin tones and soft facial shading.
- Keep the character minimal, elegant and professional.
- Use dark teal clothing and a subtle translucent background structure inspired by the reference.
- Avoid cartoon, emoji or exaggerated facial proportions.

### 2. Interactive Eye Tracking — Most Important

Implement natural mouse-follow eye movement:

- Both pupils should follow the mouse cursor.
- When the cursor moves left, both eyes should look left.
- When the cursor moves right, both eyes should look right.
- When the cursor moves up or down, pupils should follow vertically.
- Both eyes must move together and maintain natural alignment.
- Limit pupil movement within the eyeball boundaries.
- Use smooth interpolation rather than directly snapping pupils to the cursor.
- Add a small delay for natural human-like eye movement.
- When the mouse leaves the avatar area, eyes should smoothly return to their default forward-looking position.

### 3. Head Tracking

- Slightly rotate the head toward the cursor.
- Add subtle X-axis and Y-axis rotation.
- Keep head movement smaller and slower than eye movement.
- Prevent unnatural neck twisting.
- Smoothly reset the head when the cursor leaves.

### 4. Natural Idle Animations

- Gentle breathing animation.
- Occasional natural blinking.
- Subtle head movement.
- Soft floating animation.
- Natural eye movement during idle state.
- No continuous exaggerated movement.

### 5. Mobile Support

- Make the avatar responsive.
- On touch devices, provide subtle idle animation.
- Avoid requiring mouse interaction on mobile.
- Ensure eyes remain correctly positioned at every screen size.

### 6. Technical Implementation

- First inspect the existing avatar implementation.
- Prefer Three.js with procedural geometry if a genuine 3D face and eyes are needed.
- CSS 3D transforms can be used for supporting animations.
- Do not fake eye tracking with a static image.
- If using Three.js, implement pupil tracking with proper 3D vector calculations and constrain pupil movement.
- Use `requestAnimationFrame` efficiently.
- Handle resize and cleanup properly.
- Respect `prefers-reduced-motion`.
- Keep the existing single `index.html` requirement wherever technically practical.

### 7. Testing

Test all of the following:

1. Cursor moving left and right.
2. Cursor moving up and down.
3. Diagonal cursor movement.
4. Cursor leaving and re-entering the avatar.
5. Natural blinking.
6. Mobile responsiveness.
7. Light and dark theme compatibility.

The final result should look like a premium interactive 3D digital human whose eyes genuinely follow the user, creating a natural sense of engagement.

Do not finish with a static mockup. Implement and test the actual working interaction.

