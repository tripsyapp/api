---
sidebar_position: 7
title: Trips
---

# Trips

## V2 trip fetch endpoints

Use v2 for paginated reads and [merging trips](#merge-trips). Use v1 to create, update, or delete a trip.

To display a list of trip names and dates, request `GET /v2/trips?fields=id,name,starts_at,ends_at`. Omitting `guests` and `collaborators` lets the server skip loading the roster and counting collaborators.

## `GET /v2/trips`

Lists trips accessible to the authenticated user using a lean, paginated response.

Authentication: required.

Accessible means the caller is the trip owner, an edit collaborator, or a view collaborator.

Query parameters:

- `page` optional page number
- `deleted=true` optional to return soft-deleted trips instead of active trips
- `updatedSince` optional ISO-8601 datetime
- `fields=...` optional
- `fields!=...` optional

Notes:

- Follow the [v2 pagination and sync rules](./intro.md#list-envelopes).
- Accepts timestamps such as `2026-03-17T00:00:00Z`.
- Includes trips changed directly or through nested documents, emails, permissions, activities, hostings, transportations, and expenses.
- Collaborator trips are always included in the filtered response.
- The v2 trip payload omits `emails` and `documents`.
- V2 returns the count in `collaborators` and omits `collaborators_count`. The count excludes the owner and pending invitations.
- The `guests` list includes the owner and joined collaborators. Users who can manage guests also see pending invitees. See [guest permissions](./guests.md).
- When `deleted=true` is present, each result contains only `id`.

To get the count without loading the guest list, exclude `guests` from the response.

```bash
curl -X GET 'https://api.tripsy.app/v2/trips?updatedSince=2026-03-15T00:00:00Z&fields!=guests' \
  -H "Authorization: Token YOUR_TOKEN_HERE"
```

Success response uses the standard paginated list envelope:

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 42,
      "internal_identifier": "trip_42_local",
      "name": "Italy",
      "timezone": "Europe/Rome",
      "hidden": false,
      "description": "Summer vacation",
      "starts_at": "2026-06-01",
      "ends_at": "2026-06-15",
      "cover_gradient": 3,
      "cover_image_url": null,
      "owner": 1,
      "collaborators": 2,
      "has_dates": true,
      "number_of_days": 0
    }
  ]
}
```

## `GET /v2/trip/{trip_id}/hostings`
## `GET /v2/trip/{trip_id}/activities`
## `GET /v2/trip/{trip_id}/transportations`

Lists hostings, activities, or transportations for one accessible trip using lean,
paginated responses.

Authentication: required.

Permissions: trip must be accessible to the caller.

Query parameters:

- `page` optional page number
- `deleted=true` optional to return soft-deleted child objects instead of active child objects
- `updatedSince` optional ISO-8601 datetime
- `activityType=...` optional exact-match filter for activities only
- `transportationType=...` optional exact-match filter for transportations only
- `fields=...` optional
- `fields!=...` optional

Notes:

- Follow the [v2 pagination and sync rules](./intro.md#list-envelopes).
- `updatedSince` includes changes to the item and to visible documents and emails attached to it.
- Deleted child objects are returned only when the parent trip is still active and accessible.
- When `deleted=true` is present, each result contains only `id`.
- `price` and `currency` may be omitted when the caller cannot see expenses.
- Itinerary items can include [place identifiers](#place-identifiers).
- Transportation objects include `departure_apple_maps_id`, `arrival_apple_maps_id`, `actual_transport_number`, and [`flight_updated_at`](./transportations.md#flight-updates).

```bash
curl -X GET "https://api.tripsy.app/v2/trip/42/hostings" \
  -H "Authorization: Token YOUR_TOKEN_HERE"

curl -X GET "https://api.tripsy.app/v2/trip/42/activities?activityType=restaurant" \
  -H "Authorization: Token YOUR_TOKEN_HERE"

curl -X GET "https://api.tripsy.app/v2/trip/42/transportations?transportationType=airplane" \
  -H "Authorization: Token YOUR_TOKEN_HERE"
```

The results use [hosting](./shared-objects.md#hosting-object), [activity](./shared-objects.md#activity-object), or [transportation](./shared-objects.md#transportation-object) fields and omit `emails` and `documents`. Fetch attachments separately when needed.

## `GET /v2/trip/{trip_id}/hosting/{id}`
## `GET /v2/trip/{trip_id}/activity/{id}`
## `GET /v2/trip/{trip_id}/transportation/{id}`

Retrieves one child object from an accessible trip.

Authentication: required.

Permissions: trip must be accessible to the caller.

Success response: object response without the pagination envelope.

Failure response: `404 Not Found` when the object does not exist, is deleted, is not in the trip, or the trip is not accessible.

## `GET /v2/trip/{trip_id}/emails`

Use the [email list/detail routes](./email-and-inbox.md#attached-booking-emails) and [document list/detail routes](./documents.md) to retrieve attachments. Trip-level routes aggregate attachments from the trip and its active itinerary. These reads require document visibility permission and active Pro for the trip owner; permitted collaborators do not need their own Pro.

## `GET /v2/trip/{trip_id}/hosting/{hosting_id}/emails`
## `GET /v2/trip/{trip_id}/activity/{activity_id}/emails`
## `GET /v2/trip/{trip_id}/transportation/{transportation_id}/emails`

See the [attached booking-email guide](./email-and-inbox.md#attached-booking-emails) for exact child scope, permissions, pagination, and individual retrieval. Existing email section anchors remain available here.

## `POST /v2/trip/merge` {#merge-trips}

Merge two distinct active trips you own. You need document visibility and edit rights on both trips. The source cannot contain imported emails owned by someone else.

**Review sharing before merging.** The destination combines permissions from both trips, which can give guests access to additional content. The merge moves itinerary items, attachments, and expenses, expands the destination date range to cover both dated trips, and deletes the original trip. The changes succeed or fail together.

Generate a new UUID for each merge and keep it until you receive a receipt.

```json
{
  "request_id": "060526f5-8cff-4db9-a886-8e6708189679",
  "original_trip_id": 42,
  "destination_trip_id": 73
}
```

A successful merge returns `200 OK` with the three request fields, `status: "completed"`, and the destination's `starts_at` and `ends_at` as dates or null. Invalid input returns `400`. A permission denial returns `403` with `status: "rejected"`.

If a response is lost or a concurrent change causes a `409`, retry with the same account, UUID, and trip IDs. A completed or rejected request returns its saved receipt. Reusing the UUID for a different pair returns `409`.

## Itinerary writes

The v1 activity, hosting, and transportation endpoints share these rules.

- Creating a duplicate of the same item type in the same trip with an `internal_identifier` longer than five characters returns an empty `200 OK`.
- Send `assigned_users` as an array of trip member IDs. Send an empty array to clear assignments.
- The server ignores changes to `price` and `currency` without expense visibility and edit rights. Document visibility and edit rights are required to change `provider_document` and `provider_reservation_description`.
- To move an item, send `update_trip` with the destination trip ID in a separate update. Other edits in that request are ignored. You must be able to edit both trips. The item owner and assignees must belong to the destination, and any attached emails must be yours.
- Moving or deleting an item with protected expense or document data requires visibility and edit rights for that data on every affected trip.
- A successful move returns an empty `200 OK`. A concurrent change can return `409 Conflict`.

## Place identifiers

Activities and hostings use `location_external_identifier`. Transportations track `departure_location_external_identifier` and `arrival_location_external_identifier` independently. You can read these fields in v1 and v2 and write them in v1.

Keep the full ExactPlaces ID, including the `exactplaces:` prefix, separate from Apple Maps and Google Places IDs. An invalid identifier returns `400`. This example sets the place ID in a hosting `PATCH` request.

```json
{
  "location_external_identifier": "exactplaces:osm:W:628990501"
}
```

Send `null` to clear an ID. If you omit it, edits to unrelated fields such as `notes` preserve it. Changing the address, coordinates, or Apple Maps ID clears the corresponding external ID unless you include it in the same request.

- For activities and hostings, changing `google_places_id` or `tripsy_unique_identifier` also clears an omitted ID.
- For transportations, changing `departure_description` or `arrival_description` clears an omitted ID only on that side.

To link an activity or hosting to a Tripsy favorite address, send its UUID in `tripsy_unique_identifier`. A UUID reserved by another user returns `400`. The server sets `custom_icon` and `custom_color` from the linked address. Both fields are read-only.

## `GET /v1/trips`

Lists trips accessible to the authenticated user.

Authentication: required.

Accessible means the caller is the trip owner, an edit collaborator, or a view collaborator.

Query parameters:

- `updatedSince` optional ISO-8601 datetime
- `deleted=true` optional to return only deleted trip IDs
- `fields=...` optional
- `fields!=...` optional

Notes on `updatedSince`:

- Accepts timestamps such as `2026-03-17T00:00:00Z`.
- The implementation subtracts 2 days before filtering.
- Includes trips changed directly or via nested updates.
- Collaborator trips are always included in the filtered response.

With document visibility, an incremental trip response can contain both full email objects and entries with only an `id`. An ID alone means the email is unchanged within the sync window. Keep its cached content. If you need the body, [fetch the individual email](./email-and-inbox.md#read-one-original-email). The server omits `emails` and `documents` when you lack document visibility.

This example requests only the trip summary and emails.

```bash
curl -X GET "https://api.tripsy.app/v1/trips?updatedSince=2026-04-15T00:00:00Z&fields=id,name,timezone,starts_at,ends_at,emails" \
  -H "Authorization: Token YOUR_TOKEN_HERE"
```

Success response uses the custom trips envelope:

```json
{
  "results": [
    {
      "id": 42,
      "name": "Italy",
      "timezone": "Europe/Rome",
      "starts_at": "2026-06-01",
      "ends_at": "2026-06-15",
      "emails": [{"id": 55}]
    }
  ]
}
```

## `POST /v1/trips`

Creates a new trip.

Authentication: required.

Writable fields:

- `internal_identifier`
- `name`
- `timezone`
- `hidden`
- `description`
- `starts_at`
- `ends_at`
- `cover_gradient`
- `cover_image_url`
- `has_dates`
- `number_of_days`
- `guest_invites` (create only): an array of objects with numeric `user_id` and `permissions` for known guests; use [guest management](./guests.md) for existing trips

`has_dates=false` is authoritative: ignore stored start/end date values in that case.

```bash
curl -X POST "https://api.tripsy.app/v1/trips" \
  -H "Authorization: Token YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Italy",
    "starts_at": "2026-06-01",
    "ends_at": "2026-06-15",
    "timezone": "Europe/Rome",
    "description": "Summer vacation"
  }'
```

Success: `201 Created` with a trip object.

Important behavior:

- The server sets `owner` to the authenticated user.
- The trip owner automatically receives full permissions.
- If `internal_identifier` already exists for another trip owned by the same user and is longer than 5 characters, the endpoint returns an empty `200` response instead of creating a duplicate.

## `GET /v1/trips/{id}`

Returns one trip accessible to the current user.

For all four `/v1/trips/{id}` methods, a numeric value selects the database ID. You can also use a nonnumeric `internal_identifier`. A missing, deleted, inaccessible, or ambiguous match returns `404`.

Authentication: required.

Success response: trip object.

## `PUT /v1/trips/{id}`
## `PATCH /v1/trips/{id}`

Updates a trip the caller can edit.

Authentication: required.

Writable fields are the same trip fields used on create, except `guest_invites`, which is processed only during creation.

For uploaded trip cover images, call `POST /v1/storage/uploads` with `purpose=trip_cover`, upload the bytes to S3, then save the returned `public_url` into `cover_image_url`.

If the trip already exists, the client may also send `parent_type="trip"` and the trip `id`, but that is optional.

Success response: trip object.

## `DELETE /v1/trips/{id}`

Only the owner can delete a trip.

Authentication: required.

Success: `204 No Content`.
