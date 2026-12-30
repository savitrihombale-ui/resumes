# VISVESVARAYA TECHNOLOGICAL UNIVERSITY, BELAGAVI

## PES Institute of Technology and Management (PESITM), Shivamogga
### Department of Computer Science and Engineering

---

# LAB REPORT
## Web Technology Lab (BCSL504)
### Project Title: Multi-Page Resume & Bio-data Website

- **Name:** Smitha C Naik
- **USN:** 4PM24CS152
- **Semester & Branch:** 5th Semester, Computer Science and Engineering (CSE)
- **Subject Code:** BCSL504 (Web Technology Lab)
- **Email:** smitacnaik27@gmail.com
- **Academic Year:** 2026

---

## 1. Aim

To design, develop, and test a responsive multi-page **Resume & Bio-data** website using **HTML5, CSS3, JavaScript, and jQuery** without external CSS frameworks or build tools, featuring consistent navigation, dark/light theme switching, client-side form validation, and a clean print stylesheet.

---

## 2. Tools & Technologies Used

| Category | Tool / Technology | Purpose |
| :--- | :--- | :--- |
| Markup | HTML5 | Semantic structure across 6 linked web pages |
| Styling | CSS3 | Layout (Flexbox/Grid), CSS Variables, responsive media queries, and `@media print` |
| Scripting | JavaScript & jQuery 3.7.1 | DOM manipulation, fade-in animation, mobile menu, theme persistence, form validation |
| Editor | Visual Studio Code (VS Code) | Writing and organizing source files |
| Version Control | Git & GitHub | Source code tracking and GitHub Pages hosting |
| Browser | Google Chrome | Testing desktop/mobile views and print preview |

---

## 3. Folder Structure

```text
smita 1/
├── index.html          # Home page (photo, intro, career objective, Print Resume)
├── education.html      # Academic qualification table
├── skills.html         # Technical skills and certifications/achievements
├── projects.html       # Project showcase cards
├── biodata.html        # Personal bio-data table
├── contact.html        # Contact information and jQuery-validated demo form
├── css/
│   └── style.css       # Shared stylesheet, dark/light theme variables, responsive & print rules
├── js/
│   └── script.js       # Shared jQuery logic (fade-in, menu toggle, theme toggle, validation, print)
├── images/
│   └── photo.jpg       # Profile photograph
└── report.md           # Lab documentation report
```

---

## 4. Page-wise Description

### 4.1 `index.html` (Home Page)
- Displays the student's profile photo (`images/photo.jpg`), full name (`Smitha C Naik`), USN (`4PM24CS152`), college/branch/semester (`PESITM, Shivamogga — 5th Semester CSE`), email (`smitacnaik27@gmail.com`), and phone (`7676878001`).
- Includes a **Career Objective** section, quick summaries of core skills and featured project, and a **Print Resume** button that triggers `window.print()`.

### 4.2 `education.html` (Education Page)
- Presents academic qualifications inside a responsive HTML `<table>` wrapped in `.table-responsive` for mobile scrolling.
- Columns: Course / Qualification, Institution, Year, and Score (CGPA / Percentage).

### 4.3 `skills.html` (Skills & Certifications Page)
- Categorizes technical skills (HTML, CSS, JavaScript, Java, Python, C Programming, Full Stack Web Development, DBMS, Git and GitHub, VS Code) using styled `.skill-badge` pills.
- Provides a dedicated **Certifications & Achievements** section featuring the **Infosys Certificate**.

### 4.4 `projects.html` (Projects Page)
- Uses a responsive CSS Grid layout to display project cards.
- Highlights **YatraTrack – Railway Route Optimization**, explaining how it uses graph-based algorithms such as Dijkstra’s algorithm to find optimal railway routes by distance, time, cost, and connections.

### 4.5 `biodata.html` (Bio-data Page)
- Displays personal bio-data fields in a clean two-column key-value table (Name, USN, College, Branch & Semester, Email, Phone, Date of Birth, Languages Known, and Hobbies).

### 4.6 `contact.html` (Contact Page)
- Shows public contact details alongside an interactive contact form (`Name`, `Email`, `Subject`, `Message`).
- Includes a clear **Demo Notice** explaining that the form performs client-side jQuery validation only and is not connected to a backend server.

---

## 5. Key Code Snippets

### 5.1 CSS Variables & Print Stylesheet (`css/style.css`)
```css
:root {
  --bg-color: #f8fafc;
  --surface-color: #ffffff;
  --text-color: #1e293b;
  --primary-color: #2563eb;
}

body.dark-mode {
  --bg-color: #0f172a;
  --surface-color: #1e293b;
  --text-color: #f1f5f9;
  --primary-color: #60a5fa;
}

@media print {
  .site-header, .site-footer, .no-print, #theme-toggle, #print-btn {
    display: none !important;
  }
}
```

### 5.2 jQuery Theme Toggle, Mobile Menu & Form Validation (`js/script.js`)
```javascript
$(document).ready(function () {
  $(".fade-in").hide().fadeIn(450);

  $("#theme-toggle").on("click", function () {
    $("body").toggleClass("dark-mode");
    localStorage.setItem("theme", $("body").hasClass("dark-mode") ? "dark" : "light");
  });

  $("#menu-toggle").on("click", function () {
    $("#nav-links").slideToggle(200);
  });

  $("#print-btn").on("click", function () {
    window.print();
  });
});
```

---

## 6. Screenshots (Placeholders)

> Replace each placeholder below with your captured browser screenshots before final submission.

1. **Home Page (`index.html`) – Light Mode & Dark Mode**
   - `[Insert Screenshot 1: index.html Desktop View]`
   - `[Insert Screenshot 2: index.html Dark Mode]`
2. **Education (`education.html`) & Skills (`skills.html`)**
   - `[Insert Screenshot 3: education.html Qualification Table]`
   - `[Insert Screenshot 4: skills.html Skills & Certifications]`
3. **Projects (`projects.html`) & Bio-data (`biodata.html`)**
   - `[Insert Screenshot 5: projects.html YatraTrack Card]`
   - `[Insert Screenshot 6: biodata.html Personal Details]`
4. **Contact Form Validation (`contact.html`)**
   - `[Insert Screenshot 7: contact.html Validation Error & Demo Success]`
5. **Mobile Responsive View & Print Preview**
   - `[Insert Screenshot 8: Mobile Hamburger Menu View]`
   - `[Insert Screenshot 9: Print Resume Preview]`

---

## 7. Live Website URL

- **GitHub Repository URL:** `[Insert your GitHub repository URL after pushing]`
- **GitHub Pages Live URL:** `[Insert your live URL, e.g., https://<username>.github.io/<repo-name>/]`

---

## 8. Conclusion

The multi-page Resume & Bio-data website for **BCSL504 (Web Technology Lab)** was successfully built using HTML5, CSS3, JavaScript, and jQuery. The project demonstrates semantic multi-page navigation with active-page highlighting, responsive CSS Grid/Flexbox layouts for mobile and desktop screens, persistent dark/light theming via `localStorage`, jQuery client-side form validation, and print-friendly resume formatting.
