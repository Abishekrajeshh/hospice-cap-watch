# Hospice Cap Watch

Follow a hospice from first referral to what is left after costs, and compare hospice use in New York with other states.

**Live demo:** https://hospice-cap-watch.netlify.app

![Screenshot of the app](docs/screenshot.png)

## Why I built it

Hospice revenue starts long before a bill goes out. It starts with a referral. I wanted one page that follows the whole path, so I could see which step is really holding revenue back.

## What it does

- Follows the year from referrals to conversion, admissions, length of stay, census, deaths, live discharges and patient days, and shows when the team has no room to admit more people.
- Shows conversion and time to admit for each referral source, and how many admissions the wait costs.
- Splits stays into short and long, and days into the four levels of care.
- Turns patient days into revenue by payer, then takes away costs to show what is left. It also checks the Medicare cap.
- Compares hospice use across states with real 2024 figures, including the top 10, New York, New Jersey, the Bronx and Brooklyn.

## How to use it

1. Open the live demo. It starts with a made-up hospice.
2. Read the four steps at the top: coming in, in care, leaving, and paid and left over.
3. Move the sliders under "Try a change". The whole page updates.
4. Enter your own conversion, length of stay, time to admit, payer mix, level of care and costs.
5. Upload a CSV of monthly referrals with these columns: Month, Hospitals, Doctors and clinics, Nursing and assisted living, Families and community.
6. Copy the note or download the forecast.

To run it on your own computer, download this folder and open `index.html`. There is nothing to install.

## Sample data note

Sample data for demonstration. The hospice and all its numbers are made up, including its costs and the 4% of people lost for each day of waiting. The Medicare rates and cap amount are the real, public 2027 figures. The state and county figures are real, public 2024 figures. Please use monthly totals only, never patient records. What you enter stays in your browser tab. `sample-data.csv` has the same sample referrals.

## How the calculations work

- **Admissions** = referrals × conversion, up to the number the team can handle in a month
- **Census** = yesterday's patients + admissions − deaths − live discharges, worked out for every day
- **Patient days** = everyone in care, counted every day
- **Average daily census** = patient days ÷ days in the period
- **Revenue** = patient days × the daily rate for each payer
- **What one referral is worth** = chance of admission × average stay × average rate per day
- **Conversion if admitted the same day** = conversion ÷ (1 − share lost per day) for each day of waiting
- **Left after costs** = what you collect − cost of care each day − cost of each admission − overhead

The Medicare rates are $236.33 a day for a patient's first 60 days of routine home care, $186.33 after that, $1,231.51 for general inpatient care, $545.93 for respite care and $1,726.16 for a full 24 hours of continuous home care. The local wage index adjusts them. Other payers are set as a percent of Medicare.

I checked the model against a separate simulation that follows made-up patients one by one. The main results agreed within 1%.

It leaves out extra payments for visits in the last week of life, nursing home room and board, the cost of hiring for more room, and the separate cap on inpatient days. It assumes the same chance of leaving care every day, so the split between short and long stays is a guide.

Hospice use by state is the share of people on Medicare who died in 2024 and used hospice in their last 12 months. It is not a conversion rate. It is a planning estimate, not a Medicare filing.

Sources: [CMS 2027 hospice rates and cap](https://www.cms.gov/files/document/r13976cp.pdf), [42 CFR 418.309](https://www.ecfr.gov/current/title-42/section-418.309), [MedPAC, March 2026](https://www.medpac.gov/wp-content/uploads/2026/03/Mar26_Ch10_MedPAC_Report_To_Congress_SEC.pdf), [Health Trends, hospice use in 2024](https://healthtrends.consulting/wp-content/uploads/2026/08/Hospice_Use_White_Paper_2024-2026-08-24-final.pdf) and [Medicare's 2024 hospice file](https://data.cms.gov/provider-summary-by-type-of-service/medicare-post-acute-care-hospice/medicare-post-acute-care-hospice-by-geography-provider).

## What I learned

More referrals don't always mean more revenue. If the team has no room to admit people, conversion drops and the extra referrals are lost. Conversion says more than the referral count does.

## Part of my FP&A storyline

[Home Care Cost per Case](https://github.com/Abishekrajeshh/home-care-cost-per-case) shows what one patient costs, and this one shows how referrals turn into patients, patient days, revenue and margin.

[Portfolio](https://abishekrajesh.netlify.app/) · [GitHub](https://github.com/Abishekrajeshh) · [Medium](https://abishekrajeshh.medium.com/)
