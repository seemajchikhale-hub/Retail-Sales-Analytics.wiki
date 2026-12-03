# Source Contracts and Target Schema

## Source Systems

| Source | Description |
|----------|-----------|
| Sales ERP | Transaction Data |
| Customer CRM | Customer Data |
| Inventory System | Inventory Metrics |

## Target Model

Fact Tables

- Fact Sales
- Fact Orders

Dimension Tables

- Dim Customer
- Dim Product
- Dim Date
- Dim Region

## Data Quality Rules

- No Duplicate Transactions
- Mandatory Customer ID
- Revenue Cannot Be Negative