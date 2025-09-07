# Taipei MRT Next Train Finder

A simple, client-side web application to quickly find upcoming train times for the Taipei MRT system. This project is built with vanilla JavaScript, HTML, and styled with Tailwind CSS. It's designed to be a fast and easy-to-use tool for commuters.

The entire application runs in a single `index.html` file, making it lightweight and easy to deploy on any static web host, such as GitHub Pages.

## Features

*   **Geolocation-based Station Finder:** Automatically detects your location to find the nearest MRT station when the page loads.
*   **Manual Station Selector:** A complete, searchable dropdown list of all Taipei MRT stations allows for manual selection.
*   **Flexible Time & Day Query:**
    *   Select any day of the week (Monday - Sunday) to view the corresponding schedule.
    *   Use the time input to check for train times at any point in the day.
    *   Defaults to the current day and time for immediate relevance.
*   **Cross-Midnight Timetable:** Correctly displays train times that run past midnight (e.g., finding "00:15" when querying at "23:50").
*   **Comprehensive Route Display:** Shows upcoming times for all lines and destinations servicing the selected station.
*   **Fully Responsive:** Clean, mobile-first design that works seamlessly on desktops, tablets, and mobile devices.
*   **No Backend Needed:** The app is entirely self-contained and runs in the browser using static JSON files.

## Data Source

This project uses static station and timetable data sourced from Taiwan's **Transport Data eXchange (TDX) platform**. The data is not fetched in real-time but is based on the provided `station_info.json` and `time_table.json` files.

For more information on the original data source, please visit the official API documentation:

*   **Metro API - Station Timetable:** [https://tdx.transportdata.tw/api-service/swagger/basic/268fc230-2e04-471b-a728-a726167c1cfc#/Metro/MetroApi_StationTimeTable_2104](https://tdx.transportdata.tw/api-service/swagger/basic/268fc230-2e04-471b-a728-a726167c1cfc#/Metro/MetroApi_StationTimeTable_2104)

## How to Use

1.  Clone this repository.
2.  Ensure the `station_info.json` and `time_table.json` files are in the same directory as `index.html`.
3.  Open `index.html` in your web browser, or deploy the folder to a static hosting service like GitHub Pages.
