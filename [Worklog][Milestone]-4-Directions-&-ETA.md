# PR: https://github.com/wu-jeffrey/tour-to/pull/6

# Spec Breakdown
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
- Ah seems like it's passed here: https://github.com/visgl/react-google-maps/blob/main/examples/directions/src/app.tsx#L57
```
    directionsService
      .route({
        origin: '100 Front St, Toronto ON',
        destination: '500 College St, Toronto ON',
        travelMode: google.maps.TravelMode.DRIVING,
        provideRouteAlternatives: true
      })
      .then(response => {
        directionsRenderer.setDirections(response);
        setRoutes(response.routes);
      });
```
- The response object is passed into a directions renderer, which is defined:
```
  useEffect(() => {
    if (!routesLibrary || !map) return;
    setDirectionsService(new routesLibrary.DirectionsService());
    setDirectionsRenderer(new routesLibrary.DirectionsRenderer({map}));
  }, [routesLibrary, map]);
```

- So we can just use our own directions service (FakeWebsocket) and use the DirectionsRenderer here, figure out the shape of the data we need to pass from the API response. 
- Cool, for ETA, I'm under the impression that the ETA is somewhere on the response obj
- let's make a curl call to see. 

```
curl -G \
  'https://maps.googleapis.com/maps/api/directions/json' \
  --data-urlencode 'origin=245 Queens Quay West, Toronto, ON' \
  --data-urlencode 'destination=Eaton Centre, Toronto, ON' \
  --data-urlencode 'waypoints=optimize:true|Kensington Market, Toronto, ON|Nathan Phillips Square, Toronto, ON|CN Tower, Toronto, ON' \
  --data-urlencode 'key=AIzaSyBPg-YZ2Bl2pMPj3Bsffk71BJ-Q_hCANPs' > temp
```

GIves me: 
```
{
   "geocoded_waypoints" : 
   [
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJAxd7Nio1K4gRcH7M1JG4vdA",
         "types" : 
         [
            "premise"
         ]
      },
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJmzrzi9Y0K4gRgXUc3sTY7RU",
         "types" : 
         [
            "establishment",
            "point_of_interest",
            "tourist_attraction"
         ]
      },
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJ68ICPcI0K4gRDOBbkTJRLUc",
         "types" : 
         [
            "neighborhood",
            "political"
         ]
      },
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJBxZ2UMw0K4gR1LmKMBvveP0",
         "types" : 
         [
            "establishment",
            "point_of_interest",
            "tourist_attraction"
         ]
      },
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJvUYHUcs0K4gRN8i7jHsUiYs",
         "types" : 
         [
            "establishment",
            "point_of_interest",
            "shopping_mall"
         ]
      }
   ],
   "routes" : 
   [
      {
         "bounds" : 
         {
            "northeast" : 
            {
               "lat" : 43.6608355,
               "lng" : -79.3826589
            },
            "southwest" : 
            {
               "lat" : 43.6382964,
               "lng" : -79.40317089999999
            }
         },
         "copyrights" : "Map data ©2024 Google",
         "legs" : 
         [
            {
               "distance" : 
               {
                  "text" : "0.9 km",
                  "value" : 878
               },
               "duration" : 
               {
                  "text" : "4 mins",
                  "value" : 262
               },
               "end_address" : "290 Bremner Blvd, Toronto, ON M5V 3L9, Canada",
               "end_location" : 
               {
                  "lat" : 43.6416823,
                  "lng" : -79.3866622
               },
               "start_address" : "245 Queens Quay W, Toronto, ON M5J 2K9, Canada",
               "start_location" : 
               {
                  "lat" : 43.6382964,
                  "lng" : -79.3852512
               },
               "steps" : 
               [
                  {
                     "distance" : 
                     {
                        "text" : "0.1 km",
                        "value" : 96
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 44
                     },
                     "end_location" : 
                     {
                        "lat" : 43.63911540000001,
                        "lng" : -79.3854978
                     },
                     "html_instructions" : "Head \u003cb\u003enortheast\u003c/b\u003e on \u003cb\u003eRobertson Crescent\u003c/b\u003e toward \u003cb\u003eMartin Goodman Trl\u003c/b\u003e",
                     "polyline" : 
                     {
                        "points" : "kbjiGx|ocNAAAAAAAAAAA?C?C?e@NGBy@VMDIBA?MD"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6382964,
                        "lng" : -79.3852512
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.2 km",
                        "value" : 225
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 46
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6395925,
                        "lng" : -79.3827816
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eQueens Quay W\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "ogjiGj~ocNC[SsBGq@CMGq@CSC[Ea@Gs@QwAI_A"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.63911540000001,
                        "lng" : -79.3854978
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.3 km",
                        "value" : 328
                     },
                     "duration" : 
                     {
                        "text" : "2 mins",
                        "value" : 109
                     },
                     "end_location" : 
                     {
                        "lat" : 43.64239449999999,
                        "lng" : -79.3840129
                     },
                     "html_instructions" : "Turn \u003cb\u003eleft\u003c/b\u003e onto \u003cb\u003eLower Simcoe St\u003c/b\u003e",
                     "maneuver" : "turn-left",
                     "polyline" : 
                     {
                        "points" : "mjjiGjmocN[Ja@T[L_@RQF[LOFSH[LMFa@HaARSDa@J_AX_Bh@"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6395925,
                        "lng" : -79.3827816
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.2 km",
                        "value" : 229
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 63
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6416823,
                        "lng" : -79.3866622
                     },
                     "html_instructions" : "Turn \u003cb\u003eleft\u003c/b\u003e onto \u003cb\u003eBremner Blvd\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eDestination will be on the right\u003c/div\u003e",
                     "maneuver" : "turn-left",
                     "polyline" : 
                     {
                        "points" : "}{jiG`uocND^BPDX@NF`@Ht@Jz@Jx@D^BPBL@D?B@D?B@B@B?D@D@B?BBF?B@DBF@HBD?B@@?@BD@DBFHRFLBFDF"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.64239449999999,
                        "lng" : -79.3840129
                     },
                     "travel_mode" : "DRIVING"
                  }
               ],
               "traffic_speed_entry" : [],
               "via_waypoint" : []
            },
            {
               "distance" : 
               {
                  "text" : "2.6 km",
                  "value" : 2631
               },
               "duration" : 
               {
                  "text" : "13 mins",
                  "value" : 764
               },
               "end_address" : "Kensington Market, Toronto, ON M5T, Canada",
               "end_location" : 
               {
                  "lat" : 43.6546074,
                  "lng" : -79.4015096
               },
               "start_address" : "290 Bremner Blvd, Toronto, ON M5V 3L9, Canada",
               "start_location" : 
               {
                  "lat" : 43.6416823,
                  "lng" : -79.3866622
               },
               "steps" : 
               [
                  {
                     "distance" : 
                     {
                        "text" : "0.6 km",
                        "value" : 558
                     },
                     "duration" : 
                     {
                        "text" : "2 mins",
                        "value" : 134
                     },
                     "end_location" : 
                     {
                        "lat" : 43.64067540000001,
                        "lng" : -79.39289119999999
                     },
                     "html_instructions" : "Head \u003cb\u003esouthwest\u003c/b\u003e on \u003cb\u003eBremner Blvd\u003c/b\u003e",
                     "polyline" : 
                     {
                        "points" : "owjiGrepcN@BFHHNHLLPPVLN@B@D?@@@@@NVv@jA@@HLDF?@HNDHBFDLBDPh@@HBJ@D@H@J@JBJ@X@H?N@L?H?B?N?NAJ?HKdAGp@MrACZ?@Cf@ATOzA?JCRETCX?L?D?J?H?F@D?J@PBVJr@D\\Bd@"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6416823,
                        "lng" : -79.3866622
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "1.8 km",
                        "value" : 1763
                     },
                     "duration" : 
                     {
                        "text" : "8 mins",
                        "value" : 481
                     },
                     "end_location" : 
                     {
                        "lat" : 43.65588100000001,
                        "lng" : -79.3990843
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eSpadina Ave.\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "gqjiGplqcNOFo@RE@m@PQD_@Ne@Nq@TIBA@k@P]Lm@Pa@Na@Lm@PIBYJs@VMDi@Pa@Nm@RYHk@P_@JE?y@RQHw@VcBh@o@Tc@LUFo@RYJ{Ab@aBd@eBl@oA`@gBb@a@NaAXy@VaAXOD_@LUFMDQFwA^WHODw@TcCt@_Bb@[Ji@PQF]HkA^_Bd@cBf@oBh@oA\\"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.64067540000001,
                        "lng" : -79.39289119999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.1 km",
                        "value" : 102
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 58
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6551204,
                        "lng" : -79.3990173
                     },
                     "html_instructions" : "Make a \u003cb\u003eU-turn\u003c/b\u003e at \u003cb\u003eNassau St\u003c/b\u003e",
                     "maneuver" : "uturn-left",
                     "polyline" : 
                     {
                        "points" : "gpmiGfsrcN@H@L@F@LFCRENELEFClA_@"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.65588100000001,
                        "lng" : -79.3990843
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.2 km",
                        "value" : 208
                     },
                     "duration" : 
                     {
                        "text" : "2 mins",
                        "value" : 91
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6546074,
                        "lng" : -79.4015096
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eBaldwin St\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eDestination will be on the left\u003c/div\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "okmiGzrrcNHt@XzBJx@TbBPxALfA"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6551204,
                        "lng" : -79.3990173
                     },
                     "travel_mode" : "DRIVING"
                  }
               ],
               "traffic_speed_entry" : [],
               "via_waypoint" : []
            },
            {
               "distance" : 
               {
                  "text" : "2.7 km",
                  "value" : 2728
               },
               "duration" : 
               {
                  "text" : "11 mins",
                  "value" : 661
               },
               "end_address" : "100 Queen St W, Toronto, ON M5H 2N1, Canada",
               "end_location" : 
               {
                  "lat" : 43.6530299,
                  "lng" : -79.3826589
               },
               "start_address" : "Kensington Market, Toronto, ON M5T, Canada",
               "start_location" : 
               {
                  "lat" : 43.6546074,
                  "lng" : -79.4015096
               },
               "steps" : 
               [
                  {
                     "distance" : 
                     {
                        "text" : "42 m",
                        "value" : 42
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 15
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6544984,
                        "lng" : -79.40200589999999
                     },
                     "html_instructions" : "Head \u003cb\u003ewest\u003c/b\u003e on \u003cb\u003eBaldwin St\u003c/b\u003e toward \u003cb\u003eAugusta Ave\u003c/b\u003e",
                     "polyline" : 
                     {
                        "points" : "ihmiGlbscN@BR~A"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6546074,
                        "lng" : -79.4015096
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.3 km",
                        "value" : 331
                     },
                     "duration" : 
                     {
                        "text" : "2 mins",
                        "value" : 117
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6573535,
                        "lng" : -79.40317089999999
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eAugusta Ave\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "sgmiGpescNMDIBIBODODQFk@POFyA`@g@Nk@Pc@LaEnAUH"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6544984,
                        "lng" : -79.40200589999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.2 km",
                        "value" : 152
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 35
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6577429,
                        "lng" : -79.4013664
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eCollege St\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "mymiGxlscNG_@AKEe@G[K{@SqACSOiAAM"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6573535,
                        "lng" : -79.40317089999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "1.3 km",
                        "value" : 1297
                     },
                     "duration" : 
                     {
                        "text" : "5 mins",
                        "value" : 324
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6608355,
                        "lng" : -79.3858556
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e to stay on \u003cb\u003eCollege St\u003c/b\u003e",
                     "maneuver" : "keep-left",
                     "polyline" : 
                     {
                        "points" : "{{miGpascNGc@E_@Gg@COGk@E[?GAG?G?I?MDk@AK?GAG?GAIMy@OwACOMcAAOG[E[Gg@Gk@E]Gg@?ACSCWCQCOAKCMC[Im@MmAGi@Gq@Ga@Go@OiAGe@[}BWqBe@sDIm@G]OeAIu@OcACYEWIw@EYIq@E[OmA[_CM}@COK}@QmAGm@UwA_@uCMoAQqA"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6577429,
                        "lng" : -79.4013664
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : 
                     {
                        "text" : "0.9 km",
                        "value" : 906
                     },
                     "duration" : 
                     {
                        "text" : "3 mins",
                        "value" : 170
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6530299,
                        "lng" : -79.3826589
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eBay St.\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eDestination will be on the right\u003c/div\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : 
                     {
                        "points" : "goniGr`pcNp@Uh@QRIr@U^Kl@Qr@YHCPGHCdBg@PEPKnA_@|CaAbA[dA[b@Of@O\\K@A@?HCFAl@ONCTIj@SZKNE`@MTGPGbA[JCjA[^KVKTG^K`@Mh@O"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6608355,
                        "lng" : -79.3858556
                     },
                     "travel_mode" : "DRIVING"
                  }
               ],
               "traffic_speed_entry" : [],
               "via_waypoint" : []
            },
            {
               "distance" : 
               {
                  "text" : "0.2 km",
                  "value" : 226
               },
               "duration" : 
               {
                  "text" : "1 min",
                  "value" : 42
               },
               "end_address" : "220 Yonge St, Toronto, ON M5B 2H1, Canada",
               "end_location" : 
               {
                  "lat" : 43.6549858,
                  "lng" : -79.3834298
               },
               "start_address" : "100 Queen St W, Toronto, ON M5H 2N1, Canada",
               "start_location" : 
               {
                  "lat" : 43.6530299,
                  "lng" : -79.3826589
               },
               "steps" : 
               [
                  {
                     "distance" : 
                     {
                        "text" : "0.2 km",
                        "value" : 226
                     },
                     "duration" : 
                     {
                        "text" : "1 min",
                        "value" : 42
                     },
                     "end_location" : 
                     {
                        "lat" : 43.6549858,
                        "lng" : -79.3834298
                     },
                     "html_instructions" : "Head \u003cb\u003enorth\u003c/b\u003e on \u003cb\u003eBay St.\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eDestination will be on the right\u003c/div\u003e",
                     "polyline" : 
                     {
                        "points" : "m~liGrlocNi@Na@L_@JUFWJ_@JkAZKBcAZQFUFIB"
                     },
                     "start_location" : 
                     {
                        "lat" : 43.6530299,
                        "lng" : -79.3826589
                     },
                     "travel_mode" : "DRIVING"
                  }
               ],
               "traffic_speed_entry" : [],
               "via_waypoint" : []
            }
         ],
         "overview_polyline" : 
         {
            "points" : "kbjiGx|ocNEEICsCz@y@sIYkCI_A[J}@b@q@Z{Al@o@PuAXaBd@_Bh@D^Hj@Hp@f@jEHh@H`@Np@`@`AXd@v@fABJjAfBPXXn@ZdAFf@F~@@j@MjBYbDUdDMpA?b@Fz@PpABd@OFu@T_AVaCx@yBr@{Br@eCz@uC~@e@JkA\\oFdB{DjAgErAwDdA_FzAeFxAwHzBeDbAcKtCFl@x@UtAc@b@pD`A~HTbBWH{@V}DjAgHxBWmBkAeJQwAAa@Dy@ASQsAaAgI_@aD_AsIsCeTcAkIyBmPm@eFQqAp@U|@[rAa@jBo@rCy@`Bk@`F}AnDgATG|@S`A]bBg@lDcAv@Wt@SjA]kA\\u@Rw@VmDbA_@J"
         },
         "summary" : "Queens Quay W, Lower Simcoe St and Bremner Blvd",
         "warnings" : [],
         "waypoint_order" : 
         [
            2,
            0,
            1
         ]
      }
   ],
   "status" : "OK"
}
```

- Oh it seems like each leg has a duration associated, interesting, so I guess we can sum that... text is in minutes with unit, looks like value is in seconds. We can sum value for a more accurate time estimate. 
- To account for traffic I think we need to set a departure time, we can send time.now
- cool ok, let's break this down

### TODO:
1. Create fake websocket worker to poll and get the directions data and pass it into our application (just console.log it so it's available)
2. Use the Directions renderer in our MapWrapper and setup that so it can render stuff
3. Consume the response from fakesocket and render it
4. Parse out the ETA and display it (create components to show it)
5. It's probably expensive too, can we cache a route for testing purposes? or maybe add a realtime toggle that starts the worker?


# Worklog
- Ugh, ran into CORS issues with the webWorker method. Darn
- We'll need a proxy server to circumnavigate the CORS issue. Might as well make it a websocket. 
- Ok, simple node.js server that polls the api, then proxies the frontend using a WS. 
- How do we deploy? We're already using GCP, might as well continue. Our options are: 

Google Cloud Run: (Fargate)
    Pricing: $0.000024 per vCPU-second, $0.0000025 per GB-second. You pay only for the resources you use, and it can scale to zero during inactivity.

Google App Engine: (EBS)
    Pricing: Free tier includes 28 instance hours per day. Beyond that, costs are based on instance type and usage, but it can be more expensive than Cloud Run for low-usage scenarios.

Google Compute Engine: (EC2)
    Pricing: Varies based on VM type and usage. Cheapest option is using E2 micro instances with sustained use discounts, but it requires continuous operation, leading to higher baseline costs.

Let's go with Fargate lol...


#### More Progress

lol ok, got the WS proxy working between front and backend, ran into an issue with duplicate re-renders and thus duplication of WS creation. Used a `react.useRef` to make sure WS is only initialized once in the component, also removed the `dep` from `setLocations` in the useEffect that I think was causing this. The single init stuff is just safeguard for leaking a WS that doesn't close. 

Now, ran into issues rendering the response lol, I guess I shouldn't have assumed the DirectionsService and the DirectionsServiceAPI would return the same stuff and be compatible with the DirectionsRenderer. I found this: https://github.com/googlemaps/google-maps-services-js/issues/161, going to read into it lol. Need to keep the ws functionality because that was one of the ACs, otherwise I would've made the call with both SDK objects.

The solutions seem to need to import some maps objects from the gmaps SDK, exposing that on the "API" layer I have might be a bit janky, so I'll try to find another way to shim it. ~Also it's mentioned in some PRs, will read into those.~ nvm those were stale issues lol


Oh man, had to shim an extra "request.travelMode" filed ontop of the NESW bounds and legs lol 