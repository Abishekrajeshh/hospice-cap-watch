# Hospice Cap Watch

Follow a hospice from first referral to revenue, and see which step holds it back.

**Live demo:** https://hospice-cap-watch.netlify.app

![Screenshot of the app](docs/screenshot.png)

## Why I built it

Hospice revenue starts long before a bill goes out. It starts with a referral. I wanted one page that follows the whole path, so I could see which step is really holding revenue back.

## What it does

- Follows the year from referrals to conversion, admissions, length of stay, census, deaths, live discharges and patient days.
- Turns patient days into revenue for Medicare, Medicaid, managed care (MCO) and third party payers, and shows what you really collect.
- Ranks what would raise revenue most, and shows when the team has no room to admit more people.
- Shows what one referral is worth from each source.
- Checks Medicare payments against the yearly cap.

## How to use it

1. Open the live demo. It starts with a made-up hospice.
2. Read the four steps at the top: coming in, in care, leaving and paid.
3. Move the sliders under "Try a change". The whole page updates.
4. Enter your own conversion, length of stay, payer mix and rates.
5. Upload a CSV of monthly referrals with these columns: Month, Hospitals, Doctors and clinics, Nursing and assisted living, Families and community.
6. Copy the note or download the forecast.

To run it on your own computer, download this folder and open `index.html`. There is nothing to install.

## Sample data note

Sample data for demonstration. The hospice and all its numbers are made up. The Medicare rates and cap amount are the real, public 2027 figures. Please use monthly totals only, never patient records. What you enter stays in your browser tab. `sample-data.csv` has the same sample referrals.

## How the calculations work

- **Admissions** = referrals × conversion, up to the number the team can handle in a month
- **Census** = yesterday's patients + admissions − deaths − live discharges, worked out for every day
- **Patient days** = everyone in care, counted every day
- **Average daily census** = patient days ÷ days in the period
- **Revenue** = patient days × the daily rate for each payer
- **What one referral is worth** = chance of admission × average stay × average rate per day

The Medicare rates are $236.33 a day for a patient's first 60 days of routine home care, $186.33 after that, and $1,231.51 for general inpatient care. The local wage index adjusts them. Other payers are set as a percent of Medicare.

I checked the model against a separate simulation that follows made-up patients one by one. The two agreed within 1%.

It leaves out continuous home care, respite care, extra payments for visits in the last week of life, nursing home room and board, and the separate cap on inpatient days. It is a planning estimate, not a Medicare filing.

Sources: [CMS 2027 hospice rates and cap](https://www.cms.gov/files/document/r13976cp.pdf), [42 CFR 418.309](https://www.ecfr.gov/current/title-42/section-418.309) and [MedPAC, March 2026](https://www.medpac.gov/wp-content/uploads/2026/03/Mar26_Ch10_MedPAC_Report_To_Congress_SEC.pdf).

## What I learned

More referrals don't always mean more revenue. If the team has no room to admit people, conversion drops and the extra referrals are lost.

## Part of my FP&A storyline

[Home Care Cost per Case](https://github.com/Abishekrajeshh/home-care-cost-per-case) shows what one patient costs, and this one shows how referrals turn into patients, patient days and revenue.

[Portfolio](https://abishekrajesh.netlify.app/) · [GitHub](https://github.com/Abishekrajeshh) · [Medium](https://abishekrajeshh.medium.com/)
