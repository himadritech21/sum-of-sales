# Sales Summary Application

This is a simple, single-page web application designed to fetch sales data from a local `data.csv` file, calculate the total sales, and display the sum on a responsive user interface.

## Features

*   **Data Fetching:** Automatically loads sales data from `data.csv`.
*   **Sales Calculation:** Parses the CSV and sums the values in the 'sales' column.
*   **Dynamic Title:** Sets the browser tab title to reflect the summary.
*   **Responsive Design:** Built with Tailwind CSS for a modern, mobile-friendly interface.
*   **Error Handling:** Includes basic error handling for file fetching and data parsing.

## Setup

To run this application:

1.  Ensure you have `index.html` and `data.csv` in the same directory.
2.  Open `index.html` in your web browser.

No server or build process is required, making it ideal for quick deployment or local viewing.

## Usage

Upon opening `index.html`, the application will:
1.  Attempt to fetch `data.csv`.
2.  Parse its content, assuming the first row contains headers and one of them is named `sales`.
3.  Sum all numeric values found under the `sales` column.
4.  Display the total sales prominently on the page.
5.  Set the browser tab title to "Sales Summary ${seed}".

If `data.csv` is not found, improperly formatted, or the 'sales' column is missing, an appropriate error message will be displayed.

## Data Format (data.csv)

The `data.csv` file is expected to be a comma-separated values file with a header row. A column named `sales` is mandatory for the calculation to succeed.

Example `data.csv`:
```csv
product,sales,region
Laptop,1200,North
Mouse,50,North
Keyboard,75,South
Monitor,300,East
Webcam,40,West
Laptop,1500,South
```

## Technologies

*   HTML5
*   JavaScript
*   Tailwind CSS (via CDN)