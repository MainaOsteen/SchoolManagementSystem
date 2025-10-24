# 📚 School Management System — Meru University

A modular full-stack web application designed to streamline academic operations at Meru University. This system enables efficient student registration, course enrollment, fee tracking, library management, and performance analytics — all through a unified, responsive dashboard.

---

## 🚀 Features

- ✅ **Student Registry** — Register and retrieve students using a hash table for fast lookup
- ✅ **Course Scheduling** — Enroll students in courses with queue-based waitlist management
- ✅ **Fee Tracking** — Record and sort payments using an AVL tree for efficient reporting
- ✅ **Library System** — Borrow and return books using a stack and hash map
- ✅ **Performance Analytics** — Rank students with a max heap and model subject prerequisites using a graph
- ✅ **Unified Dashboard** — All modules accessible from a single responsive `index.html` page
- ✅ **Accessibility** — Labeled forms, semantic HTML, and mobile-friendly layout

---

## 🛠️ Tech Stack

| Layer     | Technology         |
|-----------|--------------------|
| Backend   | Node.js, Express.js |
| Frontend  | HTML, CSS, JavaScript |
| Data Structures | Hash Table, Queue, AVL Tree, Stack, Max Heap, Graph |

---

## 📁 Folder Structure

SchoolManagementSystem/ ├── backend/ │ ├── controllers/ # Logic for each module │ ├── routes/ # API endpoints │ ├── utils/ # Data structure implementations │ └── app.js # Express server setup ├── frontend/ │ └── public/ │ ├── index.html # Unified dashboard │ ├── styles.css # Global styles │ └── scripts/ # JS files for each module │ ├── register.js │ ├── course.js │ ├── fee.js │ ├── library.js │ └── analytics.js ├── docs/ │ ├── design_document.md │ ├── performance_report.md │ └── ethical_reflection.md └── README.md

---

## 🧪 Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A modern browser (Chrome, Edge, Firefox)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/SchoolManagementSystem.git
   cd SchoolManagementSystem/backend
npm install
node app.js
http://localhost:5000/index.html
