# Financial Modelling and Valuation — companion Excel models

These are the Excel workbooks for the book *Financial Modelling and Valuation: Valuing Indian companies with real data* by Prashant Kumar Jha.

There is one workbook for each chapter. Every workbook values a real Indian listed company as at **31 March 2026**, using ten years of its accounts and share prices from 30 March 2026.

## The workbooks

| Chapter | Company | Method | Workbook |
| --- | --- | --- | --- |
| 1 | Foundations | Discounting, ratios, cost of capital | [Ch1_Foundations.xlsx](models/ch01-foundations/Ch1_Foundations.xlsx) |
| 2 | Asian Paints | Integrated three-statement model | [AsianPaints_Ch2_Model.xlsx](models/ch02-asian-paints/AsianPaints_Ch2_Model.xlsx) |
| 3 | Maruti Suzuki | DCF (free cash flow to the firm) | [Maruti_Ch3_Model.xlsx](models/ch03-maruti-suzuki/Maruti_Ch3_Model.xlsx) |
| 4 | Coal India | Dividend discount model and FCFE | [CoalIndia_Ch4_Model.xlsx](models/ch04-coal-india/CoalIndia_Ch4_Model.xlsx) |
| 5 | ICICI Bank | Residual income and justified P/B | [ICICIBank_Ch5_Model.xlsx](models/ch05-icici-bank/ICICIBank_Ch5_Model.xlsx) |
| 6 | Infosys and peers | Trading multiples | [Infosys_Ch6_Comps.xlsx](models/ch06-infosys-peers/Infosys_Ch6_Comps.xlsx) |
| 7 | Trent | Multi-stage DCF for a high-growth company | [Trent_Ch7_Model.xlsx](models/ch07-trent/Trent_Ch7_Model.xlsx) |
| 8 | JSW Steel | Valuing a cyclical company | [JSWSteel_Ch8_Model.xlsx](models/ch08-jsw-steel/JSWSteel_Ch8_Model.xlsx) |
| 9 | Reliance Industries | Sum of the parts | [Reliance_Ch9_SOTP.xlsx](models/ch09-reliance/Reliance_Ch9_SOTP.xlsx) |
| 10 | UltraTech and India Cements | Acquisition: premium, synergies, deal NPV | [UltraTech_IndiaCements_Ch10_Model.xlsx](models/ch10-ultratech-india-cements/UltraTech_IndiaCements_Ch10_Model.xlsx) |

## Solutions

[Solutions_End_of_Chapter_Questions.xlsx](solutions/Solutions_End_of_Chapter_Questions.xlsx) answers the end-of-chapter questions and mini-cases for every chapter, one sheet per chapter. Each answer has a worked table (inputs shaded, everything else a formula) and a written explanation. Results labelled "model run" come from making the stated change in that chapter's workbook.

To download one workbook, click its name and then **Download raw file**. To download them all, click **Code → Download ZIP** at the top of this page.

## How to use them

- Open the workbook for the chapter you are reading. The **Cover** sheet lists the sheets and explains the layout.
- Inputs, formulas and links to other sheets each have their own font style. Change only the inputs; everything else recalculates.
- Most workbooks have a scenario switch on the Assumptions or Inputs sheet: 1 = Base, 2 = Bull, 3 = Bear.
- Amounts are in ₹ crore unless a sheet says otherwise. FY26 is the year from April 2025 to March 2026.
- Values on sheets labelled as pasted scenario or sensitivity results do not update live; they were recorded by running the model for each case.

## Data

Company financial statements and share prices come from a commercial database of Indian company data and are shown in each workbook's Raw_Data sheets as exported. Market inputs (risk-free rate 4.97%, being the 10-year G-Sec yield of 6.84% less India's default spread of 1.87%, and an equity risk premium of 7.08%) are explained in Chapter 1. Other sources are cited in the book.

These models are for learning. They are not investment advice.
