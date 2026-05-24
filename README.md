<div align="center">

```
██████╗  ██████╗ ██╗    ██╗███████╗██████╗     ██████╗ ██╗
██╔══██╗██╔═══██╗██║    ██║██╔════╝██╔══██╗    ██╔══██╗██║
██████╔╝██║   ██║██║ █╗ ██║█████╗  ██████╔╝    ██████╔╝██║
██╔═══╝ ██║   ██║██║███╗██║██╔══╝  ██╔══██╗    ██╔══██╗██║
██║     ╚██████╔╝╚███╔███╔╝███████╗██║  ██║    ██████╔╝██║
╚═╝      ╚═════╝  ╚══╝╚══╝ ╚══════╝╚═╝  ╚═╝    ╚═════╝ ╚═╝
```

### 📊 Sales Intelligence Dashboard · Built with Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)
![Release](https://img.shields.io/badge/Release-2026.05-blue?style=for-the-badge)
![Visuals](https://img.shields.io/badge/Visuals-13-purple?style=for-the-badge)

> *"Turning raw transactions into razor-sharp business intelligence — one visual at a time."*

</div>

---

## 🌟 What Is This?

**project_01.pbix** is a single-page Power BI dashboard designed to give business stakeholders a **360° view of sales performance**. From top-spending customers to regional profit trends, it transforms raw order data into visuals that actually answer the questions decision-makers are asking.

No more digging through spreadsheets. No more guessing which category is bleeding margin. Just clean, interactive intelligence.

---

## 🗂️ Data Architecture

The report is powered by **two core tables**:

```
┌─────────────────────────┐       ┌──────────────────────────────┐
│         ORDERS          │       │           DETAILS             │
│─────────────────────────│       │──────────────────────────────│
│ 📅 Order Date           │◄──────│ 🏷️  Category                 │
│ 👤 Customer Name        │       │ 🔖 Sub-Category               │
│ 📍 State                │       │ 💳 Payment Mode               │
│ 🗓️  Month / Quarter     │       │ 📦 Quantity                   │
│                         │       │ 💰 Amount                     │
│                         │       │ 📈 Profit                     │
└─────────────────────────┘       └──────────────────────────────┘
```

---

## 📐 Dashboard Visuals At a Glance

The single report page packs **13 interactive visuals** covering every angle of sales performance:

| # | Visual Type | What It Reveals |
|---|-------------|-----------------|
| 📊 | **Column Chart** | Sales trend over time (Month / Quarter) |
| 📊 | **Column Chart** | Top customers by revenue |
| 📉 | **Bar Chart** | Profit by Sub-Category |
| 📉 | **Bar Chart** | Amount by State |
| 🍩 | **Donut Chart** | Sales split by Category |
| 🍩 | **Donut Chart** | Revenue distribution by Payment Mode |
| 🔢 | **Card** | Total Quantity Sold |
| 🔢 | **Card** | Total Amount |
| 🔢 | **Card** | Total Profit |
| 🔢 | **Card** | Average Order Value (AOV) |
| 🎚️ | **Slicer** | Filter by State |
| 🎚️ | **Slicer** | Additional dimension filter |
| 🏷️ | **Text Box** | Report title / branding |

---

## 📏 Key Metrics Tracked

| Metric | Description |
|--------|-------------|
| **Sum of Amount** | Total revenue generated across all orders |
| **Sum of Profit** | Net profit after costs |
| **Sum of Quantity** | Total units sold |
| **Sum of AOV** | Average Order Value — a key health metric |

---

## 🎛️ Filters & Interactivity

The dashboard is fully interactive:

- 🗺️ **Filter by State** — Drill into any region's performance instantly
- 📅 **Time slicing** — Toggle between monthly and quarterly views
- 🖱️ **Cross-filtering** — Click any visual to filter the entire page

---

## 🚀 Getting Started

### Prerequisites
- **Power BI Desktop** (free) — [Download here](https://powerbi.microsoft.com/desktop/)
- OR **Power BI Service** (browser-based)

### Open the Report

```bash
# Clone this repository
git clone https://github.com/your-username/your-repo.git

# Navigate to the folder
cd your-repo

# Open the file in Power BI Desktop
start project_01.pbix        # Windows
open project_01.pbix         # macOS (if Power BI is installed)
```

Or simply double-click `project_01.pbix` if Power BI Desktop is installed.

---

## 🗺️ Repository Structure

```
📁 your-repo/
│
├── 📊 project_01.pbix        ← Main Power BI report file
└── 📄 README.md              ← You are here
```

---

## 🧱 Built With

| Tool | Role |
|------|------|
| **Power BI Desktop** | Dashboard design & DAX measures |
| **Power BI Service (Cloud)** | Published & shared via cloud |
| **VertiPaq Engine** | In-memory columnar data model |
| **DAX** | Calculated metrics (AOV, Profit, etc.) |

---

## 💡 Insights You Can Unlock

With this dashboard, you can instantly answer questions like:

- 🔍 *Which state is driving the most revenue?*
- 🔍 *Which product sub-category has the highest profit margin?*
- 🔍 *How does sales volume shift across quarters?*
- 🔍 *Who are the top 10 customers by order value?*
- 🔍 *What payment methods do customers prefer?*

---

## 📬 Contributing

Got a suggestion or want to extend the report with more pages?

1. Fork the repository
2. Make your changes in Power BI Desktop
3. Save and commit the `.pbix` file
4. Open a Pull Request with a description of what you added

---

## 📄 License

This project is open for learning and portfolio use.
Feel free to fork, remix, and build on it — just give credit where it's due. 🙌

---

<div align="center">

Made with 💛 and a lot of DAX

⭐ **Star this repo if it helped you!** ⭐

</div>
