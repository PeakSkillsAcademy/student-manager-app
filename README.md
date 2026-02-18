
A DOM manipulation project using HTML, CSS and JavaScript
# Student Manager App (With Modal)

## Module
Web Development – Software Development

## Instructor
Githinji Kamau

---

# 📌 Project Overview

This project assesses understanding of core web development building blocks:

- HTML structure
- CSS styling and transitions
- JavaScript DOM manipulation
- Arrays
- Objects
- Event handling
- Dynamic rendering
- Modal creation and control
- Input validation

This is not just about making it work.  
It is about understanding *why* it works.

---

# 🎯 Objective

Build a Student Manager web application where:

- Students are added through a modal popup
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

---

# 📋 Functional Requirements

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

You are not allowed to use `alert()` for form handling.

---

## 2️⃣ CSS Requirements

You must:

- Style the page cleanly and professionally
- Design the modal properly:
  - Centered on screen
  - Dark overlay background
  - Smooth transition or animation when opening
- Add hover effects on student cards
- Use transitions for hover effects
- Use spacing, padding and alignment correctly

### Required Knowledge Check

You must use:
- `transition`
- `:hover`
- `position`
- `display` or `visibility`
- CSS animation using `@keyframes` (simple fade or slide)

---

## 3️⃣ JavaScript Requirements

### Modal Control

- Open modal when "Add Student" button is clicked
- Close modal when:
  - Close button is clicked
  - (Bonus) Clicking outside the modal

---

### Student Creation Logic

When submit button is clicked:

1. Get input values using DOM selection
2. Validate:
   - If fields are empty → show error
   - If age is not a number → show error
3. Create a student object:

```js
{
  name: "John",
  age: 20
}
```

4. Push the object into an array
5. Clear input fields
6. Close modal
7. Re-render students on the page

---

### Rendering Requirements

- Students must display as cards
- Each card must show:
  - Student name
  - Student age
  - Remove button
- Remove button must:
  - Remove student from array
  - Update the UI

You must use:

- An array to store students
- A loop to render students
- `.push()`
- `.splice()` (for remove)

---

# 🧠 Conceptual Questions (Student Must Explain)

Be prepared to explain:

1. What is an object?
2. Why do we use an array here?
3. Why must we loop when rendering students?
4. What is DOM manipulation?
5. Why do we clear the container before re-rendering?
6. What is the purpose of `@keyframes` in CSS?
7. What does `eventListener` do?

If you cannot explain it clearly, you do not understand it.

---

# 📊 Marking Scheme (100 Marks)

HTML Structure – 15  
CSS Layout & Modal Design – 20  
CSS Animation (@keyframes) – 10  
Modal Functionality – 15  
JavaScript Logic – 20  
Array & Object Usage – 10  
Dynamic Rendering – 5  
Code Organization & Cleanliness – 5  

Total – 100 Marks

---

# ⭐ Bonus (Optional)

- Prevent duplicate student names
- Display total number of students
- Add edit functionality inside modal
- Close modal when pressing ESC key

---

# 🚫 Rules

- No copying from tutorials
- No frameworks
- No AI code generation
- You must write and understand every line
- Code must be clean and readable

---

# 🏁 Submission Requirements

- Push complete project to GitHub
- Ensure repository is public
- Code must run without errors
- Instructor will test:
  - Functionality
  - Code structure
  - Explanation of logic

---

# 🔍 Assessment Focus

This project tests your understanding of:

- How data is stored (arrays & objects)
- How data is displayed (DOM rendering)
- How state changes affect UI
- How modal logic works
- How animations enhance user experience

These are core foundations of web development.

Master this, and you’re building real fundamentals.
