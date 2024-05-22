# Let's start from the user and work backwards
1. I am a tourist visiting Toronto. I want to visit some of the popular landmarks. 
2. I want to open the app and see what landmarks there are to visit
3. I want to pick the ones to visit and see the menu collapse into the side (3 position sidebar -> full, open, closed), users should be greeted with "full", then it recedes to "open". Full should only occur on initial page load
4. I want to see the map with all the waypoints on it and the path between all of them
5. I now want to not visit one of the landmarks, which is too far, I want to uncheck it and its waypoint disappears and the trip time adjusts. 

# Features
#### Milestone 1: Get a Map with waypoints/markers of each landmark. 
- How do we store the landmarks? Lat long? Nvm, I think Google Places has a `place ID` we can use. 
- Where are we going to store it? Maybe add an "API" layer in the frontend, it will just return a hard-coded array for now

#### Milestone 2: Create a Menu UI to pick and choose which markers to visit
- State TourContext -> {placesToVisit, focusedPlace}
- Menu Component (Collapsible Sidebar) -> Sidebarstate
- Checkbox list component
- We should use Context for business logic, App.js for UI logic? hm might be overcomplicating it. Might want to leave as am impl detail

#### Milestone 3: Interactive markers. 2 ways of interacting: 1, the menu allows you to cycle through destinations and it will "pop" the marker so it has "additional context" in a speech bubble; 2, See more will pop a modal. Modal can then be full-screened.
- The popover for the marker should show: SERIALIZEABLE_INFO {hours, address, description, crowdsize}
- Let's keep it simple and assume only a single modal can be opened at once. 
- ModalContext -> opened, full-screened, content? (App.js)
- Maybe we can try the new `<dialog>` native tag and create a generic UI thingy
- Then compose a `<PlaceModal/>` with it
- Do we want to share a modal with different content? We probably want diff pages right? or maybe it'll be scrollable. TABS {Image carousel, video carousel} STRING INFO {admission, hours, website, phone number, address, description, crowdSize}

#### Milestone 4: Directions; Based on the tourContext, find the path and connect all waypoints. Display the ETA from start to fin
- Will probably use the Google Maps Directions or Route API. Let's see what data this returns...
- Went here https://developers.google.com/maps/documentation/routes/demo and used the network tab to inspect `https://routes.googleapis.com/directions/v2:computeRoutes` request. Has all these "legs" 
    - Ah I guess, each "leg" is a straight line in the path geo between "nodes". Neat!
- Hmm only drive and two-wheeler have traffic aware data, so we might not be able to using the walk. Let's allow user to pick walk vs drive. Drive will enable auto refresh based on traffic
Mapbox has a "traffic" mode, hmm it might be better for this... but there doesn't appear to be an equivalent to Google Places. I'd prefer not to mix and match. Could run into future compatibility issues in the future so let's stick with Google stuff. 
- Do we want to display the ETA at each landmark? Ideally a customer would like to see this. 
- For the polling system, we could setup a simple nodejs server to poll the api requests... although that would be a hassle to test and deploy. We'll stick to frontend polling for now... we could have an "API" class, JS classes and inheritance kinda suck but we could have am API class that has methods for each maps API and then a general method that polls an HTTP endpoint given any of those other ones as a callback. `fakeWebSocket()`