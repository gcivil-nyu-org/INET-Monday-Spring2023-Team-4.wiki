# High-Level Context Diagram

![swe drawio](https://user-images.githubusercontent.com/55351107/218532962-eee072b6-a136-417e-b6e9-60b1ba429b96.png)

# User Personas

1. Personal composter - drops off personal- or family-amount size of food scraps at a drop-off site 1-3x a week 
2. Small-scale compost acceptor - has a home composter/worm garden / etc; accepts small amounts of food scraps from neighbors
3. Large-scale compost acceptor (not operated by NYC Sanitation) - runs a community composting program, accepts the larger amount of food scraps from individuals and businesses (e.g. coffee shops)
    1. Option to pick up food scraps if large enough quantity
    2. Option to give free compost back to the community 
4. Small business composter - wants to donate food scraps and be contacted by a compost acceptor

**Orange shows up on the map

# **User Stories**

As a personal composter, I want to see all the locations near me that will accept my food scraps (i.e. NYC Sanitation community sites, Smart bins, small- and large-scale compost acceptors) 

As a personal composter, I want to be able to specify the type of food waste I want to dispose of and see only the locations that match my criteria.  

- same for the rating (e.g. show only compost acceptors with ratings of 4 or higher)
- same for acceptor type (e.g. show only Smart bins and small-scale acceptors)

As a personal composter, I want to keep track of my composting activity.

As a personal composter, I want to have a user profile with a photo, an about me section, and an activity log. 

As a personal composter, I want to view and follow the user profiles of other composters. 

As a personal composter, I want to reach out to a compost acceptor and schedule a drop-off of my food scraps. 

As a personal composter, I want to get directions to my chosen composting site.

As a personal composter, I want to see the ratings of compost acceptors. 

As a personal composter, I want to rate my experience exchanging compost with an acceptor. 

As a personal composter, I want to find out where I can get free compost for my plants. 

As a small-scale compost acceptor, I want to be contacted by community members looking to dispose of their food scraps. 

As a small-scale compost acceptor, I want to see the ratings of composters that contact me. 

As a small-scale compost acceptor, I want to rate my experience exchanging compost with a composter. 

As a small-scale compost acceptor, I should be able to register as such and show myself on the map/list.

As a small-scale compost acceptor, I can specify the types and amount of items that I accept as compost.

As a small-scale compost acceptor, I should be able to list my capacity/availiabilty to accept.

As a small-scale compost acceptor, I can toggle myself between different status e.g. actively asking for compost or temporarily pause.

As a large-scale compost acceptor, I should be able to register my organization as such.

As a large-scale compost acceptor, there should be a 2C portol for me to contact composter with larger capacity.

# Epics

### Account Registration & Management

- Create an account using email and password
- Log in
- Log out
- Forgot username or password
- Update account profile
- Select composter or acceptor?
    - What if the person wants to do both? Use the same account but can create two different profiles

### Search and Browse

- Search which type of compost they have and tell them which compost can go to which bin nearest to them based on their current location or entered location
- Browse bin/drop-off nearby current location or entered location
- Able to click on the bin/pickup location and get more information
    - For Bin
        - How full it is
        - Recent comments posted about the bin
    - For Pickup
        - What day and time the pickup is scheduled
        - Recent comments posted about the pickup
- Able to click on the bin/pickup and choose to turn on/off notification about the bin/pickup location
- When the bin is selected to open them, direct the user to the appropriate app

### Host Donor Connection

- Chat function to connect host and donor
- Host should be able to post that one is collecting compost. The post should include the location, time, and the type of compost one is accepting
- Donor should be able to look at the post and contact the host for more info or schedule a time
- Maybe a map function to see in what location there are hosts collecting. Kind of like the bins map? If not at least be able to see the location of the host on google maps

### User Engagement

- Input the amount of compost they did
- Give streak based on input
- Be able to share with other social media apps
- Have educational videos about the compost