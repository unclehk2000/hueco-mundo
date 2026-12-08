# Hueco Mundo

**A macro event terminal on TradingView: NFP, CPI & FOMC models for NQ, ES & RTY**

TradingView indicator, Pine Script v6. Open source under the Mozilla Public License 2.0.

*Status (8 Dec 2026): all six libraries are published on TradingView and Hueco Mundo compiles against them. The TradingView description is in [TradingView_description.txt](TradingView_description.txt).*

![Hueco Mundo](images/Hueco_Mundo_follow_mock.png)

*Mock-up of how it looks on the chart.*

**Hueco Mundo brings the macro desk of a Bloomberg Terminal to a TradingView chart.** Before NFP, CPI or FOMC, a terminal user opens a handful of screens: the release calendar, the rate-probability page, the Fed's dot plot, the dollar, volatility and the 10-year. Hueco Mundo rebuilds those screens for index futures, puts them beside price, and adds what a terminal doesn't show: how NQ, ES and RTY traded on every one of those days since 2018.

It puts my four economic-calendar indicators into one script. Each is imported as a library, the way NWOG / NDOG imports OpenGaps:

- **Desgarrón**: NFP day (Model 6);
- **Gran Rey Cero**: CPI day and the day after (Models 7–8), with the PO3 candles and the VIX / DXY cards;
- **Vizard**: FOMC day and day 1 (Models 9–10), with the Fed card and Fed map;
- **Hollow**: NFP week and the day after FOMC (Models 11–12), with Shirosaki.

Each module is the same code as its own indicator, so the figures, rows and tooltips match. Each can be switched off.

## The terminal, on your chart

- **Release calendar** (a terminal's ECO screen): every NFP, CPI and FOMC date from the BLS and Federal Reserve schedules, loaded to Dec 2027. An event clock counts down to the next release, and the cards follow whichever event comes next.
- **Rate probabilities** (WIRP): Vizard's Fed card and Fed map read seventeen CBOT 30-day fed funds futures live and chain them the way CME Group's FedWatch Tool does. Checked against CME's page on 12 Oct 2026, every meeting was within 0.06 percentage points.
- **Dot plot** (DOTS): the market's path against the Fed's dot-plot median at each year's last meeting.
- **Cross-asset monitor:** VIX against its 20-day average, a DXY battery and its 4-week change, the US 10-year live, and NQ · ES · RTY each against its own week open.
- **Implied range:** Rikugan's R from the prior VIX9D close, times the event's multiplier (NFP ×1.16, CPI ×1.14, the day after FOMC ×1.29), with release-window and post-release completion bands.
- **Event study:** Grimmjow, Shirosaki and the stages cards. How index futures traded on 99 NFP releases, about 100 CPI days, 67 FOMC decisions and 329 NFP weeks. A row is shown only if it held in 2018–24 and again in 2025–26.
- **On price:** the structure each day trades into. Dealing ranges, release windows, the FOMC high and low, gap octants, the PO3 candles and the release flags.

*Not a Bloomberg Terminal: no news, no consensus forecasts, no chat. It brings the event-day screens, and their history, to the chart.*

## How it shows four modules

TradingView allows one table per corner, so the cards can't all show at once.

- **Structure on price** (dealing ranges, ATH CE, the FOMC high / low, gap octants, release windows and flags): every module draws its own, on its own days.
- **Cards and indicator pane** (tally, stages card, clock card, event clock and the findings table): these follow one module. By default it is the module whose day is today, or else comes next. On a tie, Desgarrón comes first, then Gran Rey Cero, Vizard and Hollow.
- *Cards follow* in View pins one module instead.

October to November 2026, for example:

- CPI on 14 Oct: Gran Rey Cero;
- 15–28 Oct: Vizard, counting down to FOMC day 1 (27 Oct) and the decision (28 Oct);
- 29 Oct: Hollow, the day after FOMC;
- 2–5 Nov: Hollow, NFP week;
- 6 Nov: Desgarrón, NFP;
- 10 Nov: Gran Rey Cero, CPI.

## Settings

- **View:**
  - Pane: clock + findings, the clock, the findings table, or cards only;
  - Cards follow;
  - Clock measure, Theme (Auto follows the chart), Layout (Desktop or Mobile) and Card text.
- **Modules:** on or off. An off module draws nothing and stops running.
- **Event day, Cards, Event clock and Data** are shared by every module: the tally, stages card, clock card and findings table positions; the DXY, VIX, 10-year and fed funds symbols.
- **Rikugan blend** (Dec 2026), shared by every module: the event clocks (and Gran Rey Cero's model candle) sized by Rikugan's R × the day's multiplier, release-window and post-release completion bands, the release tag and the optional ZN rescale. VIX9D and ZN are requested once for all four; ZN only with the rescale on. Numbers in each module's README; study in [hueco-mundo-research](https://github.com/unclehk2000/hueco-mundo-research).
- **One section per module** follows, holding its model-structure, PO3, Fed and findings settings, as in its own indicator.

Two defaults differ from the single indicators, so nothing is drawn twice:

- Gran Rey Cero shades its 08:30–09:00 window on CPI days and the day after;
- Hollow leaves the NFP flag to Desgarrón.

## How to use

- Built for **NQ / MNQ**, **ES / MES** and **RTY / M2K**, on 1 to 15-minute charts. The live stage rows need 30 minutes or less, and the clock 60 minutes or less.
- Make the indicator pane tall enough for the findings table.
- Each module's own description has its data, method and ✓ rule: Desgarrón, Gran Rey Cero, Vizard and Hollow. The figures are pooled across NQ, ES and RTY where those descriptions say so.
- Hueco Mundo runs all four modules on every bar, so it loads slower than one indicator. Switch off what you don't use.

## Under the hood

- Six open-source libraries. **HM_DataA** (Gran Rey Cero and Desgarrón) and **HM_DataB** (Hollow and Vizard) hold the release dates, event-clock paths and stats tables, read with `get(key)`. **HM_Desgarron**, **HM_GranRey**, **HM_Vizard** and **HM_Hollow** are the four engines. Keeping the data apart keeps every library inside TradingView's token limit (built with `pine_datalib.py` and `pine_pack.py` in [pinetools](https://github.com/unclehk2000/pinetools)).
- DXY, VIX, VIX9D, the 10-year and the fed funds contracts are requested once and shared by every module. ZN is requested only with the rescale on.
- Every model was fitted on 2018–24 and scored once on 2025–26.

## Limitations

*Historical frequencies, not guarantees.* Without a CBOT data subscription, TradingView delays the fed funds contracts behind Vizard's Fed card and map. In Bar Replay, TradingView may not feed TVC:DXY minute by minute. Nothing here is financial advice.

## Credits

ICT concepts (*Michael J. Huddleston*). The Fed odds follow the method of CME Group's FedWatch Tool; the implied range comes from Rikugan; the event clock after Kyōka Suigetsu. Written from scratch; open source under MPL 2.0.

*Bloomberg and Bloomberg Terminal are trademarks of Bloomberg Finance L.P. Hueco Mundo is not affiliated with, endorsed by or sponsored by Bloomberg; the screen names are mentioned only for comparison.*

## Publishing order on TradingView

Hueco Mundo imports four module libraries, which import two data libraries; all six are kept in `libraries/`. They must exist on TradingView before the indicator compiles.

1. Publish the two data libraries first: `HM_DataA` (data for Gran Rey and Desgarrón) and `HM_DataB` (Hollow and Vizard). They hold the date lists, event-clock and stats tables that pushed the module libraries over TradingView's token limit (HM_GranRey: 112,977 against 100,256); the modules import them as version 1 (`Unclehk2000/HM_DataA/1`).
   Then publish the four module libraries from their `.pine` files: `HM_Desgarron`, `HM_GranRey`, `HM_Vizard`, `HM_Hollow` (Pine Editor → open the file → *Publish script* → *Library*).
   - A **public** script can only import **public** libraries. Publish them public if Hueco Mundo will be public.
2. Publish `Hueco_Mundo.pine`.
   - Its imports expect version 1 of each library (`Unclehk2000/HM_Hollow/1`), the first published versions (6 Dec 2026). If TradingView numbers a library differently, change the four import lines to match.
   - After you update a library, raise its number in the four import lines at the top.
3. `libraries/HM_Calendar.pine` (optional): one shared copy of the release dates, multipliers, bands and odds. Publish it, then `calendar_switch.py` in [hueco-mundo-research](https://github.com/unclehk2000/hueco-mundo-research) points the single indicators at it.
4. Changes to a module go into its own indicator (Desgarrón, Gran Rey Cero, Vizard, Hollow). The library is regenerated from it and republished as the next version.

## Add it to TradingView

Follow the publishing order above: the two data libraries, then the four module libraries, then `Hueco_Mundo.pine`.

## More screenshots

![Hueco_Mundo_settings_mock.png](images/Hueco_Mundo_settings_mock.png)

## License

Mozilla Public License 2.0, see [LICENSE](LICENSE). © Unclehk2000.

*Historical frequencies, not guarantees. Nothing here is financial advice.*
