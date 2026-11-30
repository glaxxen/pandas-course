# Past Hundred | Pandas Practice Assignments

**Dataset:** [`global-shipments.csv`](../datasets/practice/global-shipments.csv)

**Scenario:** You are a junior data analyst at an international logistics company. Management needs reliable information about its shipments. Use the dataset and the Pandas skills you learn in class to answer the questions below.

Complete only the assignment your instructor has released. Reuse the same notebook and dataset as you progress, or keep one notebook per assignment. You may consult the official [Pandas documentation](https://pandas.pydata.org/docs/) or search for unfamiliar methods. Explain your approach in your own words. Do not edit the original CSV manually.

## Assignment 1 — Getting familiar with data

*After Pandas fundamentals, data types, importing/exporting and describing data.*

1. Import the CSV. Display the first five and last five records. How many rows and columns are there?
2. Display all column names, the index and the data types. Which columns represent quantities, categories, money and dates? Do their loaded types match their intended meaning?
3. Display the Service column using dot notation and the Weight (g) column using bracket notation. Explain why the latter is necessary.
4. Produce descriptive statistics for the numerical columns. Report the average weight, smallest and largest weight, and total number of parcels in the raw records. Explain why these are provisional figures.
5. Identify how many cells are missing in each column. Which columns need investigation before you can use them for business reporting?
6. Export the first ten rows to `shipment-preview.csv`, then import that file again and confirm its dimensions. Do not export an extra index column.

## Assignment 2 — Viewing, selecting and analysing data

*After viewing and selecting data, useful functions and introductory manipulation.*

7. Select Shipment ID, Destination, Service and Status. Display rows at positions 5 through 14 using positional indexing. Compare positional and label-based selection on the original default index.
8. Find records whose status is Delivered and whose destination is Japan. How many matching records are there in the raw dataset?
9. Find shipments weighing more than 30,000 grams and containing at least three parcels. Display the identifier, destination, weight and parcels.
10. Sort records by weight from highest to lowest. Report the five heaviest shipments with a known weight.
11. Count the occurrences of each shipping service and each shipment status. Do any category labels appear suspicious? Explain before changing anything.
12. Compare average shipment weight and total parcels by destination. Explain how missing values, duplicate rows and inconsistent destination names could affect your results.
13. Management wants to know which shipping service is most expensive on average. What prevents you from calculating this directly from the raw cost column? Explain and, if you can, research a solution. You will implement it in Assignment 3.

## Assignment 3 — Manipulating and cleaning data

*After data manipulation and missing-value handling.*

14. Make a working copy of the raw dataset. Identify and remove exact duplicate rows. Report the number removed and check whether shipment identifiers are now unique.
15. Standardize Service labels and remove unwanted whitespace from Destination. Compare the distinct values before and after cleaning.
16. Convert Shipping Cost into a numerical column while retaining cents and preserving missing costs. Verify the resulting type and calculate descriptive statistics.
17. Investigate missing weights and parcel counts. Apply a reasonable strategy to the weight column (for example, a median imputation for exploratory analysis or retaining unknowns). Explain your choices. Do not invent actual parcel counts or shipping charges; leave unknowns missing unless you are explicitly producing a separate estimated field.
18. Investigate missing delivery dates and customer ratings by shipment status. Explain which missing values may be expected and why replacing every blank with zero would be misleading.
19. Create a Weight (kg) column. For delivered shipments with a known positive parcel count and a known cost, calculate a new Cost per Parcel column. Verify a few calculations manually.
20. Compare average recorded shipping cost across services for delivered shipments. Include the number of known costs in each group so management understands the basis of the comparison. Export your working dataset as `global-shipments-cleaned.csv` without an extra index column.

## Final practical challenge — Management brief

Use the cleaned dataset. This is deliberately less guided; research unfamiliar Pandas functions if necessary. Report any important limitations.

21. Which three destinations account for the most delivered parcels with known counts? How many delivered shipments lack a parcel count, and could this change your conclusion?
22. Which service has the highest average known shipping cost among delivered shipments? Compare its typical shipment weight with the other services before drawing conclusions.
23. Investigate delivery duration in days for successfully delivered shipments. You may need to research Pandas date conversion and date subtraction. Compare typical delivery times across services.
24. Write three evidence-based findings and two practical recommendations for management. Include one limitation of your analysis.

## What to submit

- Your notebook (`.ipynb`) or Python script (`.py`) with answers and outputs.
- The requested CSV exports.
- A short written management brief for the final challenge.

Your work will be assessed on correctness, reasoning, reproducibility and how clearly you explain decisions, not on whether your code exactly matches the instructor's.

Submit your completed notebook and requested CSV exports to the instructor on WhatsApp, or upload them to your own GitHub repository and send the link on WhatsApp. You do not need to create a GitHub repository to submit your work.
