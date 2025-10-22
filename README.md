# SEC Common Stock Shares Outstanding Viewer

This is a single-page responsive web application built with HTML, Tailwind CSS, and JavaScript. It provides a quick overview of a company's Common Stock Shares Outstanding, displaying the maximum and minimum values since Fiscal Year 2021, based on data from the SEC EDGAR API.

## Features

- **Dynamic Data Display**: Fetches and displays common stock shares outstanding data for a given company (initially Bio-Techne).
- **Max/Min Values**: Highlights the highest and lowest outstanding share counts since FY 2021.
- **Interactive**: Supports changing the company by appending a CIK to the URL (e.g., `index.html?CIK=0001018724`).
- **Responsive Design**: Utilizes Tailwind CSS for a mobile-first, responsive user interface.

## Technologies Used

- HTML5
- Tailwind CSS (via CDN)
- JavaScript (ES6+)
- SEC EDGAR API (data.sec.gov)
- AllOrigins Proxy (to handle client-side CORS for SEC API requests)

## Setup and Usage

1.  **Clone or Download**: Save the `index.html` file to your local machine.
2.  **Open in Browser**: Simply open the `index.html` file in any modern web browser.

    *   By default, the page will display data for **Bio-Techne (CIK 0000842023)**.

3.  **View Data for Other Companies**: To view data for a different company, append a `?CIK=` parameter to the URL in your browser's address bar. Replace `[YOUR_CIK_NUMBER]` with the 10-digit CIK of the desired company.

    Example:
    ```
    file:///path/to/index.html?CIK=0001018724
    ```
    (For Apple Inc., CIK 0000320193)

    The page will automatically fetch and update the displayed information without a full page reload.

## Data Source

Data is fetched from the SEC EDGAR API: `https://data.sec.gov/api/xbrl/companyconcept/CIK[CIK_NUMBER]/dei/EntityCommonStockSharesOutstanding.json`.

**Note on User-Agent**: Due to browser security restrictions, a client-side `fetch` request cannot directly set the `User-Agent` header as required by SEC guidance. This application uses `https://api.allorigins.win/get?url=` as a proxy to circumvent potential CORS issues and make the request. In a production environment, a dedicated server-side proxy would be used to manage API requests and properly set `User-Agent` headers.

## Development Notes

- The application filters for data entries where `fy` (fiscal year) is greater than "2020" and `val` (value) is numeric.
- Max and min values are determined from this filtered dataset.
- The `toLocaleString()` method is used for number formatting to improve readability.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.
