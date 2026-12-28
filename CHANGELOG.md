# Changelog

All notable changes to `qalainau/filament-warp-pivot` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.19.5] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- A value defined with `showAs()`, such as the change from the same period last year, turned into the plain value when it was placed from the field panel, taken off and put back, or when its settings were reset. It now starts as it is defined; the plain value can still be chosen. The MCP tool also shows such a value as it is defined.

## [1.19.4] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- On slower devices, letters typed right after Ctrl+F (Cmd+F) did not reach the header search box. They now do.

## [1.19.3] - 2026-12-26

Run `php artisan filament:assets` after this update.

### Security

- Text that a spreadsheet would run as a formula is now copied from the pivot table as text, with a `'` in front. Numbers, amounts and units are copied as before, and when you copy a single cell only text that starts with `=` or `@` is changed.

### Fixed

- Editing a drill-down cell with a date that contains a control character (a NUL byte) shows a validation message instead of an error page.

## [1.19.2] - 2026-12-26

### Changed

- README: added direct links to the sales analysis, charts and cross-filtering demos, product page and pivot guide, added a "When to choose Warp Pivot" section, and updated "Tested on" to reflect the current release test matrix and link to `warpui.com/how-we-test`.

## [1.19.1] - 2026-12-25

### Fixed

- A drill-down cell saved without a change no longer writes anything, so it can't put back a value someone else changed meanwhile, or move the second 01:30 of the night the clocks go back by an hour.
- A drill-down value that someone else changed after the list was opened is no longer overwritten: the save is refused with a message and what was typed stays in the box.

## [1.19.0] - 2026-12-17

### Added

- Export menu checkbox "Excel and CSV: repeat row labels on every row": xlsx and CSV files get the parent row labels on every row, for sorting, filtering, VLOOKUP and imports. Unchecked by default, as before; `repeatExportRowLabels()` makes it checked by default. In all 10 languages.
- `Mcp\PivotTool::limit(rows:, characters:)` changes how much one response may return.

### Changed

- `Mcp\PivotTool` also stops at 30,000 characters of Markdown table, not only at 200 rows, so a wide table cannot grow past what a client accepts. The truncation message now tells the agent to narrow the table with filters or fewer rows or columns.

### Fixed

- `Mcp\PivotTool` repeats the parent row labels on every row (for example the region on each store row). Before, only the first row of a group had the label, so an AI agent reading the middle of a long table, or a table cut at 200 rows, could not tell which group a row belonged to. CSV export is unchanged.

## [1.18.0] - 2026-12-17

### Added

- `Mcp\PivotTool` takes a `filters` argument, so an AI agent can count only some values of a dimension (for example channel = Online) in one call, instead of reading every row and hitting the 200-row limit. Values can be the labels shown in the table or their keys; unknown values are rejected with the list of available ones.

## [1.17.0] - 2026-12-17

### Added

- Optional `Mcp\PivotTool` exposes pivot aggregates to AI agents through laravel/mcp, with panel permissions, tenant isolation, saved layouts, and results as a Markdown table (with a link to open the page) plus structured content.

## [1.16.1] - 2026-12-11

### Fixed

- Pages written right to left (`dir="rtl"`) no longer get a 10,000px horizontal scrollbar. The hidden element used to measure tabular digits sat off screen to the left, which counts as scrollable width in RTL.

## [1.16.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.15.0] - 2026-12-06

### Added

- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.14.0] - 2026-12-02

### Added

- Manual header grouping with `userGroups()`, per-dimension overrides, validated saved/URL layouts, and group editing from headers and dimension settings.

- Conditional formatting for top/bottom cells or percentages and above/below average, available through `formatTop()`, `formatBottom()`, `formatAboveAverage()`, `formatBelowAverage()` and the field panel, with saved layout support.

- **Find headers**: opt-in `searchableHeaders()` searches row and column headers, including closed groups, with Ctrl/Cmd+F (the button names ⌘F on Apple devices and Ctrl+F elsewhere), previous/next navigation and canvas highlighting. Search follows filters, permissions and tenant scope.

- **Members without data**: `Pivot::includeEmptyMembers()` and per-dimension `includeEmptyMembers()` show empty rows and columns for missing date periods (including fiscal years), cycles, options, bins and members from tenant-scoped source records. Under a year or fiscal year, only the periods inside that year are added. Empty cells stay blank, totals stay unchanged, and dimensions with limits or value conditions are skipped. Without the method nothing changes.

- **Fiscal years**: `Date::make('sold_at')->year()->fiscalYearStartsIn(4)` cuts years and quarters at a fiscal year that starts in April (or any other month). Headers read “FY2026” and “FY2026 Q1” (“2026年度”, “2026年度 第1四半期” in Japanese). The year is named after the year it starts in; `fiscalYearNamedByEndYear()` names it after the year it ends in. `quarterOfYear()` shows the months of each fiscal quarter (“Q1 (Apr – Jun)”), `monthOfYear()` starts at the first month, and period comparisons and the “last / this / next year” date conditions follow the fiscal year. Without the method nothing changes.

## [1.13.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.12.2] - 2026-11-30

### Fixed

- **`whenIdle()` now waits for Filament filters and the drill-down search**: right after you applied a filter of the page (`filters()`), `whenIdle()` resolved before the pivot had loaded the filtered totals, so a browser test could read the old numbers. It now also waits for the page's Livewire requests, and for the debounce of a search field you just typed into (the drill-down search waits 300 ms).
- With Filament 5.12, clicking inside the filters dropdown showed the JavaScript error "rememberActionFocus is not defined" in the browser console (Filament renamed that function). It works with every supported Filament version again.
- Under heavy load, "Default layout" could reset the filters on the server while the pivot kept the old layout on screen. If the reply never arrives, the pivot now goes back to the original layout, reloads the filters and warns you that it could not confirm the change.
- Under heavy load, opening a row or column heading could leave it marked as open without loading its children, so the next click closed it instead. If the reply never arrives, the heading now stays closed and the next click tries again.
- `whenIdle()` also waits for a text field bound with `wire:model.live` and no debounce of its own (such as a Filament filter with `deferFilters(false)`): Livewire waits 150 ms before sending what you typed, and `whenIdle()` could resolve before that.

## [1.12.1] - 2026-11-28

### Fixed

- **The last column heading no longer overlaps “Trend”**: when the table was wider than its frame and trend lines were on, the heading of the last column (for example “Aug 2025”) was drawn under the “Trend” column and the two texts collided. The heading is now placed in the part of the column that stays visible.

## [1.12.0] - 2026-11-28

### Added

- **`fillWidth()`: let the table fill the pivot's width.** When the table is narrower than the pivot, the spare width is shared among the value columns in proportion to their content, like a Filament table, instead of being left empty on the right. Columns a user resized keep their width, the Trend column stays at the right edge, and PDF and PNG exports keep the content widths. Opt-in: without it, nothing changes.

## [1.11.4] - 2026-11-28

### Fixed

- **When the server's reply to saving a drill-down cell went missing, the cell stayed open as if nothing was saved** (since 1.11.3), although the totals had already changed. The pivot now says "We could not confirm that your change was saved. The pivot has been reloaded, so check it before trying again.", closes the cell and shows the value the server actually has. Deleting a saved layout gives the same message when its reply is missing (new text key `save_unknown`, 10 languages).

## [1.11.3] - 2026-11-28

### Fixed

- **Under heavy load, refreshing a pivot or opening the saved layouts could stop with an error** (`Cannot read properties of undefined (reading 'cells')`, or `views.length`). When the server's reply goes missing, the pivot now asks once more and otherwise keeps the numbers it already shows. A formula is no longer added when its check got no reply, and saving a drill-down cell, deleting a layout or applying a layout is never sent twice: the pivot reloads instead.

## [1.11.2] - 2026-11-28

### Fixed

- The Trend column (`sparklines()`) now sits right after the last value column when the table is narrower than the pivot, instead of being pinned to the far right with an empty band in between (most visible with `valuesOn('rows')` on wide screens). When the table is wider than the pivot and scrolls sideways, the Trend column still stays pinned to the right edge.

## [1.11.1] - 2026-11-25

### Fixed

- A pivot with `sparklines(measure: '…')` no longer fails to render when a layout leaves that value out (a user removes it in the Fields panel, a saved layout without it, or `warpPivotFetch(layout: [...])`). The Trend column falls back to the first value in the layout. A name that was never one of the pivot's values still throws.

## [1.11.0] - 2026-11-23

### Added

- Scheduled Excel and CSV reports from saved layouts through `PivotReport` and `warp-pivot:send`, with per-recipient authorization and tenant scoping, synchronous mail attachments and customizable notifications.

- Relationship dimensions retain member filters and conditions through layout serialization. Top/bottom N on many-valued dimensions shows N members without an "Other" header; true totals include omitted members. Separate many-valued dimensions can be used on both axes without multiplying cells or totals.

- Relationship dimensions support one `BelongsToMany` or `HasMany` step, `emptyLabel()`, distinct source-record aggregates, true subtotals and grand totals, membership filters and drill-down. The README explains overlapping members and the supported relationship paths, including Troubleshooting.

- Optional `crossFilter()` links pivot headers to other pivots, Warp Chart and existing Filament dashboard filters, with selection badges and temporary scoped aggregation.

- Row sparklines (`sparklines()`) and accessible trend arrows (`trendIcons()`), with layout controls, saved layouts, URL state, and PDF/PNG/print rendering.

- Excel and CSV export of drill-down records, with the current search, sort, visible columns and formats, a configurable 50,000-record limit, tenant and access checks, and `saveExportsUsing()` support.

- Calendar differences and percentage changes from the same period last year or the previous period in "Show values as", with a named Date dimension, scoped baseline queries outside date filters, and date subtotals.

### Changed

- "Show values as": the options that compare with the cell before it are now called "Difference from previous item" and "% difference from previous item" (they were "… from previous"), so they are not confused with the new "… from previous period". The values and the saved layouts are the same.

### Fixed

- Long row and column dimension labels in the table's top-left corner no longer overlap in Compact, Classic or Flat layouts; labels that do not fit side by side use two lines.

## [1.10.2] - 2026-11-20

### Fixed

- **Console error `warpPivot is not defined`**: on pages where Livewire re-renders the component inside another Alpine component, the browser console could show `warpPivot is not defined` before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.10.1] - 2026-11-17

### Fixed

- **Copying cells**: a cell whose text contains a lone carriage return (`\r`, e.g. text that came from an old Mac file) is now quoted when copied, so pasting it into Excel or Google Sheets no longer splits it into extra rows.

## [1.10.0] - 2026-11-17

### Added

- `Relationship::titleUsing()`: build the header from the related record, for example `fn (SalesOrder $record): string => "{$record->number} {$record->title}"`, instead of one column with `titleAttribute()`. Without `orderBy()`, headers are sorted by the text it returns.

### Fixed

- Drill-down: the `with()` (and `without()`) of the query given to `query()` is now kept when the records of a cell are listed. It was dropped, so a `recordUrl()`, record action or format that reads a relation loaded it once per record, and failed in apps that use `Model::preventLazyLoading()`.
- Screen readers: when the data was reloaded with fewer columns (for example after a layout or tenant change) just after scrolling, building the hidden table for screen readers could fail with "Cannot read properties of undefined" in the browser console. It now only reads the rows and columns that still exist.

## [1.9.0] - 2026-11-15

### Added

- `PivotPage::canWrite()`: override it to make a page view only for some roles. The drill-down's in-place editing and its edit and delete actions are hidden and refused, and layouts can't be shared; reading, export and the user's own layouts stay. `canAccess()` of the page is now also checked on every call the open page sends. See "Restricting pages per role" in the README.
- `blankLabel()` on every dimension: the header of the records without a value (`NULL`), in the table and in the list of values of a filter. For example `Relationship::make('department')->blankLabel('No department')`. It is "(blank)" by default, as before.

## [1.8.1] - 2026-11-14

### Fixed

- Drill-down: columns that show a related value (`store.name`, `order.customer.name`) no longer fail in apps that use `Model::shouldBeStrict()` or `Model::preventLazyLoading()`. The relations of the page's records are now loaded in one query per relation, instead of one query per record.
- Accessibility: the table for screen readers is now a tree grid (`role="treegrid"`), because its rows have levels and can be expanded. As a grid, the levels of the rows were not valid ARIA.

## [1.8.0] - 2026-11-12

### Added

- `Pivot::summarize()`: the aggregation as categories and series (plain arrays), with the level below a row when you pass its path. For charts, APIs and your own code.
- `Pivot::fromComponent(SalesByRegion::class)`: the pivot of a page or widget class, without rendering it.

### Changed

- Now requires Filament 5.9 or later (was 5.0). Parts of the plugin did not work on older 5.x versions, which were never tested. The tests now also run on the lowest supported versions before each release.

## [1.7.0] - 2026-11-10

### Changed

- A table with few rows is as tall as its rows instead of the full height of the window; `height()` is now the largest height. With a chart, the pivot keeps the full height.
- Bold from `formatWhen()` and `customizeCell()` is drawn heavier (700) than the subtotals (600), and the numbers of a closed group row are drawn at the normal weight, so a bold cell stands out in every row.
- The filter dialog names each part of a condition: "Value to compare", "Comparison", "Compare with" and "Period" (in the ten languages).
- Japanese: the saved layouts button is "保存した表示", so it is no longer confused with "表示の設定" (layout options).

### Fixed

- Slanted category names of a column or line chart are no longer cut on the left (the first name) or at the bottom.
- Related records with the same `orderBy()` value (a position inside a region, for example) are ordered by their title, the same way on every database.

## [1.6.1] - 2026-11-07

### Fixed

- Two different measures with the same name in one `values()` or `measures()` call (a share of sales written as
  `Sum::make('amount')->showAs(...)` next to `Sum::make('amount')`, without `name()`) no longer replace each other
  silently, which made the Sales column disappear and showed the share twice. The pivot now stops with
  `The pivot has two measures named [amount_sum]` and says to give the second one its own `name()`. Passing the same
  measure again, or a measure of the same name in a later call (a page changing the values of its parent), still works.

### Documentation

- README "Money stored in cents": divide every amount a formula combines in the same way (`divideBy()` on the cost too),
  or the formula subtracts cents from dollars.
- README "Dimensions": dates are read in `app.timezone` and grouped in the dimension's timezone; how to report in Tokyo
  time with dates stored in UTC.
- README "Cell actions": what `$arguments` holds, why to use `cellQuery()` instead of rebuilding the records from
  `conditions`, and a new section "Testing cell actions" (`callAction(TestAction::make(...)->table()->arguments([...]))`).
- Laravel Boost guidelines and skill: the same three points.

## [1.6.0] - 2026-11-06

### Added

- `money('USD', divideBy: 100)` (and `divideBy()`) for amounts stored in cents: the integers are added up in SQL and each
  cell is divided once, so screens, formulas, filters and Excel cells get exact values (no `44.9999998`).
- `DrillDownFormat::money('USD', divideBy: 100)` formats drill-down columns of cents in `drillDownFormats()`.
- Values in rows: `valuesOn('rows')`, and a "Σ Values" field in the field panel to drag between Rows and Columns
  (saved as `valuesAxis` in the layout). Exports, totals, sorting and the chart work with it.
- `drillDownModalWidth()` changes the width of the drill-down dialog.
- Browser tests: `rowHeaderRect(row)` gives the position of a row header and its open/close triangle, and
  `fieldRect(name)` the position of a field in the field panel.

### Changed

- The drill-down dialog is wider (`Width::SevenExtraLarge`, was `FiveExtraLarge`), and columns of short values
  (numbers, dates, text up to 20 characters such as order numbers) no longer wrap; only long text wraps. Call
  `drillDownModalWidth(Width::FiveExtraLarge)` for the old width.

### Fixed

- Excel: amounts with a currency get the decimals of the currency (`$#,##0.00` for USD) when `decimals()` is not set,
  as on screen; they were written with no decimals.

## [1.5.0] - 2026-11-06

### Added

- Browser tests: `cellPoint({ row, column, measure })` gives the position of a cell (found by header paths or labels)
  to click, with its value and text, and `whenIdle()` waits until queries, the drill-down and saves have finished.

## [1.4.1] - 2026-11-06

### Fixed

- README: the "Tenancy" example put `rows(['store'])` without registering `store` in `dimensions()`, so it stopped with
  "The pivot has no dimension named [store]". It now passes `Relationship::make('store')`.

### Changed

- README, "Filters and permissions": the policy's `viewAny` (and `authorize()`) only refuse the pivot's data calls with
  a 403; the page still opens and stays in the navigation. An example shows Filament's `canAccess()` on the page to lock
  it and hide it from the navigation.
- README, "Dimensions": strings in `rows()` and `columns()` must be registered names, and a `Date` dimension is always
  named `column:granularity` (`ordered_at:month`), even alone, in `rows()`, `columns()`, `$conditions` and tests.

## [1.4.0] - 2026-11-06

### Added

- Instructions for AI coding assistants (Claude Code, Cursor, Codex) through [Laravel Boost](https://laravel.com/docs/boost):
  a guideline that Boost adds to `CLAUDE.md` and `AGENTS.md`, and the `warp-pivot-development` skill for building
  pivots and testing them. Select `qalainau/filament-warp-pivot` in `php artisan boost:install`, or add it to
  `"packages"` in `boost.json`. See [AI coding assistants (Laravel Boost)](README.md#ai-coding-assistants-laravel-boost).
- `php artisan warp:assign-tenant "App\Models\Team" 1`: for apps that add Filament's tenancy after saving layouts. Saved
  layouts without a tenant are hidden from every tenant; the command gives them (`warp_pivot_views`) to one tenant, together with
  the rows without a tenant of every other installed Warp plugin, in one transaction. `--dry-run` only counts them.
  See "Adding tenancy to an app that already has saved layouts" in the README.
- README: "Testing with tenancy". Another tenant's records and saved layouts are treated like ones that do not exist
  (no exception or 403), with a table of what each call returns and an example test of what a tenant sees.

## [1.3.0] - 2026-11-02

### Fixed

- Relative date conditions read naturally in every language: the current period is one word or phrase ("today",
  "this week", 「今日」, 「今天」, 「本週」, 「이번 달」) instead of "this" + "day" (「本天」), the units are plural after a
  number ("in the last 3 months", 「直近 3 か月」), and the words before the number agree with the period in Spanish,
  Italian and Portuguese ("en las últimas 2 semanas"). The language files have `filter.relative.*` in place of
  `filter.periods.*`; if you published and changed `filter.periods`, move your wording to `filter.relative`.
- Translations read more naturally: the Korean name of the Compact layout is a noun (「압축 형식」, it was the adverb
  「간단히」), Spanish speaks to the user with tú everywhere (it mixed usted and tú), and French says
  « Ordre personnalisé » for a custom sort order.

## [1.2.0] - 2026-10-31

### Added

- `drillDownFormats()`: a closure per drill-down column to show its value your own way (money in cents, percentages,
  your own date format), also for columns that are not attributes and are worked out from the record.
  Columns of amounts and percentages are aligned to the right.

### Fixed

- Date-only columns of related models in the drill-down (`'order.order_date' => 'Order date'` with a `date` cast on
  the order) were shown with a time ("12:00 AM"), and could be shown as the day before in a timezone behind UTC.
  The cast of the related model is now used, also through nested relationships (`order.customer.signed_up_on`).

## [1.1.1] - 2026-10-25

### Fixed

- After publishing the migrations (`php artisan vendor:publish --tag=filament-warp-pivot-migrations`, as the README
  says for editing them), `php artisan migrate` stopped with "table already exists": Warp Pivot ran its own copy as
  well. A published migration now replaces the bundled one; migrations you have not published still run as before.

## [1.1.0] - 2026-10-25

### Upgrading

- Run `php artisan migrate` after updating. The new `update_warp_pivot_views_keys_to_strings` migration turns
  `warp_pivot_views.owner_id` and `tenant_id` into text columns and keeps the saved layouts.

### Added

- A "Tenancy" section in the README: a full panel example, what is kept to the current tenant, how the relationship is found, and things to know.

### Changed

- `warp_pivot_views.owner_id` and `tenant_id` are text columns, so users and tenants with UUID or ULID keys can save layouts (MySQL, MariaDB and PostgreSQL refused them before). Run `php artisan migrate` after updating: a new migration changes the columns of an existing table and keeps the saved layouts. `PivotView::$owner_id` and `$tenant_id` are now strings.
- When the model has no relationship to the tenant, the pivot says how to fix it (name another relationship with `scopeToTenant(relationship: …)`, or turn the scope off) instead of failing with "Call to undefined method".

## [1.0.1] - 2026-10-20

### Added

- Widgets that use `InteractsWithPageFilters` are queried again when the dashboard's filters change.
- When records are changed from a drill-down or a cell action, other pivots on the same page that read the same table are queried again.

### Fixed

- After a record is edited in the drill-down, the list is loaded again, so columns that the model changes along with the edited one (an amount worked out from the quantity, say) show their new values.
- Pressing Esc or opening another cell while an edit was being saved left the totals and the list as they were.
- Hiding or showing a drill-down column while editing could save the value to the neighbouring column.
- Editing a date and time in the drill-down moved it by the difference between Filament's timezone and the app's. Date-only columns are now shown and saved without a timezone.
- When a model event stopped the save of a drill-down edit, the edit looked saved.
- Saved layouts now keep the display settings and the column widths, and applying one no longer leaves the previous display in place.
- "Reset" now also puts the filters back to their defaults.
- Columns grow when their values get wider after the pivot is queried again (after an edit, say), and are measured again when the web font has loaded.
- The context menu closes when the pivot is queried again, so its items no longer act on a different cell.
- The selected cells stay selected when the pivot is queried again or a header is opened from the keyboard.
- The chart's measure, the sorted column and the column widths follow their measure when values are removed or reordered.
- A saved layout that was deleted or unshared is taken out of the list when it is chosen.

## [1.0.0] - 2026-10-20

### Added

- `PivotPage`, `PivotWidget` and `InteractsWithPivot` to put a canvas-rendered pivot table on a page, on a dashboard or in any Livewire component.
- Aggregation in the database with `GROUP BY`: `Count`, `CountDistinct`, `Sum`, `Avg`, `Min`, `Max`, `Ratio` and SQL expressions, with subtotals and grand totals that are computed from the records.
- Dimensions: `Column`, `Relationship` (any depth of `belongsTo`), `Date` (periods and cycles in the display timezone), `Bins` and `Expression`, with `limit()`, `orderByValue()` and `formatLabelUsing()`.
- Headers that open on demand, expand and collapse all, sorting rows by a column, "Other" for the rest of a top N, and `maxCells()`.
- Values shown as shares of totals, differences from the previous column and running totals.
- A field panel to rearrange rows, columns and values, saved layouts with filters (private, shared and default), and the layout in the URL.
- Number formats, heatmaps, data bars and colors by thresholds.
- Drilling down from a cell to its records, with links to each record and to another screen.
- Searching and sorting the drill-down list (`drillDownSearchable()`, `drillDownSortable()`), and Filament actions on its records (`drillDownRecordActions()`) that open on top of it and update the totals when they finish.
- Excel and CSV export and printing. The CSV writes values that spreadsheets would read as formulas (`=`, `+`, `-`, `@`) as text.
- Filament table filters, `viewAny` policies and tenancy.
- Cell selection with the keyboard, copying as tab-separated text, a live count, sum and average, and an ARIA grid for screen readers.
- `StdDev` and `Variance` measures, computed from the records for every subtotal.
- `Formula` measures and calculated values users write in the field panel, evaluated in PHP from the aggregated values.
- Pivot charts: column, stacked column, bar, stacked bar, line, area, column and line, pie, donut and scatter, with tooltips, a legend that hides series, drilling down from a mark and PNG export.
- Member filters with a searchable checklist, a filters area in the field panel, sorting headers by label or value, and the top or bottom N from the field panel or `limit(bottom: true)` and `orderByLabel()`.
- Users can change the aggregation, decimals, heatmap, data bars and conditional formatting (text or fill) of a value.
- Values shown as an index or a rank among their siblings.
- Compact, classic and flat layouts, grand totals and subtotals shown or hidden per axis, columns resized by dragging, and the display saved with layouts and in the URL.
- Context menus on headers and cells, expanding or collapsing one level, HTML export and full-screen mode.
- Conditions on dimensions: on the label (contains, begins with, between…), on a value of each header, and on dates (between two days, the last, current or next period).
- `Median` and `Product` measures, durations (`duration()`), negative numbers in parentheses, text for empty cells and divisions by zero, and custom separators.
- Conditional formatting with formulas over the cell and the other values of the cell (`formatWhen()`), with bold and italic, for all cells, values only or totals only.
- Calculated values over the columns of each record (`recordFormulaColumns()`), and `and`, `or` and `not` in formulas.
- The grand total row at the top (`grandTotalsPosition()`), the table and the chart together, a title, value labels with their aggregation, pivots that cannot be opened and closed, and headers in the user's own order.
- Choosing the columns of the drill-down and editing its cells in place (`drillDownEditable()`).
- PDF and PNG exports of the table, headers and footers for every export, the xlsx sheet name, exports handed to the server (`saveExportsUsing()`), and layouts saved to and opened from a file.
- Cell actions (`cellActions()`, `cellClickAction()`, `cellQuery()`), a JavaScript API, events, and hooks to draw cells and build the context menu.
- English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional) translations.
