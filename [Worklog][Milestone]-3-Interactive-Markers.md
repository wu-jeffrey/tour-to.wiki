# PR: https://github.com/wu-jeffrey/tour-to/pull/3
# Spec breakdown
> Milestone 3: Interactive markers. 2 ways of interacting: 1, the menu allows you to cycle through destinations and it will "pop" the marker so it has "additional context" in a speech bubble; 2, See more will pop a modal. Modal can then be full-screened.

>    The popover for the marker should show: SERIALIZEABLE_INFO {hours, address, description, crowdsize}
    Let's keep it simple and assume only a single modal can be opened at once.
    ModalContext -> opened, full-screened, content? (App.js)
    Maybe we can try the new <dialog> native tag and create a generic UI thingy
    Then compose a <PlaceModal/> with it
    Do we want to share a modal with different content? We probably want diff pages right? or maybe it'll be scrollable. TABS {Image carousel, video carousel} STRING INFO {admission, hours, website, phone number, address, description, crowdSize}

# Plan
We'll need to create 
- modal component
- image carousel / video carousel
- probably a tabs component so we can toggle between them
- look into how to customize the advanced marker (I think it was using the "Pin") component last I read
    - Can use a pin or plain old HTML. Might go with HTML so I can more easily animate. We should do a dot that pops into a pin like shape. Maybe we can do an SVG animation with path/shape morph
- create a forward / back button
- add "currently Selected location" state into the tour context
- currently selected location (we'll store as a variable and compare the label with it as opposed to updating the whole `locations[]` array) will make the marker be in "pin shape" and also have an `<InfoWindow/> that will have some basic details and then modal
- figure out how to use places API so we can fetch images/videos and other data. We should probably include the PLACE_ID in the locations array [documentation](https://developers.google.com/maps/documentation/places/web-service/choose-fields?_gl=1*107z6i*_up*MQ..*_ga*MjExMTA0MzYzNC4xNzE3NDM1MjE0*_ga_NRWSTWS78N*MTcxNzQzNTIxMy4xLjAuMTcxNzQzNTIxMy4wLjAuMA..)
- Modal should make the request, and then we can cache it. On second thought, the places API can get the lat/lng so we might as well load all of that using the places API. 

So we'll need to build:
- Generic UI
    - Modal component
    - ~Tabs component~ Just make the modal scrollable
    - Carousel component
- Application specific
    - Collapsed content for sidebar (fwd, bck btns; make them rounded squares)
    - Expanded content buttons (fwd bck) same squares at bottom of expanded sidebar
    - PlaceModal
        - Name and addr, image carousel, more specific details
        - Lazyload (i.e. make the API call otherwise have a cached value (can just have a const cache in the component) 
    - CustomMarker component
    - animated glyph component
- Context/business logic
    - currently selected location into state

# Worklog
### Some nuance with the prev next buttons
- If the current location is X, and we remove X, we should nullify our current location
- We should cycle back to the start if we're at the last location
- Mocks are breaking things because the state isn't actually being updated. We'll leave this unit test out for now

### Custom Map Markers
Pin graphic:
    - Recreated the "pin" look with a div and a css triangle (div with only border)
    - Tried with SVG but I don't have illustrator installed on this computer since it would've been cool to do a dot -> pin stroke morph from scratch
    
Positioning:
    - you want the pointy part of the triangle to be exactly where the lat/long is (i.e. focal point), otherwise when you zoom or tilt the map, the point will shift and you'll get this parallax effect that makes the marker look inaccurate
    - custom markers are rendered by default to have their left upper corner on the focal point
    - I used `transform(translate(...` combined with know height of the triangle (equal to border-top) to achieve the correct positioning
    
Animations:
    - combined 2 animations
    - first is a css transitinon make the selected marker grow in size
    - second is a custom animation I had to define in css to make the selected marker spin on its Y-axis (I just always wanted to use rotate3D in css lol)
    - to achieve "bounciness" I used https://cubic-bezier.com/ and over/undershot to create this elastic feeling
    
Other:
    - If a location is deselcted, instead of unrendering the whole `AdvancedMarker`, we use `visibility: hidden`. I did this because I noticed a visual blip on the last marker when deselecting (since I was using an `Array.filter`, so I was guessing it was rerending the whole array). `visibility: hidden` keeps it in the DOM and just show/hides it.
    - The infowindow that pops when a marker is selected can be closed onclick with the X, or with the esc key. There is no way to discern which type of event it is since the callback function from the lib doesn't contain an event object. I chose to remove the current location because I felt it more intuitive to want to "click off" the selected marker somehow

### Modal Component
- Moved providers from App.js -> index.js so we can use hooks in index.js (kinda makes MapWrapper useless aside from granular testing)
- Create ModalContext so we can control a single modal instead of many for each marker. I am pretty against modal nesting
- Create standalone modal component (it should be able to handle external state management with our Context and hooks, but also stand alone)
- was kinda debating a custom vs generic modal, decided to go generic for separation of concerns
- Now to actually use it in the app, I want each marker to have a button that will pop the modal. We should pace the placeID.
- We should have an API file and hit the places API. I think the "NEW" api allows specifying which fields to return, so we can just have one call for lat/lng and names, then one call for all images and details

### Popping the modal
- Next goal is to add a button that will pop the modal and setContent based on a placeID.
- We add the button in the InfoWindow and also create a "PlaceDetail" component that takes a placeID and renders a bunch of info for it.
NEED:
    - Add button to InfoWindow -> should trigger `openModal` and `setModalContent(<PlaceDetails id={location.id}/>)`
    - Create `PlaceDetails` components
    - API layer to hit Places API, (We'll use the NEW instead of old since I tested NEW and it still works with placeID)
    - Just raw paste the info, next step we can make a carousel and organize the data

- Hmm, on second thought, we don't need to have a setModalContent, we could just use the existing locationId in the tourcontext lol. This is a cool pattern I want to try, but having 2 places store the "currentLocation" might cause a bug in the future where they fall out of sync. Will leave the method there but won't use it.
- Also there was this [extended UI library](https://visgl.github.io/react-google-maps/examples/extended-component-library), but I'm going to do it with a raw API call and insert stuff myself for more customization. 
- We can either use the [JS Lib](https://developers.google.com/maps/documentation/javascript/place-details?_gl=1*13977p8*_up*MQ..*_ga*MTU4ODQyODk2LjE3MTc4ODc1OTM.*_ga_NRWSTWS78N*MTcxNzg4NzU5My4xLjAuMTcxNzg4ODA2OS4wLjAuMA..#javascript) or the [raw API call](https://developers.google.com/maps/documentation/places/web-service/place-details?_gl=1*1537tup*_up*MQ..*_ga*MTU4ODQyODk2LjE3MTc4ODc1OTM.*_ga_NRWSTWS78N*MTcxNzg4NzU5My4xLjAuMTcxNzg4ODA2OS4wLjAuMA..)
- Will play by ear, my only reasoning for the raw API call is that I want to show that I can do stuff without an SDK lol

...jk
- Actually extended component lib from visgl seems to wrap the google SDK. Seems like google released a custom webcomponent... Let's try that and save time. If it looks bad, then we can do raw API call. 

<img width="1191" alt="Screenshot 2024-06-08 at 7 49 20 PM" src="https://github.com/wu-jeffrey/tour-to/assets/38020792/69faba00-cc33-4a3a-98e5-552801e77580">

Looks ok... but I could do this quickly lol, and this doesn't easily allow us to get the lat/lng without using their autocomplete and other input elements. Going to do the raw API call. No need for carousel too, just display-flex horizontal, overflow scroll-x, forEach img gen component border-radius: 8px, make them a bit bigger so we don't need to make fullscreen feature. For details, add a bordertop and icon that flanks on the left

