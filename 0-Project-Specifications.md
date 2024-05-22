# 0 Project Specifications

### Objective:
Develop a web application that plots a tour route in Toronto, incorporating real-time data handling. Starting from 245 Queens Quay W and ending at Eaton center, the route should pass through several key attractions including the CN Tower, Kensington Market, and Nathan Philips Square. The application should offer an estimated time of arrival (ETA) for the entire route, dynamically adjusted for real-time conditions, and allow users to interact with detailed modals for each point of interest.
### Enhanced Requirements:
#### Setup and Dependencies:
- Use Create React App for setting up the project.
- Integrate a mapping library such as Google Maps API, Mapbox GL JS, or Leaflet.
- Use a Directions API that supports walking directions, like Google Directions API or Mapbox Directions API, with real-time traffic updates.
#### Real-Time Data Handling:
- Integrate real-time traffic updates to dynamically adjust route ETAs.
- Use WebSockets or polling to fetch live data updates about points of interest, such as crowd levels or event updates.
#### Advanced Route Plotting:
- Allow users to add or remove waypoints dynamically with real-time updates to the route.
- Automatically re-calculate and display the route in real-time as conditions change.
#### Interactive Waypoints and Modals:
- Enhance waypoint markers with animations or custom designs that react to user interactions.
- Develop detailed modals that can expand to full-screen views, include image galleries, and have interactive elements like video or audio guides.
#### Advanced User Interface Features:
- Implement custom map overlays for displaying additional route information or historical context about locations.
#### Testing and Documentation:
- Include comprehensive testing across unit, integration, and functional levels using Jest, React Testing Library, and Cypress.
- Provide extensive documentation covering architecture, component design, and handling of real-time data.
#### Evaluation Criteria:
- Code Quality: Well-organized, modular, and documented code.
- Functionality: All features implemented effectively with real-time data integration.
- Problem Solving and Innovation: Creative solutions for real-time data handling and user interaction challenges.
#### Submission:
- Submit the project code via a GitHub repository.
- Instructions on how to run and test the application.
