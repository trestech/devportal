---
layout: post
title: "Tres API docs refresh: cross-area columns and filters in person, profile, and payment search"
date: 2026-12-16 09:00:00 -0800
description: "The developer portal now reflects AppServer 1.8.6.6, including cross-area columns in person, profile, payment, and trip search, new person and profile filters, and the retirement of the standalone remarks endpoints."
---

The Tres Developer Portal now reflects the API documentation shipped with AppServer 1.8.6.6.

As of December 16, production reports 1.8.6.6, so everything below is available in production. Check your target environment's [Version]({{ '/api/Version.html' | relative_url }}) before relying on a new field.

## Cross-area columns in more searches

[Adding client data to Trip Search results]({% post_url 2026-08-07-cross-area-trip-search %}) introduced cross-area columns: prefixed columns that bring another search's data into each row. Person, profile, and payment search now have them too, and trip search has a new group:

| Search | Prefix | Source | One row per |
| --- | --- | --- | --- |
| [`PersonSearch`]({{ '/api/PersonSearch.html' | relative_url }}) | `Profile_` | [`ProfileSearch`]({{ '/api/ProfileSearch.html' | relative_url }}) columns | Profile linked to the person, of any profile type |
| `PersonSearch` | `Trip_` | [`TripSearch`]({{ '/api/TripSearch.html' | relative_url }}) columns | Trip where the person is a reservation traveler |
| `ProfileSearch` | `Person_` | `PersonSearch` columns | Person linked to the profile |
| `ProfileSearch` | `Trip_` | `TripSearch` columns | Trip on the client profile |
| [`PaymentSearch`]({{ '/api/PaymentSearch.html' | relative_url }}) | `Trip_` | `TripSearch` columns | Reservation the payment is applied to |
| `TripSearch` | `Destination_` | [`DestinationSearch`]({{ '/api/DestinationSearch.html' | relative_url }}) columns | Destination linked to the trip |

Request them by name in `includeCols` or `includeColsExtended`. They are not returned when the request omits them. The `Trip_` groups carry the full trip search column set, including reservation-level columns. When you include reservation-level `Trip_` columns, expect a row per reservation, the same rows trip search would return.

A few rules apply across these groups:

- A person or profile with nothing linked still returns one row, with the cross-area columns blank. The same applies to a payment that is not applied to any reservation.
- Filters choose the base rows. The cross-area columns then list everything linked to each row, not only the linked records that matched a filter. Two filters are exceptions: `profileRecNo` on `PersonSearch` limits the `Profile_` columns to the matching profile, and `personRecNo` on `ProfileSearch` limits the `Person_` columns to the matching person.
- `Profile_profileType` tells you which kind of profile each `Profile_` row came from. Use it to keep only the profile types you need.
- `ProfileSearch` `Trip_` columns apply to clients only. Supplier, advisor, and other profiles return them blank.
- Requesting `Person_` and `Trip_` columns together on `ProfileSearch` returns a row for each combination of person and trip.
- A split payment returns a row per reservation, each with that reservation's trip.

Count distinct `recNo` values when the question is how many people, profiles, payments, or trips matched.

## Linking columns

Some new columns give the ID that links a row to the other area:

- `PersonSearch` has `associatedProfileRecNo`, the ID of a profile the person is linked to, with a row per linked profile. Trip search exposes it as `Traveler_associatedProfileRecNo`, and profile search as `Person_associatedProfileRecNo`.
- `ProfileSearch` has `personRecNo`, the ID of a person linked to the profile, with a row per linked person. Trip search exposes it as `ClientProfile_personRecNo` and `SupplierProfile_personRecNo`, which also return a row per person linked to that profile.

These two columns change searches that send no column list. A `PersonSearch` or `ProfileSearch` without `includeCols` or `includeColsExtended` returns every native column, which now includes these links. Expect a row per linked profile from `PersonSearch` and a row per linked person from `ProfileSearch`. To keep one row per record, name the columns you need.

## New filters on person and profile search

`PersonSearch` has two new child filter objects, alongside the existing `personActivitySearchParams`:

- `personProfileSearchParams` takes `ProfileSearch` parameters. A person matches when a profile it is linked to matches. Profiles of every type are considered unless you set `profileType` inside the object.
- `personTripSearchParams` takes `TripSearch` parameters. A person matches when it is a reservation traveler on a matching trip. Reservation-level trip filters work here too.

All of a person search's filters must now match: `recNo`, the trip filters, the activity filters, and the profile filters narrow the results in turn. Before this release, `personActivitySearchParams` replaced a `recNo` filter instead of combining with it.

`ProfileSearch` has a new `personSearchParams` object that takes `PersonSearch` parameters. A profile matches when a person linked to it matches, and is returned once even when several of its persons match. It combines with the profile filters and with `clientTripSearchParams`.

`personFirstName` and `personLastName` on `ProfileSearch` are deprecated in favor of `personSearchParams.firstName` and `personSearchParams.lastName`. They still work: the server copies them into `personSearchParams` when the request leaves those fields empty, and `personSearchParams` wins when both are sent. When either deprecated filter is combined with `personRecNo`, they must match the same person, as before.

## Standalone remarks endpoints retired

The standalone `TripRemarks` and `ReservationRemarks` endpoints (`GET /TripRemarks/{recNo}`, `POST /TripRemarks`, and the same routes for `ReservationRemarks`) are no longer served, and their reference pages have been removed. Remarks now load and save only as child rows:

- Trip remarks are `tripRemarks` rows inside a [`Trip`]({{ '/api/Trip.html' | relative_url }}) or [`ClientTripProposal`]({{ '/api/ClientTripProposal.html' | relative_url }}).
- Reservation remarks are `reservationRemarks` rows inside each reservation and sub-reservation.

These saves apply the Trip permissions. The fields and view options are unchanged. [Loading and saving reservation remarks with Trip]({% post_url 2026-09-30-loading-and-saving-reservation-remarks-with-trip %}) walks through the load-edit-save flow. The `reservationRemarks` filter and column on trip search, described in [Migrating TripSearch to reservation remarks]({% post_url 2026-09-18-migrating-tripsearch-to-reservation-remarks %}), are not affected.

## Other reference updates

- [`Agency`]({{ '/api/Agency.html' | relative_url }}): `agencyAffiliationLink.id` now holds up to 128 characters, up from 32, to fit Virtuoso data-sharing keys. Only Tres administrators can change the ID on a Virtuoso or Signature affiliation link.

More changes are in testing and will be covered here when they reach production.

## What integrators should do

If you call `TripRemarks` or `ReservationRemarks` directly, move those reads and writes to Trip loads and saves now. If you call `PersonSearch` or `ProfileSearch` without a column list, either name your columns or allow for the extra rows. Replace `personFirstName` and `personLastName` with `personSearchParams` in new work. Then review the new cross-area columns and filters for reporting you currently do with several searches joined on your side.
