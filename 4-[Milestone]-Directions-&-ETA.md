> Milestone 4: Directions; Based on the tourContext, find the path and connect all waypoints. Display the ETA from start to fin

>     Will probably use the Google Maps Directions or Route API. Let's see what data this returns...
>     Went here https://developers.google.com/maps/documentation/routes/demo and used the network tab to inspect https://routes.googleapis.com/directions/v2:computeRoutes request. Has all these "legs"
>         Ah I guess, each "leg" is a straight line in the path geo between "nodes". Neat!
>     Hmm only drive and two-wheeler have traffic aware data, so we might not be able to using the walk. Let's allow user to pick walk vs drive. Drive will enable auto refresh based on traffic Mapbox has a "traffic" mode, hmm it might be better for this... but there doesn't appear to be an equivalent to Google Places. I'd prefer not to mix and match. Could run into future compatibility issues in the future so let's stick with Google stuff.
>     Do we want to display the ETA at each landmark? Ideally a customer would like to see this.
>     For the polling system, we could setup a simple nodejs server to poll the api requests... although that would be a hassle to test and deploy. We'll stick to frontend polling for now... we could have an "API" class, JS classes and inheritance kinda suck but we could have am API class that has methods for each maps API and then a general method that polls an HTTP endpoint given any of those other ones as a callback. fakeWebSocket()

# Plan
- I think I can mimic the websocket with a serviceWorker instead, we'll use a setInterval and have it poll the directions API at minute intervals. 
- We will send messages to the worker every time Tour context is updated too
- We should clear interval in that case and re-init with the new locations to visit
- We should explicitly figure out the structure of the API call to directions:
    - see [waypoints](https://developers.google.com/maps/documentation/directions/get-directions?_gl=1*lkq74c*_up*MQ..*_ga*MTEyNTM4OTQwOS4xNzE4MDY3Mzk5*_ga_NRWSTWS78N*MTcxODA2NzM5OS4xLjAuMTcxODA2NzM5OS4wLjAuMA..#Waypoints) cuz we have multiple places to visit:
```
https://maps.googleapis.com/maps/api/directions/json
  ?destination=Concord%2C%20MA
  &origin=Boston%2C%20MA
  &waypoints=via%3ACharlestown%2CMA%7Cvia%3ALexington%2CMA
  &key=YOUR_API_KEY
```
- Seems like we can also prefix the waypoints/destinations/origin with `placeId` for benefits
- and also there is an optimize flag we can use

Now, we need to display on the map somehow:
- I read there is the `useMap` hook we can use that gives us access to the google maps API Map object, looking at the example on the maps lib:
https://github.com/visgl/react-google-maps/blob/main/examples/directions/src/app.tsx

