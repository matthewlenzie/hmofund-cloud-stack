# HMO Refinance Calculator - Google Sheets Template

## Overview
This calculator helps HMO investors analyse refinancing opportunities, calculate equity release potential, and compare refinancing options.

---

## Sheet 1: Current Position

### Section A: Property Details
| Cell | Label | Input |
|------|-------|-------|
| A1 | **HMO REFINANCE CALCULATOR** | Header |
| A3 | Property Address | [Enter] |
| A4 | Original Purchase Date | [Date] |
| A5 | Original Purchase Price | £ [Enter] |
| A6 | Refurbishment Spent | £ [Enter] |
| A7 | **Total Investment** | =A5+A6 |

### Section B: Current Mortgage
| Label | Value |
|-------|-------|
| Current Lender | [Enter] |
| Original Loan Amount | £ [Enter] |
| Current Balance | £ [Enter] |
| Current Interest Rate | [%] |
| Rate Type | [Fixed/Variable] |
| Fixed Rate Expiry | [Date] |
| Early Repayment Charge | £ [Enter or calc] |
| Monthly Payment | £ [Enter] |
| Annual Payment | =Monthly*12 |

### Section C: Current Property Value
| Label | Value | Notes |
|-------|-------|-------|
| Agent Valuation 1 | £ [Enter] | |
| Agent Valuation 2 | £ [Enter] | |
| Agent Valuation 3 | £ [Enter] | |
| **Average Valuation** | =AVERAGE | |
| Conservative Estimate (90%) | =Avg*0.9 | For stress testing |
| Current LTV | =Balance/Value | |

---

## Sheet 2: Current Cash Flow

### Rental Income
| Room | Current Rent | Annual |
|------|--------------|--------|
| Room 1 | £ | =B*12 |
| Room 2 | £ | =B*12 |
| Room 3 | £ | =B*12 |
| Room 4 | £ | =B*12 |
| Room 5 | £ | =B*12 |
| Room 6 | £ | =B*12 |
| **Total** | =SUM | =SUM |

### Current Operating Position
| Item | Annual Amount |
|------|---------------|
| Gross Rent | £ |
| Less: Voids (8%) | (£) |
| Less: Operating Costs | (£) |
| **Net Operating Income** | £ |
| Less: Current Mortgage | (£) |
| **Current Cash Flow** | £ |
| Monthly Cash Flow | £ |

---

## Sheet 3: Refinance Scenarios

### Scenario 1: Rate Improvement Only
| Item | Current | New | Change |
|------|---------|-----|--------|
| Loan Amount | £ | £ [same] | - |
| Interest Rate | % | % [lower] | |
| Annual Interest | £ | £ | =savings |
| Monthly Payment | £ | £ | =savings |
| **Annual Saving** | | | £ |

### Scenario 2: Maximum Equity Release
| Item | Value |
|------|-------|
| Current Value | £ |
| Target LTV | 75% |
| Maximum New Loan | =Value*75% |
| Current Balance | £ |
| Early Repayment Charge | £ |
| **Gross Equity Release** | =Max-Balance |
| Refinance Costs | £ |
| **Net Equity Release** | £ |

### Scenario 3: Moderate Equity Release
| Item | Value |
|------|-------|
| Target LTV | 70% |
| New Loan Amount | =Value*70% |
| Current Balance | £ |
| **Gross Equity Release** | =Loan-Balance |
| Refinance Costs | £ |
| **Net Equity Release** | £ |

---

## Sheet 4: Refinance Costs

### One-Time Costs
| Cost Item | Amount | Notes |
|-----------|--------|-------|
| Early Repayment Charge | £ | From current lender |
| Valuation Fee | £ | Typically £500-1,500 |
| Arrangement Fee | £ | Typically 1-2% |
| Legal Fees | £ | Typically £1,000-2,000 |
| Broker Fee | £ | If applicable |
| Admin Fees | £ | Lender admin costs |
| **Total Refinance Costs** | =SUM | |

### Break-Even Analysis
| Calculation | Value |
|-------------|-------|
| Monthly Interest Saving | £ |
| Total Refinance Costs | £ |
| **Break-Even (Months)** | =Costs/Monthly Saving |
| Break-Even (Years) | =Months/12 |

---

## Sheet 5: New Loan Comparison

### Compare Lender Offers
| Feature | Lender 1 | Lender 2 | Lender 3 |
|---------|----------|----------|----------|
| Lender Name | | | |
| Product Type | | | |
| LTV Available | % | % | % |
| Maximum Loan | £ | £ | £ |
| Interest Rate | % | % | % |
| Rate Type | Fixed/Var | Fixed/Var | Fixed/Var |
| Fixed Period | years | years | years |
| Arrangement Fee | £ | £ | £ |
| Valuation Fee | £ | £ | £ |
| Legal Fees | £ | £ | £ |
| **Total Upfront Costs** | £ | £ | £ |
| Monthly Payment | £ | £ | £ |
| Annual Payment | £ | £ | £ |
| ERC Year 1 | % | % | % |
| ERC Year 2 | % | % | % |
| **Total Cost of Loan (5yr)** | £ | £ | £ |

### Recommendation
| Criteria | Best Option | Notes |
|----------|-------------|-------|
| Lowest Rate | | |
| Lowest Total Cost | | |
| Maximum Flexibility | | |
| Best for Equity Release | | |
| **Overall Recommendation** | | |

---

## Sheet 6: Post-Refinance Position

### New Financial Position
| Item | Before Refinance | After Refinance |
|------|-----------------|-----------------|
| Property Value | £ | £ |
| Loan Amount | £ | £ |
| LTV | % | % |
| Equity | £ | £ |
| Interest Rate | % | % |
| Monthly Payment | £ | £ |
| Annual Payment | £ | £ |

### Updated Cash Flow
| Item | Before | After | Change |
|------|--------|-------|--------|
| Gross Rent | £ | £ | - |
| Operating Costs | (£) | (£) | - |
| NOI | £ | £ | - |
| Mortgage Payment | (£) | (£) | |
| **Annual Cash Flow** | £ | £ | =change |
| **Monthly Cash Flow** | £ | £ | =change |

### Equity Released Usage
| Use of Funds | Amount | Return Expected |
|--------------|--------|-----------------|
| Next HMO Deposit | £ | % |
| Portfolio Improvements | £ | % |
| Debt Repayment | £ | % |
| Reserves | £ | % |
| **Total Equity Released** | £ | |

---

## Sheet 7: Interest Coverage Ratio

### ICR Calculation (Lender Requirement)
| Item | Value |
|------|-------|
| Annual Rental Income | £ |
| New Annual Interest | £ |
| **ICR at Pay Rate** | =Rent/Interest |

### Stressed ICR (Required for Personal Borrowers)
| Item | Value |
|------|-------|
| Annual Rental Income | £ |
| Stress Test Rate | [5.5%] |
| Loan Amount | £ |
| Stressed Annual Interest | =Loan*StressRate |
| **Stressed ICR** | =Rent/StressedInterest |

### ICR Requirements
| Borrower Type | Minimum ICR | Your ICR | Pass/Fail |
|---------------|-------------|----------|-----------|
| Limited Company (Pay Rate) | 125% | % | =IF |
| Personal (Stressed) | 145% | % | =IF |

---

## Sheet 8: Portfolio Refinance Summary

### If Refinancing Multiple Properties
| Property | Current Value | Current Debt | New Debt @75% | Equity Release |
|----------|---------------|--------------|---------------|----------------|
| Property 1 | £ | £ | £ | £ |
| Property 2 | £ | £ | £ | £ |
| Property 3 | £ | £ | £ | £ |
| Property 4 | £ | £ | £ | £ |
| Property 5 | £ | £ | £ | £ |
| **Portfolio Total** | £ | £ | £ | £ |

### Portfolio Metrics
| Metric | Before | After |
|--------|--------|-------|
| Total Portfolio Value | £ | £ |
| Total Debt | £ | £ |
| Weighted Average LTV | % | % |
| Weighted Average Rate | % | % |
| Total Annual Interest | £ | £ |
| Total Annual Cash Flow | £ | £ |

---

## Instructions for Use

1. **Complete Sheet 1** with current property and mortgage details
2. **Enter current income** in Sheet 2
3. **Model scenarios** in Sheet 3 (rate-only vs equity release)
4. **Calculate refinance costs** in Sheet 4
5. **Compare lender offers** in Sheet 5 (work with your broker)
6. **Project new position** in Sheet 6
7. **Verify ICR compliance** in Sheet 7
8. **Use Sheet 8** for portfolio-level refinancing

---

## Key Decision Points

### Refinance When:
✓ Current fixed rate expires (avoid ERCs)
✓ Property value has increased significantly
✓ Better rates available in market
✓ Need capital for new acquisitions
✓ Current lender service is poor

### Delay Refinance When:
✗ ERCs exceed savings over new fixed period
✗ Property value hasn't increased sufficiently
✗ Current rate is competitive
✗ No need for released capital
✗ Market conditions unfavourable

---

## Calculator Provided By

**HMO Fund** - UK's Specialist HMO Finance Broker
- Website: [hmofund.co.uk](https://hmofund.co.uk/hmo-refinancing)
- Email: enquiries@hmofund.co.uk
- Access to 28+ HMO refinancing lenders

*Planning to refinance your HMO portfolio? Contact us for a free portfolio review and refinancing options assessment.*
