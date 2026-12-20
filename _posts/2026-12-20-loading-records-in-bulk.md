---
layout: post
title: "Loading records in bulk"
date: 2026-12-20 09:00:00 -0800
description: "Load many records in one request with comma-separated record numbers, choose a batch size, and use skipLookup and readOnlyIntent to make loads faster."
---

Every load endpoint (`GET /trip/{recNo}`, `GET /clientProfile/{recNo}`, `GET /person/{recNo}` and the rest) accepts more than one record number. Put them in a comma-separated list, and one request returns all of the records:

```sh
GET https://api.trestechnologies.com/trip/101,102,103,104,105
Authorization: Bearer <token>
```

If your integration loads many records, such as every trip from a search, a nightly sync or a year-end report, load them in batches. Don't make one call per record. This article covers why batches help, how big they should be, and two options that make loads faster: `skipLookup` and `readOnlyIntent`.

As of December 20, production reports 1.8.6.6, and everything in this article works there. Check your target environment's [Version]({{ '/api/Version.html' | relative_url }}) to confirm.

## Why load in bulk

A common pattern is to run a search, then loop through the results and load each record one at a time:

```
POST /tripSearch                     → 2,500 trips
for each trip:
    GET /trip/{recNo}
    GET /advisorProfile/{advisorRecNo}
    POST /paymentSearch (for that trip)
```

That is 7,501 requests. It works for a small date range, but it breaks down as the data grows:

- **Rate limits.** The API gateway limits how many requests a client can send in a given period. A tight loop over thousands of records can reach that limit, and the gateway refuses the rest of its requests with `403 Forbidden` until the rate drops.
- **Connection limits.** Every request opens a connection to your agency's database, and each database allows a limited number of connections at once. A burst of parallel single-record loads can exhaust them. When that happens, the next request fails with `400 Bad Request` and result code 1052:

  ```json
  {
      "resultCode": 1052,
      "resultDescription": "Connection limit exceeded for ...",
      "method": "ConnectionLimitExceededException"
  }
  ```

  The connections belong to your agency. Users working in the Tres app at the same time can get the same error.
- **Overhead.** Every request goes through authentication, permission checks and a database round trip. A single-record load spends most of its time on that overhead. In a batch load, the overhead is paid once, and each additional record only adds the time it takes to read its data.

The same 2,500 trips loaded 25 at a time take 100 requests instead of 2,500. They stay far below the rate limit, use one connection at a time, and finish much faster.

## How to load in bulk

Pass the record numbers as a comma-separated list, with no spaces, in place of the single `{recNo}`:

```sh
curl 'https://api.trestechnologies.com/trip/101,102,103' \
--header 'Authorization: Bearer <token>'
```

The response is the same JSON array a single load returns, with one element per record:

```json
[
    { "recNo": 101, "name": "Smith Family - Maui", "tripReservationLink": [ ... ] },
    { "recNo": 102, "name": "Jones Anniversary", "tripReservationLink": [ ... ] },
    { "recNo": 103, "name": "Lee - Paris", "tripReservationLink": [ ... ] }
]
```

Things to know:

- **Match records by `recNo`.** Don't rely on the order of the array.
- **Records that aren't found are left out.** If none of the records are found, the response is `204 No Content`. If some are found, only those are returned, so compare the returned `recNo` values to the list you sent.
- **Permissions apply as usual.** A batch needs the same Read permission as loading each record on its own.
- **Use the same endpoint for every record in a batch.** A trip batch holds only trip record numbers.

### Choosing a batch size

Start with **20 to 50 records** per request and adjust from there.

> **Larger batches are coming.** Upcoming changes will raise the recommended range. Once they're released, we expect a batch of 100 or more records to take about as long as a batch of 20 to 50 does today. Every integration's data is different, so test a few batch sizes against your own data and use the one that works best.

When choosing a size:

- Records with many children, such as trips with dozens of reservations, make large responses. Use smaller batches for those.
- Small records, such as profiles or persons, can go in larger batches.
- Very long lists make long URLs, which some HTTP clients and proxies refuse. Keep each URL under about 2,000 characters, which is roughly 200 seven-digit record numbers.
- Send batches one after another, or a few at a time. Don't send them all in parallel. Batching cuts the number of requests, and running them in parallel brings the connection problem back.

### Other ways to cut requests

- **Cache records that repeat.** Many trips share the same advisor, client or supplier. Load each of those once per run and reuse it, rather than loading it again for every trip.
- **Get the data from the search when you can.** If a search returns the columns you need, you don't need to load each record. Ask only for the columns you use (`includeCols`). Columns such as tags are expensive, so request them only when you need them.
- **Sync only what changed.** For a regular sync, filter the search on the last-modified date (for trips, `modifiedDateTimeFrom` on [`TripSearch`]({{ '/api/TripSearch.html' | relative_url }})), and load only the records that changed since your last run. Don't load everything every time.
- **Look up related records in bulk.** A search can filter on a list of record numbers, such as the payments for a batch of trips (`tripRecNo` on [`PaymentSearch`]({{ '/api/PaymentSearch.html' | relative_url }}) takes a list). Use one search for the whole batch rather than one per trip.

## Skip lookups

Some fields in a load response don't come from the record itself. They are looked up from related records so that they're easy to display, for example:

| Field | Looked up from |
| ----- | -------------- |
| `clientName_Lookup` | The trip's client profile |
| `advisorName_Lookup`, `advisorId_Lookup` | The trip's advisor profile |
| `branch_name` | The trip's branch |
| `createDateTime` | The record's history |
| `supplierName_Lookup`, `providerName_Lookup` | Each reservation's supplier and provider profiles |
| `travelSubCategory_Lookup` | Each reservation's travel subcategory |

Each lookup costs extra database work for every record, and child records add their own: a trip with 30 reservations does dozens of lookups. If your integration doesn't use these fields, or already has the related data (for example, from your cache of advisors), add `/skipLookup` to the load URL:

```sh
GET https://api.trestechnologies.com/trip/101,102,103/skipLookup
```

The response has the same shape, but the lookup fields are left out. Everything else is unchanged, including the record numbers that link to related records (`clientProfile_recNo`, `advisorProfile_recNo` and so on), which you can use to join the data yourself.

Use `skipLookup` when:

- You're loading data to store or sync, not to display.
- You're loading a record so you can update it with an `oldNewDataset` save. The save ignores the lookup fields anyway.

## Read-only intent

Each agency database has a read-only replica: a copy kept in sync with the main database. Queries sent to the replica don't compete with the saves and screens of users working in the Tres app. Add `/readOnlyIntent` to a load URL to read from the replica:

```sh
GET https://api.trestechnologies.com/trip/101,102,103/readOnlyIntent
```

The replica is usually only a few seconds behind the main database, but it can lag. A record saved moments ago might not appear yet, or might come back in its earlier state. So:

- **Use `readOnlyIntent`** for reports, exports, analytics and syncs, where data a few seconds old is fine.
- **Don't use it** to load a record you are about to update, or one you just saved. An `oldNewDataset` save needs the current version as `oldData`, so load it without `readOnlyIntent`.

Searches already read from the replica by default (`readOnlyIntent` defaults to `true` in search parameters). Loads default to the main database, so you have to ask for the replica on a load.

## Combining the options

Both options can be used together:

```sh
GET https://api.trestechnologies.com/trip/101,102,103/skipLookup/readOnlyIntent
```

| URL | Lookups | Database |
| --- | ------- | -------- |
| `/{object}/{recNos}` | Included | Main |
| `/{object}/{recNos}/skipLookup` | Skipped | Main |
| `/{object}/{recNos}/readOnlyIntent` | Included | Read-only replica |
| `/{object}/{recNos}/skipLookup/readOnlyIntent` | Skipped | Read-only replica |

Every load endpoint supports all four forms, for one record or for many.

## Example: a reporting job

A job that reports on a year of trips and their segments:

1. Search for the trips with `POST /tripSearch` ([`TripSearch`]({{ '/api/TripSearch.html' | relative_url }})), filtered to the date range, asking only for `recNo` and the columns you report on.
2. Split the record numbers into batches of 25.
3. Load each batch with `GET /trip/{recNos}/skipLookup/readOnlyIntent` ([`Trip`]({{ '/api/Trip.html' | relative_url }})), one batch at a time.
4. Collect the advisor record numbers from the trips, remove duplicates, and load the advisors in batches the same way.
5. Get the payments with one `POST /paymentSearch` per batch of trips, filtered on the batch's trip record numbers with `tripRecNo`.

For 2,500 trips, that is about 100 trip loads, a handful of advisor loads and about 100 payment searches, instead of more than 7,500 requests. It reads from the replica throughout, so it doesn't slow down the agency's users.

```js
const recNos = tripSearchResults.map(t => t.recNo);
const batchSize = 25;                                // try other sizes against your own data
const trips = [];

for (let i = 0; i < recNos.length; i += batchSize) {
    const batch = recNos.slice(i, i + batchSize);
    const response = await fetch(
        `https://api.trestechnologies.com/trip/${batch.join(',')}/skipLookup/readOnlyIntent`,
        { headers: { Authorization: `Bearer ${token}` } });
    if (response.status === 204) continue;           // none of the batch was found
    if (!response.ok) throw new Error(`Load failed: ${response.status}`);
    trips.push(...await response.json());
}
```

## Result codes

| Status | Result code | Meaning | What to do |
| ------ | ----------- | ------- | ---------- |
| 200 | | The records that were found (a JSON array, with no result code) | Match them by `recNo` |
| 204 | | None of the record numbers were found | |
| 400 | 1052 | The agency database's connection limit was exceeded | Send fewer requests at once; use bigger batches |
| 401 | 300–305 | The identity token is missing (302), invalid (300) or expired (301) | Log in again for a new token |
| 403 | 501 | No Read permission for this type of record | Check the API user's permissions |
| 403 | | The API gateway's rate limit was exceeded (no result code) | Slow down and batch your requests |
| 429 | 1080 | Too many requests in progress for this identity token | Wait for earlier requests to finish before sending more |
