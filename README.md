A DOM Manipulation Project using HTML, CSS and JavaScript

# Student Manager App (With Modal + Auto ID)

## Module
Web Development – Software Development

## Instructor
Githinji Kamau

---

# 📌 Project Overview

This project assesses understanding of core web development building blocks:

- HTML structure
- CSS styling and animations
- JavaScript DOM manipulation
- Arrays
- Objects
- Event handling
- Dynamic rendering
- Modal creation and control
- Input validation
- Automatic ID generation

This is not just about functionality.  
It is about understanding logic, structure, and state management.

---

# 🎯 Objective

Build a Student Manager web application where:

- Students are added through a modal popup
- Each student is assigned a **unique 6-digit ID automatically**
- Student data is stored in an array of objects
- Students are dynamically rendered on the page
- Students can be removed
- Inputs are validated properly

---

# 🧱 Project Structure

Your repository must contain:

```
student-manager-app/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

No frameworks allowed.  
No libraries allowed.  
Vanilla HTML, CSS, JavaScript only.

---

# 📋 Functional Requirements

---

## 1️⃣ HTML Requirements

Your page must include:

- A main heading
- A button labeled: **Add Student**
- A section/div where student cards will be displayed
- A modal structure that contains:
  - Student Name input
  - Student Age input
  - Submit button
  - Close button (X)
  - Error message area

The modal must be hidden by default.

You are NOT allowed to use `alert()` for validation.

---

## 2️⃣ CSS Requirements

You must:

- Style the page cleanly and professionally
- Design the modal properly:
  - Centered on screen
  - Dark overlay background
  - Smooth animation when opening
- Add hover effects on student cards
- Use proper spacing, padding and layout
- Ensure layout is visually organized

### Required CSS Concepts

You must use:

- `transition`
- `:hover`
- `position`
- `display` or `visibility`
- `@keyframes` animation (fade or slide effect for modal)

If animations are missing, marks will be deducted.

---

## 3️⃣ JavaScript Requirements

---

### A. Modal Control

- Open modal when "Add Student" button is clicked
- Close modal when:
  - Close button is clicked
  - (Bonus) Clicking outside the modal
  - (Bonus) Pressing ESC key

---

### B. Student Object Structure

Each student must be stored as an object inside an array.

Example structure:

```js
{
  id: "123456",
  name: "John",
  age: 20
}
```

---

### C. Automatic 6-Digit Student ID

Each student must receive a unique 6-digit ID automatically.

Requirements:

- Must be generated using JavaScript
- Must always be 6 digits
- Must not be typed by the user
- Must be displayed on the student card
- Must be stored in the object

Example logic idea:

- Use `Math.random()`
- Ensure number is between 100000 and 999999
- Convert to string if needed

If IDs are not auto-generated, the project is incomplete.

---

### D. Student Creation Logic

When submit button is clicked:

1. Get input values using DOM selection
2. Validate:
   - If fields are empty → show error
   - If age is not a number → show error
3. Generate 6-digit student ID
4. Create student object
5. Push object into array
6. Clear input fields
7. Close modal
8. Re-render students on the page

---

### E. Rendering Requirements

- Students must display as styled cards
- Each card must show:
  - Student ID
  - Student Name
  - Student Age
  - Remove button

Remove button must:

- Remove student from array
- Use `.splice()`
- Update UI immediately

You must use:

- An array to store students
- A loop to render students
- `.push()`
- `.splice()`

Re-rendering must clear container first before re-displaying students.

---

# 🧠 Conceptual Questions (Student Must Explain)

Be prepared to explain clearly:

1. What is an object?
2. Why do we use an array here?
3. Why must we loop when rendering students?
4. What is DOM manipulation?
5. Why do we clear the container before re-rendering?
6. How does the 6-digit ID generation work?
7. Why is the ID stored inside the object?
8. What is the purpose of `@keyframes` in CSS?
9. What does `addEventListener()` do?

If explanations are weak, understanding is weak.

---

# 📊 Marking Scheme (100 Marks)

HTML Structure – 15  
CSS Layout & Design – 15  
CSS Animation (@keyframes) – 10  
Modal Functionality – 15  
Automatic 6-Digit ID Generation – 10  
JavaScript Logic – 15  
Array & Object Usage – 10  
Dynamic Rendering – 5  
Code Organization & Cleanliness – 5  

Total – 100 Marks

---

# ⭐ Bonus (Optional)

- Prevent duplicate student names
- Prevent duplicate IDs
- Display total number of students
- Add edit functionality inside modal
- Add search/filter feature
- Close modal when pressing ESC key

---

# 🚫 Rules

- No copying from tutorials
- No frameworks
- No AI code generation
- You must understand every line written
- Code must be clean and readable
- Proper indentation required

---

# 🏁 Submission Requirements

- Push complete project to GitHub
- Ensure repository is public
- Code must run without console errors
- Instructor will test:
  - Functionality
  - ID generation
  - Modal behavior
  - Removal logic
  - Code explanation

---

# 🔍 Assessment Focus

This project tests whether you truly understand:

- Data storage using arrays
- Data modeling using objects
- State updates and UI synchronization
- DOM manipulation
- Modal control logic
- Input validation
- Animation fundamentals
- Programmatic ID generation

These are foundational building blocks in web development.

If you master this, you are not guessing anymore.
You are thinking like a developer.
