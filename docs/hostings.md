---
title: Hostings
---

# Hostings

## `GET /v1/trip/{trip_id}/hostings`

Lists hostings for a trip.

Authentication: required.

Permissions: trip must be accessible to the caller.

Query parameters:

- `updatedSince=...` optional
- `deleted=true` optional to return only deleted IDs
- `fields=...` optional
- `fields!=...` optional

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 101,
      "name": "Hotel Eden",
      "emails": []
    }
  ]
}
```

## `POST /v1/trip/{trip_id}/hostings`

Creates a hosting in a trip.

Authentication: required.

Permissions: trip must be editable by the caller.

See [itinerary writes](./trips.md#itinerary-writes) for duplicate handling, assignments, and field permissions.

Writable fields:

- `internal_identifier`
- `assigned_users`
- `sort_order`
- `hidden`
- `starts_at`
- `ends_at`
- `timezone`
- `name`
- `description`
- `address`
- `longitude`
- `latitude`
- `phone`
- `custom_icon`
- `custom_color`
- `apple_maps_id`
- `room_type`
- `room_number`
- `website`
- `notes`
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
curl -X POST "https://api.tripsy.app/v1/trip/42/hostings" \
  -H "Authorization: Token YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Hotel Eden",
    "address": "Via Ludovisi 49, Rome, Italy",
    "starts_at": "2026-06-01T14:00:00Z",
    "ends_at": "2026-06-05T11:00:00Z",
    "timezone": "Europe/Rome",
    "price": 1200,
    "currency": "EUR"
  }'
```

Success: `201 Created` with the created hosting object.

## Detail endpoint

Routes:

- `GET /v1/trip/{trip_id}/hosting/{id}`
- `PUT /v1/trip/{trip_id}/hosting/{id}`
- `PATCH /v1/trip/{trip_id}/hosting/{id}`
- `DELETE /v1/trip/{trip_id}/hosting/{id}`

Permissions:

- `GET`: trip accessible
- `PUT|PATCH|DELETE`: trip editable

To move this item, follow the [`update_trip` rules](./trips.md#itinerary-writes).

Normal update success: full hosting object.

Delete success: `204 No Content`.
