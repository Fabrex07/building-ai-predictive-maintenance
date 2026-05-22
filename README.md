# Predictive Maintenance for Heavy Industrial Machinery

## Summary
This Building AI course project uses machine learning to predict potential failures in heavy industrial machinery. By analyzing sensor data and historical logs, it aims to schedule maintenance proactively, optimizing industrial operations and reducing downtime.

## Background
Unplanned downtime in industrial operations causes massive financial losses and disrupts lean manufacturing flows. 
* Equipment failure severely disrupts production schedules and Kanban systems.
* Reactive maintenance is significantly more expensive than proactive maintenance.
* Identifying anomalies early improves safety protocols for operators.
This topic is critical because modernizing industrial maintenance shifts the focus from repairing broken assets to optimizing overall production efficiency.

## How is it used?
Maintenance coordinators and operations engineers will use a dashboard connected to the AI model. The system continuously monitors machinery and flags assets with a high probability of failure within the next 7 to 14 days. This allows teams to generate work orders automatically and prepare necessary resources before a critical failure occurs.

## Data sources and AI methods
The data will be sourced from IoT sensors installed on the machinery (measuring variables like vibration frequencies, operating temperatures, and pressure levels) combined with historical maintenance logs and downtime records.

AI methods involved:
* **Logistic Regression:** To calculate a baseline probability of failure (binary classification: failure vs. no failure).
* **Neural Networks / Deep Learning:** To process complex, non-linear time-series data from sensors to find hidden patterns that precede mechanical degradation.

## Challenges
This project does not solve the physical root cause of mechanical wear and tear. A major limitation is the reliance on high-quality, continuous sensor data; outfitting older, legacy machinery with IoT sensors can be cost-prohibitive. Furthermore, false positives could lead to unnecessary maintenance actions, temporarily reducing efficiency.

## What next?
The project could grow into a fully integrated automated system. By connecting the AI predictions directly to enterprise software via tools like Power Automate, the system could automatically order necessary spare parts and schedule technicians based on inventory levels and staff availability.

## Acknowledgments
* Building AI course by Reaktor and University of Helsinki for the inspiration and foundational knowledge.
