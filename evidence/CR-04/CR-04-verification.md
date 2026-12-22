
# CR-04: Firestore Security Rules Verification

## Objective
To review and strengthen Firestore security rules
to prevent unauthorised access to customer
appointment records.

## Verification Checklist

| Test ID | Test Scenario | Expected Result | Actual Result |
|---|---|---|---|
| TC-04-01 | Unauthenticated user reads appointment | Access denied | Simulated - Pass |
| TC-04-02 | Customer reads own appointment | Access allowed | Simulated - Pass |
| TC-04-03 | Customer reads another customer's appointment | Access denied | Simulated - Pass |
| TC-04-04 | Customer creates own appointment | Access allowed | Simulated - Pass |
| TC-04-05 | Customer updates appointment | Access denied | Simulated - Pass |
| TC-04-06 | Staff reads appointment records | Access allowed | Simulated - Pass |
| TC-04-07 | Staff updates appointment status | Access allowed | Simulated - Pass |

## Verification Method
A simulated access-control review was conducted
based on the proposed Firestore security rules.
No actual Firebase database or MagicTouch application
was modified.

## Limitations
- Verification was not executed using Firebase Emulator.
- Other Firestore collections require separate
  permission reviews.
