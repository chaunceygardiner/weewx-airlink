# weewx-airlink change history

## 4.2 12/15/2026
- The sample report ships in Danish, Italian, Norwegian (Bokmål) and
  Swedish, as well as German, French, Dutch and Spanish: set `lang = da`,
  `it`, `no` or `sv` on the report.  The Italian and Norwegian plot-period
  tabs are WeeWX's own Seasons translations.  Corrections welcome -- file an
  issue at https://github.com/chaunceygardiner/weewx-airlink/issues.
- A reading whose pm1_0, pm2_5 or pm10_0 carries a fraction is accepted.
  The AirLink sends those three as whole numbers, but an airlink-proxy
  archive record averages them; had a proxy served the fraction, every
  record it backfilled would have been dropped as not sane.  Any field read
  as a decimal now also takes a whole number, and a true/false value is
  never accepted as a number.  A reading carrying NaN or Infinity in any
  number field, a number too large to hold in a decimal field, or a PM
  concentration beyond 1,000,000 µg/m³ either way from zero, is now rejected
  as not sane; the AQI calculation used to raise on each.
- On WeeWX 5, the AQI's averages, lows and peaks are computed from pm2_5
  again: the sample report's day tiles and hourly strip, and the week,
  month and year AQI plots.  WeeWX's own generic code had been answering
  first, averaging the AQI of each record rather than taking the AQI of
  the average pm2_5, and comparing and averaging colors as plain numbers.
  An hour with both green and yellow readings could come out nearly black in
  the hourly strip (issue #11), and a Very Unhealthy day could show a yellow
  peak swatch.  The extension now
  registers its AQI ahead of WeeWX's, as weewx-purple has since 3.9, which
  also lets those aggregates use the daily summaries instead of reading
  every record.  WeeWX 4 was not affected.
- The lowest AQI over a span of whole days -- `$week.pm2_5_aqi.min` and
  the like, and its color -- is no longer blank when one of those days had
  no pm2_5 at all, such as the catch-up records an outage leaves behind.
- The sample report's "last 24 hours" strip now covers exactly the last 24
  hours, one cell per hour, across a daylight-saving change.  It used to
  count hours on the clock, so for a day after the clocks fell back it
  covered 25 hours, with one cell two hours long and, during the repeated
  hour, the newest hour missing; for a day after they sprang forward it
  covered 23.  "Hours above Good" counts from the same cells.  Across a
  change two cells can now carry the same clock time, truthfully: in the
  fall the two hours ending in the repeated hour, and in the spring the
  strip's two ends, a day apart.  On
  WeeWX 4, an hour with no data is now a gray cell in its place, as on
  WeeWX 5, rather than being dropped and closing up the strip.
- The sample report's `<html lang>` attribute is a plain language tag
  ("de") even when the report's lang is written as a locale.  A lang with
  an encoding or a modifier reached the page with it (de.UTF-8, de@euro),
  and before WeeWX 5.1 with its country too (de_DE.UTF-8); none of them
  passes HTML validation.
- When fresh concentrations arrive after an outage, the log line saying so
  now says how long they were missing ("Fresh concentrations available again
  after 13 min."), so an outage can be read whole from that one line,
  even when the "Found no fresh concentrations to insert." line that
  began it is in an earlier log.
- Internal: the change history is now changes.md, in Markdown, so it
  reads as formatted text on GitHub; it was changes.txt.
- Internal: a test now requires that skin.conf set nothing any lang file
  sets, derived from the lang files themselves, as weewx-purple's does.
- Internal: weewxd's shutdown is recognized as the running weewxd's own
  Terminate class rather than by its name, as in weewx-purple and
  weewx-airgradient, so another library's exception that happens to be
  called Terminate is handled as the failure it is.

## 4.1.1 09/15/2026
- The sample report renders again on Python 3.11 and earlier, which
  includes Debian bookworm.  Since 4.1 the page was not generated there, and
  the log read "cannot find 'aqi_tops'" (weewx-purple issue #18; the two
  extensions share the page).  The page itself is unchanged.

## 4.1 09/02/2026
- The sample report is now a page rather than a headline.  It opens with a
  six-segment dial of the US EPA AQI categories, the category the current
  reading falls in, that category's health sentence, and all three
  particulate sizes -- pm1_0, pm2_5 and pm10_0 -- side by side; until now
  the page showed one of the three and spent the AQI color on a line of
  text.  Below it are the day's peak, average and low AQI (the peak with
  the time it happened), a count of the hours above Good, and a strip of
  the last 24 hours with one cell per hour colored by its category, so a
  smoke day is legible at a glance.  The four period plots stay where they
  were, in their own card behind the same Day/Week/Month/Year tabs.
- The page wears your station's name.  Its heading and browser title are
  now built from [Station] location in weewx.conf -- "Palo Alto, CA Air
  Quality" rather than "WeeWX-AirLink Demo Page" -- because the report that
  ships with an extension is the one most stations actually put on their
  site, and it should not announce the extension to their visitors.  A
  station that has set no location gets a plain "Air Quality".  The
  location sits inside the translatable phrase rather than being glued to
  it, so each language places it and its preposition where it belongs.
- Twenty new translatable strings come with it -- the six category names,
  their six health sentences, the card headings and the tile labels -- and
  German, French, Dutch and Spanish translations of every one.  The sample
  report's own dictionary, lang/en.conf, also gains labels for pm1_0 and
  pm10_0, which the page now shows.
- The plots are a little taller (image_height 180 -> 230) and are drawn in
  the page's own blue rather than the stock tan.  Particulate readouts now
  carry one decimal.  WeeWX's stock format for this unit is whole numbers,
  which throws away the resolution that makes the three sizes worth showing
  side by side: an archive record holds the average of a period's readings,
  and that average is rarely a whole number.
- The sample report's clock times now follow your own [Units] [[TimeFormats]]
  setting.  The peak tile's time and the hourly strip's axis and tooltips
  were hard-coded to 24-hour time regardless of what the rest of your site
  used.  The skin sets the within-a-day format to %H:%M, which is what those
  narrow labels need, and you can override it per report in weewx.conf like
  any other skin setting.
- A station whose [Station] location contains &, < or > no longer puts raw
  markup into the page.  The heading and browser title are new in this
  release, and they are the only place a user-written string reaches the
  page; WeeWX's html_entities encoding transcodes accented characters but
  does not escape markup, so a location such as "Bell & Howell Ranch" could
  produce HTML that fails validation.
- The README and the user manual describe the new page, both screenshots
  were recaptured from it, and the manual now says which aggregates the AQI
  xtype implements itself and which WeeWX serves generically -- with the
  advice to read the time of a peak off pm2_5.maxtime rather than off the
  xtype, since that comes straight from the daily summaries and does not
  raise on a NULL record.  Customizing the report now has a section of its
  own: which settings are worth knowing, and why they belong in weewx.conf
  rather than in the skin.
- The options weewx-airlink has its own default for -- each source's port
  and timeout -- are now written into weewx.conf COMMENTED OUT rather than
  live.  Existing installations are untouched: an upgrade never rewrites an
  existing weewx.conf, so whatever your [AirLink] section says today it goes
  on saying.  On a fresh install the option is still visible with the value
  it is set to, but it is the extension that supplies that value, so a
  station that leaves it commented follows the default forward if a later
  release improves it; uncommenting it pins the station to the value written
  there.  What stays live is each source's enable and hostname -- the switch
  and the placeholder you have to replace with your own -- and the
  [StdReport] entries the report engine needs.  Each hostname's comment now
  leads with PLACEHOLDER, so the one kind of line that breaks the extension
  if you leave it alone says so first rather than last.
- The sensor timeout the extension falls back on is now 2 seconds, not 10.
  This corrects a disagreement, not a default: the installer has written
  timeout = 2 into every fresh [[SensorN]] section since 2020, so 2 is what
  installations have actually been running, while the 10 in the code was
  only ever reached by a hand-written section that omits the option.  (The
  3.0 note saying a sensor keeps "a ten second timeout" described the code,
  not what any install was running.)  Now that the installer writes the
  option commented out, the code's value is the one that governs, so it had
  to be the one installs have been getting.  On upgrade this changes one
  case: a [[SensorN]] you wrote by hand that carries no timeout line drops
  from 10 seconds to 2.  If your sensor needs longer than that, add
  timeout = 10 to the section and it is yours for good.
- README and the user manual now show the stanza as it is actually written,
  explain which options are commented out and why, and give 2 rather than 10
  as the sensor timeout default.

## 4.0 08/28/2026
- ACTION REQUIRED for installations running WeeWX older than 4.6: upgrade
  WeeWX first.  This release requires WeeWX 4.6 or later, up from WeeWX 4.
  4.6 (February 2022) is the release that introduced lang and $gettext,
  which the demo page now uses unconditionally; on an older WeeWX Cheetah
  echoes those placeholders into the page verbatim, so it renders its own
  source text rather than falling back to English.  Refusing to install is
  the honest answer.  Both the installer and the extension check, and the
  check compares version numbers as integers -- WeeWX 4.10 is NEWER than
  4.6, though it sorts before it as text.
- The demo page is now translatable, entirely through WeeWX's own
  mechanisms.  Every string the page renders is either a gettext-style
  [Texts] key (the English string IS the key, and a report falls back
  to English one string at a time, so a partial translation is fine),
  or an observation label ([Labels] [[Generic]]), both supplied by
  `lang/<lang>.conf`.  (The " AQI" and " RGB" unit labels are not
  translatable per report: this extension registers them in WeeWX's
  process-global unit label dictionary, which wins over any skin or
  lang setting.  Both are acronyms in every language anyway.)  The
  skin ships lang/en.conf, the reference dictionary:
  a test now fails if a rendered string is missing from it, or if it
  carries a string nothing renders.  Set the language per report with
  `lang = <code>` in weewx.conf ([StdReport] [[AirLinkReport]]).
- German, French, Dutch and Spanish ship with the skin: lang/de.conf,
  fr.conf, nl.conf and es.conf are complete translations of the
  dictionary (a test keeps each complete, so new strings cannot ship
  untranslated; another pins the plot-period tabs to the translations
  of WeeWX's own Seasons skin).  Corrections are welcome -- file an
  issue -- as are further languages; a lang file is a self-contained,
  no-code contribution.
- The plots are now drawn with the skin's own OpenSans fonts (the same
  fonts WeeWX's Seasons skin ships): the built-in bitmap font cannot
  draw the accented characters of the translated plot labels.
- The pm2_5 label (the concentration plots' title) is now the standard
  short form PM2.5 -- PM2,5 in the translations, per European agency
  usage -- replacing "Concentration of Particles < 2.5 Micrometers".
- The demo page's `<img>` tags no longer carry a stray $graph_width.  The
  skin defines no such variable, so with #errorCatcher Echo the name was
  rendered into the page verbatim, as an attribute no browser knows and
  the W3C validator rejects (eight errors on every rendering of the
  page).  Nothing about the page's appearance changes.
- The demo page screenshot in the README and the manual has been recaptured.
  It dated from 2020 and showed the old plot title in WeeWX's built-in bitmap
  font -- the two things this release changes.
- The user manual now covers translating the demo page:
  https://chaunceygardiner.github.io/weewx-airlink/i18n.html

## 3.0 08/27/2026
- Archive records for periods WeeWX was down for are now filled in from an
  airlink-proxy's archive history, so a restart no longer leaves a permanent
  hole in pm1_0/pm2_5/pm10_0.  Requires a [[ProxyN]] source running
  airlink-proxy API version 2 or later (airlink-proxy 1.0 or later), whose
  archive interval divides evenly into WeeWX's; catch-up is refused (and
  logged) otherwise.  A value is only ever
  written for an archive period this extension put nothing into, and a period
  no proxy holds a record for keeps its empty columns.  With no proxy
  configured nothing is asked and nothing is logged.
- A reading may fill an archive period only if it OVERLAPS that period.  When
  no archive record covers the period, the proxy's two minute average is used
  if its window reaches into the period, and failing that the reading already
  in hand if it was taken inside the period.  A sample taken after the period
  closed describes a moment the period does not contain, however recent it is,
  and is not used.  This is also what keeps a proxy's last two minute average
  out once the AirLink stops answering: the proxy goes on serving it, but it
  no longer reaches the periods being filled.
- The API version and archive interval of each proxy are asked once and
  remembered for as long as WeeWX runs.  After upgrading an airlink-proxy
  from API version 1 to 2, or changing its archive-interval-secs, restart
  WeeWX -- until then the extension acts on the answer it got at startup.
- 'No airlink-proxy data with which to fill ...' is now logged once per
  outage rather than once per archive record; a catchup burst no longer
  emits one line per record.  It is logged again after the next successful
  fill.
- An airlink-proxy is now configured with its own [[ProxyN]] sections,
  separate from the [[SensorN]] sections used for AirLink sensors, matching
  weewx-purple.  A proxy defaults to port 8040 and a one second timeout; a
  sensor keeps port 80 and a ten second timeout.  Proxies are polled ahead
  of sensors.  Nothing needs to change on upgrade: an airlink-proxy already
  configured as a [[SensorN]] with port 8000 keeps working exactly as before.
  Note that timeout governs every request to a source -- the five second
  polling that feeds loop packets as well as archive filling -- so moving a
  [[SensorN]] to a [[ProxyN]] and taking the default shortens the polling
  timeout too.
- New --test-catchup harness: asks an airlink-proxy the same questions the
  catch-up path asks it and prints what would be filled into an archive
  record, so a proxy that is not filling records can be diagnosed without
  reading the log.
- The config stanza a fresh install writes into weewx.conf now arrives
  commented, so each option comes with a line saying what it does and which
  values are placeholders to replace.  Existing installs are unaffected --
  weectl only ever fills in absent keys.
- New user manual at https://chaunceygardiner.github.io/weewx-airlink/,
  covering installation, configuration, every field the extension provides,
  how AQI is computed, and troubleshooting.
- Insane readings are now logged as warnings (were logged as info).
- Clean mypy pass.

## 2.0.1 07/19/2026
Action required: none for typical installs.  Only if you added a
pm2_5_aqi/pm2_5_aqi_color column to your database schema, see below.

- $current.pm2_5_aqi (and the other five AQI/color types) showed wrong,
  non-integer values in reports generated in real time by weewxd: WeeWX's
  accumulator folded the loop-injected AQI fields into the archive record
  with its default avg extractor (an averaged AQI is meaningless -- AQI is
  a non-linear transform of concentration), and $current used that record
  value instead of the AQI xtype.  The extension now registers
  extractor = noop for the six AQI/color fields (the same pattern WeeWX's
  own defaults use for windSpeed), so archive-record lookups fall through
  to the xtype and real-time, standalone, and graphed values all agree.
  An [Accumulator] entry in weewx.conf still takes precedence, so the
  workaround stanza (or any deliberate override) keeps working.
- If you added an AQI column to your database schema (not suggested by
  this extension's README, but possible), the accumulator no longer fills
  it.  Add to weewx.conf:

  ```
  [StdWXCalculate]
      [[Calculations]]
          pm2_5_aqi = prefer_hardware
          pm2_5_aqi_color = prefer_hardware
  ```

  This computes the stored values through the AQI xtype -- correctly
  EPA-rounded, unlike the averaged values stored before this release.

## 2.0 07/18/2026
Action required: none for typical installs.  If a report used
$span.pm2_5_aqi.sum, remove it (see below).

- AQI now conforms to the 2024 EPA definition (May 2024 AirNow Technical
  Assistance Document).  The old code used the pre-2024 breakpoints; AQI
  values shift across the whole scale.  Good now ends at 9.0 ug/m^3 (was
  12.0), Unhealthy at 125.4 (was 150.4), Very Unhealthy at 225.4 (was
  250.4), and AQI 500 is anchored at 325.4 (was 500.4; TAD breakpoint-table
  footnote 4).  As before, values above 500 continue on the same slope
  with no cap.  Because AQI is computed on demand from stored pm2_5,
  history re-renders with the new values automatically.
- pm2_5_aqi_color now uses the EPA-defined category RGB colors (e.g.,
  green is (0,228,0) instead of (0,128,0)).
- weewx could fail to shut down if SIGTERM arrived while AirLink was
  fetching the first sensor reading at startup: the fetch's broad
  exception handlers swallowed weewxd's Terminate.  Shutdown is now
  passed through.
- The 'first' and 'last' aggregates of pm2_5_aqi/pm2_5_aqi_color produced
  invalid SQL and always failed.  Fixed.
- The 'count' aggregate of pm2_5_aqi returned the AQI *of the record count*
  rather than the count.  It now returns the count.
- The 'sum' aggregate of pm2_5_aqi is no longer accepted: the AQI of summed
  concentrations is not a meaningful quantity.  (Its SQL was invalid anyway,
  so it never actually worked.)
- The 'avg' and 'count' aggregate SQL selected a bare usUnits column next
  to an aggregate function, which breaks MySQL's ONLY_FULL_GROUP_BY mode.
- AQI aggregates (avg/min/max) over whole archive days now use the pm2_5
  daily summary table -- much faster on large databases.  The fast path
  requires both span endpoints on local midnight, so a trailing 24-hour
  window still (correctly) uses the archive table.
- The AQI xtype now resolves every registered AQI type (pm2_5_1m_aqi,
  pm2_5_nowcast_aqi and their colors, previously only pm2_5_aqi) against
  a record that carries the source field, and the nowcast observation
  types are now registered in the unit system (labels and formats work).
- 'Found no fresh concentrations to insert' is now logged once per outage
  instead of on every loop packet; recovery is logged.
- Replaced the deprecated threading setName/setDaemon calls (removed in
  Python 3.13) with Thread constructor arguments.
- Removed the dead archive_delay configuration plumbing (read but never
  used).
- Added an offline --test-is-sane harness (no sensor needed);
  --test-extension is unchanged.
- Tests moved to tests/ at the top level and expanded from 3 to 91 (97%
  branch coverage; uncovered: only the poller loop and import-time version
  guards); all aggregation SQL now executes against a real database in
  the tests.
- README rewritten.  (Also: this extension does not use python-dateutil;
  the old install instructions required it unnecessarily.)

## 1.4 05/30/2024
Fix broken install.

## 1.3 10/07/2022
When computing AQI, round to nearest integer (rather than truncate).

## 1.2 06/25/2022
Remove EPA correction.  The EPA correction is meant for PurpleAir.  It needs PM2.5 CF1 readings,
but the Airlink only provides PM2.5 ATM readings.  Hence forth, this Airlink extension will
report Airlink readings with no correction.

## 1.1 08/27/2021
Switch to 2021 version of US EPA Correction
See: https://www.epa.gov/sites/default/files/2021-05/documents/toolsresourceswebinar_purpleairsmoke_210519b.pdf
Provide more guidance on applicability of Purple Air's EPA correction to the AirLink sensor.

## 1.0.2 03/23/2021
Fix broken labels for aqi and aqi_color observations.  Thanks to ArendPWS for this fix.

## 1.0.1 12/02/2020
Minor changes in dealing with when a PM2.5 value is not availble.
Installer and extension of 1.0 release incorrectly listed version as 0.2.
Minor code cleanup.

## 1.0 10/31/2020
Switch to US EPA correction for PM2.5.  This correction is
always applied.  The US EPA correction is meant for PurpleAir sensors;
however--in a sample size of 1, AirLink tracks well to PurpleAir sensors.

This release removes availability of the uncorrected PM2.5
concentrations.  It also removes the LRAPA and UNBC corrections.

The reason for this change is that the EPA correction needs the
temperature and humidity as reported by the sensor.  These values
are not saved by the extension, so it is not possible to construct
the EPA corrected concentration later.  The extension could find an
unused column in the schema to store the AirLink's temperature and
humidity, but the author has deemed this more trouble than it is
worth.  If the user doesn't like this change, please continue to
use the 0.1 version of this extension.

Please note that the value stored as PM2.5 (i.e., the EPA corrected
value) is much better than the raw value, the LRAPA value and the
UNBC value.  The EPA corrected concentration has been shown to
result in the correct US EPA AQI category 92% of the time and only
one off from the correct category 100% of the time.  This was
true for all regions in the study (throughout the USA) and for
all conditions (including wildfire smoke).

## 0.1 09/26/2020
Initial check-in.
