# student-intelligence-dashboard

A complete dashboard for all academic management, specifically for Purdue students. It will have the ability to track courses, monitor and visualize performance, and organize their upcoming workload.

## The Problem

College students currently do have tools to manage their academics and mark deadlines, but they generally don't have the ability to help analyze workload, prioritize tasks, and monitor academic performance from a single dashboard.

## How It Works

This software has the capability to add courses and assignments from said courses, and organizes them automatically into an Eisenhower matrix based on the due date and importance(which the user sets). It also uses the planned start and finish date given by the user to calculate daily and weekly workload. Everything is built into a website using the Python library Streamlit, and is hosted by the Streamlit Community Cloud.

![System diagram](docs/diagram.png)

## Tech Stack

- **Language:** Python
- **Libraries:** pandas, Plotly, datetime, streamlit
- **External tools:** SQLite database

## Setup

```bash
git clone https://github.com/you/student-intelligence-dashboard.git
cd student-intelligence-dashboard
```
