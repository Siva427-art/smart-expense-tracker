
<div align="center">

# 💰 SpendWise PRO

### Smart Expense Tracker & Financial Intelligence Copilot

**Track Smarter. Spend Wisely. Save Better.**

A modern, intelligent personal finance management application that transforms everyday transactions into meaningful financial insights.

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=for-the-badge)

![Financial Intelligence](https://img.shields.io/badge/Financial-Intelligence-success?style=flat-square)
![Smart NLP](https://img.shields.io/badge/Smart-NLP-blueviolet?style=flat-square)
![Local First](https://img.shields.io/badge/Architecture-Local%20First-blue?style=flat-square)
![Dark Mode](https://img.shields.io/badge/Dark%20Mode-Supported-18181B?style=flat-square)
![Multi Currency](https://img.shields.io/badge/Currencies-7-orange?style=flat-square)

[Overview](#-project-overview) •
[Features](#-key-features) •
[Architecture](#-system-architecture) •
[Installation](#-getting-started) •
[Roadmap](#-development-roadmap)

</div>

---

## 🚀 Project Overview

**SpendWise PRO** is an intelligent personal finance management platform designed to simplify expense tracking, budgeting, financial planning, and everyday money management.

Unlike conventional expense trackers that focus only on recording transactions, SpendWise PRO combines natural language transaction entry, dynamic financial analytics, automated spending insights, subscription management, and smart bill splitting into a unified experience.

Built using **React, Vite, Tailwind CSS, and Recharts**, the application provides a modern, responsive, and local-first financial management experience.

> 🎯 **Mission:** Make personal finance management simpler, smarter, and more accessible through intelligent automation and meaningful data visualization.

---

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🤖 Smart Transaction Entry | Add transactions using conversational English |
| 📊 Financial Dashboard | Visualize income, expenses, balance and savings |
| 🧠 Financial Copilot | Receive automated spending insights and suggestions |
| 💚 Financial Health Score | Understand financial habits through a 0–100 score |
| 🎯 Budget Management | Create and monitor category-wise spending limits |
| 🔔 Budget Alerts | Identify approaching and exceeded budget limits |
| 📅 Subscription Manager | Track recurring bills and renewal schedules |
| 👥 Smart Bill Splitter | Calculate and share group expenses |
| 🌍 Multi-Currency | Support for seven currency display options |
| 🌙 Dark Mode | Modern light and dark appearance |
| 💾 Local-First Storage | Persist financial records in browser storage |
| 📤 Data Export | Export financial records in CSV and JSON formats |
| 🔍 Advanced Filtering | Search, filter and paginate transactions |
| 📱 Responsive Design | Designed for desktop, tablet and mobile devices |

---

## 🖥️ Application Preview

<!--
Add actual application screenshots here.

![SpendWise Dashboard](assets/dashboard.png)
![Dark Mode](assets/dark-mode.png)
![Smart Quick Add](assets/smart-quick-add.png)
![Budget Management](assets/budgets.png)
-->

| Application Module | Showcase |
| :--- | :--- |
| Financial Dashboard | Income, expenses and balance overview |
| Smart Quick Add | Natural language transaction entry |
| Financial Analytics | Interactive charts and spending trends |
| Budget Planner | Category-wise financial goals |
| Subscription Manager | Recurring payment management |
| Bill Splitter | Shared expense calculations |
| Dark Mode | Alternative visual experience |

---

## 🤖 01 — Smart Natural Language Transaction Entry

Forget lengthy forms and manual transaction entry.

SpendWise PRO allows users to enter financial transactions using simple conversational English.

### Example Inputs

| Natural Language Input | Extracted Information |
| :--- | :--- |
| `Dinner at Italian bistro $54.20 yesterday using credit card` | Expense · Food · $54.20 · Yesterday |
| `Got 1500 freelance client payment into checking account` | Income · Freelance · 1500 |
| `Uber ride to downtown 24.50 transport` | Expense · Transport · 24.50 |
| `Paid 500 for groceries today using cash` | Expense · Groceries · 500 · Cash |

### Intelligent Data Extraction

The smart parser extracts:

- Transaction amount
- Income or expense type
- Spending category
- Transaction date
- Payment account
- Transaction description

### NLP Processing Workflow

```mermaid
flowchart TD
    A["Natural Language Input"] --> B["Smart NLP Parser"]
    B --> C["Amount Extraction"]
    B --> D["Transaction Classification"]
    B --> E["Category Identification"]
    B --> F["Date and Account Extraction"]
    C --> G["Structured Transaction"]
    D --> G
    E --> G
    F --> G
    G --> H["Transaction Ledger"]
    H --> I["Dashboard Update"]

    style A fill:#2563eb,color:#fff
    style B fill:#7c3aed,color:#fff
    style G fill:#0891b2,color:#fff
    style I fill:#059669,color:#fff
```

The current NLP engine uses local parsing logic. It does not require an external large language model or paid AI API.

---

## 📊 02 — Real-Time Financial Analytics

Transform financial records into meaningful, interactive visualizations.

### Financial Overview

- Total available balance
- Total income
- Total expenses
- Savings ratio
- Financial health score
- Daily spending rate

### Interactive Analytics

| Visualization | Purpose |
| :--- | :--- |
| Donut Chart | Category-wise expense distribution |
| Bar Chart | Seven-day income versus expense comparison |
| Progress Bars | Category spending percentages |
| Budget Meters | Budget consumption and remaining limits |
| Financial Cards | Key financial performance indicators |

### Burn Rate & Expense Projection

The application calculates daily spending patterns and estimates potential month-end expenditure based on available transaction records.

These projections are estimates, not guaranteed future spending outcomes.

---

## 🧠 03 — Intelligent Financial Copilot

SpendWise PRO includes an automated financial insights engine that evaluates spending behavior and generates personalized suggestions.

### Financial Health Score

The application calculates a financial health score between **0 and 100** using factors such as:

- Income-to-expense ratio
- Savings behavior
- Budget discipline
- Spending regularity

### Intelligent Financial Insights

- Identify high-spending categories.
- Monitor savings performance.
- Detect approaching budget limits.
- Highlight recurring subscription costs.
- Estimate monthly spending.
- Generate actionable savings suggestions.

### Budget Alert System

| Budget Consumption | Status |
| :--- | :--- |
| Below 80% | Within Budget |
| 80% to 100% | Warning |
| Above 100% | Budget Exceeded |

The financial copilot uses application-defined calculations and rule-based insights rather than external AI-generated financial recommendations.

---

## 🎯 04 — Smart Budget Management

Take control of spending with customizable monthly category budgets.

### Features

- Create category-specific budgets.
- Modify existing spending limits.
- Monitor real-time budget consumption.
- View remaining spending allowance.
- Identify overspending categories.
- Receive automated budget warnings.

### Budget Workflow

```mermaid
flowchart LR
    A["Set Budget"] --> B["Record Expense"]
    B --> C["Calculate Usage"]
    C --> D{"Budget Status"}
    D --> E["Within Limit"]
    D --> F["Warning"]
    D --> G["Exceeded"]

    style E fill:#059669,color:#fff
    style F fill:#d97706,color:#fff
    style G fill:#dc2626,color:#fff
```

---

## 📅 05 — Subscription & Recurring Bills Manager

Manage recurring financial commitments from a centralized interface.

### Supported Use Cases

- Streaming services
- Music subscriptions
- Gym memberships
- Cloud hosting
- Software subscriptions
- Internet services
- Monthly recurring bills

### Management Features

- Add monthly or yearly subscriptions.
- Monitor renewal dates.
- Pause and resume subscriptions.
- Calculate monthly recurring expenses.
- Estimate annual subscription costs.
- Identify recurring financial commitments.

---

## 👥 06 — Smart Bill Splitter

Simplify shared expenses with an interactive bill-splitting calculator.

### Features

- Equal expense distribution.
- Custom individual contributions.
- Tax calculation.
- Tip percentage calculation.
- Per-person payable amount.
- Copy formatted WhatsApp or SMS summaries.
- Record your personal share in the transaction ledger.

### Example Calculation

| Description | Amount |
| :--- | ---: |
| Restaurant Bill | ₹2,000 |
| Tax | ₹100 |
| Tip | ₹200 |
| Total Payable | ₹2,300 |
| Number of People | 4 |
| Individual Share | ₹575 |

---

## 🌍 07 — Multi-Currency Support

SpendWise PRO supports seven currency display formats.

| Currency | Symbol | Code |
| :--- | :---: | :---: |
| Indian Rupee | ₹ | INR |
| US Dollar | $ | USD |
| Euro | € | EUR |
| British Pound | £ | GBP |
| Canadian Dollar | CA$ | CAD |
| Australian Dollar | A$ | AUD |
| Japanese Yen | ¥ | JPY |

Currency formatting allows users to personalize their financial dashboard.

Currency switching does not imply live exchange-rate conversion unless a dedicated conversion service is integrated.

---

## 🌙 08 — Modern UI & User Experience

SpendWise PRO focuses on a clean, intuitive and visually engaging financial management experience.

### Design Highlights

- Modern dashboard interface
- Glassmorphic visual accents
- Interactive financial charts
- Light and dark themes
- Responsive layouts
- Dynamic category icons
- Color-coded financial indicators
- Modal-based transaction management
- Organized financial navigation

---

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| React | Component-based frontend architecture |
| Vite | Development server and build tooling |
| JavaScript | Application logic |
| Tailwind CSS | Responsive styling and UI design |
| Recharts | Interactive financial visualizations |
| Lucide React | Modern interface icons |
| Context API | Global application state management |
| LocalStorage | Browser-based data persistence |
| Smart NLP Parser | Natural language transaction extraction |
| Financial Insights Engine | Financial calculations and automated insights |

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["User Interface - React"] --> B["Application Components"]

    B --> C["Transaction Management"]
    B --> D["Budget Management"]
    B --> E["Subscription Management"]
    B --> F["Bill Splitter"]
    B --> G["Smart Quick Add"]

    G --> H["NLP Parser"]
    H --> I["Expense Context"]

    C --> I
    D --> I
    E --> I
    F --> I

    I --> J["Financial Insights Engine"]
    I --> K["LocalStorage"]
    I --> L["Data Export"]

    J --> M["Financial Health Score"]
    J --> N["Budget Alerts"]
    J --> O["Spending Projection"]

    I --> P["Financial Dashboard"]
    M --> P
    N --> P
    O --> P

    P --> Q["Recharts Visualizations"]

    style A fill:#2563eb,color:#fff
    style I fill:#7c3aed,color:#fff
    style J fill:#0891b2,color:#fff
    style K fill:#475569,color:#fff
    style P fill:#059669,color:#fff
```

### Architecture Layers

| Layer | Responsibility |
| :--- | :--- |
| Presentation Layer | Dashboard, charts, forms and user interactions |
| Component Layer | Reusable financial application modules |
| State Management Layer | Global state, transaction CRUD and filters |
| Intelligence Layer | NLP parsing, financial calculations and insights |
| Persistence Layer | LocalStorage-based data management |
| Export Layer | CSV and JSON data portability |

---

## 🔄 Application Workflow

```mermaid
flowchart LR
    A["Add Transaction"] --> B["Validate Data"]
    B --> C["Update Global State"]
    C --> D["Save to LocalStorage"]
    C --> E["Financial Calculations"]
    E --> F["Update Dashboard"]
    F --> G["Generate Insights"]
    G --> H["Monitor Budgets"]

    style A fill:#2563eb,color:#fff
    style C fill:#7c3aed,color:#fff
    style F fill:#059669,color:#fff
```

### How It Works

1. The user adds a transaction manually or through Smart Quick Add.
2. Transaction information is extracted and validated.
3. React Context updates the global application state.
4. Financial records are persisted using LocalStorage.
5. The insights engine recalculates financial indicators.
6. Dashboard charts and budget meters update dynamically.
7. Spending insights and budget alerts are displayed.

---

## 📁 Project Structure

```text
SpendWise-PRO/
│
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
├── README.md
│
└── src/
    │
    ├── main.jsx
    ├── index.css
    ├── App.jsx
    │
    ├── constants/
    │   └── index.js
    │
    ├── context/
    │   └── ExpenseContext.jsx
    │
    ├── utils/
    │   ├── formatters.js
    │   ├── smartParser.js
    │   └── financialInsights.js
    │
    └── components/
        ├── Navbar.jsx
        ├── StatCards.jsx
        ├── ChartsSection.jsx
        ├── FinancialInsightsCard.jsx
        ├── TransactionList.jsx
        ├── TransactionModal.jsx
        ├── SmartQuickAddModal.jsx
        ├── BudgetModal.jsx
        ├── SubscriptionsView.jsx
        ├── SplitBillModal.jsx
        └── CategoryIcon.jsx
```

### Core Application Modules

| Module | Responsibility |
| :--- | :--- |
| `ExpenseContext.jsx` | Global state, CRUD, filters and persistence |
| `smartParser.js` | Natural language transaction extraction |
| `financialInsights.js` | Health score, spending rate and insights |
| `formatters.js` | Currency, date and relative-time formatting |
| `StatCards.jsx` | Financial summary indicators |
| `ChartsSection.jsx` | Interactive financial charts |
| `TransactionList.jsx` | Transaction history, search and filtering |
| `BudgetModal.jsx` | Category budget configuration |
| `SubscriptionsView.jsx` | Recurring payment management |
| `SplitBillModal.jsx` | Shared expense calculations |
| `FinancialInsightsCard.jsx` | Automated financial suggestions |

---

## 🚀 Getting Started

### Prerequisites

Ensure the following are installed:

- Node.js
- npm
- Git
- Modern web browser

### Step 1 — Open the Project

Clone or download this repository and navigate to the project directory.

### Step 2 — Install Dependencies

```bash
npm install
```

### Step 3 — Start Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

Depending on the Vite configuration, this may be:

```text
http://localhost:3000
```

### Step 4 — Build for Production

```bash
npm run build
```

The optimized production files are generated in:

```text
dist/
```

---

## 💾 Local-First Data Management

SpendWise PRO uses browser-based persistence to provide a lightweight experience without requiring a dedicated backend database.

### Data Management Features

- Automatic transaction persistence.
- Budget configuration storage.
- Subscription record storage.
- Application preference management.
- CSV transaction export.
- JSON data backup.
- Demo data restoration.

### Export Formats

| Format | Use Case |
| :--- | :--- |
| CSV | Microsoft Excel and Google Sheets |
| JSON | Structured application data backup |

LocalStorage is browser-specific. Clearing browser data may remove saved records, so regular exports are recommended.

---

## 🔐 Privacy & Responsible Financial Intelligence

SpendWise PRO follows a local-first approach.

- No mandatory account registration.
- No dedicated cloud database required.
- No external AI API required for the current insights engine.
- Financial records are stored locally in the browser.
- Users can export their financial information.

LocalStorage is not encrypted secure storage. Avoid storing banking credentials, card numbers, passwords or other highly sensitive information.

> SpendWise PRO is a personal finance management tool. Its financial health scores, projections and suggestions are informational and do not constitute professional financial advice.

---

## 🌟 What Makes SpendWise PRO Different?

| Capability | Basic Expense Tracker | SpendWise PRO |
| :--- | :---: | :---: |
| Transaction Management | ✓ | ✓ |
| Expense Categories | ✓ | ✓ |
| Financial Charts | Varies | ✓ |
| Natural Language Entry | Varies | ✓ |
| Financial Health Score | Varies | ✓ |
| Automated Insights | Varies | ✓ |
| Budget Alerts | Varies | ✓ |
| Subscription Tracking | Varies | ✓ |
| Smart Bill Splitting | Varies | ✓ |
| Multi-Currency Formatting | Varies | ✓ |
| CSV & JSON Export | Varies | ✓ |
| Local-First Architecture | Varies | ✓ |

---

## 🎯 Potential Applications

SpendWise PRO can be used for:

- Personal financial management
- Student expense tracking
- Freelancer income management
- Household budget planning
- Travel expense management
- Shared accommodation expenses
- Subscription cost monitoring
- Small-scale financial planning

---

## 🔮 Development Roadmap

### Current Features

- [x] Income and expense management
- [x] Smart NLP transaction entry
- [x] Interactive financial dashboard
- [x] Financial health score
- [x] Automated financial insights
- [x] Category budget management
- [x] Subscription tracking
- [x] Smart bill splitting
- [x] LocalStorage persistence
- [x] CSV and JSON export
- [x] Multi-currency formatting
- [x] Dark mode

### Future Enhancements

- [ ] User authentication
- [ ] Secure cloud database integration
- [ ] Cross-device synchronization
- [ ] AI chatbot financial assistant
- [ ] OCR-based receipt scanning
- [ ] Voice-based transaction entry
- [ ] Live currency exchange rates
- [ ] Savings goal management
- [ ] Monthly financial reports
- [ ] PDF statement export
- [ ] Subscription renewal notifications
- [ ] Progressive Web App (PWA)
- [ ] Mobile application
- [ ] Machine learning-based spending forecasts
- [ ] Advanced financial anomaly detection
- [ ] Automated testing and CI/CD pipeline

---

## 🤝 Contributing

Contributions, feature suggestions, bug reports and improvements are welcome.

1. Fork this repository.
2. Create a feature branch.

```bash
git checkout -b feature/new-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature/new-feature
```

5. Open a pull request.

---

## 👨‍💻 Developer

### Loga Pranesh S

**M.Sc. Computer Science**

Passionate about Software Development, Artificial Intelligence, Modern Web Applications, UI/UX Design and Intelligent Automation.

---

<div align="center">

## ⭐ Support This Project

If you find SpendWise PRO useful or interesting, consider giving this repository a star.

**Your finances. Your decisions. Your future.**

### 💰 SpendWise PRO

*Making every transaction count.*

**Built with React, JavaScript & Financial Intelligence.**

</div>
