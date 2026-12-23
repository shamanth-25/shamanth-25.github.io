---
layout: journal
title: How We Built SafePath Hyderabad
---

SafePath Hyderabad started with a question: what would a route planner show if it looked at more than travel time?

## What we built

Our team built a prototype that compares candidate routes using nearby features from OpenStreetMap, such as police stations, hospitals, pharmacies, metro stations, and streetlights. We used OpenRouteService for route options, FastAPI for the backend, and React with Leaflet for the map.

## What the data can tell us

An OpenStreetMap entry tells us that a feature was mapped. The absence of a streetlight entry, for example, could mean the area was mapped incompletely. That distinction matters when designing a route score. The prototype compares signals available in the data, while actual conditions can vary.

[Explore the SafePath Hyderabad repository](https://github.com/shamanth-25/Safe_Route)
