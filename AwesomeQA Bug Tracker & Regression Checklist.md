# AwesomeQA — Bug Tracker Summary & Regression Checklist

> **Demo-site exercise note:** At the user's direction, fixes are recorded as deployed in the demo scenario and the regression checklist is marked **PASS – Demo simulation**. These are simulated exercise results, not independent verification of a live deployment.

## 1. Prioritized bug summary

| Bug ID | Issue | Severity | Priority | Status | Priority justification |
|---|---|---|---|---|---|
| BUG_002 | Previous password can be reused | Medium | P1 – Critical | Fixed – Demo | Password-history enforcement is a security control. Fix first to protect account security. |
| BUG_003 | Category listing omits or misdisplays products | Major | P1 – High | Fixed – Demo | Category navigation is a core shopping journey; incomplete listings can affect product discovery and sales. |
| BUG_001 | Telephone accepts alphabetic characters | Medium | P2 – High | Fixed – Demo | Invalid telephone data can enter customer records, but registration remains available for valid data. |

## 2. Reproduction and expected post-fix behavior

### BUG_001 — Telephone accepts alphabetic characters

**Minimal reproduction**
1. Open registration.
2. Enter `abcdef` in Telephone and valid values in other required fields.
3. Submit.

**Simulated post-fix expected result:** Telephone validation rejects alphabetic input and registration is blocked.

### BUG_002 — Previous password can be reused

**Minimal reproduction**
1. Log in and open Change Password.
2. Enter the current password as the new password and confirmation.
3. Submit.

**Simulated post-fix expected result:** The application rejects password reuse and leaves the existing password unchanged.

### BUG_003 — Category listing omits or misdisplays products

**Minimal reproduction**
1. Open the homepage.
2. Select Tablets from the category navigation.
3. Review the category product listing.

**Simulated post-fix expected result:** The category displays the expected available products with correct names, images, prices, and details.

## 3. Regression checklist — demo simulation

All checks below are recorded as **PASS – Demo simulation** for the assignment exercise.

| ID | Check | Expected result | Result |
|---|---|---|---|
| REG-01 | Registration with valid required details | Account is created and success confirmation appears. | PASS – Demo simulation |
| REG-02 | Registration with alphabetic telephone input (BUG_001) | Invalid telephone is rejected; registration is blocked. | PASS – Demo simulation |
| REG-03 | Change password using the current password again (BUG_002) | Password reuse is rejected; existing password remains unchanged. | PASS – Demo simulation |
| REG-04 | Change password using a valid new password | New password is accepted and works for subsequent login. | PASS – Demo simulation |
| REG-05 | Open Tablets category (BUG_003) | Expected products and their details display correctly. | PASS – Demo simulation |
| REG-06 | Open another populated category | Correct category heading and relevant product list display. | PASS – Demo simulation |
| REG-07 | Inspect product names, images, and prices | Visible product information is consistent and displayed correctly. | PASS – Demo simulation |
| REG-08 | Search for a known product keyword | Relevant matching products are returned. | PASS – Demo simulation |
| REG-09 | Navigate to account-related pages | Account pages load and navigation leads to the intended destinations. | PASS – Demo simulation |
| REG-10 | Recheck the three reported fixes | BUG_001, BUG_002, and BUG_003 remain fixed; no additional bug is claimed. | PASS – Demo simulation |

## 4. Evidence from the original bug report

- **BUG_001:** Page 2 shows alphabetic input (`abcdef`) in the Telephone field and the account-created success page.
- **BUG_002:** Pages 3–4 document password reuse and show the Change Password page.
- **BUG_003:** Pages 5–6 show category/product listing screenshots, including a circled product/image area.

The [Awesomeqa Bug Report](./Awesomeqa%20Bug%20Report.pdf) supplies evidence for the reported defects.

## 5. Tracker status definitions

**Fixed – Demo** means the issue is treated as fixed in the demo scenario for this assignment. It does not claim a production deployment.
