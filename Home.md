# TourTO Architecture

This document aims to familiarize you with the project context and get you ramped up and contributing ASAP. For deeper context, refer to PR descriptions and commit messages. Use `git blame` for insights into the code development process.

## What does the app do? 🤔

TourTO allows users to explore Toronto's iconic landmarks.



https://github.com/wu-jeffrey/tour-to/assets/38020792/1ddf8eee-0546-48e4-8372-7fbed1d5f088


## Main Features

### 1. Map Feature 🗺️
- Displays markers for landmarks (locations).
- Uses the [react-google-maps](https://visgl.github.io/react-google-maps/examples) package, specifically `AdvancedMarkers` which require a `MapId` from the Google Cloud Maps console.
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/1) and optionally [worklog 1](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-1-Get-a-Map-with-waypoints-markers-of-each-landmark) for more context.

### 2. Sidebar Menu Feature ⚙️
- Collapsible left sidebar menu for selecting and cycling through locations.
- Implements the `useContext` pattern. Read more [here](#3-how-state-is-managed-).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/2) and optionally [worklog 2](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-2-Menu-UI) for more context.

### 3. Interactive Markers w/ Location Info Feature 📍
- Interactive, animated markers that open a modal with reviews, images, operating hours, and more.
- Extracts API calls into a separate layer. Read more [here](#4-how-to-fetch-over-the-network-data-).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/3) and optionally [worklog 3](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-3-Interactive-Markers) for more context.

### 4. Directions, ETA & Travel Time Feature
- Displays dynamic ETA and travel time in the bottom right-hand corner.
- Displays routes between all landmarks.
- Introduces a WebSocket, addressing issues with the Google Maps API and SDK shim. Read more [here](#5-proxy-server-and-google-sdk-shim-).
- Refer to this [PR](https://github.com/wu-jeffrey/tour-to/pull/4) and optionally [worklog 4](https://github.com/wu-jeffrey/tour-to/wiki/%5BWorklog%5D%5BMilestone%5D-4-Directions-&-ETA) for more context.

## Great! How do I build stuff now? 🛠️

### 1. Folder Structure 📂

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

### 2. Adding Things ➕

- Determine if your new React component deals with domain-specific information or if it should be a general UI element. This determines if it should go in `components/` or `components/ui`.
- Create your component in the appropriate directory and start coding! If you need help with React, refer to [this guide](https://react.dev/).

### 3. How State is Managed 💾

The `useContext` pattern in React allows for efficient state and function sharing across multiple components without prop drilling. It involves creating a context, providing the context to a tree of components, and consuming the context within those components.

#### Steps
1. **Create Context**: Use `createContext` to create a context object.
2. **Provider Component**: Create a provider component that uses the context's provider to supply state and functions.
3. **Consume Context**: Use `useContext` to access the context in any component within the provider's tree.

#### MyContext Example

1. **Creating Context**:
   ```javascript
   import React, { createContext, useContext, useState } from 'react';

   const MyContext = createContext();
   ```

2. **Provider Component**:
   ```javascript
   const MyProvider = ({ children }) => {
     const [myState, setMyState] = useState([]);
     const [selectedItem, setSelectedItem] = useState(null);

     const addItem = (item) => setMyState([...myState, item]);
     const selectItem = (item) => setSelectedItem(item);

     return (
       <MyContext.Provider value={{ myState, addItem, selectedItem, selectItem }}>
         {children}
       </MyContext.Provider>
     );
   };

   export { MyProvider, MyContext };
   ```

3. **Consuming Context**:
   ```javascript
   import React from 'react';
   import { MyContext } from './MyProvider';

   const MyList = () => {
     const { myState, selectItem } = useContext(MyContext);

     return (
       <ul>
         {myState.map((item, index) => (
           <li key={index} onClick={() => selectItem(item)}>
             {item}
           </li>
         ))}
       </ul>
     );
   };

   export default MyList;
   ```

### Data Types in Tour and Modal Contexts

The `<DataProviders/>` are created in `index.js` ([src](https://github.com/wu-jeffrey/tour-to/blob/111af3731dbcb36489a6c0c51df0b0271deaa2e8/src/index.js)). This allows hooks to be used everywhere inside the App's descendants, including itself. Tour and Modal context provide domain-specific and presentation logic respectively, which should be kept distinct because they serve different purposes. They are good candidates for the `useContext` pattern because they contain information that might need to be known by distantly related components (e.g., two buttons that are distantly related might need to trigger the modal).

#### ModalContext

The `ModalContext` provides modal-related data and functions, including:
- **isOpen**: Boolean indicating if the modal is open.
- **modalContent**: The content to be displayed in the modal.
- **openModal**: Function to open the modal.
- **closeModal**: Function to close the modal.
- **setModalContent**: Function to set the modal content.

Here's a diagram showing how the data flows between the ModalContextProvider and components
```mermaid
graph TD
    A[ModalContextProvider] -->|Provides| B[App]
    A[ModalContextProvider] -->|Provides| C[MapMarker]
    
    B[App] -->|Consumes| D[useModalContext]
    C[MapMarker] -->|Consumes| E[useModalContext]
    
    D[useModalContext] -->|Accesses| F[ModalContext]
    E[useModalContext] -->|Accesses| F[ModalContext]
    
    F[ModalContext] -->|Provides| G[isOpen]
    F[ModalContext] -->|Provides| H[openModal]
    F[ModalContext] -->|Provides| I[closeModal]
    F[ModalContext] -->|Provides| J[modalContent]
    F[ModalContext] -->|Provides| K[setModalContent]
    
    B[App] -->|Accesses| G[isOpen]
    B[App] -->|Accesses| I[closeModal]
    
    C[MapMarker] -->|Accesses| H[openModal]

```

#### TourContext

The `TourContext` provides tour-related data and functions, including:
- **locations**: Array of place objects with details such as id, latitude, longitude, name, and address.
- **currentLocationId**: The ID of the currently selected location.
- **directions**: Directions data between locations.
- **travelTimeSeconds**: Total travel time between locations in seconds.
- **setLocations, setCurrentLocationId, setDirections, setTravelTimeSeconds**: Functions to update the respective states.

Here's a diagram showing how the data flows between the TourContextProvider and components
```mermaid
graph TD
    A[TourContextProvider] -->|Provides| B[MainMenu]
    A[TourContextProvider] -->|Provides| C[MapWrapper]
    A[TourContextProvider] -->|Provides| D[MapMarker]
    A[TourContextProvider] -->|

Provides| E[PlaceDetails]
    A[TourContextProvider] -->|Provides| F[TravelTime]
    
    B[MainMenu] -->|Consumes| G[useTourContext]
    C[MapWrapper] -->|Consumes| H[useTourContext]
    D[MapMarker] -->|Consumes| I[useTourContext]
    E[PlaceDetails] -->|Consumes| J[useTourContext]
    F[TravelTime] -->|Consumes| K[useTourContext]
    
    G[useTourContext] -->|Accesses| L[locations]
    G[useTourContext] -->|Accesses| M[currentLocationId]
    G[useTourContext] -->|Accesses| N[setLocations]
    G[useTourContext] -->|Accesses| O[setCurrentLocationId]
    
    H[useTourContext] -->|Accesses| L[locations]
    H[useTourContext] -->|Accesses| P[directions]
    
    I[useTourContext] -->|Accesses| M[currentLocationId]
    I[useTourContext] -->|Accesses| Q[setCurrentLocationId]
    
    J[useTourContext] -->|Accesses| M[currentLocationId]
    
    K[useTourContext] -->|Accesses| R[travelTimeSeconds]
    
    L[TourContext] -->|Provides| locations
    M[TourContext] -->|Provides| currentLocationId
    N[TourContext] -->|Provides| setLocations
    O[TourContext] -->|Provides| setCurrentLocationId
    P[TourContext] -->|Provides| directions
    Q[TourContext] -->|Provides| setCurrentLocationId
    R[TourContext] -->|Provides| travelTimeSeconds

```

### 4. How to Fetch Over the Network Data 📡

To streamline our network calls, we adopted a pattern that separates API calls and WebSocket initialization (network logic) from React components. This allows our components to focus solely on presentation rather than data flow or API calling. This separation of concerns allows for more atomic unit tests and facilitates component mocking. It also allows for a frontend caching layer for the Google Places API. Note that it will cause an issue with the operating hours in the modal with the 24-hour cache expiry I set. I chose this tradeoff because spamming the API for 5 locations caused $75 of Google Maps credits to be spent, so I took this tradeoff. Also, I used localStorage instead of sessionStorage for the same reason.

* The `api/` folder contains the logic for API calls and WebSocket initialization. This includes:
   * `directionsWSApi.js`: Handles WebSocket initialization.
   * `googlePlacesApi.js`: Manages HTTP requests to the Google Places API with frontend caching.

### 5. Proxy Server and Google SDK Shim 😵‍💫

The Google SDK is included in `react-google-maps` and can be accessed using the `useMapsLibrary(...)` hook. To display the directions between waypoints, use the `DirectionsService` and `DirectionsRenderer`. Passing the output of the former directly into the latter will effortlessly render a path on the map.

However, because I wanted to mimic a WebSocket connection, I tried calling the Directions API to get the object inside a web worker. I thought this was fitting as it lived outside the React app on the main thread and communicated with it using duplex messages. I ran into a CORS error (I was surprised this didn't happen for the Places API, but I guess directions would be a more expensive operation and also might give away sensitive user info). Since we could use a proxy server to get around CORS (taking the call off the browser), I decided to create a proxy WebSocket server.

This is when I found out the Google Directions SDK and Directions API respond with slightly different objects. Passing the response from the API resulted in several errors. After some research, I found a [similar issue](https://github.com/googlemaps/google-maps-services-js/issues/161), which gave me a different error claiming `c.request.travelMode is undefined`. I created it, and it started working! See the shim [here](https://github.com/wu-jeffrey/tour-to/blob/111af3731dbcb36489a6c0c51df0b0271deaa2e8/proxy-server/index.js#L37-L55).

Here is a timing diagram outlining the data flow
```mermaid
sequenceDiagram
    participant Browser
    participant ReactApp
    participant WebSocketProxyServer
    participant GoogleMapsDirectionsAPI

    Browser->>ReactApp: User interacts with the map
    ReactApp->>WebSocketProxyServer: Initialize WebSocket connection
    WebSocketProxyServer->>ReactApp: WebSocket connection established

    ReactApp->>WebSocketProxyServer: Send directions request (origin, destination, waypoints)
    WebSocketProxyServer->>GoogleMapsDirectionsAPI: Fetch directions using API call
    GoogleMapsDirectionsAPI->>WebSocketProxyServer: Return directions response
    WebSocketProxyServer->>ReactApp: Send directions data through WebSocket

    ReactApp->>Browser: Render directions on the map

    Note over WebSocketProxyServer: WebSocket server polls Google Maps API periodically
```

## Future Enhancements 🤖

Some things I want to improve:

1. **Cypress Integration**: Add E2E tests to mimic user flow based on the demo.
2. **Testing Directory**: Combine unit and E2E tests outside `src/`. Need to dig deeper into why Jest isn't detecting files. Also, add more test cases to cover missing code paths.
3. **Places Data Caching**: Find a better solution for the 24h front-end cache for Places data. We could save the lat/lng on the frontend like initially or create our own DB since this data rarely changes.
4. **Remove `data-testid`**: Remove `data-testid` from components. It feels hacky, although I saw it in "production" in a react-google-maps example and got excited 😅.
5. **Proxy-Server Improvements**:
   1. Implement `wss` (secure WebSocket) with auth and HTTPS. Also, find a better way than polling to save money on Directions API.
   2. Make the WS server multi-tenant; the current config would need horizontal scaling since every client requires its own proxy.
   3. Avoid the brittle shim; consider rewriting the directions renderer 🤣 or finding a Node.js SDK.
   4. Add more dynamic route ETA/Travel Time. Initially wanted driving_mode directions affected by real-time traffic, but they only allow paths on the road, which didn't align with the custom markers' lat/lng. The walking_mode ETAs don't change with live info, but it lines up. Since I didn't want to even poll that much to avoid spending money, I chose walking. To make up for this, I wanted to flash a color with new polling messages, but the optimized state in context doesn't cause re-renders unless forced externally. Selecting/deselecting waypoints demonstrates that functionality for now.
   5. Also proxy all api calls since we are exposing my api key on the frontend... lol
