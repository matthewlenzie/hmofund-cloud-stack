# HMO Yield Calculator - Google Sheets Template

## Overview
This calculator helps HMO investors analyse potential returns before purchasing. Copy this structure into Google Sheets.

---

## Sheet 1: Property Details

### Section A: Basic Information
| Cell | Label | Input | Notes |
|------|-------|-------|-------|
| A1 | **HMO YIELD CALCULATOR** | | Header |
| A3 | Property Address | [Enter address] | |
| A4 | Number of Bedrooms | [Enter number] | |
| A5 | Property Type | [Dropdown: Semi/Terrace/Detached/Flat] | |
| A6 | Location | [Enter city/area] | |

### Section B: Purchase Details
| Cell | Label | Input | Formula/Notes |
|------|-------|-------|---------------|
| B3 | Purchase Price | £ [Enter] | |
| B4 | Stamp Duty | £ | =IF(B3<=250000,0,IF(B3<=925000,(B3-250000)*0.05,etc)) + 3% surcharge |
| B5 | Legal Fees | £ [Enter] | Typically £1,500-2,500 |
| B6 | Survey Costs | £ [Enter] | Typically £500-1,500 |
| B7 | Broker Fees | £ [Enter] | Typically 1% of loan |
| B8 | Refurbishment Budget | £ [Enter] | |
| B9 | **Total Acquisition Cost** | £ | =SUM(B3:B8) |

---

## Sheet 2: Rental Income

### Section A: Room-by-Room Income
| Room | Monthly Rent | Annual Rent |
|------|--------------|-------------|
| Room 1 | £ [Enter] | =B*12 |
| Room 2 | £ [Enter] | =B*12 |
| Room 3 | £ [Enter] | =B*12 |
| Room 4 | £ [Enter] | =B*12 |
| Room 5 | £ [Enter] | =B*12 |
| Room 6 | £ [Enter] | =B*12 |
| Room 7 | £ [Enter] | =B*12 |
| Room 8 | £ [Enter] | =B*12 |
| **Total** | =SUM | =SUM |

### Section B: Void Adjustment
| Label | Value | Formula |
|-------|-------|---------|
| Gross Annual Rent | £ | =Sum of above |
| Void Allowance % | [8%] | Adjustable input |
| Void Deduction | £ | =Gross*Void% |
| **Effective Annual Income** | £ | =Gross-Void |

---

## Sheet 3: Operating Costs

### Annual Operating Expenses
| Expense Category | Monthly | Annual | % of Rent |
|------------------|---------|--------|-----------|
| Management Fees | £ | =B*12 | [12%] |
| Insurance | £ | =B*12 | |
| Maintenance Reserve | £ | =B*12 | [10%] |
| Utilities (if inclusive) | £ | =B*12 | |
| Council Tax (voids) | £ | =B*12 | |
| HMO Licence (amortised) | £ | =B*12 | |
| Gas Safety Certificate | £ | =B*12 | |
| Electrical Testing | £ | =B*12 | |
| Fire Safety Maintenance | £ | =B*12 | |
| Cleaning (common areas) | £ | =B*12 | |
| Broadband/TV | £ | =B*12 | |
| Garden/Exterior | £ | =B*12 | |
| Accountancy | £ | =B*12 | |
| Miscellaneous | £ | =B*12 | |
| **Total Operating Costs** | =SUM | =SUM | |

---

## Sheet 4: Finance Costs

### Mortgage Details
| Label | Input | Notes |
|-------|-------|-------|
| Property Value | £ | From Sheet 1 or current value |
| Loan to Value (LTV) | [75%] | Adjustable |
| Loan Amount | £ | =Value*LTV |
| Interest Rate | [6.0%] | Adjustable |
| Annual Interest | £ | =Loan*Rate |
| Monthly Payment | £ | =Annual/12 |

### Alternative Finance Scenarios
| Scenario | LTV | Rate | Annual Cost |
|----------|-----|------|-------------|
| Conservative | 65% | 5.5% | =calc |
| Standard | 75% | 6.0% | =calc |
| Maximum | 80% | 6.5% | =calc |

---

## Sheet 5: Return Calculations

### Summary Returns
| Metric | Value | Formula |
|--------|-------|---------|
| **Gross Rental Yield** | [%] | =(Annual Rent / Purchase Price)*100 |
| **Net Rental Yield** | [%] | =(NOI / Purchase Price)*100 |
| **Cash on Cash Return** | [%] | =(Annual Cash Flow / Cash Invested)*100 |

### Detailed Calculations
| Label | Annual Amount |
|-------|---------------|
| Gross Rental Income | £ |
| Less: Void Allowance | (£) |
| **Effective Gross Income** | £ |
| Less: Operating Costs | (£) |
| **Net Operating Income (NOI)** | £ |
| Less: Mortgage Interest | (£) |
| **Annual Cash Flow** | £ |
| Monthly Cash Flow | £ |

### Investment Summary
| Label | Amount |
|-------|--------|
| Total Cash Invested | £ |
| Annual Cash Flow | £ |
| **Cash on Cash Return** | % |
| Property Value | £ |
| Loan Amount | £ |
| **Equity Position** | £ |

---

## Sheet 6: Sensitivity Analysis

### Rent Sensitivity
| Scenario | Rent Change | New Cash Flow | New CoC |
|----------|-------------|---------------|---------|
| -20% | =Base*0.8 | =calc | =calc |
| -10% | =Base*0.9 | =calc | =calc |
| Base Case | Base | Base | Base |
| +10% | =Base*1.1 | =calc | =calc |
| +20% | =Base*1.2 | =calc | =calc |

### Interest Rate Sensitivity
| Rate | Monthly Cost | Annual Cash Flow | CoC |
|------|--------------|------------------|-----|
| 5.0% | =calc | =calc | =calc |
| 5.5% | =calc | =calc | =calc |
| 6.0% | =calc | =calc | =calc |
| 6.5% | =calc | =calc | =calc |
| 7.0% | =calc | =calc | =calc |
| 7.5% | =calc | =calc | =calc |
| 8.0% | =calc | =calc | =calc |

### Void Rate Sensitivity
| Void % | Lost Income | Cash Flow | CoC |
|--------|-------------|-----------|-----|
| 5% | =calc | =calc | =calc |
| 8% | =calc | =calc | =calc |
| 10% | =calc | =calc | =calc |
| 15% | =calc | =calc | =calc |
| 20% | =calc | =calc | =calc |

---

## Sheet 7: Comparison

### Compare Multiple Properties
| Metric | Property 1 | Property 2 | Property 3 |
|--------|------------|------------|------------|
| Address | | | |
| Purchase Price | £ | £ | £ |
| Number of Beds | | | |
| Monthly Rent | £ | £ | £ |
| Gross Yield | % | % | % |
| Total Investment | £ | £ | £ |
| Annual Cash Flow | £ | £ | £ |
| Cash on Cash | % | % | % |
| **RANK** | | | |

---

## Formatting Guidelines

### Colour Coding
- **Blue cells**: Input cells (user enters data)
- **Grey cells**: Calculated cells (formulas)
- **Green cells**: Positive results
- **Red cells**: Negative results or warnings
- **Yellow cells**: Key metrics

### Conditional Formatting Rules
1. Gross Yield: Green if >12%, Yellow if 10-12%, Red if <10%
2. Cash on Cash: Green if >15%, Yellow if 10-15%, Red if <10%
3. Monthly Cash Flow: Green if >£500, Yellow if £200-500, Red if <£200

---

## Instructions for Use

1. **Enter property details** in Sheet 1
2. **Input rental estimates** room by room in Sheet 2
3. **Estimate operating costs** in Sheet 3 (use defaults where unsure)
4. **Input finance assumptions** in Sheet 4
5. **Review returns** in Sheet 5
6. **Stress test** using Sheet 6 sensitivity tables
7. **Compare opportunities** using Sheet 7

---

## Calculator Provided By

**HMO Fund** - UK's Specialist HMO Finance Broker
- Website: [hmofund.co.uk](https://hmofund.co.uk)
- Email: enquiries@hmofund.co.uk
- Access to 28+ HMO lenders

*Need finance for your HMO investment? Contact us for a no-obligation discussion.*
