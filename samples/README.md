# Tariff Response Samples

This directory contains sample JSON responses demonstrating district heating tariff structures supported by the District Heating Tariff API. The operator-specific files model published 2026 private and business tariffs. They are illustrative API representations, **not** operator-issued responses or guaranteed-complete billing implementations. Always use the operator's applicable contract and published price list for billing. The older `tariffs-response.json` remains a separate, partial structure example.


## Operator-specific 2026 examples

The five additional suppliers are a user-approved selection of large suppliers, **not a verified national top-five ranking**. Each file selects a particular network; its prices must not be applied to all networks belonging to the same corporate group. Göteborg Energi's existing local example is retained independently.

| File | Network and products | Distinctive model |
| --- | --- | --- |
| [goteborg-energi-2026.json](goteborg-energi-2026.json) | Göteborg; subscribed-effect business and villa | Existing local example using the established TieredPrice model |
| [stockholm-exergi-2026.json](stockholm-exergi-2026.json) | Stockholm; normal business and villa tariffs, with all capacity/consumption tiers | Cold-weather excess energy and signed return-temperature adjustment |
| [eon-2026.json](eon-2026.json) | Malmö/Burlöv business; Malmö villa | Monthly demand rates, supply-temperature-corrected flow and conditional villa flow fee |
| [vattenfall-2026.json](vattenfall-2026.json) | Uppsala; normal and spetsig business, villa | Subscribed demand, excess demand and asymmetric flow credit/charge |
| [kraftringen-2026.json](kraftringen-2026.json) | Lund conventional network; one tiered business tariff, standard and variable-only villa | Demand from normalized winter consumption and supply-temperature-corrected flow |
| [tekniska-verken-2026.json](tekniska-verken-2026.json) | Linköping conventional network; one tiered business tariff, ordinary villa | Two-year demand signature and consumption-dependent minimum annual villa fee |

### Representation and limits

- Tiered tariffs and customer parameters follow the integrated specification on `main` at **7bced66ac34be8e0e3d982621a030fcad2c24f59**. Fixed group fees use `stepped`, whole-quantity rates use `volume`, and Linköping's villa fee uses a constant minimum plus a `graduated` increment. E.ON and Vattenfall have separate products rather than quantity-selected groups and retain constant prices. Local specification files are unchanged.
- Contracted or operator-determined power quantities are declared in `customerParameters`. Power components use `type: parameter`, identify their `parameter`, and have no `peakIdentificationSettings`. `peak(c)` resolves the declared customer value; quantity-selected tiers use `parameter(reference)` for the same declared value. No private customer values are included.
- Stockholm villa prior-calendar-year consumption and Linköping villa normalized previous-winter consumption are also declared customer parameters. Kraftringen declares both actual billed demand and the separate group index; these are distinct inputs.
- The first tier starts at zero and an exact threshold belongs to the tier starting there. Zero-start tiers do not override product eligibility: Stockholm business requires at least 10 kW and Linköping business at least 5 kW. Inputs include operator normalization/rounding where published tables give integer ranges; no rounding rule is invented.
- Fixed and power tiers use the same billing basis within each tariff. Stockholm villa fixed and energy tiers both use preceding calendar-year consumption in kWh; the energy rate is SEK/MWh and applies to the whole current-period quantity. No `tierPeriod` is used to misrepresent the prior-year basis as current-year accumulation.
- Amounts are in SEK; business source rates exclude VAT and villa source rates include VAT. The counterpart is calculated at 25%. Energy rates are normalized to SEK/MWh; multiplying an öre/kWh rate by 10 gives SEK/MWh. All date intervals are inclusive at the start and exclusive at the end, in `Europe/Stockholm`.
- UUIDs, product identifiers and `published` timestamps are sample metadata. `published` is a synthetic timestamp and does not claim the actual publication date. Organisational metadata is sourced separately from prices.
- Annual power rates now declare `pricedPeriod: P1Y`; the specification divides them evenly over monthly billing periods. E.ON monthly rates and Vattenfall one-off excess-event rates explicitly use `P1M`, with no annual division. A zero excess-event quantity must be supplied on invoices with no new chargeable event. Vattenfall subscription changes remain externally determined contract data; the example uses a billing-period snapshot and the specification's equal-month convention, not the earlier daily-allocation convention. Actual operator invoice apportionment remains unverified.
- Linköping's business demand rate has an explicit `12*billingDays()/365` correction in the cost pseudocode. Combined with the specification's annual-to-monthly division by twelve, it preserves the published days/365 allocation without applying both divisions. The villa fee keeps the same correction for its previous sample convention; actual villa invoice apportionment remains unverified. These calendar expressions are sample-specific pseudocode requiring consumer support, not additional API methods.
- `costFunction` is explanatory pseudocode. Historical normalized consumption, operator signatures, subscribed capacity, weather conditions, network flow benchmarks and operator decisions require external inputs. Functions beyond the methods in [DEVELOPER_GUIDE.md](../DEVELOPER_GUIDE.md) are explicitly sample-specific; these examples do not extend the API's defined methods or provide executable billing code.
- Empty component lists mean no separate component is listed for the selected product. They must not be used to hide an unknown rate or conditional fee. Applicable efficiency components are included even where the usual charge can be zero.
- Kraftringen's table gives upper bounds without lower-bound rules. Its power price therefore uses `tierUnit: group`, `tierBasis: parameter(demandGroup)` and thresholds 0/3/4/5. Valid external group inputs are only 2/3/4/5. Actual demand in kW is multiplied by the selected rate; the group index is never the billed quantity.
- Stockholm Exergi's cold-weather quantity replaces the seasonal rate for qualifying excess energy. The external ordinary/excess quantities must partition delivered MWh without double counting. Return-temperature credits have negative signed deviations.
- E.ON villa flow is chargeable only in November–March when monthly cooling is below 10 °C **and the operator chooses to levy it**. Its normal price list and EIFS disclosure disagree; the example uses the dated normal price list (5,435 SEK/year and 1,052 SEK/MWh including VAT), not the conflicting disclosure.
- Kraftringen's flow correction depends on **supply** temperature, not return temperature. Detailed methodological context comes from its later 2027–2029 price-model document; applicability of that detailed definition to 2026 needs operator confirmation. No villa return-temperature fee is included: that announced change starts in 2027.
- Vattenfall business flow rates apply to operator-calculated **deviation volumes**, not all delivered m³. The exact conversion from the customer/network m³/MWh difference to billable m³ remains unverified. The examples therefore require external operator quantities. Seasonal months and excess-event mechanics come from supplementary current guidance, not the 2026 rate table alone; 2026 contract applicability needs confirmation. Equal-month allocation of annual subscribed demand follows the specification convention; actual invoice allocation is unverified. Current December 2026 supplier metadata is used; the historical legal-entity transfer is not reconstructed.
- Tekniska verken's villa annual fee is `max(6900, 1350 + 370*W)` including VAT, with W the normalized previous December–February MWh. The sample has the equivalent VAT-exclusive minimum of 5,520 SEK plus a graduated increment with zero rate through 15 MWh and 296 SEK/MWh above it. This reproduces the minimum and linear continuation; the increment is part of the annual fee and is not a second charge on current-month heat.

### Validation

All six operator-specific response files contain 15 tariffs (13 for the five additional suppliers and two for Göteborg Energi). On **2026-12-16**, validation uses the current `TariffsResponse` and referenced Draft-07 schemas on `main` at 7bced66ac34be8e0e3d982621a030fcad2c24f59, with Ajv 8.17.1 and ajv-formats 3.0.1. Additional checks cover declared parameter references and units, power component types and priced periods, VAT, zero-start ascending tiers, shared tier bases, prior-year selection, annual versus monthly allocation, new-only excess-event charges and the Linköping graduated minimum. These checks validate the representation; they do not verify external operator inputs or establish complete invoice equivalence.

Göteborg Energi's fixed and power tier amounts are aligned with the updated table in `samples/tiered-tariffs-response.json` at that integrated commit. This replaces the older feature-branch table used in the first version of the local sample. Other operator prices, energy prices and efficiency rates are retained from the 2026-12-02 research; they have not been independently reverified in this schema update. The earlier recorded first-tier calculation/table discrepancy remains documented in the sample.

### Public sources

Rates and metadata were researched through the approved Foundry web-search flow on **2026-12-02**. These are source links, not vendored copies of the operators' documents. Web-search extraction is not an operator confirmation or an end-to-end billing test.

| Supplier | 2026 price sources |
| --- | --- |
| Stockholm Exergi | [Normal business tariff](https://www.stockholmexergi.se/wp-content/uploads/2026/04/Normalprislista_fjarrvarme_2026-1.pdf); [villa / smaller property](https://www.stockholmexergi.se/wp-content/uploads/2025/09/Prislista_Villa_och_mindre_fastighet_2026.pdf) |
| E.ON | [Malmö/Burlöv business](https://www.eon.se/content/dam/eon-se/swe-documents/swe-jamfor-fjarrvarmepriser-malmo-2026.pdf); [small-house normal tariff](https://www.eon.se/content/dam/eon-se/swe-documents/swe-normalprislista-smahus-2026.pdf); [conflicting EIFS disclosure](https://www.eon.se/content/dam/eon-se/swe-documents/swe-prisredovisning-fjv-eifs.pdf) |
| Vattenfall | [Uppsala 2025 price-change model, containing the 2026 normal tariff](https://www.vattenfall.se/siteassets/2.-foretag/fjarrvarme/priser/prispolicy-och-prognos/prisandringsmodell-uppsala-2025.pdf); [supplementary current price methodology](https://www.vattenfall.se/foretag/varme-kyla/fjarrvarme/priser/prismodell/) |
| Kraftringen | [Business, 2026 section](https://www.kraftringen.se/foretag/varme-och-kylalosningar/fjarrvarme/fjarrvarmepriser/); [villa, 2026 section](https://www.kraftringen.se/privat/fjarrvarme/fjarrvarmepriser/); [later methodological context](https://www.kraftringen.se/globalassets/kraftringen/media/dokument-ny-sajt/prislista/fjarrvarme/kraftringens_prisandringsmodell_2027-2029.pdf) |
| Tekniska verken | [Linköping business](https://www.tekniskaverken.se/foretag/fjarrvarme/priser); [villa](https://www.tekniskaverken.se/privat/fjarrvarme/priser) |

Company identity sources: [Stockholm Exergi's 2026 disclosure](https://www.stockholmexergi.se/wp-content/uploads/2025/09/Redovisning_av_fjv-kostnader_for_B2C_-_pa_hemsidan-2026.pdf), [E.ON Malmö/Burlöv supplier decision](https://www.konkurrensverket.se/globalassets/dokument/konkurrens/beslut/avskrivningsbeslut/23-0642.pdf), [Vattenfall organisational change](https://www.vattenfall.se/foretag/varme-kyla/om-oss/), [Kraftringen articles](https://www.kraftringen.se/om-oss/foretagsfakta/bolagsordning/), and [Tekniska verken company facts](https://www.tekniskaverken.se/om-oss/vilka-vi-ar).

Comparable ranking remains unverified: [Energiföretagen delivery statistics](https://www.energiforetagen.se/statistik/fjarrvarmestatistik/fjarrvarmeleveranser/) and [Ei technical data](https://ei.se/om-oss/statistik-och-oppna-data/tekniska-uppgifter---fjarrvarme) distinguish local price areas from corporate groups. No unsupported national ranking or cross-network price generalization is asserted here.

## Tariff Structure Examples

**[tariffs-response.json](tariffs-response.json)**
- **Företag 0-100 kW** (business): all four price components.
  - `fixedPrice`: annual fixed effect fee for the 0-100 kW subscribed-effect bracket
  - `energyPrice`: per-MWh heat energy price, differentiated by calendar month (only January, February, December, and July are populated with confirmed published rates — the rest are intentionally omitted rather than guessed)
  - `powerPrice`: effect fee based on the average of the three highest daily mean heat power values over the trailing 12 months
  - `efficiencyPrice`: a `returnTemperature`-method component — the facility's monthly return temperature is compared to the district network's system-average return temperature, priced per MWh·°C, applied only during the heating season (October-April)
- **Villa - Normalprislista (Äga)** (private/residential): only two components are used at all.
  - `fixedPrice`: fixed monthly nätavgift
  - `energyPrice`: per-kWh heat energy price, differentiated by season (summer/shoulder/winter)
  - `powerPrice` and `efficiencyPrice` are both present but empty - Göteborg Energi's residential tariff has no effect charge and no efficiency charge at all

**[tiered-tariffs-response.json](tiered-tariffs-response.json)**
- **Företag** (business): a minimal tariff whose only purpose is to show how tiered prices work next to a constant price. It uses the power table of Göteborg Energi's business price list for 2026, with all six power tiers in one tariff.
  - `fixedPrice`: annual fixed fee as a `stepped` tiered price, selected by the heat power peak of the power price component (`tierBasis` `peak(main)`)
  - `powerPrice`: effect fee as a `volume` tiered price, where the whole peak is priced at the rate of the tier it falls in
  - `energyPrice`: one constant price (January), for contrast
  - `efficiencyPrice`: empty
  - See [DEVELOPER_GUIDE.md](../DEVELOPER_GUIDE.md#tieredprice-stafflade-priser) for how tiered prices work

**[power-signature-tariffs-response.json](power-signature-tariffs-response.json)**
- **Företag, effektsignatur** (business): a minimal tariff whose only purpose is to show a power fee based on a customer parameter instead of a measured peak. All prices are invented.
  - `customerParameters`: declares the power signature (effektsignatur) as a customer specific value in kW that is not provided by the API
  - `powerPrice`: a component with `type` `parameter`, priced per kW of power signature and year (`pricedPeriod` `P1Y`), charged with one twelfth each month
  - `fixedPrice`: annual fixed fee as a `stepped` tiered price, selected by the power signature (`tierBasis` `parameter(powerSignature)`)
  - `energyPrice`: one constant price; `efficiencyPrice`: empty
  - See [DEVELOPER_GUIDE.md](../DEVELOPER_GUIDE.md#customerparameter-effektsignatur) for how customer parameters work

## Why these two examples

Comparing a real business and private tariff from the same operator shows the range the spec needs to cover:
- Not every tariff uses every component - `powerPrice` and `efficiencyPrice` are commonly empty for residential products.
- `efficiencyPrice` components can use either `measurementMethod`: a facility that only has a flow meter would be billed by `volume` (SEK/m³), while one with temperature sensors - like Göteborg Energi's business customers - can be billed by `returnTemperature` (SEK/(MWh·°C)) instead. See [DEVELOPER_GUIDE.md](../DEVELOPER_GUIDE.md#why-a-unified-efficiencyprice-instead-of-separate-volumetemperature-components) for why both live in one component type.
- Energy prices can be differentiated far more finely than a simple summer/winter split (Göteborg Energi's business price list varies essentially every month) - this only requires adding more `EnergyPriceComponent` entries with narrower `validPeriod`s, no schema change.

## Common Elements Across Tariffs

- **Fixed prices**: subscription/network fee, billed monthly or annually
- **Energy prices**: price per unit of delivered heat energy (kWh for residential-scale, MWh for business-scale in these samples), which may vary by season or by calendar month
- **Power prices**: effect/demand charge based on peak heat power (kW) during a billing period, or on a customer specific power value such as the power signature - required on every tariff, but may be an empty component list
- **Efficiency prices**: district-heating-specific charge for how efficiently a facility uses the heating medium, either per m³ delivered or per °C of return-temperature deviation from a reference - required on every tariff, but may be an empty component list
- **Valid periods**: date ranges for price applicability
- **Billing periods**: typically monthly (`P1M`)
- **Time zones**: all samples use `Europe/Stockholm`
