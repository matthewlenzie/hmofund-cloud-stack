# HMO Development Appraisal Calculator - Google Sheets Template

## Overview
This calculator helps investors appraise HMO development and conversion projects, calculating profit, returns, and funding requirements.

---

## Sheet 1: Project Summary

### Project Details
| Field | Input |
|-------|-------|
| **PROJECT TITLE** | [Enter Name] |
| Project Address | [Enter] |
| Project Type | [Dropdown: Conversion/New Build/Refurb] |
| Number of Bedrooms (End) | [Enter] |
| Appraiser | [Name] |
| Date | [Auto: TODAY()] |

### Key Metrics Summary (Auto-Calculated)
| Metric | Value | Target | Pass/Fail |
|--------|-------|--------|-----------|
| **Gross Development Value** | £ | - | - |
| **Total Project Cost** | £ | - | - |
| **Development Profit** | £ | - | - |
| **Profit on Cost** | % | >20% | =IF |
| **Profit on GDV** | % | >15% | =IF |
| **Return on Equity** | % | >25% | =IF |
| **Peak Funding Requirement** | £ | - | - |
| **Project Duration** | months | - | - |

---

## Sheet 2: Acquisition Costs

### Purchase Costs
| Item | Amount | Notes |
|------|--------|-------|
| Purchase Price | £ | |
| Stamp Duty Land Tax | £ | =SDLT formula with 3% surcharge |
| Legal Fees (Purchase) | £ | Typically £1,500-3,000 |
| Survey/Valuation | £ | Typically £500-1,500 |
| Agent Fees | £ | If off-market introduction |
| Due Diligence Costs | £ | Planning searches, etc. |
| **Total Acquisition Cost** | =SUM | |

### SDLT Calculator Reference
| Value Band | Rate | Calculation |
|------------|------|-------------|
| Up to £250,000 | 3% (surcharge only) | |
| £250,001 - £925,000 | 8% (5% + 3%) | |
| £925,001 - £1.5m | 13% (10% + 3%) | |
| Over £1.5m | 15% (12% + 3%) | |

---

## Sheet 3: Build/Development Costs

### Construction Costs
| Category | Quantity | Rate | Total |
|----------|----------|------|-------|
| **Demolition/Strip Out** | | | |
| Strip out/removal | lump sum | £ | £ |
| Skip hire | no. skips | £ | £ |
| | | | |
| **Structural Works** | | | |
| Structural alterations | lump sum | £ | £ |
| New walls/partitions | sqm | £ | £ |
| Roof works | sqm | £ | £ |
| | | | |
| **First Fix** | | | |
| Electrical first fix | rooms | £ | £ |
| Plumbing first fix | rooms | £ | £ |
| Heating installation | rooms | £ | £ |
| | | | |
| **Second Fix** | | | |
| Electrical second fix | rooms | £ | £ |
| Plumbing second fix | rooms | £ | £ |
| Joinery | rooms | £ | £ |
| | | | |
| **Finishes** | | | |
| Plastering | sqm | £ | £ |
| Flooring | sqm | £ | £ |
| Decoration | rooms | £ | £ |
| | | | |
| **Kitchens** | | | |
| Main kitchen | no. | £ | £ |
| Kitchenettes (if any) | no. | £ | £ |
| | | | |
| **Bathrooms** | | | |
| Shared bathrooms | no. | £ | £ |
| En-suites | no. | £ | £ |
| | | | |
| **Fire Safety** | | | |
| Fire doors | no. | £ | £ |
| Fire alarm system | lump sum | £ | £ |
| Emergency lighting | lump sum | £ | £ |
| | | | |
| **External Works** | | | |
| Garden/landscaping | lump sum | £ | £ |
| Bin storage | lump sum | £ | £ |
| Cycle storage | lump sum | £ | £ |
| | | | |
| **TOTAL CONSTRUCTION** | | | =SUM |

### Build Cost Summary
| Metric | Value |
|--------|-------|
| Total Construction Cost | £ |
| Gross Internal Area (sqm) | |
| **Cost per sqm** | =Total/Area |
| Number of Bedrooms | |
| **Cost per Bedroom** | =Total/Beds |

---

## Sheet 4: Professional Fees

### Design and Planning
| Item | Fee Basis | Amount |
|------|-----------|--------|
| Architect - Design | % of build or fixed | £ |
| Architect - Planning | fixed | £ |
| Architect - Building Regs | fixed | £ |
| Planning Application Fee | standard fee | £ |
| Building Control Fee | standard fee | £ |
| Structural Engineer | fixed | £ |
| Party Wall Surveyor | per neighbour | £ |
| Fire Consultant | fixed | £ |
| **Total Design/Planning** | | =SUM |

### Project Management
| Item | Fee Basis | Amount |
|------|-----------|--------|
| Project Manager | % of build | £ |
| Quantity Surveyor | fixed or % | £ |
| CDM Advisor | fixed | £ |
| **Total PM Costs** | | =SUM |

### Legal and Compliance
| Item | Amount |
|------|--------|
| Legal - Planning/Contracts | £ |
| HMO Licence Application | £ |
| EPC Certificate | £ |
| EICR | £ |
| Gas Safety | £ |
| **Total Legal/Compliance** | =SUM |

### **TOTAL PROFESSIONAL FEES** | =SUM ALL |

---

## Sheet 5: Finance Costs

### Development Finance
| Parameter | Value |
|-----------|-------|
| Total Project Cost (before finance) | £ |
| Loan to Cost (LTC) | [85%] |
| Development Loan | =TPC*LTC |
| Interest Rate (annual) | [10%] |
| Loan Term (months) | [12] |
| Interest Calculation | [Rolled Up/Serviced] |
| Average Outstanding Balance | [65%] of peak |
| **Interest Cost** | =Loan*Rate*Term/12*65% |

### Finance Fees
| Fee | Calculation | Amount |
|-----|-------------|--------|
| Arrangement Fee | 2% of facility | £ |
| Exit Fee | 1% of facility | £ |
| Valuation Fee | fixed | £ |
| Legal Fee (lender) | fixed | £ |
| QS/Monitoring Fees | no. visits x rate | £ |
| **Total Finance Fees** | | =SUM |

### **TOTAL FINANCE COSTS** | =Interest + Fees |

---

## Sheet 6: Contingency and Other Costs

### Contingency
| Item | Basis | Amount |
|------|-------|--------|
| Build Contingency | [10%] of construction | £ |
| Cost Overrun Reserve | [5%] of total | £ |
| **Total Contingency** | | =SUM |

### Other Costs
| Item | Amount |
|------|--------|
| Utilities Connection | £ |
| Council Tax (during build) | £ |
| Insurance (development) | £ |
| Marketing (if selling) | £ |
| Furnishing (if letting) | £ |
| Void Period (letting up) | £ |
| **Total Other Costs** | =SUM |

---

## Sheet 7: Gross Development Value

### Rental Valuation Approach
| Room | Monthly Rent | Annual Rent |
|------|--------------|-------------|
| Room 1 | £ | =B*12 |
| Room 2 | £ | =B*12 |
| Room 3 | £ | =B*12 |
| Room 4 | £ | =B*12 |
| Room 5 | £ | =B*12 |
| Room 6 | £ | =B*12 |
| Room 7 | £ | =B*12 |
| Room 8 | £ | =B*12 |
| **Total Annual Rent** | | =SUM |

### Value Calculation
| Method | Calculation | Value |
|--------|-------------|-------|
| Yield Valuation | Rent / [8%] yield | £ |
| Comparable Sales | Market evidence | £ |
| Replacement Cost | Land + Build | £ |
| **Adopted GDV** | Conservative of above | £ |

---

## Sheet 8: Project Summary

### Total Development Cost
| Category | Amount |
|----------|--------|
| Acquisition Costs | £ |
| Construction Costs | £ |
| Professional Fees | £ |
| Finance Costs | £ |
| Contingency | £ |
| Other Costs | £ |
| **TOTAL DEVELOPMENT COST** | =SUM |

### Profit Analysis
| Metric | Value | Formula |
|--------|-------|---------|
| Gross Development Value | £ | From Sheet 7 |
| Total Development Cost | £ | From above |
| **GROSS PROFIT** | £ | =GDV-TDC |
| | | |
| **Profit on Cost** | % | =Profit/TDC*100 |
| **Profit on GDV** | % | =Profit/GDV*100 |

### Equity and Returns
| Item | Amount |
|------|--------|
| Total Development Cost | £ |
| Development Finance (85%) | £ |
| **Equity Required** | =TDC-Finance |
| Development Profit | £ |
| **Return on Equity** | =Profit/Equity*100 |

---

## Sheet 9: Cash Flow Projection

### Monthly Cash Flow
| Month | Costs | Cumulative | Drawdown | Net Position |
|-------|-------|------------|----------|--------------|
| Month 0 - Acquisition | £ | £ | £ | £ |
| Month 1 | £ | £ | £ | £ |
| Month 2 | £ | £ | £ | £ |
| Month 3 | £ | £ | £ | £ |
| Month 4 | £ | £ | £ | £ |
| Month 5 | £ | £ | £ | £ |
| Month 6 | £ | £ | £ | £ |
| Month 7 | £ | £ | £ | £ |
| Month 8 | £ | £ | £ | £ |
| Month 9 | £ | £ | £ | £ |
| Month 10 | £ | £ | £ | £ |
| Month 11 | £ | £ | £ | £ |
| Month 12 - Exit | £ | £ | £ | £ |

### Peak Funding Requirement
| Metric | Value |
|--------|-------|
| Maximum Cumulative Cost | £ |
| Maximum Borrowing | £ |
| **Peak Equity Requirement** | =Cost-Borrowing |

---

## Sheet 10: Sensitivity Analysis

### GDV Sensitivity
| GDV Change | New GDV | Profit | Profit on Cost |
|------------|---------|--------|----------------|
| -15% | £ | £ | % |
| -10% | £ | £ | % |
| -5% | £ | £ | % |
| Base Case | £ | £ | % |
| +5% | £ | £ | % |
| +10% | £ | £ | % |

### Build Cost Sensitivity
| Cost Change | New Cost | Profit | Profit on Cost |
|-------------|----------|--------|----------------|
| +5% | £ | £ | % |
| +10% | £ | £ | % |
| +15% | £ | £ | % |
| +20% | £ | £ | % |
| +25% | £ | £ | % |

### Combined Stress Test
| Scenario | GDV | Costs | Profit | Pass/Fail |
|----------|-----|-------|--------|-----------|
| Base Case | Base | Base | £ | ✓ |
| Moderate Stress | -5% | +10% | £ | ? |
| Severe Stress | -10% | +15% | £ | ? |
| Worst Case | -15% | +20% | £ | ? |

---

## Sheet 11: Exit Strategy

### Option 1: Refinance and Hold
| Item | Value |
|------|-------|
| GDV | £ |
| Refinance LTV | 75% |
| New Mortgage | £ |
| Development Loan Repayment | £ |
| Cash Released/(Required) | £ |
| Annual Rent | £ |
| New Mortgage Interest | £ |
| Net Annual Income | £ |
| **Yield on Final Investment** | % |

### Option 2: Sale
| Item | Value |
|------|-------|
| Sale Price (GDV) | £ |
| Agent Fees (1.5%) | £ |
| Legal Fees | £ |
| Net Proceeds | £ |
| Total Development Cost | £ |
| **Net Profit** | £ |
| **Profit on Cost** | % |

---

## Instructions

1. **Enter property details** in Sheet 1
2. **Calculate acquisition costs** in Sheet 2
3. **Detail build costs** line by line in Sheet 3
4. **Add professional fees** in Sheet 4
5. **Calculate finance costs** in Sheet 5
6. **Allow for contingency** in Sheet 6
7. **Determine GDV** in Sheet 7
8. **Review summary** in Sheet 8
9. **Model cash flow** in Sheet 9
10. **Stress test** using Sheet 10
11. **Plan exit** using Sheet 11

---

## Key Decision Rules

### Proceed if:
✓ Profit on Cost > 20%
✓ Profit survives 10% cost overrun
✓ Profit survives 5% GDV reduction
✓ Return on Equity > 25%
✓ Clear planning route
✓ Experienced team in place

### Review carefully if:
⚠ Profit on Cost 15-20%
⚠ Tight contingency
⚠ Planning uncertainty
⚠ First development project

### Do not proceed if:
✗ Profit on Cost < 15%
✗ Profit negative under stress test
✗ Unable to secure finance
✗ Planning likely to be refused

---

## Calculator Provided By

**HMO Fund** - UK's Specialist HMO Finance Broker
- Website: [hmofund.co.uk](https://hmofund.co.uk/hmo-development-finance)
- Email: enquiries@hmofund.co.uk
- Development Finance Specialists

*Planning an HMO development? Contact us for a funding assessment and development finance options.*
