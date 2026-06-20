User Story:

As a logistics planner,
I want to place a warehouse and multiple delivery locations on a map,
so that I can generate the fastest possible delivery route based on real road travel times.

-------------
inputs:
Warehouse Location

Delivery Locations
- Stop A
- Stop B
- Stop C
...
==================

userFLow:

1. Select warehouse location.
2. Add delivery locations.
3. Click "Optimize Route".
4. View optimized route on map.

==================
Given:

1 warehouse
5 drivers
100 stops

Determine:
Which driver gets which stops?
In what order?

while respecting:
Capacity
Work hours
Distance limits

====================

Leaflet (click map)
        ↓
Coordinates (lat/lng)
        ↓
OSRM (real travel time)
        ↓
Matrix (cost graph)
        ↓
OR-Tools (optimization)
        ↓
Route order
        ↓
Leaflet (draw result)



Stops
  ↓
OSRM Table API
  ↓
Distance Matrix
  ↓
OR-Tools
  ↓
Optimal assignments
  ↓
OSRM Route API
  ↓
Road geometry
  ↓
Leaflet


---------------------
Second OSRM Call

For each route:

W → C → B

ask OSRM:

Give me the actual roads.
OSRM returns hundreds/thousands of coordinates.

====================
POST /optimize
GET /result
====================

OSRM answers:

"How do I drive from A to B?"


OR-Tools answers:

"Who should visit which stops,
and in what order?"

====================
OSRM is a giant distance calculator.

OR-Tools looks at DISTANCE matrix and asks:

How can I divide stops
among drivers so total cost
is minimum?
==========================

Before:

D1: A B
D2: C D

Move C to D1

After:

D1: A C B
D2: D

OR-Tools repeatedly asks:

What if I:
- swap two customers?
- move one customer?
- reverse a segment?
- move customers between drivers?
- exchange route fragments?

Each change creates a neighbor solution.

===========================
so OR tools uses the matrix for distance lookups?
===========================

Server 1 (API):
  - Go API
  - RabbitMQ producer

Server 2 (Worker):
  - RabbitMQ consumer
  - OR-Tools
  - OSRM calls

