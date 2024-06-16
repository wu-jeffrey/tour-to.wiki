# PR: https://github.com/wu-jeffrey/tour-to/pull/2
# Spec Breakdown:
> Milestone 2: Create a Menu UI to pick and choose which markers to visit
State TourContext -> {placesToVisit, focusedPlace}
Menu Component (Collapsible Sidebar) -> Sidebarstate
Checkbox list component
We should use Context for business logic, App.js for UI logic? hm might be overcomplicating it. Might want to leave as am impl detail

# Plan
- Create a sidebar component, I like the idea of a left collapsible thing so it's kinda like google maps and also extensible to mobile experiences if we wanted to turn this into a PWA
    - It should contain checklist of the routes
    - Eaton and 245 Queens Quay W should be disabled, order doesn't matter for now ig
    - Eventually I want the ability to "pop" the selected marker, which I guess could be next/prev arrows, and possibly clicking on the location? 
    - Should we have icons for each location? 
        - Nah, That would make the list of locations less extensible if we wanted to fetch them from an API ig. 
        - Maybe a tooltip for now?
    - Or maybe collapsed content is just super collapsed and there's nothing, just a hamburger menu little semi-circle
    - But we do want a next/previous button maybe to toggle between the markers... oh and ETA... ok maybe it needs to be a sliver while collapsed.
- I should really mock it up lol
![image](https://github.com/wu-jeffrey/tour-to/assets/38020792/19bf3c04-04ec-4fc7-8c62-5a593fb495c5)
[Figma link](https://www.figma.com/design/My3UnCnzYRKOykd96DCjLK/tour-to?node-id=0-1&t=oHb3AFnJaoyrKRyK-1)

- okay cool now how do we build it
- We should have an agnostic UI component so it's not coupled to the menu and for unit testability
- Then our Menu will compose the sidebar component with expanded and unexpanded content
- For animations, do we want the expanded to transform into unexpanded? Then there might have to be some coupling...
    - This would require expanded/collapsed state embedded within children...? Then we might as well couple the menu logic
- let's have 2 props for now for expanded/collapsed content, can fade in out for the content or something instead
- We should then have a higher order state i.e. context for the business logic of:
    - Locations to visit
    - In later milestones:
        - ETA
        - Travel Time
        - Current location/landmark
        - lets' be consistent with naming, call everything landmark from here on out

- Use context hooks to get data

# Worklog
### Sidebar
- Mostly smooth sailing
- There is some coupling created because of the screenwidth
    - was previously rendering the map 100vw, 100vh, and thinking I could just place the sidebar ontop, since the map is draggable, that wouldn't be a problem; turns out there are some buttons and interactive elements that will get obscured. (e.g. back btn streetviewer, satellite vs terrain, etc).
    - ~Didn't seem trivial to disable either with the react wrapper~
    - instead narrowed the map with css calc to equal the sidebar's collapsed width `(w-16 == 4rem)`
- EDIT: It is trivial, there is a `disableDefaultUi` flag I didn't see lol. We can use that!

### Checklist
- One small thing in the unit tests, I wanted to test only clicking the checkbox and make sure only a single event fired. I learned jest frontend has these selectors, but I couldn't find an easy way to match the checkbox only, so I added a testId to the actual component. This probably isn't best pratice but I'll live with it for now. 

### Overall Menu component & functionality
- Was debating on how to store the data in "global state". I didn't want to bring redux in for overkill reasons, so went with the tried and true Context provider + hook.
- Now, checkbox and map all have to share this data, our constraints are: 
    1. Disable the start and end nodes
    2. All locations must remain in the menu (disable/enable)
    3. need somewhere to keep the `{lat/lng/name}`

A. I guess if we wanted to keep concerns separate, we could have 2 arrays, one containing ALL the locations and info about them, other contains only frontend state abt which one is selected
B. Keep them all in 1 array and mix the data layer and frontend that picks which one to visit or not

I decided on B because:
- didn't want to calculate array difference, seemed like a waste of computation. Also 
- even though it's kinda mixing state, if this wasn't pure frontend, we might want to persist the user's actions across sessions, so that data may be stored into DB. (I was thinking I could do it in a cookie or session store but figured that's out of scope for now)

