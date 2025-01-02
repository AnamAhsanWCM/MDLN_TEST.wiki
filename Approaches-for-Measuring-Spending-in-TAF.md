February’s Learning Session featured presentations from Mathematica’s Dr. Carol Irvin and Ms. Ellen Singer

# Differences Between CMS-64 and TAF Data

To calculate per capita expenditures by eligibility category, Ms. Singer’s team used data from both CMS-
64 (for the numerator) and TAF (for the denominator).

CMS-64 data are pulled from the Medicaid Budget and Expenditure System/State CHIP Budget
and Expenditure System (MBES/CBES).

CMS-64 data do not map to the granular level of claims service.

TAF claims capture data at the service level.

When benchmarked expenditures from TAF data are compared to CMS-64, from 2018-2021, TAF expenditures are 15% less than CMS-64.

# Claim Payment Fields Found on TAF Records

* Total Medicaid Paid Amount (TOT_MDCD_PD_AMT) – This is a paid amount variable from the state at header claim level.
* Medicaid Paid Amount (MDCD_PD_AMT) – This is at the claim line level. Ms. Singer noted that this variable was used frequently when using OT file.
* Service Tracking Payment Amount (SRVC_TRCKING_PYMT_AMT) – This is a header level variable, lump sum amount.
* Payment Level Indicator (PYMT_LVL_IND) – Ms. Singer’s team at Mathematica has used this variable quite a bit; it indicated whether a claim is paid at the header or line level.
* Medicaid FFS Equivalent Amount (MDCD_FFS_EQUIV_AMT) – This variable is supposed to be what the managed care company would have paid in an encounter claim had it been FFS.

## TAF Claim Types 

1: A Fee-For-Service Medicaid or Medicaid-expansion CHIP Claim

2: Medicaid or Medicaid-expansion CHIP Capitated Payment

3: Medicaid or Medicaid-expansion CHIP Managed Care Encounter (a.k.a. “Dummy”) record that simulates a bill for a service rendered to a patient covered under some form of Capitation Plan. This includes billing records submitted by providers to non-state entities (e.g., MCOs, health plans) for which the State has no financial liability since the at riskentity has already received a capitated payment from the State.

4: Medicaid or Medicaid-expansion CHIP Service Tracking Claim

5: Medicaid or Medicaid-expansion CHIP Supplemental Payment (above capitation fee or above negotiated rate) (e.g., FQHC additional reimbursement)
* A: Separate CHIP (Title XXI) claim: A Fee-for-Service Claim
* B: Separate CHIP (Title XXI) claim: Capitated Payment
* C: Separate CHIP (Title XXI) encounter record that simulates a bill for a service or items rendered to a patient covered under some form of Capitation Plan. This includes billing records submitted by providers to non-State entities (e.g., MCO’s, health plans) for which a state has no financial liability as the at-risk entity has already received a capitated payment from the state
* D: Separate CHIP (Title XXI) Service Tracking Claim
* E: Separate CHIP (Title XXI) claim for a supplemental payment (above capitation fee or above negotiated rate) (e.g., FQHC additional reimbursement)
* U: Other FFS claim
* V: Other Capitated Payment
* W: Other Managed Care Encounter
* X: Non-Medicaid/CHIP service tracking claims
* Y: Other Supplemental Payment
See “NULL Conditions” for situations where value can be NULL.

# Types of Medicaid Payments: Managed Care Companies and Providers

If it is a supplemental claim (claim type 5 or E), we can tie these to a beneficiary for a specific service, such as FQHC wrap payments.

If you are using service tracking claims and want to look at payments associated with those claims, you should look at both the
total Medicaid paid amount field and the service tracking payment amount field, as states sometimes use one, or the other, or both of these fields.

# Some Tips About Using Payment Data in TAF

To exactly and accurately determine payments for CHIP, you must match to eligibility data and use CHIP CODE to determine if the beneficiary is enrolled in M-CHIP or S-CHIP.

Some states classify large capitation payment adjustments as lump sum service tracking claims.
To identify these, use TOS_CD=119-122.

Mathematica advises using a hierarchy: 
1. MDCD_DSH_PD_AMT (IP only)
2. SRVC_TRCKNG_PYMNT_AMT
3. TOT_MDCD_PD_AMT.

# The Difference Between FASC and Title 19 Code

FASC relies on procedure codes and other pieces of information that providers put on their bills.
Title 19 code, however, is something that the state populates onto the claims and are the categories that states report to form CMS-64 to determine FMAP. How the states decide what is a clinic claim and what is not varies by state.

Title 19 does a good job of linking with how states submit information on CMS-64, making it a good data element to use when benchmarking against CMS-64
