# Day 01 — Research and Preparation

Date: 23 December 2026

## 1. Development Environment
- Git installed
- VS Code installed
- GitHub account created
- Repository created
- Repository cloned to Windows
- Project folders created

## 2. Project Management
- GitHub Project Board created
- Initial tasks added

## 3. Research
- [ ] Nordex company profile
- [ ] Official annual reports
- [ ] Turbine technology research
- [ ] Public project announcements

## 4. Data Preparation
- [ ] Excel workbook created
- [ ] Company facts collected
- [ ] Sources documented
- [ ] Power Query transformations

## 5. Lessons Learned
- Git and GitHub fundamentals
- Repository cloning
- VS Code workspace management
- GitHub project tracking

## 6. Challenges
Document technical issues and solutions.

## 7. Next Steps
Complete company research and prepare
the first structured Excel dataset.## Excel Data Preparation and Validation

### Completed Activities

- Prepared five structured raw datasets.
- Created five Power Query cleaning pipelines.
- Applied appropriate data types and text-cleaning transformations.
- Resolved Power Query refresh connection issues.
- Preserved existing worksheet and table names.
- Created a dedicated Data_Quality_Checks worksheet.
- Implemented automated row-count validation.
- Implemented Source_ID relationship validation.
- Applied conditional formatting to validation results.

### Data Quality Results

| Dataset | Expected Records | Actual Records | Status |
|---|---:|---:|---|
| Company_Facts | 20 | 20 | PASS |
| Turbine_Models | 4 | 4 | PASS |
| Projects | 7 | 7 | PASS |
| Innovations | 6 | 6 | PASS |
| Sources | 19 | 19 | PASS |
| Total | 56 | 56 | PASS |

### Relationship Validation

- Company_Facts: 0 unmatched Source_IDs.
- Turbine_Models: 0 unmatched Source_IDs.
- Projects: 0 unmatched Source_IDs.
- Innovations: 0 unmatched Source_IDs.

### Technical Learning Outcomes

- Excel data preparation
- Power Query transformations
- Data type management
- Data quality assurance
- Referential integrity validation
- Excel formula development
- Connection troubleshooting
- Conditional formatting

### Limitations

The dataset represents selected publicly reported Nordex information rather than the company's complete operational portfolio. Record-count and relationship validation have passed, but independent verification of all source claims remains a separate activity.

### Next Phase

Power BI data integration, relationship modelling, DAX calculations and interactive dashboard development.