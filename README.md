# SmartOPD-AI-Hospital-Management
An AI-powered hospital OPD management assistant designed to support patient registration, appointment scheduling, queue management and hospital operational intelligence using synthetic data.

from pathlib import Path
import ast
import json
import re

ROOT = Path(__file__).resolve().parent

# ------------------------------------------------
# 1. PROJECT SOURCE CODE ANALYSIS
# ------------------------------------------------

IGNORE_DIRS = {
    ".git", ".venv", "venv", "node_modules",
    "__pycache__", "dist", "build"
}

files = [
    p for p in ROOT.rglob("*")
    if p.is_file()
    and not any(part in IGNORE_DIRS for part in p.parts)
    and p.name != "generate_readme.py"
]

extensions = {p.suffix.lower() for p in files}

technologies = set()

if ".py" in extensions:
    technologies.add("Python")

if any(p.name == "requirements.txt" for p in files):
    technologies.add("Python dependencies (requirements.txt)")

if any(p.name == "package.json" for p in files):
    technologies.add("Node.js / JavaScript ecosystem")

if ".js" in extensions or ".jsx" in extensions:
    technologies.add("JavaScript")

if ".ts" in extensions or ".tsx" in extensions:
    technologies.add("TypeScript")

if ".html" in extensions:
    technologies.add("HTML")

if ".css" in extensions:
    technologies.add("CSS")

if any(p.name == "Dockerfile" for p in files):
    technologies.add("Docker")

# Read dependency files
dependencies = []

req = ROOT / "requirements.txt"
if req.exists():
    dependencies += [
        line.strip()
        for line in req.read_text(errors="ignore").splitlines()
        if line.strip() and not line.startswith("#")
    ]

package = ROOT / "package.json"
if package.exists():
    try:
        data = json.loads(package.read_text())
        dependencies += list(
            data.get("dependencies", {}).keys()
        )
        dependencies += list(
            data.get("devDependencies", {}).keys()
        )
    except (json.JSONDecodeError, OSError):
        pass

# Identify likely application entry points
entry_names = {
    "app.py", "main.py", "server.py",
    "index.js", "index.html", "streamlit_app.py"
}

entry_points = [
    str(p.relative_to(ROOT))
    for p in files if p.name.lower() in entry_names
]

# Identify likely datasets
dataset_files = [
    str(p.relative_to(ROOT))
    for p in files
    if p.suffix.lower() in {
        ".csv", ".xlsx", ".json", ".parquet"
    }
]

# Identify test files
test_files = [
    str(p.relative_to(ROOT))
    for p in files
    if "test" in p.name.lower()
]

# Identify screenshot files
screenshots = [
    str(p.relative_to(ROOT))
    for p in files
    if p.suffix.lower() in {".png", ".jpg", ".jpeg"}
    and any(x in str(p).lower()
            for x in ["screenshot", "screenshots", "demo"])
]

# Extract Python imports for additional evidence
python_imports = set()

for p in files:
    if p.suffix == ".py":
        try:
            tree = ast.parse(p.read_text(errors="ignore"))
            for node in ast.walk(tree):
                if isinstance(node, ast.Import):
                    python_imports.update(
                        alias.name.split(".")[0]
                        for alias in node.names
                    )
                elif isinstance(node, ast.ImportFrom) and node.module:
                    python_imports.add(
                        node.module.split(".")[0]
                    )
        except (SyntaxError, OSError):
            pass

# ------------------------------------------------
# 2. CREATE SECURITY-FOCUSED GITIGNORE
# ------------------------------------------------

gitignore = ROOT / ".gitignore"

security_rules = """
# Environment variables and secrets
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
secrets.json
credentials.json
service-account*.json
*secret*
*credentials*

# Python
__pycache__/
*.py[cod]
*.pyo
.venv/
venv/
env/
*.egg-info/
.pytest_cache/
.mypy_cache/

# Node
node_modules/
npm-debug.log*
yarn-debug.log*

# IDE and operating system
.vscode/
.idea/
.DS_Store
Thumbs.db

# Logs and temporary files
*.log
tmp/
temp/

# Local databases and backups
*.sqlite3
*.db
*.bak

# Build outputs
dist/
build/
"""

existing = (
    gitignore.read_text(errors="ignore")
    if gitignore.exists() else ""
)

with gitignore.open("a", encoding="utf-8") as f:
    for line in security_rules.strip().splitlines():
        if line and line not in existing.splitlines():
            f.write("\n" + line)

print("Updated .gitignore")

# ------------------------------------------------
# 3. FORMAT SOURCE CODE INVENTORY
# ------------------------------------------------

def markdown_list(items):
    if not items:
        return "- Not detected; review project manually."
    return "\n".join(f"- `{item}`" for item in items)

technology_text = (
    ", ".join(sorted(technologies))
    if technologies else "Not automatically identified"
)

dependency_text = markdown_list(dependencies)
entry_text = markdown_list(entry_points)
dataset_text = markdown_list(dataset_files)
test_text = markdown_list(test_files)
screenshot_text = markdown_list(screenshots)

# ------------------------------------------------
# 4. GENERATE README
# ------------------------------------------------

readme = f"""# SmartOPD AI

**AI-Assisted Outpatient Department Management System**

---

## 1. Project Title

SmartOPD AI – An AI-Assisted Hospital OPD Management Prototype.

## 2. Student Details

| Field | Details |
|---|---|
| Student Name | [Enter student name] |
| Programme | MBA in Healthcare Management |
| Roll Number | [Enter roll number] |
| Institution | Chitkara University |
| Department | [Enter department] |
| Academic Year | [Enter academic year] |
| Project Guide | [Enter guide name] |

## 3. Project Overview

SmartOPD AI is an academic project exploring how artificial
intelligence and digital technologies can support outpatient
department management in hospitals.

The project aims to demonstrate how hospital operational data
can be organised and analysed to support management decisions,
monitor performance and identify potential operational
inefficiencies.

This is an academic prototype developed using synthetic data.
It is not intended for clinical diagnosis, treatment decisions
or real-world hospital deployment.

## 4. Healthcare Industry Problem Statement

Hospital OPDs may experience challenges such as:

- Long patient waiting times.
- Inefficient patient flow.
- Uneven distribution of workload.
- Delays in consultation.
- Difficulty monitoring operational performance.
- Limited visibility into OPD management indicators.

SmartOPD AI explores a technology-assisted approach to
understanding these operational challenges.

## 5. Research Aim and Objectives

### Aim

To explore the application of AI in improving outpatient
department management and operational efficiency.

### Objectives

1. Understand common OPD management challenges.
2. Explore AI applications in hospital operations.
3. Develop an academic prototype for OPD management.
4. Demonstrate operational performance monitoring.
5. Evaluate the prototype using synthetic data.
6. Identify limitations and opportunities for future development.

## 6. Proposed AI Solution

SmartOPD AI proposes a digital application that explores
AI-assisted analysis of OPD operational information.

The intended solution is to support hospital managers by
organising relevant information and presenting operational
indicators.

**Note:** Actual AI capabilities must be confirmed from the
application implementation before this section is finalised.

## 7. Application Features

### Source Code Inspection

The following files were identified during project inspection:

{entry_text}

### Feature Verification

| Feature | Status |
|---|---|
| OPD registration | [Verify in source code] |
| Appointment management | [Verify in source code] |
| Patient queue management | [Verify in source code] |
| Waiting-time monitoring | [Verify in source code] |
| KPI dashboard | [Verify in source code] |
| AI-based analysis | [Verify in source code] |
| Reports and analytics | [Verify in source code] |

Only mark features as implemented after verifying their
actual functionality.

## 8. Target Users

Potential intended users include:

- Hospital administrators.
- OPD managers.
- Healthcare operations managers.
- Hospital management students.
- Healthcare technology researchers.

## 9. Application Architecture

The architecture must be updated to reflect the actual
application implementation.

Proposed architecture for reference:

```text
        User Interface
              |
              v
     Application Logic
              |
       Data Processing
              |
       AI / Analytics
              |
       KPI Calculation
              |
       Dashboard Output
```

This is a conceptual architecture, not a verified
description of the existing source code.

## 10. Technologies Used

### Automatically Identified Technologies

{technology_text}

### Python Imports

{markdown_list(sorted(python_imports))}

### Project Dependencies

{dependency_text}

Confirm which detected dependencies are actually used
by the application before final submission.

## 11. Synthetic Dataset Description

Dataset files detected:

{dataset_text}

The project should use fictional or synthetic records
for demonstration and academic analysis.

| Dataset Attribute | Description |
|---|---|
| Data type | [Describe actual dataset] |
| Number of records | [Enter verified count] |
| Data fields | [Enter actual columns] |
| Data source | Synthetic data |
| Patient identifiers | [Describe anonymisation] |
| Intended use | Academic demonstration |

Do not include real patient information.

## 12. Seven Hospital Management KPIs

The following are suggested OPD management indicators.
Include only those actually calculated by the application.

| No. | KPI | Measurement |
|---|---|---|
| 1 | Average Waiting Time | Total waiting time / patients |
| 2 | Average Consultation Time | Total consultation time / consultations |
| 3 | Patient Throughput | Patients served per time period |
| 4 | Appointment Adherence | Attended appointments / scheduled appointments × 100 |
| 5 | No-Show Rate | Missed appointments / scheduled appointments × 100 |
| 6 | Patient Satisfaction | Average patient satisfaction score |
| 7 | OPD Utilisation Rate | Actual utilised capacity / available capacity × 100 |

**Important:** These are proposed indicators.
Verify the actual formulas and availability of required
dataset fields before claiming implementation.

## 13. Application Screenshots

Add actual screenshots in the following folder:

`assets/screenshots/`

Suggested screenshots:

- Application homepage.
- OPD dashboard.
- Patient management screen.
- KPI dashboard.
- AI analysis screen.

Replace the placeholders below with actual screenshot paths.

![Application Homepage](assets/screenshots/homepage.png)

![OPD Dashboard](assets/screenshots/dashboard.png)

![KPI Dashboard](assets/screenshots/kpi-dashboard.png)

## 14. Installation and Execution Instructions

### Prerequisites

- Python [required version].
- Git.
- Visual Studio Code or another code editor.

### Step 1: Clone the Repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL]
```

### Step 2: Open Project Directory

```bash
cd SmartOPD-AI
```

### Step 3: Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\\Scripts\\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

If the project uses another dependency manager,
follow its actual installation instructions.

### Step 5: Run Application

[Replace with the actual command after checking the entry point.]

Example, only if Streamlit is used:

```bash
streamlit run app.py
```

## 15. Live Application Link

**Deployment Status:** [Not verified]

Live Application: [Add verified deployment URL]

GitHub Repository: [Add repository URL]

Do not publish an unverified deployment link.

## 16. Five Application Testing Questions

1. Does the application launch without errors?
2. Does the application correctly load synthetic data?
3. Are the displayed KPI calculations mathematically correct?
4. Does the application handle missing or invalid inputs?
5. Does the application provide appropriate output for
   unexpected or incomplete data?

## 17. Actual Testing Results

No automated or manual test results have been recorded
by this script.

Complete the table after performing actual tests.

| Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Application launch | Application opens | [Record result] | Pending |
| Dataset loading | Data loads correctly | [Record result] | Pending |
| KPI calculations | Correct calculations | [Record result] | Pending |
| Invalid input | Safe error handling | [Record result] | Pending |
| Output validation | Expected output | [Record result] | Pending |

Do not mark tests as passed without executing them.

Test files detected:

{test_text}

## 18. Responsible AI and Ethical Considerations

The project follows these academic safety principles:

- Uses synthetic data for demonstration.
- Does not require real patient information.
- Does not claim to provide medical diagnosis.
- AI outputs must be reviewed and validated.
- Avoids presenting predictions as clinical facts.
- Recognises risks of algorithmic bias.
- Emphasises transparency and accountability.
- Considers patient privacy and data security.

## 19. Business Impact and Potential Benefits

Potential benefits to investigate include:

- Better visibility into OPD performance.
- Improved operational monitoring.
- Identification of waiting-time bottlenecks.
- Better resource planning.
- Support for management decisions.
- More structured performance reporting.

These are potential benefits, not measured project outcomes.

## 20. Project Limitations

- Academic prototype, not production software.
- Uses synthetic rather than real hospital data.
- Limited external validation.
- No established clinical validation.
- Performance depends on dataset quality.
- Results may not represent actual hospital operations.
- Integration with hospital information systems is not established.

## 21. Future Scope

Possible future improvements include:

- Integration with hospital information systems.
- Real-time OPD queue monitoring.
- Advanced operational forecasting.
- Multilingual user interface.
- Improved reporting and visualisation.
- Role-based access control.
- Security and privacy validation.
- Pilot evaluation in a controlled environment.

## 22. Skills Demonstrated

- Healthcare management research.
- Hospital OPD operations.
- AI application understanding.
- Data analysis.
- KPI development.
- Synthetic dataset handling.
- Application development.
- Prompt engineering.
- Responsible AI awareness.
- Technical documentation.

## 23. Research References

Add verified academic and industry references here.

Suggested reference sources:

1. World Health Organization – Digital Health:
   https://www.who.int/health-topics/digital-health

2. Ministry of Health and Family Welfare, India:
   https://mohfw.gov.in/

3. National Health Authority:
   https://nha.gov.in/

4. ABDM:
   https://abdm.gov.in/

5. Add relevant peer-reviewed research papers
   with authors, publication year, journal and DOI.

References must be checked against the original publications
before academic submission.

## 24. Author and Contact Details

**Author:** [Student Name]

**Programme:** MBA Healthcare Management

**Institution:** Chitkara University

**Roll Number:** [Enter roll number]

**Email:** [Enter academic email]

**GitHub:** [Enter GitHub profile]

---

## Academic Disclaimer

SmartOPD AI is an academic prototype developed for
educational and research purposes using synthetic data.

It is not a clinically validated system and is not intended
for patient diagnosis, treatment recommendations or
real-world hospital deployment.

Any future implementation would require appropriate
clinical, technical, regulatory, privacy and security
validation.
"""

# ------------------------------------------------
# 5. WRITE README FILE
# ------------------------------------------------

readme_path = ROOT / "README.md"
readme_path.write_text(readme, encoding="utf-8")

print("\nREADME.md created successfully.")
print("Project root:", ROOT)
print("Files inspected:", len(files))
print("Detected technologies:", technology_text)
print("Detected datasets:", len(dataset_files))
print("Detected test files:", len(test_files))
print("Screenshots detected:", len(screenshots))

# ------------------------------------------------
# 6. BASIC SECRET FILE SCAN
# ------------------------------------------------

secret_patterns = [
    re.compile(r"(?i)api[_-]?key\s*[:=]\s*['\"]?[\w-]{12,}"),
    re.compile(r"(?i)password\s*[:=]\s*['\"][^'\"]{4,}"),
    re.compile(r"-----BEGIN (?:RSA |EC |OPENSSH )?PRIVATE KEY-----"),
    re.compile(r"AKIA[0-9A-Z]{16}")
]

print("\nPotential secret scan:")

found_secrets = False

for p in files:
    if p.suffix.lower() not in {
        ".py", ".js", ".ts", ".json", ".yaml", ".yml", ".txt"
    }:
        continue

    # Do not scan dependency lockfiles or generated files.
    try:
        content = p.read_text(errors="ignore")
    except OSError:
        continue

    if any(pattern.search(content) for pattern in secret_patterns):
        print("REVIEW REQUIRED:", p.relative_to(ROOT))
        found_secrets = True

if not found_secrets:
    print("No matches found by basic secret scan.")

print("\nIMPORTANT:")
print("This is not a complete security audit.")
print("Review Git history and existing tracked files too.")
