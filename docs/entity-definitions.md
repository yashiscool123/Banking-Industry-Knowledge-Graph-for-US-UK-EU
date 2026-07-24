# Entity Definitions (US, UK, EU & India)

## FinancialInstitution

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| institutionId | string | yes | FI-US-001 | Unique identifier with jurisdiction prefix |
| name | string | yes | JPMorgan Chase | Legal entity name |
| institutionType | enum | yes | bank | bank, credit_union, building_society, neo_bank, savings_association, investment_bank |
| jurisdiction | enum | yes | US | US, UK, EU, IN |
| country | string | no | United States | Country of incorporation |
| regulator | string | no | Federal Reserve / OCC / FDIC / RBI | Primary regulatory body |
| totalAssets | float | no | 3874.0 | Total assets in billions |
| foundedYear | int | no | 1799 | Year established |
| digitalOnly | boolean | no | false | Whether the institution is digital-only (neo-bank) |
| swiftBic | string | no | CHASUS33 | SWIFT/BIC code |
| leiCode | string | no | 7H6GL4QY2SXJ6L6K9H72 | Legal Entity Identifier |
| abaRouting | string | no | 021000021 | ABA routing number (US) |
| sortCode | string | no | 60-00-01 | Sort code (UK) |
| euBankId | string | no | DE12345678 | EU banking identifier |
| ifscCode | string | no | SBIN0001234 | Indian Financial System Code (IFSC) |
| creditRatingMoody | string | no | Aa2 | Moody's credit rating |
| creditRatingSP | string | no | AA- | S&P credit rating |
| cet1Ratio | float | no | 13.5 | Common Equity Tier 1 ratio (%) |
| totalCapitalRatio | float | no | 15.2 | Total capital ratio (%) |
| leverageRatio | float | no | 5.8 | Leverage ratio (%) |
| lcrPercent | float | no | 128 | Liquidity Coverage Ratio (%) |
| nsfrPercent | float | no | 115 | Net Stable Funding Ratio (%) |
| employeeCount | int | no | 293000 | Number of employees |
| headquartersCity | string | no | New York | Headquarters city |
| website | string | no | www.jpmorganchase.com | Website URL |

## Customer

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| customerId | string | yes | CUST-US-001 | Unique identifier |
| customerType | enum | yes | retail | retail, smb, corporate, institutional, private_banking |
| name | string | yes | John Doe | Customer name |
| jurisdiction | enum | yes | US | US, UK, EU, IN |
| country | string | no | United States | Country of residence |
| segment | enum | no | affluent | mass_market, affluent, high_net_worth, ultra_hnw, smb, mid_corp, large_corp |
| riskProfile | enum | no | low | low, medium, high, very_high |
| onboardingDate | date | no | 2024-01-15 | Account opening date |
| kycStatus | enum | no | verified | pending, verified, rejected, expired |
| amlStatus | enum | no | clear | clear, flagged, investigated, sanctioned |
| creditScore | int | no | 740 | Credit score (300-850) |
| annualIncome | float | no | 125000.00 | Annual income |
| netWorth | float | no | 450000.00 | Estimated net worth |
| occupation | string | no | Software Engineer | Occupation |
| educationLevel | enum | no | bachelors | high_school, bachelors, masters, phd, postgraduate |
| maritalStatus | enum | no | married | single, married, divorced, widowed |
| dependents | int | no | 2 | Number of dependents |
| yearsAtResidence | int | no | 5 | Years at current residence |
| yearsEmployed | int | no | 8 | Years with current employer |
| taxIdUsEIN | string | no | 12-3456789 | US EIN/TIN |
| taxIdUkUTR | string | no | 12345-67890 | UK UTR |
| taxIdEuVAT | string | no | DE123456789 | EU VAT number |
| taxIdInPAN | string | no | ABCDE1234F | Indian Permanent Account Number (PAN) |
| taxIdInAadhaar | string | no | 1234-5678-9012 | Indian Aadhaar number (12-digit unique ID) |

## Account

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| accountId | string | yes | ACCT-US-001 | Unique identifier |
| accountType | enum | yes | checking | checking, savings, money_market, current, isa, cd, brokerage, custodial, trust, escrow |
| accountSubType | string | no | standard | Further classification |
| currency | enum | yes | USD | ISO 4217 currency code (USD, GBP, EUR, INR, etc.) |
| balance | float | yes | 15250.75 | Current balance |
| status | enum | yes | active | active, dormant, frozen, closed, pending_close |
| openedDate | date | yes | 2024-01-15 | Account opening date |
| closedDate | date | no | | Account closing date (null if active) |
| interestRate | float | no | 0.001 | Current interest rate (decimal) |
| overdraftLimit | float | no | 500.00 | Overdraft/overdraft limit |
| iban | string | no | GB29NWBK60161331926819 | IBAN (EU/UK) |
| bban | string | no | NWBK60161331926819 | BBAN |
| accountNumber | string | no | 12345678 | Local account number |
| sortCodeUk | string | no | 60-00-01 | UK sort code |
| routingNumberUs | string | no | 021000021 | US ABA routing |
| ifscCode | string | no | SBIN0001234 | Indian Financial System Code (IFSC) |
| bic | string | no | CHASUS33 | BIC/SWIFT |
| isJoint | boolean | no | false | Joint account flag |
| isOffshore | boolean | no | false | Offshore account flag |
| averageBalance30d | float | no | 14800.00 | Average daily balance (30 days) |
| averageBalance90d | float | no | 15200.00 | Average daily balance (90 days) |
| transactionCount30d | int | no | 45 | Transaction count (30 days) |
| totalDepositsYtd | float | no | 45000.00 | Year-to-date total deposits |
| totalWithdrawalsYtd | float | no | 42000.00 | Year-to-date total withdrawals |
| accountPurpose | string | no | primary_operating | Primary account purpose |
| linkedProductId | string | no | PROD-US-003 | Linked product identifier |

## Transaction

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| transactionId | string | yes | TXN-US-001 | Unique identifier |
| type | enum | yes | wire | payment, transfer, deposit, withdrawal, wire, ach, sepa, faster_payments, fednow, rtp, fx_spot, fx_forward, card_payment, crypto_settlement, upi, imps, neft, rtgs |
| paymentScheme | string | no | SWIFT | Payment rail (SWIFT, ACH, SEPA, FedNow, RTP, UPI, IMPS, NEFT, RTGS) |
| amount | float | yes | 50000.00 | Transaction amount |
| currency | string | yes | USD | ISO 4217 currency (USD, GBP, EUR, INR, etc.) |
| fxRate | float | no | 1.25 | FX rate if cross-currency |
| timestamp | datetime | yes | 2025-03-15T14:30:00Z | ISO 8601 timestamp |
| status | enum | yes | completed | pending, completed, failed, reversed, on_hold, investigating |
| channel | enum | no | online_banking | online_banking, mobile_app, branch, atm, api, swift, ach, cheque |
| reference | string | no | INV-2025-001 | Client/transaction reference |
| counterpartyName | string | no | Acme Corp Ltd | Counterparty name |
| counterpartyBic | string | no | BOFAUS3N | Counterparty BIC |
| purposeCode | string | no | SUPP | Payment purpose code |
| isCrossBorder | boolean | no | true | Cross-border transaction flag |
| isRealTime | boolean | no | false | Real-time payment flag |
| isCryptoSettlement | boolean | no | false | Crypto settlement flag |
| feeAmount | float | no | 25.00 | Fee charged for transaction |
| feeCurrency | string | no | USD | Fee currency |
| initiatorType | enum | no | customer | customer, bank, system |
| reconciliationStatus | enum | no | settled | settled, unsettled, failed, pending_match |
| settlementDate | date | no | 2025-03-15 | Actual settlement date |
| valueDate | date | no | 2025-03-15 | Value/effective date |
| endToEndId | string | no | E2E-US-001 | End-to-end reference |
| clearingSystemRef | string | no | SW20250315US001 | Clearing system reference |
| sourceAccountId | string | no | ACCT-US-001 | Source account identifier |

## Regulation

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| regulationId | string | yes | REG-US-001 | Unique identifier |
| name | string | yes | Dodd-Frank Wall Street Reform Act | Full regulation name |
| jurisdiction | enum | yes | US | US, UK, EU, IN |
| category | enum | yes | prudential | prudential, conduct, data_protection, aml_ctf, payments, consumer_protection, competition, climate, cybersecurity |
| subCategory | string | no | systemic_risk | Sub-category |
| yearIntroduced | int | no | 2010 | Year introduced |
| yearEffective | int | no | 2010 | Year effective |
| isActive | boolean | no | true | Current status |
| enforcementBody | string | no | SEC / CFTC | Enforcement authority |
| description | text | no | Comprehensive financial reform... | Description |
| penaltyFramework | string | no | Up to $1M per day per violation | Penalty framework |
| jurisdictionLevel | enum | no | federal | federal, state, supra_national, national |
| applicableEntityTypes | string | no | G-SIBs, regional banks | Entity types regulated |
| reportingFrequency | string | no | quarterly | Reporting frequency |
| reportingThreshold | string | no | Assets > $10B | Threshold triggering regulation |

## Branch

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| branchId | string | yes | BR-US-001 | Unique identifier |
| branchName | string | yes | Chase Manhattan HQ | Branch name |
| institutionId | string | yes | FI-US-001 | Parent institution |
| branchType | enum | yes | head_office | head_office, regional_branch, digital_office, international_branch, atm_only |
| address | string | no | 270 Park Avenue | Street address |
| city | string | no | New York | City |
| stateProvince | string | no | NY | State or province |
| postalCode | string | no | 10017 | Postal/ZIP code |
| country | string | no | United States | Country |
| jurisdiction | enum | yes | US | US, UK, EU, IN |
| phoneNumber | string | no | +1-212-270-6000 | Contact number |
| bicCode | string | no | CHASUS33 | BIC code for branch |
| openedDate | date | no | 1799-01-01 | Opening date |
| isActive | boolean | yes | true | Active status |
| servicesOffered | string | no | full_service_retail_corporate | Service types |
| employeeCount | int | no | 12000 | Staff count |
| mondayHours | string | no | 09:00-17:00 | Monday operating hours |
| saturdayHours | string | no | closed | Saturday hours |

## Card

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| cardId | string | yes | CARD-US-001 | Unique identifier |
| cardType | enum | yes | credit | credit, debit, prepaid, charge |
| cardNetwork | enum | yes | Visa | Visa, Mastercard, Amex, Maestro, Diners, Discover, RuPay |
| cardProductName | string | no | Chase Sapphire Reserve | Product name |
| institutionId | string | yes | FI-US-001 | Issuing institution |
| accountId | string | no | ACCT-US-001 | Linked account |
| customerId | string | yes | CUST-US-001 | Cardholder customer |
| cardholderName | string | yes | John Doe | Name on card |
| expiryDate | date | yes | 2028-05-31 | Expiration date |
| issuedDate | date | yes | 2023-05-15 | Issue date |
| status | enum | yes | active | active, blocked, expired, cancelled, stolen, lost |
| isContactless | boolean | no | true | Contactless enabled |
| isTokenized | boolean | no | true | Tokenized for digital wallets |
| isVirtual | boolean | no | false | Virtual card only |
| creditLimit | float | no | 50000.00 | Credit limit |
| cashLimit | float | no | 10000.00 | Cash advance limit |
| cardProgram | string | no | premium_rewards | Card program type |
| cardBrand | string | no | Visa | Brand variant |
| rewardsProgram | string | no | Ultimate_Rewards | Rewards program |
| annualFee | float | no | 550.00 | Annual fee |
| currency | string | yes | USD | Card currency |

## LoanAgreement

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| loanId | string | yes | LN-US-001 | Unique identifier |
| loanType | string | yes | mortgage_30yr_fixed | Loan type description |
| productId | string | yes | PROD-US-001 | Related product |
| institutionId | string | yes | FI-US-001 | Lending institution |
| customerId | string | yes | CUST-US-001 | Borrower |
| principalAmount | float | yes | 450000.00 | Original principal |
| currency | string | yes | USD | Currency |
| interestRateFixed | float | no | 6.5 | Fixed interest rate |
| interestRateMargin | float | no | 0 | Margin over benchmark |
| benchmarkRate | string | no | SOFR | Reference rate (SOFR, SONIA, €STR, LIBOR) |
| originationDate | date | yes | 2024-01-15 | Loan start date |
| maturityDate | date | yes | 2054-01-15 | Maturity date |
| amortizationType | enum | yes | fixed_rate | fixed_rate, floating_rate, interest_only, balloon, sustainability_linked |
| loanTermMonths | int | yes | 360 | Term in months |
| repaymentFrequency | enum | yes | monthly | monthly, quarterly, semi_annual, annual |
| outstandingBalance | float | yes | 448125.00 | Current balance |
| status | enum | yes | active | active, paid_off, defaulted, restructured, pending_disbursement |
| loanPurpose | string | no | home_purchase | Purpose of loan |
| riskRating | string | no | A | Internal risk rating |
| covenants | string | no | ltv_below_80pct | Loan covenants |
| isImpaired | boolean | no | false | Impairment flag |
| nplFlag | boolean | no | false | Non-performing loan flag |
| restructuringFlag | boolean | no | false | Restructuring flag |

## Fee

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| feeId | string | yes | FEE-US-001 | Unique identifier |
| feeType | enum | yes | annual | annual, monthly, interest, service, overdraft, late_payment, atm, origination, prepayment, maintenance |
| feeName | string | yes | Chase Sapphire Reserve Annual Fee | Fee name |
| institutionId | string | yes | FI-US-001 | Institution applying fee |
| productId | string | no | PROD-US-005 | Related product |
| accountId | string | no | | Related account |
| transactionId | string | no | | Related transaction |
| amount | float | yes | 550.00 | Fee amount |
| currency | string | yes | USD | Currency |
| frequency | enum | yes | annual | one_time, monthly, quarterly, annual, per_transaction, per_occurrence |
| billingPeriod | string | no | yearly | Billing period |
| waiverConditions | string | no | waived_first_year | Waiver conditions |
| isRegulatory | boolean | no | false | Regulatory fee |
| isRefundable | boolean | no | false | Refundable |
| taxDeductible | boolean | no | false | Tax deductible |

## ComplianceAlert

| Attribute | Type | Required | Example | Description |
|-----------|------|----------|---------|-------------|
| alertId | string | yes | CA-US-001 | Unique identifier |
| transactionId | string | yes | TXN-US-004 | Triggering transaction |
| alertType | enum | yes | sanctions_screening | sanctions_screening, aml_structured, high_risk_jurisdiction, pep_screening, high_value_reporting, rapid_movement, cross_border_scrutiny, crypto_aml, failed_auth |
| alertReason | string | yes | Name matches OFAC SDN list | Reason for alert |
| severity | enum | yes | high | low, medium, high, critical |
| status | enum | yes | resolved | open, investigating, resolved, escalated, false_positive |
| generatedDate | datetime | yes | 2025-03-13T08:15:00Z | Alert generation time |
| reviewedDate | datetime | no | 2025-03-13T10:30:00Z | Review time |
| reviewedBy | string | no | Jane Analyst | Reviewer name |
| disposition | string | no | false_positive | Final disposition |
| escalatedTo | string | no | | Escalation destination |
| regulationId | string | no | REG-US-006 | Related regulation |
| riskScore | int | no | 85 | Risk score (0-100) |
| isFalsePositive | boolean | no | true | False positive flag |
| suspectedSanctionsBody | string | no | OFAC | Suspected sanctions body |
| suspectedCountry | string | no | IR | Suspected country |
