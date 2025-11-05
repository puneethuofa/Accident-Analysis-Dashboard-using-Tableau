# 🛫 Airport Accident Analysis Dashboard (Tableau)

### 📌 Project Overview

The **Airport Accident Analysis Dashboard** is an interactive **Tableau visualization project** designed to analyze and uncover insights from historical aviation accident data.
The dashboard aims to identify trends in **accident frequency, severity, aircraft type involvement, locations, and causes**, helping aviation safety teams and analysts understand patterns that contribute to incidents and improve overall flight safety.

---

## 🎯 Objective

To explore and visualize key aviation safety metrics to:

* Track **accident occurrences over time** across airlines, aircraft types, and regions.
* Identify **common causes and patterns** in aviation incidents.
* Analyze **fatality rates** and **flight outcomes** to improve future safety standards.
* Provide a **decision-support visualization** for aviation regulatory bodies, airport authorities, and airlines.

---

## 🧾 Dataset Description

The dataset (**`Airport Accident Data.xlsx`**) contains details of historical aviation incidents reported globally, including aircraft information, accident outcomes, and human impact statistics.

| **Column Name** | **Description**                                      |
| --------------- | ---------------------------------------------------- |
| `Date`          | Date of the accident                                 |
| `Location`      | City or area where the accident occurred             |
| `Operator`      | Airline or organization operating the aircraft       |
| `Flight #`      | Flight number (if available)                         |
| `Route`         | Flight path or route details                         |
| `Aircraft Type` | Model or type of aircraft involved                   |
| `Registration`  | Tail number or registration code of the aircraft     |
| `cn/In`         | Construction number or internal identification       |
| `Aboard`        | Total number of people on board                      |
| `Fatalities`    | Number of deaths resulting from the accident         |
| `Ground`        | Number of people killed or injured on the ground     |
| `Survivors`     | Passengers and crew who survived the crash           |
| `Summary`       | Brief description of the accident and probable cause |

---

## ⚙️ Data Preparation

Before building the Tableau dashboard, several **data transformation and cleaning** steps were performed in Excel and Tableau Prep:

1. **Data Cleaning:**

   * Removed missing or incomplete records.
   * Standardized date and aircraft type formats.
   * Filled missing geographic fields using lookup references.

2. **Feature Engineering:**

   * Derived new metrics like *Survival Rate (%)* and *Fatality Rate (%)*.
   * Created temporal fields (Year, Month) for time-series analysis.

3. **Categorization:**

   * Grouped aircraft types (Commercial, Cargo, Military, Private).
   * Classified accidents by severity based on fatality count.

---

## 📊 Dashboard Components

### 1️⃣ **Accidents Overview**

* **KPIs Displayed:**

  * Total Accidents
  * Total Fatalities
  * Average Survival Rate
  * Highest Accident Year
* **Insight:** Provides an at-a-glance view of overall aviation safety metrics, including total incidents and fatal outcomes.

---

### 2️⃣ **Yearly Accident Trend**

* **Visualization Type:** Line Chart
* **Purpose:** Displays the annual count of accidents, showing peaks and declines over time.
* **Insight:** Highlights time periods with increased accident frequency, helping identify potential changes in aviation regulations or safety improvements.

---

### 3️⃣ **Geographical Distribution (Map View)**

* **Visualization Type:** Map (Geographic Scatter)
* **Purpose:** Plots accident occurrences worldwide by **latitude and longitude**.
* **Insight:** Reveals high-risk regions or routes with repeated safety concerns, providing spatial awareness for authorities.

---

### 4️⃣ **Operator and Aircraft Type Analysis**

* **Visualization Type:** Bar Charts
* **Purpose:** Shows the number of accidents by airline/operator and by aircraft model.
* **Insight:** Identifies carriers or aircraft types with higher reported incidents—useful for maintenance and design reviews.

---

### 5️⃣ **Fatalities vs Survivors**

* **Visualization Type:** Dual Bar / Side-by-Side Bar Chart
* **Purpose:** Compares total fatalities and survivors for each year or incident.
* **Insight:** Helps visualize improvements in **survivability trends** and **safety advancements** over time.

---

### 6️⃣ **Accident Summary Details**

* **Visualization Type:** Table View
* **Purpose:** Displays descriptive details of each recorded accident including cause, aircraft type, and impact summary.
* **Insight:** Enables investigators and analysts to drill down into specific cases for detailed contextual understanding.

---

## 💡 Key Insights

* **Temporal Trends:** A visible decline in accident frequency post-2000, likely due to stricter international aviation safety regulations.
* **Geographic Hotspots:** Higher concentration of incidents in regions with heavy air traffic (North America, Europe, and parts of Asia).
* **Aircraft Type:** Older commercial and military aircraft contribute disproportionately to total accidents.
* **Survival Patterns:** Average survival rate shows improvement in recent years, suggesting better safety protocols and emergency response systems.
* **Fatalities:** A handful of mass-casualty events contribute significantly to total fatalities, indicating the need for route- or aircraft-specific interventions.

---

## 🧠 Business / Analytical Impact

This analysis helps stakeholders in aviation safety and operations to:

* Recognize **safety-critical patterns** and **recurring risk factors**.
* Improve **training and maintenance** priorities based on historical data.
* Support **policy formulation** and **risk management strategies** for aviation authorities.
* Enhance **communication of data-driven safety trends** through interactive dashboards.

---

## 🛠️ Tools & Technologies

| **Tool**                         | **Purpose**                                                      |
| -------------------------------- | ---------------------------------------------------------------- |
| **Tableau Desktop**              | Interactive dashboard design and analytics visualization         |
| **Microsoft Excel**              | Data cleaning, validation, and preprocessing                     |
| **Calculated Fields (Tableau)**  | Derived KPIs like Fatality Rate and Survival Rate                |
| **Parameters & Filters**         | Enable dynamic interaction across timeline, aircraft, and region |
| **Geographic Maps & Bar Charts** | For spatial and categorical pattern analysis                     |

---

## 🧩 Skills Demonstrated

* Data Cleaning and Preparation
* Data Visualization & Storytelling
* KPI and Metric Derivation
* Time-Series & Geographic Analysis
* Tableau Dashboard Development
* Analytical Reporting and Interpretation

---

## 📁 Deliverables

* **Tableau Workbook:** `Airport Accident Analysis.twbx`
* **Dataset:** `Airport Accident Data.xlsx`
* **Dashboard Preview:**
  ![Airport Accident Analysis Dashboard](./Airport_Accident_Dashboard_Preview.png)

---

## 🚀 Outcome

The **Airport Accident Analysis Dashboard** effectively visualizes large-scale accident data into intuitive and actionable insights.
By transforming static aviation logs into dynamic visual intelligence, the project supports **data-driven safety improvements**, **policy adjustments**, and **operational excellence** in the global aviation sector.

---

## 👨‍💻 Author

**Puneeth Vijay Krishna Samarla**
M.S. in Information Science (Machine Learning), University of Arizona
📧 [puneethvks9@email.com](mailto:puneethvks9@email.com)
🔗 [LinkedIn](https://www.linkedin.com/in/puneeth-samarla)
