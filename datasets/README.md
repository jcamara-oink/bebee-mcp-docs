---
license: cc-by-4.0
tags:
  - salaries
  - labor-market
  - skills
configs:
  - config_name: salaries
    data_files:
      - split: train
        path: "bebee-global-salary-benchmarks-2026.csv"
  - config_name: skills
    data_files:
      - split: train
        path: "bebee-skill-premiums-2026.csv"
---

# beBee Global Salary & Skills Index 2026

## Coverage and limitations

- **Salaries** contains 85 country averages in USD from salaries-by-country.json.
  The portal serves 99 markets. Check country_code for availability (Portugal: included, Angola: absent).
  Only positive source averages are included. Estimates may use fallback models.
- **Skills** contains 235 global records from skills-premiums.json.
  Premiums are estimated percentages, not causal effects. Labels may recur across categories.
  Blank USD averages are unavailable. The US salaries link is a reference page for global
  rows and does not indicate US-specific measurements.

## Citation

Cite [beBee, beBee Global Salary & Skills Index 2026](https://bebee.com/es/research/global-salary-skills-index-2026) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Retain attribution and source links, indicate changes and include the version DOI when assigned.
See CITATION.cff for citation metadata and datapackage.json for the CSV inventory.

MCP endpoint: https://bebee.com/mcp
