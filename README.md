Earth Microgrid Feasibility Planner (Python/Flask)
This project is a Minimal Viable Product (MVP) of a server-side web application designed for the preliminary technical and economic feasibility analysis of remote, off-grid power systems (Microgrids).

It provides essential Bill of Materials (BoM) sizing for solar PV, battery storage, and diesel generator capacity, culminating in a Levelized Cost of Energy (LCOE) calculation.

Key Technical and Economic Features
Levelized Cost of Energy (LCOE): Performs a full economic analysis by calculating the LCOE in USD/kWh, using detailed CAPEX, O&M, and fuel costs.

Capital Recovery Factor (CRF) Implementation: Utilizes the CRF formula to accurately annualize capital costs over component lifetimes, a critical metric in energy finance.

Geospatial Data Integration: Integrates with the NASA POWER API to retrieve local monthly Global Horizontal Irradiance (GHI) data based on user-provided latitude and longitude.

Scientific Sizing Logic: System sizing is based on worst-month GHI for high reliability, and battery capacity is sized based on user-defined autonomy days (accounting for Depth of Discharge and efficiency).

Tech Stack: Built using Python 3, Flask, and the Requests library for API interaction.

How to Run the Application
This is a pure Python Flask application and does not require Node.js or npm.

Install Dependencies:

pip install flask requests

Run the Server:

python app.py

Access the Planner:
Open your web browser and navigate to the local server address:

[http://127.0.0.1:5000/](http://127.0.0.1:5000/)

📐 Core Engineering Assumptions
Parameter

Value

Description

PV Performance Ratio (PR)

75%

Accounts for wiring, temperature, and soiling losses.

Battery Effective Efficiency

81%

Combines 90% Depth of Discharge and 90% Round-Trip Efficiency.

Discount Rate (WACC)

8.0%

Weighted Average Cost of Capital used for LCOE calculation.

Sizing Strategy

Worst-month GHI

Ensures year-round energy supply, with a 15% reliability bump for high-seasonality locations.
