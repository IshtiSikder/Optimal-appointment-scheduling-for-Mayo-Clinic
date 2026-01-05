# Optimal Appointment Scheduling for Chemotherapy Outpatient Units

[![Python](https://img.shields.io/badge/Python-3.7%2B-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Operations Research](https://img.shields.io/badge/Operations%20Research-MILP-green)](https://en.wikipedia.org/wiki/Integer_programming)

> **An intelligent appointment scheduling system using Mixed-Integer Linear Programming (MILP) to optimize chemotherapy outpatient scheduling with configurable override policies and resource constraints.**

Developed for Mayo Clinic's Chemotherapy Outpatient Unit to maximize patient accommodation while minimizing scheduling overrides and nurse workload violations.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technical Approach](#technical-approach)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Override Policies](#override-policies)
- [Outputs](#outputs)
- [Example Workflow](#example-workflow)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [Citation](#citation)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

Healthcare appointment scheduling is a complex optimization problem that balances multiple competing objectives: maximizing patient access, minimizing wait times, optimizing resource utilization, and maintaining quality of care. This project addresses these challenges through mathematical optimization.

### Problem Statement

Chemotherapy outpatient units face daily scheduling challenges:
- **Multiple patient types** with different treatment durations (30-360 minutes)
- **Limited nurse capacity** with varying patient-to-nurse ratios
- **Fixed appointment templates** that may not accommodate daily demand fluctuations
- **Need for schedule flexibility** while maintaining operational efficiency

### Solution

This system implements a **Mixed-Integer Linear Programming (MILP)** optimization model that:
1. Takes existing appointment templates as a baseline
2. Applies intelligent override policies to accommodate more patients
3. Validates nurse workload constraints
4. Generates optimized daily schedules with minimal disruption

---

## Key Features

- **Mathematical Optimization**: MILP-based scheduling using Gurobi solver
- **Patient Classification**: Handles 7 different treatment duration types (30, 60, 120, 180, 240, 300, 360 minutes)
- **Configurable Override Policies**: 3 prioritized policies for schedule flexibility
- **Resource Validation**: Nurse workload analysis with patient-to-nurse ratio constraints
- **Multi-Day Planning**: Processes 22-day patient influx samples
- **Detailed Reporting**: Excel outputs with schedule breakdowns and violation analysis
- **Policy Transparency**: Text logs showing when and how overrides were applied

---

## Technical Approach

### Optimization Model

**Objective Function**: Maximize patient accommodation while minimizing template overrides

**Decision Variables**:
- `x[i,t]`: Number of patients of type `i` (treatment duration) scheduled at time slot `t`

**Constraints**:
- Template capacity limits
- Patient influx demand
- Time slot availability (15-minute intervals, 44 slots per day)
- Override policy priorities (L3 > L4 > L5)

**Solver**: [Gurobi Optimizer](https://www.gurobi.com/) - Industry-leading MILP solver

### Override Policy Framework

Three prioritized policies allow flexible template modification:
1. **Policy 1** (Highest Priority - L3=1): [See OverridePolicies.pdf]
2. **Policy 2** (Medium Priority - L4=2): [See OverridePolicies.pdf]
3. **Policy 3** (Lowest Priority - L5=3): [See OverridePolicies.pdf]

*Detailed policy descriptions available in `OverridePolicies.pdf`*

---

## Installation

### Prerequisites

- Python 3.7 or higher
- Anaconda (recommended) or virtualenv
- Gurobi Optimizer (requires academic or commercial license)

### Step 1: Clone the Repository

```bash
git clone https://github.com/IshtiSikder/Optimal-appointment-scheduling-for-Mayo-Clinic.git
cd Optimal-appointment-scheduling-for-Mayo-Clinic
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Configure Gurobi License

Follow [Gurobi's installation guide](https://www.gurobi.com/documentation/quickstart.html) to set up your license.

For academic users:
```bash
# Request free academic license at: https://www.gurobi.com/academia/academic-program-and-licenses/
grbgetkey YOUR-LICENSE-KEY
```

---

## Usage

### Quick Start

```bash
# 1. Prepare your data files (sample.csv, template.csv, nurses.xlsx)
# 2. Run the optimization
python "chemo current.py"

# 3. Validate nurse workload
python "vln ovrride current.py"
```

### Detailed Usage Steps

#### 1. Prepare Input Data

**`sample.csv`**: Patient influx data
- Rows: 22 workdays
- Columns: 7 patient types (30, 60, 120, 180, 240, 300, 360 minutes)
- Values: Number of patients of each type expected per day

**`template.csv`**: Current appointment scheduling template
- Rows: Time slots (15-minute intervals)
- Columns: Patient types
- Values: Baseline capacity per slot

**`nurses.xlsx`**: Nurse distribution
- Sheet: 'Nurses'
- Data: Nurse availability by time slot

#### 2. Run Optimization Engine

```bash
python "chemo current.py"
```

**What it does**:
- Reads patient demand from `sample.csv`
- Loads baseline template from `template.csv`
- Applies 3 override policies with priorities
- Generates optimized schedules for each of 22 samples
- Creates `output.xlsx` and `.txt` log files

**Customizing Policy Priorities** (Lines 181-183):
```python
L3 = 1  # Policy 1 priority (1 = highest)
L4 = 2  # Policy 2 priority
L5 = 3  # Policy 3 priority (3 = lowest)
```

Change values 1-3 to reorder policy application.

#### 3. Validate Nurse Workload

```bash
python "vln ovrride current.py"
```

**What it does**:
- Reads optimized schedules from `output.xlsx`
- Reads nurse distribution from `nurses.xlsx`
- Calculates patient-to-nurse ratio violations
- Generates `final current.xlsx` with violation analysis

---

## Project Structure

```
Optimal-appointment-scheduling-for-Mayo-Clinic/
│
├── chemo current.py           # Core MILP optimization engine
├── vln ovrride current.py     # Nurse workload validation module
├── Override_codes.ipynb       # Jupyter notebook with implementation
│
├── sample.csv                 # Input: 22-day patient influx data
├── template.csv               # Input: Current appointment template
├── nurses.xlsx                # Input: Nurse distribution data
│
├── OverridePolicies.pdf       # Documentation: Policy descriptions
├── README.md                  # This file
├── requirements.txt           # Python dependencies
└── LICENSE                    # GNU GPL v3 License
│
└── (Generated outputs after running):
    ├── output.xlsx            # Optimized schedules per sample day
    ├── sample_1.txt           # Policy logs for day 1
    ├── sample_2.txt           # Policy logs for day 2
    ├── ...
    └── final current.xlsx     # Nurse violation analysis
```

---

## Override Policies

The system implements 3 configurable override policies to provide scheduling flexibility while maintaining operational constraints. Each policy has an associated priority level (L3, L4, L5).

**Policy Priority System**:
- Lower number = Higher priority
- Default: L3=1 (Policy 1), L4=2 (Policy 2), L5=3 (Policy 3)
- Customizable in `chemo current.py` (lines 181-183)

**Detailed Policy Descriptions**: See `OverridePolicies.pdf` for comprehensive policy definitions, constraints, and examples.

---

## Outputs

### 1. `output.xlsx` - Optimized Appointment Schedules

- **Format**: Multi-sheet Excel workbook
- **Sheets**: One per sample day (22 total)
- **Content**: Optimized patient appointments by type and time slot
- **Use**: Daily scheduling reference for clinic staff

### 2. `sample_X.txt` - Policy Application Logs

- **Format**: Text files (one per sample day)
- **Content**:
  - Number of times each policy was applied
  - Specific time slots where overrides occurred
  - Policy priority resolution details
- **Use**: Audit trail and policy effectiveness analysis

### 3. `final current.xlsx` - Nurse Workload Analysis

- **Format**: Single Excel workbook
- **Columns**:
  - Sample day number
  - 3:1 patient-to-nurse ratio violations
  - 1:1 patient-to-nurse ratio violations (high-acuity)
  - Total overrides applied
- **Use**: Resource planning and nurse staffing validation

---

## Example Workflow

```bash
# Step 1: Set up your environment
conda create -n mayo_scheduling python=3.9
conda activate mayo_scheduling
pip install -r requirements.txt

# Step 2: Prepare your data
# - Edit sample.csv with your patient demand data
# - Edit template.csv with your current template
# - Edit nurses.xlsx with your nurse staffing

# Step 3: Run optimization
python "chemo current.py"
# Expected runtime: 2-10 minutes depending on data size
# Output: output.xlsx + 22 .txt files

# Step 4: Validate nurse constraints
python "vln ovrride current.py"
# Expected runtime: < 1 minute
# Output: final current.xlsx

# Step 5: Review results
# - Open output.xlsx to see optimized schedules
# - Check sample_X.txt files for override details
# - Review final current.xlsx for nurse violations
```

---

## Future Enhancements

### Planned Features
- [ ] Support for additional patient types and treatment durations
- [ ] Real-time optimization API for integration with EHR systems
- [ ] Multi-objective optimization (minimize wait time + maximize throughput)
- [ ] Stochastic patient arrival modeling
- [ ] Integration with healthcare ERP systems (ERPNext/Marley Health)

### Potential Extensions
- [ ] Machine learning for demand forecasting
- [ ] Multi-site scheduling optimization
- [ ] Equipment resource constraints (chemotherapy chairs, infusion pumps)
- [ ] Patient preference modeling
- [ ] Emergency appointment insertion logic

### Open-Source Solver Support
- [ ] Investigate alternatives to Gurobi (PuLP, OR-Tools, CVXPY)
- [ ] Enable deployment without commercial solver licenses

---

## Contributing

Contributions are welcome! This project is particularly suitable for:

- **Healthcare Operations Researchers**: Enhance optimization models
- **Healthcare IT Developers**: Build integrations with EHR/HIS systems
- **Data Scientists**: Add predictive analytics for demand forecasting
- **Healthcare Practitioners**: Provide domain expertise and validation

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Areas for Contribution

- Documentation improvements
- Test case development
- Additional override policy implementations
- Integration with healthcare platforms (ERPNext, Marley Health, OpenEMR)
- Performance optimization
- Visualization dashboards

---

## Citation

If you use this work in academic research, please cite:

```bibtex
@software{sikder2023mayo_scheduling,
  author = {Sikder, Ishti},
  title = {Optimal Appointment Scheduling for Chemotherapy Outpatient Units},
  year = {2023},
  publisher = {GitHub},
  url = {https://github.com/IshtiSikder/Optimal-appointment-scheduling-for-Mayo-Clinic}
}
```

---

## License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](LICENSE) file for details.

**Key License Terms**:
- ✅ Commercial use allowed
- ✅ Modification allowed
- ✅ Distribution allowed
- ⚠️ Must disclose source code
- ⚠️ Must use same license for derivatives
- ⚠️ Must state changes made

---

## Acknowledgments

- **Mayo Clinic** - For providing the real-world problem context and data collaboration
- **Gurobi Optimization** - For academic licensing of their MILP solver
- **Operations Research Community** - For foundational work in healthcare scheduling optimization

---

## Related Projects

### Healthcare Scheduling & Optimization
- [Marley Health](https://github.com/earthians/marley) - Open-source hospital information system
- [ERPNext Healthcare](https://github.com/frappe/erpnext) - Enterprise resource planning for healthcare
- [LLM-Based Surgical Scheduling](https://github.com/Linyan0115/LLM-Based-Surgical-Scheduling-Optimization) - MILP + LLM for surgical scheduling

### Operations Research Resources
- [Awesome Healthcare AI](https://github.com/medtorch/awesome-healthcare-ai) - Curated healthcare AI tools
- [Awesome Operations Research](https://github.com/joaojunior/awesome-operational_research) - OR solvers and resources

---

## Contact

**Project Maintainer**: Ishti Sikder

- GitHub: [@IshtiSikder](https://github.com/IshtiSikder)
- Repository: [Optimal-appointment-scheduling-for-Mayo-Clinic](https://github.com/IshtiSikder/Optimal-appointment-scheduling-for-Mayo-Clinic)

For questions, issues, or collaboration inquiries, please [open an issue](https://github.com/IshtiSikder/Optimal-appointment-scheduling-for-Mayo-Clinic/issues) on GitHub.

---

<div align="center">

**⭐ If you find this project useful, please consider giving it a star!**

Made with ❤️ for improving healthcare operations

</div>
