# Patient Management System API

A full-stack CRUD (Create, Read, Update, Delete) **Patient Management System** built with **FastAPI**, **Python**, and **Pydantic**, storing records locally in `patient.json`. I built this project after completing the **CampusX FastAPI course**.

## Features

- **Backend (FastAPI + Pydantic)**
  - `GET /` — API welcome message
  - `GET /about` — API description
  - `GET /view` — View all patient records
  - `GET /patient/{patient_id}` — Fetch a single patient by ID
  - `GET /sort` — Sort patients by `height`, `weight`, or `bmi` in ascending or descending order
  - `POST /create` — Add a new patient with Pydantic validation
  - `PUT /edit/{patient_id}` — Partially or fully update an existing patient record
  - `DELETE /delete/{patient_id}` — Delete a patient record
  - CORS enabled for local frontend access

- **Frontend (`index.html`)**
  - Simple HTML, CSS, and JavaScript interface connected to the FastAPI backend
  - *Note: The frontend (`index.html`) was AI-generated to test and interact with the backend endpoints.*

## Tech Stack

- **Backend:** Python, FastAPI, Uvicorn, Pydantic
- **Storage:** JSON (`patient.json`)
- **Frontend:** HTML, CSS, JavaScript

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/arynyadav187-ux/patient-crud-api.git](https://github.com/arynyadav187-ux/patient-crud-api.git)
   cd patient-crud-api