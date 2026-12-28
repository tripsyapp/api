---
title: Activities
---

# Activities

## `GET /v1/trip/{trip_id}/activities`

Lists activities for a trip.

Authentication: required.

Permissions: trip must be accessible to the caller.

Query parameters:

- `updatedSince=...` optional
- `deleted=true` optional to return only deleted IDs
- `activityType=...` optional exact-match filter
- `fields=...` optional
- `fields!=...` optional

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 202,
      "name": "Colosseum Tour",
      "activity_type": "tour",
      "emails": []
    }
  ]
}
```

## `POST /v1/trip/{trip_id}/activities`

Creates an activity in a trip.

Authentication: required.

Permissions: trip must be editable by the caller.

Use a documented built-in `activity_type` (for example, `tour`) or a visible [custom category slug](./categories.md). Custom slugs apply only to activities.

See [itinerary writes](./trips.md#itinerary-writes) for duplicate handling, assignments, and field permissions.

Writable fields:

- `internal_identifier`
- `assigned_users`
- `sort_order`
- `hidden`
- `activity_type`
- `period`
- `starts_at`
- `ends_at`
- `all_day`
- `name`
- `description`
- `phone`
- `website`
- `checked`
- `address`
- `longitude`
- `latitude`
- `notes`
- `custom_icon`
- `custom_color`
- `apple_maps_id`
- `timezone`
- `provider_location_url`
- `provider_document`
- `provider_reservation_code`
- `provider_reservation_description`
- `google_places_id`
- `tripsy_unique_identifier`
- [`location_external_identifier`](./trips.md#place-identifiers)
- `price`
- `currency`

```bash
curl -X POST "https://api.tripsy.app/v1/trip/42/activities" \
  -H "Authorization: Token YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Colosseum Tour",
    "activity_type": "tour",
    "starts_at": "2026-06-03T09:00:00Z",
    "ends_at": "2026-06-03T11:00:00Z",
    "address": "Piazza del Colosseo, Rome, Italy",
    "latitude": 41.8902,
    "longitude": 12.4922,
    "timezone": "Europe/Rome"
  }'
```

Success: `201 Created` with the created activity object.

## Detail endpoint

Routes:

- `GET /v1/trip/{trip_id}/activity/{id}`
- `PUT /v1/trip/{trip_id}/activity/{id}`
- `PATCH /v1/trip/{trip_id}/activity/{id}`
- `DELETE /v1/trip/{trip_id}/activity/{id}`

Permissions:

- `GET`: trip accessible
- `PUT|PATCH|DELETE`: trip editable

To move this item, follow the [`update_trip` rules](./trips.md#itinerary-writes).

Normal update success: full activity object.

Delete success: `204 No Content`.
