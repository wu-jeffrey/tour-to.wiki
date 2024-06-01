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
![Figma link](https://www.figma.com/design/My3UnCnzYRKOykd96DCjLK/tour-to?node-id=0-1&t=oHb3AFnJaoyrKRyK-1)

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

    

