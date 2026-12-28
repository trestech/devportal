---
layout: post
title: "Choosing columns in searches and reports"
date: 2026-12-28 08:00:00 -0800
description: "List only the columns you need in includeCols or includeColsExtended to keep searches and reports fast and row counts and totals correct. Requests without columns will be rejected in a future release."
---

Every search endpoint (`POST /tripSearch`, `POST /profileSearch`, `POST /paymentSearch` and the rest) lets you choose which columns to return. List them in `includeCols`:

```sh
POST https://api.trestechnologies.com/tripSearch
Authorization: Bearer <token>
Content-Type: application/json

{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeCols": ["recNo", "name", "startDateTime", "clientProfileName"]
}
```

**Always send `includeCols`, and list only the columns your integration uses.** If you leave it out, the search returns all of its own columns. That is slow, and it can also change how many rows you get back.

The same applies to reports (`POST /tripSearch/report` and the rest). A report runs a search and then groups, totals and formats the results, so its columns matter just as much. See [Reports](#reports) for what's different.

> **Searches and reports without columns will be rejected.** Today, a search that doesn't specify columns still runs, and the server logs a warning. In a future release, that warning will become an error, and the search or report won't run. Update your requests now. See [Specifying columns will be required](#specifying-columns-will-be-required).

As of December 28, production reports 1.8.7.14, and this article describes how that release behaves. Check your target environment's [Version]({{ '/api/Version.html' | relative_url }}) to confirm.

## What happens when you don't specify columns

`includeCols` is optional, so a search without it works. With a small amount of test data it may even seem fast. But the server treats a missing or empty list as a request for all of the search's own columns, and `tripSearch` has more than 100. That has three costs.

### The database does more work

Columns aren't all equal. Some are read directly from the record, but many are looked up or calculated separately for each row. In `tripSearch`, for example:

| Columns | What the database does for each row |
| ------- | ----------------------------------- |
| `recNo`, `name`, `startDateTime`, `endDateTime` | Reads the value from the trip |
| `clientProfileName`, `advisorProfileName`, `branchName` | Looks up the name in a related record |
| `createDateTime`, `lastModifiedDateTime` | Searches the trip's history |
| `tripTotalFare`, `tripCommissionAmount`, `tripClientBalance` | Adds up the trip's reservations |
| `tags`, `reservationTags` | Finds all of the tags and combines them into one string |
| `tripWarningMessages`, `reservationWarningMessages` | Searches the history for warnings and combines them into one string |

A search without `includeCols` does all of this for every row, even if your code only reads `recNo`.

### You can get more rows, not just wider ones

Columns also decide which related tables the search reads. When you include a column from a table that can have several records per trip, you get a row for each of those records:

| Columns included | Rows returned |
| ---------------- | ------------- |
| Trip columns only | One per trip |
| Trip and reservation columns | One per reservation |
| Trip, reservation and traveler columns | One per traveler on each reservation |

These multiply. Take one trip with 5 reservations, where each reservation has 2 travelers and 2 advisors, and the trip has 3 action items (and no more than one of anything else). Asking for trip columns returns **1 row**. Leaving out `includeCols` returns 5 × 2 × 2 × 3 = **60 rows**, with the trip's name, dates and totals repeated in every one.

This affects correctness as well as speed. If you add up `tripTotalFare` across those 60 rows, your total is 60 times too high.

### The response is bigger

Every extra column and row has to be sent over the network, parsed and held in memory by your application. You may also receive personal or financial data that your integration doesn't need and is now responsible for protecting.

## Reports

Every search has a report endpoint that takes the same filters and columns: add `/report` to the search URL. Reports usually use `includeColsExtended`, so that they can set headings, sorting, grouping and totals for each column:

```sh
POST https://api.trestechnologies.com/tripSearch/report
Authorization: Bearer <token>
Content-Type: application/json

{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeColsExtended": [
        { "name": "advisorProfileName", "displayName": "Advisor" },
        { "name": "advisorProfileRecNo", "displayName": "Advisor RecNo" },
        { "name": "reservationTotalFare", "displayName": "Total Fare", "aggregate": 1 }
    ]
}
```

This report returns one row per advisor, with the sum (`"aggregate": 1`) of the total fares. It includes `advisorProfileRecNo` because names aren't unique: grouped by name alone, two advisors with the same name would be combined into one row.

The report runs the same database query as a search with those columns, so everything above applies: expensive columns are just as expensive, and columns from related tables multiply the rows. Reports also have some differences that make the column list even more important.

- **A report needs columns.** A search without columns returns all of its own columns, but a report doesn't. The server still runs the slow query for all columns, but then the report either fails or comes back with no data.
- **An extra column can change the grouping.** When any column has an aggregate, the report groups by every column that doesn't. If you add `name` (the trip name) to the report above, you no longer get one row per advisor. You get one for each combination of advisor and trip name. A few calculated columns, such as `startDateTargetTravelDate`, are never used for grouping.
- **An extra column can make totals wrong.** Totals are added up from the rows the query returns. If you add `reservationTravelerRecNo` to the report above, a reservation with two travelers comes back as two rows, and its fare is counted twice.
- **Grouping doesn't make the query smaller.** The server reads all of the detail rows, then groups them. A report that shows 10 rows may have read tens of thousands. Fewer columns from related tables means fewer rows to read.
- **Hidden columns still cost.** Hiding a column only leaves it out of the display. The server still looks up its value, and the report may still group by it.
- **A report has a row limit.** The server builds the whole report in memory before it sends any of it, so a report with too many rows fails with `400 Bad Request` and result code 551. If the report has cross-area columns, the limit applies to the rows before they're grouped. If you reach the limit, remove columns that multiply the rows, or use a shorter date range.

## Why this will get worse

Some searches and reports also offer **cross-area columns**, which come from a different search area. For example, `tripSearch` can return columns from the trip's client, such as `ClientProfile_name`, along with columns from its payments, travelers, suppliers and destinations. [`TripSearch`]({{ '/api/TripSearch.html' | relative_url }}), [`ProfileSearch`]({{ '/api/ProfileSearch.html' | relative_url }}), [`PersonSearch`]({{ '/api/PersonSearch.html' | relative_url }}) and [`PaymentSearch`]({{ '/api/PaymentSearch.html' | relative_url }}) have [cross-area columns]({% post_url 2026-12-16-api-docs-refresh-cross-area-search-columns-and-filters %}) today, and we plan to add them to every search area.

They save you from running a second search and matching up the results, but they make a careless column list much more expensive:

- **There are many more columns.** Cross-area columns already make up more than half of the columns in each search that has them. As they reach more areas, "all columns" becomes a much longer list for the server to work through.
- **Each area you include runs another search.** Asking for even one column from another area makes the server search that area for the related records and merge the results.
- **They can add rows.** If a trip matches several payments, its row is repeated for each payment, on top of the multiplying described above. In a report, those repeated rows can also inflate totals and count toward the row limit.

A search without `includeCols` doesn't load cross-area values today, but the server still has to process the longer column list for every row. A search or report that lists every available column pays the full cost of every area. In both cases, the cost grows as we add columns. A search or report that lists only the columns it needs isn't affected.

## Specifying columns will be required

Today, when a search doesn't specify columns, the server logs a warning and runs it anyway. The warning is in our logs, not in the response, so **you won't see it in your integration**.

At some point, we'll change that warning to an error. Searches that don't specify columns will then fail instead of returning results. Reports without columns already don't return anything useful, and they'll be rejected with the same error, before the query runs. We haven't set a date, so don't wait for one:

1. Find every search and report your integration sends, including ones that run rarely, such as month-end or year-end jobs.
2. Check that each one sends `includeCols` or `includeColsExtended` with at least one column. An empty list counts as not specifying columns.
3. Add the columns your code uses to any request that doesn't, and test that you get the rows you expect. The number of rows may drop, because the search no longer reads related tables you don't need.

## Include only what you need

This applies to searches and reports alike. Specifying columns only helps if the list is short. Copying every column name into `includeCols` costs at least as much as leaving it out, and more when the list has cross-area columns. For each column, ask what your code does with the value. If the answer is "nothing" or "we might need it later", remove it. You can add it when you need it.

**Too much:**

```json
{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeCols": [
        "recNo", "name", "startDateTime", "endDateTime", "clientProfileName",
        "createDateTime", "lastModifiedDateTime", "tags", "tripTotalFare",
        "tripWarningMessages", "reservationRecNo", "reservationTravelerRecNo"
    ]
}
```

**Just enough** to show a list of upcoming trips:

```json
{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeCols": ["recNo", "name", "startDateTime", "clientProfileName"]
}
```

The second search returns one row per trip. It skips the history, tag, total and warning lookups, and doesn't read reservations at all.

Some guidelines:

- **Don't include a column just to filter on it.** Filters work whether or not the column is in the list. The searches above filter on the start date, and would work the same without `startDateTime` in `includeCols`.
- **Don't add columns to a report for later use.** Include only what the report shows, groups by or sorts on.
- **Use a separate list for each purpose.** A list screen, a nightly sync and a report need different columns. One shared list grows until it includes everything.
- **Include cross-area columns only when you need them.** Each area you add runs another search.
- **Watch for columns from another table.** The column table on each search's reference page shows the table each column belongs to. Before adding a column from a new table, check whether it changes the number of rows.
- **Be sparing with tags, totals, history dates and warnings.** Include them when you use them, but not by default.
- **Review the list when your code changes.** When you stop using a value, remove its column.

## When you only need record numbers

If you're searching for records to load, ask for `recNo` alone:

```json
{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeCols": ["recNo"]
}
```

Or add `/recNoList/{column}` to the search URL. It takes the same filters, ignores `includeCols`, and returns a plain array of record numbers. A number can appear more than once, depending on the search and column, so remove duplicates before you load the records.

```sh
POST https://api.trestechnologies.com/tripSearch/recNoList/recNo
Authorization: Bearer <token>
Content-Type: application/json

{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" }
}
```

The response looks like this:

```json
[101, 102, 103]
```

Then load the records in batches, as described in [Loading Records in Bulk]({% post_url 2026-12-20-loading-records-in-bulk %}). If the search can return everything you need, use its results and skip the loads.

## When you only need one tag

The `tags` column combines all of a record's tags into one string. If you need the value of one tag, ask for that tag with `includeColsExtended`, which takes an object for each column instead of a name:

```json
{
    "tripStartDateTimeFrom": { "date": "2027-01-01" },
    "tripStartDateTimeTo": { "date": "2027-01-31" },
    "includeColsExtended": [
        { "name": "recNo" },
        { "name": "name" },
        { "name": "tagValue", "tagRecNo": 55 }
    ]
}
```

Use either `includeCols` or `includeColsExtended`, not both. If you send both, `includeColsExtended` is ignored.

## When you're looking for new or changed trips

To find trips with new or edited reservations, filter by the trip's modified date (`modifiedDateTimeFrom` on [`TripSearch`]({{ '/api/TripSearch.html' | relative_url }})), not the reservation's (`reservationModifiedDateTimeFrom`):

```json
{
    "modifiedDateTimeFrom": { "dateTimeUTC": "2027-01-15T13:00:00Z" },
    "includeCols": ["recNo"]
}
```

Adding or editing a reservation also updates its trip's modified date, so this search finds both. Searching by the reservation's modified date can be much slower, especially for agencies with many trips.

Use `reservationModifiedDateTimeFrom` only if you need changes that the system makes to a reservation's client balance, supplier balance or accounting entry. Those don't always update the trip's modified date.

## Things to know

- **Column names are on each search's reference page**, in the [API reference]({{ '/api/' | relative_url }}). They aren't case-sensitive.
- **An unknown column fails the search or report.** The response is `400 Bad Request` with result code 405, and the description names the column.
- **Empty values are left out.** If a column has no value for a row, that row's JSON doesn't include it. A missing property doesn't mean that the column name was wrong.
- **You may get a column you didn't ask for.** Some searches add a record number, or a value that another column depends on. For example, `tripSearch` adds `reservationRecNo` when you include reservation columns. Read values by name, and ignore any you don't recognize.
- **Avoid deprecated columns.** They're marked in the reference, and some no longer return a value.

## Checklist

Before you release an integration, check that:

1. Every search and report sends `includeCols` or `includeColsExtended` with at least one column. This will be required in a future release.
2. Your code uses every column in the list.
3. The number of rows is what you expect: one per trip, or one per reservation, for example.
4. Tags, totals, history dates and warnings are included only where you use them.
5. Report totals match a small set of records that you've added up yourself.
