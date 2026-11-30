# Past Hundred | Pandas

Course datasets and practical assignments for learning data analysis with Pandas.

## Start here

- [Travel Bookings](datasets/class/travel-bookings.csv): the main dataset used during live lessons.
- [Travel Bookings — Missing Data](datasets/class/travel-bookings-missing-data.csv): class exercises on missing values.
- [Global Shipments](datasets/practice/global-shipments.csv): the student dataset used throughout the Pandas section.
- [Practice assignments](exercises/pandas-practice.md): complete only the section assigned by your instructor.

## The practice scenario

You are a junior data scientist working with a fictional international logistics company. Your task is to explore, clean, manipulate and analyse shipment records to uncover meaningful insights and support business decision-making.

The dataset contains 200 records, including repeated records, and 13 columns, covering international shipment operations from January to June 2026. It is an original synthetic dataset designed to simulate realistic business operations and common data quality challenges.

## Data dictionary

| Column | Meaning |
|---|---|
| Shipment ID | Identifier for a shipment; intended to be unique |
| Origin | Country the shipment starts from |
| Destination | Destination country |
| Category | Type of goods |
| Service | Economy, Standard or Express shipping |
| Weight (g) | Combined shipment weight in grams |
| Parcels | Number of individual parcels in the shipment |
| Shipping Cost | Total charge for the shipment in USD, stored as formatted text; cancelled bookings have zero charge |
| Shipping Date | Shipment booking date, formatted YYYY-MM-DD |
| Delivery Date | Date successfully delivered; blank for shipments not successfully delivered |
| Status | Delivered, In Transit, Returned or Cancelled |
| Customer Rating | Optional rating on a 1–5 scale; only collected for delivered shipments |
| Payment Method | Recorded payment channel |

The raw data deliberately contains quality issues. Blank delivery dates and absent customer ratings are not necessarily errors. Do not replace them automatically.

## Submission

Keep the original CSV unchanged. Work in a Jupyter notebook or Python script. Download the practice CSV from GitHub and place it where your code can read it. Save any exported files separately. Explain assumptions and cite documentation used for unfamiliar methods.

Submit your completed notebook (`.ipynb`) and any requested exports directly to the instructor on WhatsApp. Alternatively, upload your work to your own GitHub repository and send the repository link on WhatsApp. GitHub portfolio submissions are encouraged but not compulsory.

## Course links

- [Past Hundred on YouTube](https://www.youtube.com/@PastHundred)
- [Pandas documentation](https://pandas.pydata.org/docs/)
