# ARIN121-Assignment3-TravelPlanner
**PURPOSE**
AI travel planning assistant used to help travellers find destinations, create itinerary, and build packing lists. This version extends my previous Assignment 2 travel planner via two features: an activity menu and a new packing list planner activity. It is for travellers who want help deciding where to go, organizing what to do each day, or figuring out what to pack, especially those who are unsure where to start.

**FILES**
system-prompt.md shows the complete system prompt for google playground
README.md shows the overview of the planner's features 


**HOW TO USE IT**
1) Open Google AI Studio and choose Playground
2) Copy contents of system-prompt.md into system instructions
3) Turn on Grounding with google seearch to ensure the code is able to search for current up-to-date destination information
4) Start the conversation with a general request depending on needs
5) Choose an activity by typing a menu number or a request in your own words
6) Answer the planner's questions. Switching the planner's activity when necessary.

**FEATURES**
Activity Menu (NEW)
Makes the process more streamlined for the traveller, unless the traveller prompts one of the three options specifically, the planner displays a menu with the following three activities 
1) Find a destination
2) Plan my itinerary
3) Build my packing list

Packing List Planner (NEW MULTI-TURN ACTIVITY)
Asks for any missing trip details (destination, trip length, travel dates, planned activities, luggage type) one question at a time, with example answers. It does not ask for information that has already previously been provided in the conversation. 
Creates a checklist grouped into Travel Essentials, Clothing, Destination-Specific Items, and Activity Gear, based on the destination's typical weather and local cultural norms.
Asks whether the list works and updates it based on the traveller's feedback.
Ends when the traveller confirms the list or chooses to skip.

Switching Activities (NEW)
Travellers can switch activities at any time by asking in their own words (e.g., "Actually, can you plan out what I'll do each day instead?"). The planner carries forward details already provided, such as destination, trip length, travel dates, budget, and themes, so the traveller does not have to repeat them.

Popular Current Starting Routes
Asks for the current month and departure city, then recommends 3 in-season destinations.

Preset Trip Themes
Foodie, History & Culture, Nightlife, Nature & Outdoors, Budget Saver, Relaxation, and Family-Friendly. Travellers can choose up to 3, and the planner flags conflicting themes (e.g., Nightlife and Family-Friendly).

Guided Clarifying Questions
Asks short questions with example answers when important details are missing, prioritizing travel dates, budget, and interests.

Itinerary Generation
Creates a day-by-day itinerary with a short description of each activity.

Application Guardrails
Only helps with travel planning and politely redirects unrelated requests.

**LIMITS**
Can't directly book flights, hotels, or trips 
Data such as weather, prices, or events may be outdated and should be double checked by traveller. It is simply used as a general planning guide rather than a comprehensive definite planner. 
Packing lists are for general population and do not account for extenuating circumstances such as medical conditions or accessibility requirements .
