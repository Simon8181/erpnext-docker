# ERPNext Development History

## 2026-04-03 - Initial Setup

### Installation
- Installed ERPNext v15 using Docker
- Ports: 8090 (frontend), 3306 (MariaDB)
- Public IP: 187.124.88.82

### Access
- URL: http://187.124.88.82:8090
- Admin credentials: Administrator / admin123
- Database: erpnext.local

### GitHub Repository
- Repo: https://github.com/Simon8181/erpnext-docker

---

## 2026-04-03 - LTL Quote Import

### Quotation Module Customization
Added custom fields to Quotation DocType for LTL shipping quotes:

| Field | Type | Description |
|-------|------|-------------|
| ltl_quote_id | Data | EW Quote ID |
| load_number | Data | Load # / BOL # |
| marker_box | Data | Marker Box |
| ship_from_zip | Data | Ship From ZIP |
| consignee_info | Small Text | Consignee Info |
| consignee_address | Small Text | Consignee Address |
| total_weight_lbs | Float | Weight (LBS) |
| dimensions | Text | Dimensions |
| total_volume | Float | Volume (m³) |
| cargo_value | Currency | Cargo Value |
| delivery_type | Select | Delivery Type |
| pallet_count | Int | Pallet Count |
| class_rate | Data | Class |
| dat_price | Currency | DAT Price |
| trucking_price | Currency | Trucking Price |
| ctc_price | Currency | CTC Price |
| worker | Data | Worker |
| rapiddeals_price | Currency | RapidDeals Price |

### Data Import
- Imported 6,323 LTL shipping quotes from Google Sheets
- Data includes: quote ID, load numbers, dimensions, weights, prices, consignee info

### Configuration
- Added default company: Default Company
- Added USD currency
- Added Standard Selling price list
- Configured Guest read permissions for API access

---

## Quick Start

```bash
# Start ERPNext
cd erpnext
docker compose up -d

# Access
# Frontend: http://187.124.88.82:8090
# API: http://187.124.88.82:8090/api/resource/Quotation
```

---

## API Examples

```bash
# Get all quotations
curl "http://localhost:8090/api/resource/Quotation?limit=10"

# Get specific quotation
curl "http://localhost:8090/api/resource/Quotation/EW11597"

# Get EW quotes with custom fields
curl "http://localhost:8090/api/resource/Quotation?filters=%7B%22name%22%3A%5B%22like%22%2C%22EW%25%22%5D%7D&fields=name,ltl_quote_id,trucking_price,total_weight_lbs,delivery_type&limit=20"
```
