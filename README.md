# Noqia-Alharamain

A smart waste management platform designed for the Hajj environment. It combines simulated IoT data, machine learning models for fill-level prediction, and route optimization algorithms to enable real-time monitoring and data-driven decision-making, reducing container overflow incidents during peak periods.

The project aligns with Saudi Arabia's Vision 2030 goals for smart cities and provides a scalable foundation for future integration with government systems and real-world data.

## Overview

The system is a web application built with **PHP** (no framework, direct procedural pages) and a **MySQL** database, featuring:

- Interactive maps showing containers and their status (Google Maps).
- Optimized collection route planning (Shortest Path / Nearest-Neighbor).
- A separate AI module (Python via Google Colab + Flask + ngrok) for fill-level prediction.
- An internal notification and chat system between users.
- Statistical dashboards for each user type.

## Users (Roles)

| Role | Description |
|---|---|
| **Admin** | Full system administration: approves officers, manages users and zones, monitors statistics, reviews session logs, chat and notifications. |
| **Officer (Field Supervisor)** | Registers an account pending admin approval, manages containers and drivers within their zones, creates collection routes and assigns them to drivers, monitors execution and resolves issues. |
| **Driver** | Executes assigned routes via Google Maps navigation, logs container collection (resetting fill level), and submits field issue reports (overflow, damage, access problems). |

## Key Features

- **Authentication & Access Control**: Login/logout, with each user redirected to role- and status-specific pages.
- **Officer Registration & Approval**: Registration requires admin approval before activation.
- **User Management**: View/approve/reject/enable/disable/delete officers and drivers based on permission level.
- **Zone Management**: Add/edit/delete zones, and assign them to officers (many-to-many relationship).
- **Container Management**: Add/edit/delete containers within an officer's assigned zones, set capacity and current level, auto-calculate fill percentage, and pick location (lat/lng) from the map.
- **Live Container Map**: Containers displayed with color-coded fill-level status, zone boundary overlays, and drag-to-update marker location.
- **Route Planning & Assignment**: Select containers from the map, order stops using a Nearest-Neighbor optimization for the shortest route, send coordinates to Google Maps, and assign the route to a driver with automatic notification.
- **Route Execution**: Driver views assigned routes and stops, opens navigation in Google Maps, updates each stop's status (Collected/Skipped), and resets container fill level after collection with a historical record logged in `container_levels`.
- **Issue Reporting & Resolution**: Driver submits an issue (overflow/damage/access problem) with notes and an optional photo; zone officers are notified; officer resolves the issue and the reporting driver is notified.
- **Notifications**: Real-time notifications for key events (new chat message, route assignment, new issue, issue resolved), with a dedicated page and mark-as-read functionality.
- **Internal Chat**: Text messaging between Admin/Officers/Drivers with optional file attachments.
- **Dashboards**: Role-specific statistics and charts for Admin/Officer/Driver.
- **Session Logs**: Records login/logout times, with a dedicated review page for Admin.
- **AI Module**: Predicts future container fill levels using a machine learning model trained in Google Colab and served as a Flask API via ngrok, called by the website to display predictions and model performance metrics.

## Tech Stack

- **Backend**: PHP (direct queries via `mysqli`).
- **Database**: MySQL, including the following tables:
  `users`, `admin`, `zones`, `officer_zones`, `containers`, `container_levels`, `routes`, `route_stops`, `issues`, `notifications`, `chat`, `user_sessions`.
- **Frontend**: HTML/CSS with Bootstrap, Font Awesome, and jQuery, with RTL/LTR direction support and language switching (Arabic/English).
- **Maps**: Google Maps integration for display, navigation, and route generation.
- **AI**: A Python model (`AI.ipynb`) run on Google Colab, where the model is trained and served via Flask, exposed temporarily to the internet via ngrok, and called by `AI.php` from the website.

### Main File Structure






## Requirements

- A PHP server (preferably via XAMPP/Laragon or similar) with `mysqli` support.
- MySQL/MariaDB database.
- A modern browser for maps and interactive UI.
- (Optional) Google Colab + ngrok account to run the AI prediction module.

## Running Locally

1. Place the project folder inside your local server directory (e.g. `htdocs` in XAMPP).
2. Create a database named `noqia_alharamain` and import `127_0_0_1.sql` into it.
3. Verify the connection settings in `config.php` (host, user, password, database name).
4. Start the server (Apache + MySQL) and open the project in your browser via `index.php`.

## Running the AI Module (Optional)

1. Create a cloud MySQL database (e.g. via Clever Cloud) to serve as a data source for the model.
2. Get an Authtoken from ngrok to expose the local Flask service on a public URL.
3. Upload `AI.ipynb` to Google Colab, paste the ngrok token into it, then run it to train the model and start the Flask API.
4. Copy the ngrok URL generated in the last Colab cell and paste it into the `$ai_api_base_url` variable in `AI.php`.
5. Repeat step 4 every time the Python code is rerun, since the ngrok URL changes on each new run.

## Important Security Note

`AI.php` currently contains hardcoded credentials for a cloud database (hosted on Clever Cloud) — host, user, and password directly in the code. It is strongly recommended to move these values to environment variables or an untracked config file before making the repository public, to avoid leaking credentials.

## Project Status

All core functional requirements for Admin, Officer, and Driver are complete (Done) per `tasks.txt`, including authentication, user/zone/container management, mapping, route planning and execution, issue reporting, notifications, chat, and dashboards. The AI module is under ongoing integration with the website.
