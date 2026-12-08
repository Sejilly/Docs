# Development Dummy Data

This document lists the deterministic development records configured through:

- `Sejily.API/Data/Configurations/UserConfiguration.cs`
- `Sejily.API/Data/Configurations/PatientConfiguration.cs`
- `Sejily.API/Data/Configurations/DoctorConfiguration.cs`
- `Sejily.API/Data/Configurations/WorkplaceConfiguration.cs`
- `Sejily.API/Data/Configurations/DoctorWorkplaceConfiguration.cs`

The records are inserted through these EF Core migrations:

- `20261130182746_AddDevelopmentReferenceSeedData`
- `20261130184853_AddAdditionalDevelopmentReferenceSeedData`

## Login credentials

Every seeded account uses the following development password:

```text
SeedPass123!
```

## Doctors

| User ID | Username | National ID | Phone | Full name | Specialty | Verified |
| ---: | --- | --- | --- | --- | --- | --- |
| 9001 | `seed.doctor` | `29001011234567` | `01012345678` | Dr. Karim Hassan | Internal Medicine | Yes |
| 9003 | `seed.doctor.sara` | `28703031234567` | `01212345678` | Dr. Sara Mostafa | Pediatrics | Yes |
| 9004 | `seed.doctor.omar` | `28504041234567` | `01512345678` | Dr. Omar Nabil | Cardiology | Yes |

| User ID | Phone | Syndicate card | Medical license |
| ---: | --- | --- | --- |
| 9001 | `01012345678` | `SYN-SEED-9001` | `LIC-SEED-9001` |
| 9003 | `01212345678` | `SYN-SEED-9003` | `LIC-SEED-9003` |
| 9004 | `01512345678` | `SYN-SEED-9004` | `LIC-SEED-9004` |

## Patients

| User ID | Username | National ID | Phone | Full name | Health card | Blood type |
| ---: | --- | --- | --- | --- | --- | --- |
| 9002 | `seed.patient` | `29802021234567` | `01112345678` | Mona Ali | `HC-SEED-9002` | O+ |
| 9005 | `seed.patient.youssef` | `29505051234567` | `01022345678` | Youssef Adel | `HC-SEED-9005` | A+ |
| 9006 | `seed.patient.nour` | `29606061234567` | `01122345678` | Nour Khaled | `HC-SEED-9006` | B- |
| 9007 | `seed.patient.layla` | `29707071234567` | `01222345678` | Layla Samir | `HC-SEED-9007` | AB+ |

## Workplaces

| Workplace ID | Name | Type | License number | Address |
| ---: | --- | --- | --- | --- |
| 9101 | Sejily General Hospital | Government Hospital | `GOV-SEED-9101` | 1 Kasr El Ainy Street, Cairo |
| 9102 | Sejily Care Clinic | Private Clinic | `PRI-SEED-9102` | 20 Abbas El Akkad Street, Nasr City |
| 9103 | Sejily Children Medical Center | Medical Center | `MED-SEED-9103` | 7 Mostafa Kamel Street, Heliopolis |
| 9104 | Sejily Heart Clinic | Private Clinic | `PRI-SEED-9104` | 44 El Thawra Street, Heliopolis |

## Doctor-workplace relationships

| Doctor ID | Doctor | Workplace ID | Workplace | Primary | Joined at (UTC) |
| ---: | --- | ---: | --- | --- | --- |
| 9001 | Dr. Karim Hassan | 9101 | Sejily General Hospital | Yes | 2026-01-01 |
| 9001 | Dr. Karim Hassan | 9102 | Sejily Care Clinic | No | 2026-02-01 |
| 9003 | Dr. Sara Mostafa | 9103 | Sejily Children Medical Center | Yes | 2026-01-05 |
| 9003 | Dr. Sara Mostafa | 9101 | Sejily General Hospital | No | 2026-02-05 |
| 9004 | Dr. Omar Nabil | 9104 | Sejily Heart Clinic | Yes | 2026-01-10 |
| 9004 | Dr. Omar Nabil | 9102 | Sejily Care Clinic | No | 2026-02-10 |

## Applying the data

The API calls `Database.Migrate()` at startup. Alternatively, apply the EF
migrations manually using your normal migration workflow. The fixed IDs are
intended for predictable local development and API testing.
