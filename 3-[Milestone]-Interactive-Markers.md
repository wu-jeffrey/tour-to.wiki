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
- Modal should make the request, and then we can cache it 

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