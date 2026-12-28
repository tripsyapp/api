---
title: Transportations
---

# Transportations

## `GET /v1/trip/{trip_id}/transportations`

Lists transportations for a trip.

Authentication: required.

Permissions: trip must be accessible to the caller.

Query parameters:

- `updatedSince=...` optional
- `deleted=true` optional to return only deleted IDs
- `transportationType=...` optional exact-match filter
- `fields=...` optional
- `fields!=...` optional

```json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 303,
      "name": "Flight to Rome",
      "transportation_type": "airplane",
      "updated_at": "2026-03-17T14:30:00Z",
      "flight_updated_at": 1773757800.75,
      "emails": []
    }
  ]
}
```

### Flight updates

In v1 and v2 transportation responses, `flight_updated_at` gives the last update time for an `airplane` item in Unix seconds. Keep the fractional part when comparing updates to the same flight. Two updates can have the same whole-second `updated_at` value.

This field is read-only. It is `null` for other transportation types or when the update time is unavailable. Continue to send an ISO-8601 timestamp for `updatedSince`.

## `POST /v1/trip/{trip_id}/transportations`

Creates a transportation item in a trip.

Authentication: required.

Permissions: trip must be editable by the caller.

See [itinerary writes](./trips.md#itinerary-writes) for duplicate handling, assignments, and field permissions.

Writable fields:

- `internal_identifier`
- `assigned_users`
- `sort_order`
- `hidden`
- `name`
- `description`
- `notes`
- `transportation_type`
- `phone`
- `website`
- `departure_description`
- `departure_at`
- `departure_timezone`
- `departure_address`
- `departure_location_type`
- `departure_custom_icon`
- `departure_custom_color`
- `departure_longitude`
- `departure_latitude`
- `arrival_description`
- `arrival_at`
- `arrival_timezone`
- `arrival_address`
- `arrival_location_type`
- `arrival_custom_icon`
- `arrival_custom_color`
- `arrival_longitude`
- `arrival_latitude`
- `company`
- `seat_number`
- `seat_class`
- `transport_number`
- `actual_transport_number`
- `coach_number`
- `vehicle_description`
- `departure_terminal`
- `departure_gate`
- `arrival_terminal`
- `arrival_gate`
- `arrival_bags`
- `flight_aware_identifier`
- `automatic_updates`
- `provider_url`
- `provider_document`
- `provider_reservation_code`
- `provider_reservation_description`
- `distance_meters`
- `price`
- `currency`
- `departure_apple_maps_id`
- [`departure_location_external_identifier`](./trips.md#place-identifiers)
- `arrival_apple_maps_id`
- [`arrival_location_external_identifier`](./trips.md#place-identifiers)

Use one of the following values for `transportation_type` and the `transportationType` filter.

`airplane`, `bike`, `bus`, `car`, `roadtrip`, `cruise`, `ferry`, `motorcycle`, `subway`, `train`, `transfer`, `walk`.

The optional `departure_location_type` and `arrival_location_type` describe each place independently of the travel mode. For example, use `airport` for an airport or `museum` for a museum. Send `null` to clear either field.

```bash
curl -X POST "https://api.tripsy.app/v1/trip/42/transportations" \
  -H "Authorization: Token YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Flight to Rome",
    "transportation_type": "airplane",
    "departure_description": "JFK",
    "departure_location_type": "airport",
    "departure_at": "2026-05-31T22:30:00Z",
    "departure_timezone": "America/New_York",
    "arrival_description": "FCO",
    "arrival_location_type": "airport",
    "arrival_at": "2026-06-01T10:30:00Z",
    "arrival_timezone": "Europe/Rome",
    "company": "ITA Airways",
    "transport_number": "AZ609"
  }'
```

Success: `201 Created` with the created transportation object.

## Detail endpoint

Routes:

- `GET /v1/trip/{trip_id}/transportation/{id}`
- `PUT /v1/trip/{trip_id}/transportation/{id}`
- `PATCH /v1/trip/{trip_id}/transportation/{id}`
- `DELETE /v1/trip/{trip_id}/transportation/{id}`

Permissions:

- `GET`: trip accessible
- `PUT|PATCH|DELETE`: trip editable

To move this item, follow the [`update_trip` rules](./trips.md#itinerary-writes).

Normal update success: full transportation object.

Delete success: `204 No Content`.
