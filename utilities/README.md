# Utilities (energy and water)

JSON-LD contexts of the utilities offer: buildings, metering, supply contracts, invoices, energy performance and
regulatory compliance (French tertiary decree / OPERAT, BACS decree). Used by the Twin Picks use cases Building
Management, Energy Finances, Energy Performance and Energy Compliance.

Use case configs point to the compound:

```
https://easy-global-market.github.io/ngsild-api-data-models/utilities/jsonld-contexts/utilities-compound.jsonld
```

## Files

Files are split by domain to stay readable, and are meant to be mixed into offer compounds. Domains that other offers
can reuse have their own folder; the utilities-specific ones are in this folder.

| File | Contents |
|---|---|
| [common/common.jsonld](../common/jsonld-contexts/common.jsonld) | Generic terms: names, addresses, identifiers (SIREN, SIRET), `Organization`, `Person`, `isPartOf`, dates, `WeeklySchedule` and opening hours |
| [building/building.jsonld](../building/jsonld-contexts/building.jsonld) | `Site`, `Building`, `Storey`, `Space`, `Usage`, floor areas, RNB id, space measurements (`occupancy`, `temperatureSetpoint`), `BuildingAutomationSystem` (BACS) |
| [weather/weather.jsonld](../weather/jsonld-contexts/weather.jsonld) | Existing weather context, plus `hasWeatherInformation` |
| [metering.jsonld](jsonld-contexts/metering.jsonld) | `DeliveryPoint`, metering tree (`ConnectivityNode`, `Cabinet`, `isFedBy`), readings and electrical measurements |
| [procurement.jsonld](jsonld-contexts/procurement.jsonld) | `FrameworkContract`, `Lot`, `Contract`, `RebillingContract`, prices |
| [billing.jsonld](jsonld-contexts/billing.jsonld) | `BillingAccount`, `Invoice`, `InvoiceDetail`, amounts, review |
| [energyPerformance.jsonld](jsonld-contexts/energyPerformance.jsonld) | `EnergyAction`, `EnergyTarget` |
| [compliance.jsonld](jsonld-contexts/compliance.jsonld) | `ComplianceEvidence` (generic regulatory evidence) |
| [operat.jsonld](jsonld-contexts/operat.jsonld) | Tertiary decree / OPERAT: `RegulatoryQualification`, `EnergyDeclaration`, `OperatStructure`, `OperatAccount`, `TechnicalFile`, OPERAT weather station code |

The compound imports, in this order: `twinPicks-compound` (templates, use cases, workflows and events, devices, and
the NGSI-LD core context), `environment.jsonld`, `weather.jsonld`, then the files above.

## Examples

One example per type, in normalized form, in the `ngsild-payloads/` folder of the file that defines the type:
[common](../common/ngsild-payloads/), [building](../building/ngsild-payloads/),
[weather](../weather/ngsild-payloads/weatherStation.json) and [utilities](ngsild-payloads/). They describe one
fictitious town hall (`urn:ngsi-ld:<Type>:example-…`) and link to each other: its building, meter and sub-meter, supply
contract, invoice, energy action and target, BACS and OPERAT declaration. A few targets have no example of their own
(supplier and distributor organizations, the parent invoice of the credit note, the main board input, the technical
room, the roof weather station). All names and identifiers are fictitious.
Send them with the `utilities-compound` context in the `Link` header.

## Rules

- Every term is `https://vocab.egm.io/<term>`, except `name` and `postalCode` (`https://schema.org/…`, as in the
  existing contexts). The URI is what Stellio stores: the file a term sits in does not matter for the data.
- A term can be in several files when several offers need it, **always with the same URI**. Its URI must never change.
- Terms of the NGSI-LD core context (`description`, `startAt`, `endAt`, `status`…) are never redefined: the core
  context is `@protected`, and a later redefinition is a JSON-LD error.
- Our files come after `twinPicks-compound`, so they decide when a term is defined in both. Today this only concerns
  `startDate` and `endDate`: `https://vocab.egm.io/…` here (as in `energy-compound`, used by the invoices already in
  production), `https://www.w3.org/ns/dcat#…` in `twinPicks-compound`. `utility-management-compound` imports
  `twinPicks-compound` last, so it resolves them to the dcat URIs: data of the energy types must not be written
  through it. Checked on 2026-12-04: no energy type holds the dcat dates on CARF, EGM_SHOWCASE or stellio-dev (only
  the `dcat:Dataset` entities of Twin Picks, where dcat is right), and Building Management reads neither term.
- Adding a term to an existing file imported by other offers changes how their data is read if they hold that term in
  the default namespace: check the tenants first.

## Relation with `energy` and `utility-management`

These files contain every term of [energy.jsonld](../energy/jsonld-contexts/energy.jsonld) and
[utility-management.jsonld](../utility-management/jsonld-contexts/utility-management.jsonld) with the same URIs,
except the core terms (`description`, `startAt`, `endAt`) and `Client`, which `authorization.jsonld` (in
`twinPicks-compound`) already defines. Those two files are left unchanged for now: `energy-compound` is used by
production ingestion flows and `utility-management-compound` by the Building Management use case in production. They
can later be reduced to imports of these files.
