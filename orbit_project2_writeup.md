# HS Classification & Duty Analysis
## Project Overview
Built an HS classification and duty revenue model for Orbit Freight Services Canada,
processing 8,150 units across 8 HS chapters including machinery, electronics, and vehicles.

## Methodology
- Applied MFN rates from CBSA tariff schedule using seed 1353
- Computed duty revenue estimates with per-chapter stochastic variance
- Generated volume and duty revenue dual-panel chart

## Key Findings
- Ch.84 (machinery) leads at 2,280 units with 5.5% MFN duty
- Ch.48 (paper) and Ch.29 (organic chemicals) carry 0% MFN -- duty-free import lanes
- Top 3 chapters (Ch.84, Ch.85, Ch.87) represent 70.9% of total shipment volume

## Tools Used
Python (NumPy, matplotlib), CBSA Customs Tariff, CIFFA classification training

## Relevance to Role
Demonstrates HS code accuracy and duty liability analysis applicable to
trade compliance at Orbit Freight Services Canada.
