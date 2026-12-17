# Case Study — Office Location and Resource Allocation Optimization

## 1. Project Overview

This project addresses a multi-objective optimization problem involving strategic office location, employee allocation, and customer assignment under operational and financial constraints.

The main purpose is to support management in determining which new offices to open, how to allocate employees across selected offices, and how to assign customers to each office while maintaining operational efficiency, employee satisfaction, and service reliability.

The project combines data analysis, mathematical optimization, heuristic methods, and simulation to support data-driven decision-making.

## 2. Business Objectives

The company aims to achieve three primary objectives:

- **Maximize employee satisfaction:** Assign employees to offices according to their individual location preferences.
- **Minimize travel time:** Reduce the time employees spend traveling to customers.
- **Maximize service reliability:** Minimize the frequency of customer visit requests that cannot be fulfilled on the requested day.

These objectives may conflict, requiring an evaluation of trade-offs between employee satisfaction, operational efficiency, and service quality.

## 3. Operational and Financial Constraints

| Constraint | Description |
|---|---|
| Monthly rental budget | Maximum of €50,000 |
| Working hours | 8 hours per employee per working day |
| Staff availability | Normally 80% of assigned employees are available for customer visits |
| Office capacity | Employee assignments must respect each office's maximum capacity |
| Transportation | Customer visits are conducted using company cars |
| Route origin | Each trip must start at the employee's assigned office |
| Route destination | Each trip must end at the employee's assigned office |
| Route duration | Total expected driving and customer visit time must not exceed 8 hours |
| Overtime | Occasional overtime is acceptable when actual visits exceed their expected duration |

## 4. Datasets

Four datasets are provided as inputs for the analysis.

| Dataset | Description |
|---|---|
| `employees.csv` | Employee preferences for each potential office. Higher values indicate stronger preferences. |
| `offices.csv` | Candidate office locations, monthly rental costs, and maximum employee capacities. |
| `ClientLocations.csv` | Geographical locations of all customers. |
| `visits.csv` | Historical customer visit records used to analyze and estimate service demand. |

## 5. Decision Variables

The optimization problem involves three fundamental decisions:

- **Facility location:** Which candidate offices should be opened?
- **Employee allocation:** Which employees should be assigned to each selected office?
- **Customer assignment:** Which office should be responsible for serving each customer?

## 6. Methodological Approach

The proposed methodology consists of the following stages:

### 6.1. Data Loading and Exploratory Analysis

- Load and validate the input datasets.
- Identify missing values and inconsistencies.
- Analyze employee preferences and office characteristics.
- Explore geographical customer distributions and historical visit patterns.

### 6.2. Demand Estimation and Travel Time Analysis

- Estimate customer demand using historical visit data.
- Analyze demand variability.
- Estimate travel times between offices and customer locations.
- Evaluate expected service workloads.

### 6.3. Facility Location and Assignment

- Evaluate candidate office configurations.
- Allocate employees according to preferences and office capacities.
- Assign customers to selected offices.
- Ensure compliance with the monthly rental budget.

### 6.4. Multi-Objective Optimization

Evaluate alternative solutions considering:

- Employee satisfaction.
- Expected travel time.
- Customer service reliability.
- Operational feasibility.

### 6.5. Heuristic Optimization

Develop computationally efficient methods to identify high-quality, feasible solutions without requiring proof of global optimality.

### 6.6. Routing and Simulation

Use routing and simulation primarily to evaluate candidate solutions under uncertain customer demand and visit durations.

Assess whether the proposed office configuration provides sufficient operational capacity to satisfy daily customer requests.

### 6.7. Simulation-Based Local Search

Explore neighboring solutions and evaluate potential improvements through simulation-based performance measures.

## 7. Key Performance Indicators (KPIs)

The following indicators are proposed to evaluate solution performance:

| KPI | Desired Direction |
|---|---|
| Employee satisfaction score | Maximize |
| Customer visit fulfillment rate | Maximize |
| Unfulfilled visit request rate | Minimize |
| Total travel time | Minimize |
| Average travel time per visit | Minimize |
| Monthly rental cost | Minimize |
| Overtime frequency | Minimize |
| Employee workload balance | Improve |
| Office capacity utilization | Optimize |

## 8. Repository Structure

```text
CaseStudy/
├── CaseStudy.ipynb
├── ClientLocations.csv
├── employees.csv
├── offices.csv
├── visits.csv
└── README.md
```

The main Jupyter Notebook, `CaseStudy.ipynb`, contains the project analysis, optimization methodology, and solution development.

## 9. Getting Started

### Prerequisites

- Python
- Jupyter Notebook or JupyterLab
- Git
- Visual Studio Code (recommended)
- Python and Jupyter extensions for VS Code

### Clone the Repository

```bash
git clone https://github.com/ferchiss1/CaseStudy.git
cd CaseStudy
```

### Open the Project

```bash
code .
```

Open `CaseStudy.ipynb`, select an appropriate Python kernel, install any required dependencies, and execute the notebook cells sequentially.

Keep the CSV files in the project directory to preserve relative file paths.

## 10. Collaboration Workflow

Each team member should work on a separate branch to avoid conflicts and maintain the stability of the main branch.

### Update the Local Repository

```bash
git switch main
git pull origin main
```

### Create a Working Branch

```bash
git switch -c feature/task-name
```

### Commit Changes

```bash
git add .
git commit -m "Describe the implemented changes"
```

### Push Changes

```bash
git push -u origin feature/task-name
```

### Submit a Pull Request

Create a Pull Request on GitHub to review and merge changes into the `main` branch.

### Collaboration Guidelines

- Avoid committing directly to `main`.
- Synchronize the repository before starting a new task.
- Use descriptive branch names and commit messages.
- Document assumptions and methodological decisions.
- Maintain reproducibility and consistency across notebook sections.
- Avoid modifying the original datasets without documenting the changes.
- Coordinate notebook modifications to prevent merge conflicts.

## 11. Expected Deliverables

- Recommended office configuration.
- Employee-to-office assignments.
- Customer-to-office assignments.
- Estimated monthly rental costs.
- Employee satisfaction assessment.
- Travel time and workload analysis.
- Customer service reliability assessment.
- Simulation results and sensitivity analysis.
- Final management recommendations.

## 12. Project Status

**In progress**

The methodology, optimization models, simulation results, and final recommendations will be updated throughout the development of the project.

---

**Case Study | Operations Research, Multi-Objective Optimization and Business Analytics**