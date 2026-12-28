# Hospice Cap Watch

See during the year whether a hospice may have to pay Medicare back, and how much to set aside.

**Live demo:** https://hospice-cap-watch.netlify.app

![Screenshot of the app](docs/screenshot.png)

## Why I built it

Medicare limits how much a hospice can be paid in a year. A hospice can look fine every month and still owe money back after the year closes. I wanted to see that risk while there is still time to plan for it.

## What it does

- Forecasts the year from new patients, length of stay and payment per day.
- Shows the room under the cap each month, at the first filing, and once every stay has ended.
- Suggests how much to set aside now and each month after.
- Lets you test more or fewer new patients, and longer or shorter stays.
- Takes a CSV of monthly totals, and gives you a forecast file and a draft note for your manager.

## How to use it

1. Open the live demo. It starts with a made-up hospice.
2. Read the first line. It says whether money may be owed back, and how much.
3. Under "Your hospice", pick the cap year and the last closed month.
4. Enter monthly totals, or upload a CSV with these columns: Month, New patients, Patient days, Medicare payments.
5. Move the "What if" sliders to see what changes the answer.
6. Copy the note or download the forecast.

To run it on your own computer, download this folder and open `index.html`. There is nothing to install.

## Sample data note

Sample data for demonstration. The hospice and all its numbers are made up. The cap amounts are the real, public Medicare figures. Please use monthly totals only, never patient records. What you enter stays in your browser tab. `sample-data.csv` has the same sample months.

## How the calculations work

- **Limit** = patients that count × the cap amount ($36,174.75 for the 2027 cap year)
- **Room under the cap** = limit − Medicare payments. Below zero means money may be owed back.
- **How much one patient counts** = days here this year ÷ all their hospice days so far
- **Forecast payments** = forecast patient days × payment per day
- **Set aside so far** = expected payback × payments to date ÷ payments for the year

The forecast assumes two groups of patients, short stays and long stays, who leave at a steady pace. It is then adjusted to match the patient days in closed months.

It leaves out the inpatient day limit, the 2% sequestration cut and the higher daily rate in a patient's first 60 days. It is a planning estimate, not a Medicare filing.

Rules used: [CMS cap amount for 2027](https://www.cms.gov/files/document/mm14557-hospice-payments-fy-2027-update.pdf), [42 CFR 418.309](https://www.ecfr.gov/current/title-42/section-418.309) and [42 CFR 418.308](https://www.ecfr.gov/current/title-42/section-418.308).

## What I learned

The cap report can look safe all year and still be wrong. A patient who stays into next year counts for less of this year, so the limit shrinks after the year is over. The payments don't.

## Part of my FP&A storyline

[Home Care Cost per Case](https://github.com/Abishekrajeshh/home-care-cost-per-case) shows what one patient costs, and this one shows whether you get to keep what you were paid.

[Portfolio](https://abishekrajesh.netlify.app/) · [GitHub](https://github.com/Abishekrajeshh) · [Medium](https://abishekrajeshh.medium.com/)
