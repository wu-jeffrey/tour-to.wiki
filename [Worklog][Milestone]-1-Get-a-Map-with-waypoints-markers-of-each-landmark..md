# PR: https://github.com/wu-jeffrey/tour-to/pull/1

The goal is simply to get the map with markers working for each landmark

The first task is to decide which map library to use. The spec mentioned
> Google Maps API, Mapbox GL JS, or Leaflet.

Asking chatGPT:
| Feature/Aspect          | Google Maps API                       | Mapbox GL JS                       | Leaflet                              |
|-------------------------|---------------------------------------|------------------------------------|--------------------------------------|
| **Pros**                | - Extensive features                  | - High customization               | - Free and open-source               |
|                         | - High-quality data                   | - WebGL for performance            | - Lightweight                        |
|                         | - Wide usage and support              | - Rich dataset or custom data      | - High customization                 |
|                         | - Easy integration with Google services | - Open-source core                 | - Simplicity                         |
| **Cons**                | - Can be expensive                    | - Can be costly with high usage    | - Performance not as good as Mapbox  |
|                         | - Limited customization               | - More complex setup               | - Limited built-in features          |
|                         | - Vendor lock-in                      | - Custom data limits               | - Reliant on external data sources   |
| **React Integration**   | Libraries: `@react-google-maps/api`, `react-google-maps` | Library: `react-map-gl`            | Library: `react-leaflet`             |
| **Best For**            | Robust, feature-rich apps             | Customizable, performant maps      | Simple, lightweight, free maps       |
| **Cost**                | High with advanced features           | Free tier limited, can be costly   | Free                                 |
| **Customization**       | Limited                               | High                               | High                                 |
| **Performance**         | Good                                   | Excellent with WebGL               | Moderate                             |
| **Data Source**         | Google’s extensive data               | Mapbox dataset or custom           | External (e.g., OpenStreetMap)       |
| **Vendor Lock-In**      | Yes                                   | No                                 | No                                   |

Digging into the direct react integrations:
https://visgl.github.io/react-google-maps
https://github.com/alex3165/react-mapbox-gl
https://react-leaflet.js.org/

They all seem relatively similar, mapbox might give a better time styling the custom markers. 
I think I'll pick google since I want to use the places API to get images in a later milestone. 

# Implementation
Non-code stuff
- Had to create a GCP project and enable maps API
- Had to create a new "mapID" so that `AdvancedMarkers` would work. Note, regular `Marker`s are deprecated