# 📚 STUDENT HUB — Premium Teacher Classroom Management Platform

> **Your Classroom. Your Students. All in One Place.**

A beautiful, fully functional teacher-only student management platform built with pure HTML, CSS, and Vanilla JavaScript.

---

## ✨ Features

### 🏫 Class Management
- Create and manage multiple classes with sections and academic years
- Add subjects with custom maximum marks
- Track class averages and attendance percentages
- Beautiful class cards with key statistics

### 👨‍🎓 Student Management
- Add individual students with full profile details
- Roll number, Student ID, email, gender, date of birth
- Parent name and contact information
- Search, filter, and sort students
- Export student data to CSV
- Click any student to view their full profile

### 📝 Examination System
- Create multiple exam types (Unit Test, Quarterly, Half-Yearly, Annual, etc.)
- Link exams to specific classes and academic years
- Manage exam dates and details

### ✏️ Marks Entry
- Keyboard-friendly marks entry table
- Enter marks for all students at once
- Real-time percentage calculation
- Validation: no negative marks, no marks above maximum
- Bulk save with single click
- Shows saved status per student

### 📊 Automatic Average Calculation
- **Student Average**: Total marks ÷ Total max marks × 100
- **Subject Averages**: Per-subject performance across exams
- **Class Average**: Arithmetic mean of all student percentages
- Missing marks are NOT counted as zero — only explicitly entered marks count
- Automatically recalculates after every update

### 📈 Performance Levels
| Range | Level |
|-------|-------|
| 90–100% | Excellent |
| 75–89.99% | Very Good |
| 50–74.99% | Average |
| Below 50% | Needs Improvement |

### 📅 Attendance System
- Mark students Present, Absent, Late, or Excused
- Mark all present with one click
- View attendance history and summaries
- Individual and class-level attendance percentages
- Monthly tracking

### 📉 Analytics Dashboard
- **Bar Charts**: Student performance, subject averages, class comparison, top 10 students, exam comparison
- **Line Graphs**: Individual student progress, class trend over time
- **Doughnut/Pie Charts**: Performance distribution, attendance distribution, subject distribution
- Dynamic filters for class, exam, and subject
- Download charts as PNG
- All charts use real data — no hardcoded values

### 🧠 Auto Performance Insights
- Automatically generated from real data
- Identifies top performers, struggling students
- Tracks improvement trends across exams
- Highlights attendance issues

### 📄 Reports
- Class Performance Report
- Individual Student Report
- Subject Analysis Report
- Attendance Report
- Print-ready format with STUDENT HUB branding
- Export to CSV

### ⚙️ Settings
- Teacher profile management
- Light / Dark theme
- School name and academic year
- JSON backup export and import
- Reset demo data
- Notification preferences

---

## 🗂️ Folder Structure

```
student-hub/
│
├── index.html          ← Login page (entry point)
├── teacher.html        ← Main teacher portal
├── README.md
│
├── css/
│   ├── style.css       ← Global design system + variables
│   ├── login.css       ← Login page styles
│   ├── dashboard.css   ← Sidebar, header, dashboard cards
│   ├── components.css  ← Modals, attendance, settings, etc.
│   ├── tables.css      ← Data tables and marks entry
│   ├── charts.css      ← Chart layouts and analytics page
│   └── responsive.css  ← Mobile/tablet breakpoints + print
│
├── js/
│   ├── storage.js      ← Centralized localStorage management
│   ├── utils.js        ← Utilities, Toast, Confirm, Modal helpers
│   ├── auth.js         ← Demo authentication module
│   ├── demo.js         ← Demo data initialization
│   ├── average.js      ← Calculation engine
│   ├── insights.js     ← Auto-generated performance insights
│   ├── analytics.js    ← Chart.js rendering module
│   ├── reports.js      ← Report generation and export
│   ├── settings.js     ← Settings page controller
│   ├── marks.js        ← Marks entry + subjects/exams controllers
│   ├── pages.js        ← Average, Attendance, Analytics page controllers
│   └── app.js          ← Main app controller, navigation, all views
│
└── assets/
    └── images/         ← (Optional) custom images
```

---

## 🚀 How to Run Locally

1. **Download or clone** this repository
2. **Open** `index.html` in any modern web browser
3. **Login** with the demo credentials below
4. That's it — no server, no installation required!

```bash
# Or using Python's built-in server:
cd student-hub
python -m http.server 8080
# Then visit: http://localhost:8080
```

---

## 📤 How to Deploy on GitHub Pages

1. **Create a GitHub account** at [github.com](https://github.com)
2. **Create a new repository** (e.g., `student-hub`)
3. **Upload all files** using GitHub's web interface or:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/student-hub.git
   git push -u origin main
   ```
4. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: `Deploy from a branch`
   - Branch: `main` / `root`
   - Click Save
5. Your site will be live at: `https://YOUR_USERNAME.github.io/student-hub/`

> ✅ No build tools needed. No server required. Works perfectly on GitHub Pages.

---

## 🔑 Demo Login Credentials

| Email / Username | Password | Name |
|-----------------|----------|------|
| `teacher@studenthub.com` | `teacher123` | Mrs. Sarah Johnson |
| `demo` | `demo123` | Mr. Demo Teacher |
| `admin` | `admin123` | Mr. Admin Teacher |

---

## 💾 Data Storage

- All data is stored in your browser's **localStorage**
- Data is **local to your browser and device** — it does not sync between devices
- Clearing browser data / cache will delete your data
- Use **Settings → Export JSON** to back up your data before clearing

### Data Structure
```
Teacher Profile → Classes → Students → Subjects → Exams → Marks → Attendance
```

---

## 🔄 Backup & Restore

### Export Backup
1. Go to **Settings**
2. Click **Export JSON**
3. Save the downloaded `studenthub-backup.json` file

### Import Backup
1. Go to **Settings**
2. Click **Import JSON**
3. Select your backup file
4. Page will reload with restored data

---

## ⚠️ Important Limitations

| Limitation | Explanation |
|-----------|-------------|
| Local storage only | Data stays in one browser/device |
| No real authentication | Frontend-only login — not suitable for production |
| No cloud sync | Teachers can't share data between devices |
| Browser storage limit | ~5–10 MB typically (plenty for classroom data) |

---

## 🛠️ Technology Stack

| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Styling and responsive design |
| Vanilla JavaScript ES6+ | All functionality |
| Chart.js (CDN) | Interactive charts |
| Google Fonts (CDN) | Inter typeface |
| localStorage | Data persistence |

**No frameworks. No build tools. No backend. Just open and use.**

---

## 🎓 Built For Teachers

Student Hub is designed to be:
- **Simple**: Any teacher can use it without training
- **Fast**: Everything runs in the browser
- **Beautiful**: Premium SaaS-quality design
- **Free**: Deploy on GitHub Pages at zero cost
- **Private**: Data stays on your device

---

*Student Hub — Your Classroom. Your Students. All in One Place.*
