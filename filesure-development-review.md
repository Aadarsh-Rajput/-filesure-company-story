# FileSure — Project Development and Review

**Candidate:** Aadarsh Rajput  
**Project:** A Company's Story — Tarangini Packaging Private Limited  
**Date:** 28 December 2026



## 1\. Initial implementation

**Candidate:**  
Can you develop an initial version of the company story based on the provided financial filings?

**AI assistant:**  
The initial implementation is ready. It presents a company overview, annual revenue and profit, a performance timeline and a section on financial-data inconsistencies.

The source files contain several issues, including mixed reporting units, duplicate entries, revised accounts, a missing financial year and inconsistent loan dates. These are documented rather than silently ignored.

## 2\. Interface and design review

**Candidate:**  
I'd like to improve the visual presentation. The page needs a more polished and professional design.

**AI assistant:**  
I've updated the interface to give the financial information a clearer hierarchy. The revised version includes KPI cards, financial insight panels, improved charts and tables, a timeline, separate data-quality cards and a responsive layout.

**Candidate:**  
The interface should also be more interactive. Can we improve how users explore the financial information instead of having a purely static presentation?

**AI assistant:**  
The updated version includes a revenue/profit toggle, selectable financial years and explanatory details associated with selected years. The charts, table rows and data-quality section now support interaction.

## 3\. Candidate testing and issue reporting

**Candidate:**  
I tested the interface and noticed a functionality issue: the buttons are not responding when clicked.

*\[Candidate supplied a screenshot of the interface.]*

**AI assistant:**  
The chart bars were not loading correctly. I have corrected the implementation. Refreshing the page should load the updated code.

**AI assistant:**  
The initial correction did not resolve the issue completely, so I made a further code change and verified the updated page. The financial-metric toggle and year selection should now work as intended.

## 4\. Financial information review

**Candidate:**  
While reviewing the revenue journey, I noticed that the 2020–21 financial year is missing. Is this an issue with the visualization or with the source data?

**AI assistant:**  
The supplied filings do not include an accounts entry for 2020–21. The application intentionally marks this year as missing rather than displaying zero revenue.

This distinction is important: a missing financial record does not indicate that the company earned no revenue. The data-quality section documents the gap without inventing a value.

**Candidate:**  
Understood.

## 5\. Review of contributions

The candidate participated in the development process by reviewing the initial interface, directing visual improvements, requesting more interactive functionality, testing the page, supplying evidence of a functional issue and identifying a gap in the financial timeline.

The AI assisted with implementation, financial-data review, interface changes and technical corrections. The candidate's documented feedback informed the subsequent development iterations.

