# TourTO Architecture

This document aims to familiarize you with the project context and get you ramped up and contributing ASAP. For deeper context, refer to PR descriptions and commit messages. Use `git blame` for insights into the code development process.

## What does the app do? 🤔

TourTO allows users to explore Toronto's iconic landmarks.

[TourTO Demo](https://github.com/wu-jeffrey/tour-to/assets/38020792/fcdcf5e3-b7cf-4266-8480-bee8fec92c6e)

## Main Features

### 1. Map Feature 🗺️
- Displays markers for landmarks (locations).
- Uses the [react-google-maps](https://visgl.github.io/react-google-maps/examples) package, specifically `AdvancedMarkers` which require a `MapId` from the Google Cloud Maps console.
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/1) and optionally [worklog 1](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-1-Get-a-Map-with-waypoints-markers-of-each-landmark) for more context.

### 2. Sidebar Menu Feature ⚙️
- Collapsible left sidebar menu for selecting and cycling through locations.
- Implements the `useContext` pattern. Read more [here](#how-state-is-managed).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/2) and optionally [worklog 2](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-2-Menu-UI) for more context.

### 3. Interactive Markers w/ Location Info Feature 📍
- Interactive, animated markers that open a modal with reviews, images, operating hours, and more.
- Extracts API calls into a separate layer. Read more [here](#network-call-layer).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/3) and optionally [worklog 3](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-3-Interactive-Markers) for more context.

### 4. ETA & Travel Time Feature
- Displays dynamic ETA and travel time in the bottom right-hand corner.
- Introduces a WebSocket, addressing issues with the Google Maps API and SDK shim. Read more [here](#websocket-and-gmaps-shim).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/4) and optionally [worklog 4](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-4-Directions-&-ETA) for more context.

## Folder Structure 📂

```
.
├── cypress               # e2e tests [still under development]
│   └── ...
├── proxy-server          # Simple node/express server for route/directions via WebSocket on port 8080
├── src                   # Source folder
│   ├── __tests__         # Unit tests [mirrors src/ structure]
│   │   ├── api
│   │   ├── components
│   │   │   └── ui
│   │   └── context
│   ├── api               # Extracted API call logic [separates data flow from components, simplifies mocking/unit tests]
│   ├── components        # Components with business logic [Tour/Map concepts specific to this app]
│   │   └── ui            # Standalone UI components [business logic agnostic, easier to swap UI kits or share for consistency]
│   ├── context           # State management hooks [handle business logic and data flow, leaving presentation to components]
│   └── ...
```
