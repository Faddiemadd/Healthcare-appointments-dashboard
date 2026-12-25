# Healthcare Appointments Performance Dashboard (Excel)

An interactive Excel dashboard that tracks appointment outcomes and revenue across 6 clinics, January to August 2026.

![Dashboard](dashboard.png)

## Questions answered

- How much revenue do completed appointments generate, and how does it change by month, clinic and specialty?
- How often are appointments cancelled or missed, and where?
- Which weekdays are the busiest?

## Tools

Excel: Power Query, Data Model (Power Pivot), PivotTables, PivotCharts and slicers.

## Data model

Star schema with one fact table, `Fact_Appointment` (720 rows), and five dimensions: `Dim_Date`, `Dim_Patient`, `Dim_Doctor`, `Dim_Clinic` and `Dim_Insurance`.

## KPIs

| KPI | Value |
|---|---|
| Total revenue (EGP) | 503,725 |
| Appointments | 720 |
| Completion rate | 82.2% |
| No-show rate | 8.3% |
| Cancellation rate | 9.4% |
| Revenue per completed visit (EGP) | 851 |

## Key findings

- **ENT has the highest cancellation rate:** 13.7%, against 9.4% overall.
- **Pediatrics has the highest no-show rate:** 11.4%, against 8.3% overall.
- **August was weaker than July:** revenue fell 14.9%, appointments fell 16.7%, and the no-show rate rose by 4.1 points.
- **Cardiology earns the most revenue** (EGP 105,375), and **Mansoura Medical Hub** is the top clinic (EGP 96,850).

## How to use

Download `Healthcare_Appointments_Dashboard.xlsx`, open it in desktop Excel and filter by month, clinic, specialty or insurance.

## About the data

This is a practice dataset. It does not describe real patients, clinics or doctors.
