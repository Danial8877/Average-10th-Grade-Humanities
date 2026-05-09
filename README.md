# 📊 Grade Point Average (GPA) Calculator – 10th Grade Humanities

A comprehensive, user-friendly web application for calculating weighted grade point averages for Iranian 10th-grade humanities students. This tool supports 16 subjects with customizable coefficients and provides instant feedback with beautiful visual notifications.

---

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Subjects Covered](#subjects-covered)
4. [How It Works](#how-it-works)
5. [Calculation Formula](#calculation-formula)
6. [Installation & Setup](#installation--setup)
7. [Project Structure](#project-structure)
8. [User Interface](#user-interface)
   - [Form Layout](#form-layout)
   - [Responsive Design](#responsive-design)
   - [Animations](#animations)
9. [Validation & Error Handling](#validation--error-handling)
10. [Result Interpretation](#result-interpretation)
11. [Customization Guide](#customization-guide)
12. [Technical Details](#technical-details)
13. [Browser Support](#browser-support)
14. [Credits](#credits)

---

## Overview

The **Grade Point Average (GPA) Calculator** is designed specifically for Iranian 10th-grade humanities curriculum. Students and teachers can input grades and coefficients for each subject to calculate the weighted average quickly and accurately. The application features a beautiful, responsive interface with smooth animations and SweetAlert2 notifications.

---

## ✨ Features

| Category | Features |
|----------|----------|
| **Subject Coverage** | 📚 16 humanities subjects |
| **Weighted Calculation** | ⚖️ Supports subject coefficients (weights) |
| **Input Validation** | ✅ Required fields, number-only inputs |
| **Visual Feedback** | 🎨 Animated UI, gradient backgrounds |
| **Result Display** | 📊 SweetAlert2 modals with emojis |
| **Performance Assessment** | 🏆 Success/failure messages based on threshold |
| **Responsive Design** | 📱 Mobile-friendly layout |
| **Persian Language** | 🇮🇷 Full RTL Persian support |
| **Zero Dependencies** | 📦 Only SweetAlert2 CDN for popups |

---

## 📚 Subjects Covered

| # | Subject (Persian) | Subject (English) | Coefficient |
|---|-------------------|-------------------|-------------|
| 1 | فارسی | Persian Literature | Custom |
| 2 | نگارش | Writing | Custom |
| 3 | آمادگی دفاعی | Defense Readiness | Custom |
| 4 | زبان خارجی | Foreign Language | Custom |
| 5 | تربیت بدنی | Physical Education | Custom |
| 6 | جغرافیای عمومی | General Geography | Custom |
| 7 | دینی اخلاق قرآن | Religion & Ethics | Custom |
| 8 | عربی | Arabic Language | Custom |
| 9 | علوم و فنون ادبی | Literary Sciences | Custom |
| 10 | ریاضی و آمار | Mathematics & Statistics | Custom |
| 11 | تاریخ | History | Custom |
| 12 | جامعه شناسی | Sociology | Custom |
| 13 | اقتصاد | Economics | Custom |
| 14 | منطق | Logic | Custom |
| 15 | سواد رسانه ای | Media Literacy | Custom |
| 16 | انظباط | Discipline | Custom |

---

## ⚙️ How It Works

### User Flow

```
1. User opens the application
         ↓
2. Enter grade (0-20) for each subject
         ↓
3. Enter coefficient (weight) for each subject
         ↓
4. Click "ادامه" (Submit) button
         ↓
5. System calculates weighted average
         ↓
6. Displays result with performance evaluation
```

### Input Requirements

| Field | Type | Range | Required |
|-------|------|-------|----------|
| Grade | Number | 0-20 | ✅ Yes |
| Coefficient | Number | Custom | ✅ Yes |

---

## 📐 Calculation Formula

### Weighted Average Formula

```
Weighted GPA = Σ (Grade × Coefficient) / Σ (Coefficient)
```

### Step-by-Step Calculation

**Step 1: Calculate weighted sum for each subject**
```
WeightedValue = Grade × Coefficient
```

**Step 2: Sum all weighted values**
```
TotalWeighted = Σ (Grade_i × Coefficient_i)
```

**Step 3: Sum all coefficients**
```
TotalCoefficient = Σ Coefficient_i
```

**Step 4: Calculate final GPA**
```
GPA = TotalWeighted / TotalCoefficient
```

**Step 5: Round to 2 decimal places**
```
Final GPA = GPA.toFixed(2)
```

### Example Calculation

| Subject | Grade | Coefficient | Weighted Value |
|---------|-------|-------------|----------------|
| Persian | 18 | 4 | 72 |
| Arabic | 15 | 2 | 30 |
| Math | 12 | 3 | 36 |
| **Total** | | **9** | **138** |

```
GPA = 138 / 9 = 15.33
```

---

## 🚀 Installation & Setup

### Method 1: Direct Download

1. Save the HTML code as `index.html`
2. Open in any modern browser
3. No server required (works locally)

### Method 2: Local Server (Optional)

```bash
# Using Python
python -m http.server 8000

# Using PHP
php -S localhost:8000

# Using Node.js (http-server)
npx http-server -p 8000
```

### Method 3: Deploy Online

- Upload to any static hosting service (GitHub Pages, Netlify, Vercel)
- Works immediately without backend

---

## 📁 Project Structure

```
grade-calculator/
├── index.html              # Main application file
├── styles                  # CSS (embedded in HTML)
│   ├── Gradient backgrounds
│   ├── Animations
│   └── Responsive layout
├── scripts                 # JavaScript (embedded)
│   ├── DOM element selection
│   ├── Calculation logic
│   └── SweetAlert2 integration
└── external dependencies
    └── SweetAlert2 CDN
```

---

## 🎨 User Interface

### Form Layout

The form uses a **flexbox grid layout** with two columns on desktop:

```css
#form {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  justify-content: center;
}

#form div {
  margin: 20px;
}
```

Each subject card contains:
- Subject name label
- Grade input field (placeholder: "نمره درس")
- Coefficient input field (placeholder: "ضریب درس")

### Visual Design

| Element | Style |
|---------|-------|
| **Background** | Linear gradient (pink tones) |
| **Container** | White card with rounded corners |
| **Input Fields** | Border radius, focus glow |
| **Button** | Gradient background with hover scale |
| **Typography** | Vazirmatn font (Persian) |

### Animations

| Animation | Duration | Effect |
|-----------|----------|--------|
| `fadeIn` | 1s | Body fade-in |
| `slideUp` | 0.8s | Container slide-up |
| `hover` | 0.3s | Button scale effect |
| `focus` | 0.3s | Input glow effect |

### Responsive Breakpoints

| Screen Width | Container Width | Padding |
|--------------|----------------|---------|
| > 480px | 90% | 30px |
| ≤ 480px | 95% | 25px |

---

## ✅ Validation & Error Handling

### Browser Validation

All input fields use the `required` attribute:

```html
<input type="number" placeholder="نمره درس" required />
```

### JavaScript Parsing

```javascript
let FarsiPlus = parseFloat(Farsi.value) * parseFloat(Farsi_a.value);
```

- `parseFloat()` converts string inputs to numbers
- Empty or invalid inputs produce `NaN`

### SweetAlert2 Notifications

| Scenario | Icon | Message |
|----------|------|---------|
| GPA ≥ 15 | ✅ Success | "میانگین نمرات شما خوب بود" |
| GPA < 15 | ❌ Error | "میانگین نمرات شما بد بود" |

### Alert Messages

The application shows two initial alerts:
1. "لطفا اینترنت خود را روشن کنید چون بدون اینترنت کار نمیکند !"
2. "سازنده : دانیال جمشیدی"

> **Note:** The first alert is informational; the application actually works offline after initial load (SweetAlert2 CDN requires internet for first visit).

---

## 📊 Result Interpretation

### Performance Threshold

| GPA Range | Rating | Icon | Message |
|-----------|--------|------|---------|
| 15 - 20 | Good | ✅ Success | "میانگین نمرات شما خوب بود" |
| 0 - 14.99 | Needs Improvement | ❌ Error | "میانگین نمرات شما بد بود" |

### What the GPA Means

| GPA | Performance Level |
|-----|-------------------|
| 17-20 | Excellent |
| 15-16.99 | Good |
| 12-14.99 | Average |
| 10-11.99 | Below Average |
| <10 | Failing |

---

## 🛠️ Customization Guide

### Adding New Subjects

1. Add HTML subject card in the form:

```html
<div>
  <label for=""> جدید: </label>
  <input type="number" placeholder="نمره درس" id="newSubject" required />
  <input type="number" placeholder="ضریب درس" id="newSubject-a" required />
</div>
```

2. Add JavaScript DOM references:

```javascript
let NewSubject = document.getElementById("newSubject");
let NewSubject_a = document.getElementById("newSubject-a");
```

3. Add calculation logic:

```javascript
let NewSubjectPlus = parseFloat(NewSubject.value) * parseFloat(NewSubject_a.value);
```

4. Add to total coefficient:

```javascript
let Ave = ... + parseFloat(NewSubject_a.value);
```

5. Add to marks sum:

```javascript
let Marks = ... + NewSubjectPlus;
```

### Changing Threshold

Modify the success condition:

```javascript
if (final >= 15) {  // Change 15 to desired threshold
```

### Customizing Messages

Update the SweetAlert2 messages:

```javascript
text: "Your custom message here",
icon: "info", // Options: success, error, warning, info, question
```

### Changing Color Scheme

Update gradient colors:

```css
body {
  background: linear-gradient(135deg, #your-color-1, #your-color-2);
}

.login-container button {
  background: linear-gradient(90deg, #your-color-1, #your-color-2);
}
```

---

## 🔧 Technical Details

### Supported Input Types

| Type | Purpose |
|------|---------|
| `number` | Only numeric input (no letters) |
| `required` | Prevents empty submission |
| `placeholder` | Shows hint text |

### JavaScript Functions

| Function | Purpose |
|----------|---------|
| `average(e)` | Main calculation handler |
| `parseFloat()` | Convert string to number |
| `toFixed(2)` | Round to 2 decimal places |
| `preventDefault()` | Stop form submission refresh |

### External Dependencies

| Library | Purpose | CDN |
|---------|---------|-----|
| SweetAlert2 | Beautiful popup modals | https://cdn.jsdelivr.net/npm/sweetalert2@11 |
| Vazirmatn Font | Persian typography | Google Fonts |

### Browser Storage

The application does not use local storage or cookies. All data is cleared on page refresh.

---

## 🌐 Browser Support

| Browser | Version | Support |
|---------|---------|---------|
| Chrome | 60+ | ✅ Full |
| Firefox | 55+ | ✅ Full |
| Safari | 12+ | ✅ Full |
| Edge | 79+ | ✅ Full |
| Opera | 47+ | ✅ Full |
| iOS Safari | 12+ | ✅ Full |
| Android Chrome | 80+ | ✅ Full |

### Required Features

- HTML5 `<input type="number">`
- CSS3 Flexbox
- CSS3 Animations
- ES6 JavaScript
- SweetAlert2 (requires JavaScript enabled)

---

## 📱 Mobile Optimization

### Touch-Friendly Design

- Input fields: 14px padding (easy tapping)
- Button: 14px padding, 17px font size
- Spacing: 20px margins between inputs

### Viewport Settings

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

### Scroll Behavior

```css
body {
  overflow-y: scroll;  /* Always show scrollbar */
}
```

---

## 👨‍💻 Credits

**Developer:** دانیال جمشیدی (Danial Jamshidi)

**Special Thanks:**
- SweetAlert2 team for the beautiful popup library
- Google Fonts for Vazirmatn font
- All students and teachers who provided feedback

---

## 📄 License

MIT – Free for personal and educational use.

---

## ⚠️ Notes

1. **Internet Requirement:** SweetAlert2 CDN requires internet connection on first load. After caching, the app works offline.
2. **Browser Compatibility:** Use modern browsers for best experience.
3. **Rounding:** Results are rounded to 2 decimal places.
4. **Coefficients:** Can be any positive number (0-20 recommended).

---

## 🚀 Future Enhancements

Potential improvements for future versions:

- [ ] Save results to local storage
- [ ] Export results as PDF or image
- [ ] Semester grade comparison
- [ ] Graphical grade visualization
- [ ] Multi-term tracking
- [ ] Share results via social media
- [ ] Dark/light theme toggle
- [ ] Keyboard shortcuts for navigation

---

**Calculate your grades accurately and beautifully! 📊✨**
```