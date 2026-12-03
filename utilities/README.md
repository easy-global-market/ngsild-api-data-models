# Utilities (energy and water)

JSON-LD contexts of the utilities offer: buildings, metering, supply contracts, invoices, energy performance and
regulatory compliance (French tertiary decree / OPERAT, BACS decree). Used by the Twin Picks use cases Building
Management, Energy Finances, Energy Performance and Energy Compliance.

Use case configs point to the compound:

```
https://easy-global-market.github.io/ngsild-api-data-models/utilities/jsonld-contexts/utilities-compound.jsonld
```

## Files

Files are split by domain to stay readable. Domains that other offers can reuse have their own folder; the
utilities-specific ones are in this folder.

| File | Contents |
|---|---|
| [common/common.jsonld](../common/jsonld-contexts/common.jsonld) | Generic terms: names, addresses, identifiers (SIREN, SIRET), `Organization`, `Person`, `isPartOf`, dates |
| [building/building.jsonld](../building/jsonld-contexts/building.jsonld) | `Site`, `Building`, `Storey`, `Space`, `Usage`, floor areas, RNB id |
| [calendar/schedule.jsonld](../calendar/jsonld-contexts/schedule.jsonld) | `WeeklySchedule` and its time slots, opening hours |
| [environment/indoorEnvironment.jsonld](../environment/jsonld-contexts/indoorEnvironment.jsonld) | Indoor measurements not in `environment.jsonld`: `temperatureSetpoint`, `occupancy` |
| [weather/weatherStation.jsonld](../weather/jsonld-contexts/weatherStation.jsonld) | Link from a building to its weather station, OPERAT station code |
| [metering.jsonld](jsonld-contexts/metering.jsonld) | `DeliveryPoint`, metering tree (`ConnectivityNode`, `Cabinet`, `isFedBy`), readings and electrical measurements |
| [procurement.jsonld](jsonld-contexts/procurement.jsonld) | `FrameworkContract`, `Lot`, `Contract`, `RebillingContract`, prices |
| [billing.jsonld](jsonld-contexts/billing.jsonld) | `BillingAccount`, `Invoice`, `InvoiceDetail`, amounts, review |
| [energyPerformance.jsonld](jsonld-contexts/energyPerformance.jsonld) | `EnergyAction`, `EnergyTarget` |
| [compliance.jsonld](jsonld-contexts/compliance.jsonld) | `ComplianceEvidence` (generic regulatory evidence) |
| [buildingAutomation.jsonld](jsonld-contexts/buildingAutomation.jsonld) | `BuildingAutomationSystem` (BACS decree) |
| [operat.jsonld](jsonld-contexts/operat.jsonld) | Tertiary decree / OPERAT: `RegulatoryQualification`, `EnergyDeclaration`, `OperatStructure`, `OperatAccount`, `TechnicalFile` |

The compound also imports `twinPicks-compound` (templates, use cases, workflows, devices), `environment.jsonld`,
`weather.jsonld` and `alertEventRisk.jsonld`, and ends with the NGSI-LD core context.

## Rules

- Every term is `https://vocab.egm.io/<term>`, except `name` and `postalCode` (`https://schema.org/…`, as in the
  existing contexts). The URI is what Stellio stores; the file a term sits in does not matter for the data, so a term
  can move between files at any time, but its URI must never change.
- A term is defined in one file only.
- Terms of the NGSI-LD core context (`description`, `startAt`, `endAt`, `status`…) are not redefined: the core context
  comes last and would override them anyway.
- Existing files imported by other offers (`environment.jsonld`, `weather.jsonld`, `calendar.jsonld`) are not modified:
  adding a term to them would change how data of those offers is read. New terms go in a new file of the same folder.

## Relation with `energy` and `utility-management`

These files contain every term of [energy.jsonld](../energy/jsonld-contexts/energy.jsonld) and
[utility-management.jsonld](../utility-management/jsonld-contexts/utility-management.jsonld) with the same URIs
(except the core terms `description`, `startAt`, `endAt`). Those two files are left unchanged for now:
`energy-compound` is used by production ingestion flows and `utility-management-compound` by the Building Management
use case in production. They can later be reduced to imports of these files.

One difference with `utility-management-compound`: `startDate` and `endDate` are `https://vocab.egm.io/…` here (as in
`energy-compound`) where `utility-management-compound` gets `http://www.w3.org/ns/dcat#…` from `twinPicks-compound`.
