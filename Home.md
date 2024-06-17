# TourTO Architecture
This document's goal is to familiarize with project context and get you ramped up and contributing ASAP.
Note that deeper context is also available in PR descriptions and within commit messages. Use git blame to peek into my mind while I was building.

## What does the app do? 🤔
It allows users to go on a tour of Toronto's iconic landmarks.

https://github.com/wu-jeffrey/tour-to/assets/38020792/fcdcf5e3-b7cf-4266-8480-bee8fec92c6e

## The main features are:
### 1 Map Feature 🗺️ 
* A map that displays markers of landmarks (aka `locations`)
* The [react-google-maps](https://visgl.github.io/react-google-maps/examples) package is used. Notably, we used AdvancedMarkers which require a `MapId` created in the Google Cloud Maps console. 
* Look at this [PR](https://github.com/wu-jeffrey/tour-to/pull/1) and optionally [worklog 1](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-1-Get-a-Map-with-waypoints-markers-of-each-landmark.) for more context.

### 2 Sidebar Menu Feature ⚙️
* A collapsible left sidebar menu that allows users to pick and cycle through locations they want to visit
* The "useContext" pattern was introduced. Read more [here](#how-state-is-managed)
* Look at this [PR](https://github.com/wu-jeffrey/tour-to/pull/2) and optionally [worklog 2](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-2-Menu-UI) for more context.

### 3 Interactive Markers w/ Location Info Feature 📍
* Interactive and animated markers that can open a modal with reviews, images, operating hours and more. 
* This is where we first extracted the API calls into a separate layer. Read more [here](#network-call-layer)
* Look at this [PR](https://github.com/wu-jeffrey/tour-to/pull/3) and optionally [worklog 3](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-3-Interactive-Markers) for more context.

### 4 ETA & Travel Time
* Dynamic ETA and travel time in the bottom RHS
* This is where the websocket was introduced and there were some issues with Google Maps API x SDK that had to be shimmed. Read more [here](#websocket-and-gmaps-shim)
* Look at this [PR](https://github.com/wu-jeffrey/tour-to/pull/4) and optionally [worklog 4](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-4-Directions-&-ETA) for more context.


## Folder Structure 📂
```
.
├── cypress               # e2e tests [still under development]
│   └── ...
├── proxy-server          # simple node/express server that provides the route/directions between landmarks via Websocket on port 8080
├── src                   # defactor src/ folder
│   ├── __tests__         # Unit tests [mimics structure of src/] [would be nicer if closer with cypress, but test runner failed to detect files that way]
│   │   ├── api
│   │   ├── components
│   │   │   └── ui
│   │   └── context
│   ├── api               # Extracted logic for API calls [To avoid bloating components with data flow. Also makes mocking/unit tests easier]
│   ├── components        # Ignoring ui/, this folder contains components with a bit of "business logic" [i.e. logic pertaining to this specific app's Tour/Map concepts]
│   │   └── ui            # Standalone UI components [business logic agnostic] [makes it easier to swap UI kits or export and share for cross company consistency]
│   ├── context           # State management hooks [These handle most of the business logic and data flow, ideally leaving presentation to the components]
│   │
...
```



