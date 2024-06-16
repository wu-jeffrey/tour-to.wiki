# TourTO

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

