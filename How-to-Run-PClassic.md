This page is meant to serve as a manual for how to run PClassic.

## Timeline
This timeline gives an overview of things to do. It's a little on the idealist side of how things generally work out, but attempting to follow to this timeline will work with some slip room.

#### 3+ months
- Decide date
- Update website with interest form
- Send out an early wave of emails
- Talk to potential sponsors
- Think about expanding reach, finding more schools to contact, etc
- Hit up engineering people to get space reserved
- Recruit people for organizing team, if necessary (do this at least once a year)
- Decide a problem theme & start coming up with problem ideas

#### 2 months
- Open registration for schools, send email
- Find people to give tech talks
- Start getting serious about problemwriting, start weekly meetings (if not already)
- Contact CETS to get a guest wifi code and guest computer logins
- Set up meeting with EOS to go over logistics and get table rentals, power cords, etc sorted

#### 1 month
- Recruit DP/CIS community minions to help out on the day of
- Find someone to take pictures on the day of
- Set up/test submission system
- Order trophies (Spike's)
- Order tshirts (BellyAcres)
- Start writing solutions to problems

#### 2 weeks 
- Send another reminder email and then close registration
- Have first draft of all problems written up, continue revising
- Focus hard on writing solutions of all problems
- Get ahold of Laura for the pizza order (as per Dining Philosophers protocol)

#### 1 week
- Have all problems written and finalized
- Run test-solving session to validate questions and get feedback
- Go buy snacks for concessions (BJs)
- Call Dunkin Donuts and tell them we'll need a bunch of donuts
- Pick up trophies

#### 3 days
- Finish all problem solutions
- Final revisions of problems
- Final setup of submission system
- Make day-of info sheet

#### Day/Night before
- Print problems and day-of info sheets
- Print some extra waivers - a few people always show up without them
- Work party in 612/Raisler/etc
- Build check-in spreadsheet from registrations
- Bring all physical things to engineering
- Pick up power cords from Kilian/facilities
- Set up power cords, tape them down
- Set up tables for checkin, tshirt sales, etc
- Package final downloads - stubs/sample test data/problem document

#### Morning of
- Get donuts from Dunkin (go in ahead of time and tell them you need a bunch then go pick them up later)
- Hang signs (like on poles and outside walls and stuff) to direct people toward the entrance
- Start manning the registration and t-shirt/concessions sales tables

#### Afterwards
- Send followup email to attending coaches/chaperones
    - Solutions and test cases
    - Feedback form
    - Get emails for Dropbox space. Maybe try to do this in person at the contest instead.
- Have a postmortem meeting
- Think about/plan team for next semester, transitioning and adding team members when necessary

## Random Notes
Make sure to have someone take pictures; someone who has a nice camera and knows what they're doing with it is ideal. Clara did this in Fall 2013 and we got some really nice pictures out of it, and I kind of wish we had that in the spring.

Have a space where organizers/judges can work without people approaching them with questions; we've attempted this with two rows of tables, but might consider an even stronger divide or getting Towne 108 or something.

Have some sort of day-of communication line; Groupme and FB chat have been used for this.

Trophy text goes like this:

```
    FIRST PLACE TEAM
    Philadelphia Classic, November 16 2013
    University of Pennsylvania
```

## Budget
The DP budget generally covers the minimum necessary expenses, which have included:

- Table/chairs rental (~$10/team)
- Lunch (usually pizza, ~$12/team)
- Donuts for breakfast (~$100)
- Bottled water (~$50)
- Trophies (~$100-150)
- Snacks ($180 worth was just right for 350 people)
- Shirts ($7-7.50/each, sell them for $10 to hopefully recover money)
- DigitalOcean box + domain ($5/month + ~$10/yr)

Spending money on unnecessary things like fancy prizes, free shirts, etc will require finding someone to sponsor. See sponsors/prizes for more.

## Talks
We have tech talks before the competition starts. We've been running two simultaneously to give students a choice (one in Heilmeier, one in Wu & Chen). Past talks have been:

- Fall 2013: Clara Wu on building a personal website, Vivian Huang on Android
- Spring 2014: Rajiv Gandhi on algorithms, Ian Sibner on JS
- Fall 2014: Rajiv Gandhi on algorithms, Microsoft dev rep on butt tech
- Spring 2015: Rajiv Gandhi on algorithms, Ishaan Gulrajani on artificial intelligence

The purpose of these talks is two-fold:

- To give an accessible and interesting introduction, overview, or demonstration of the topic
- To provide the students with some takeaway or starting point from which they can, if so inclined, explore the topic further on their own.

Potential speakers:

- People who give good DP tech talks
- Ian Sibner
- Rajiv Gandhi
- Nadia Heninger
- Various professors

Potential topics:

- Python crash course
- Project Euler crash course
- Crypto/security stuff

Some topics have an ideal speaker (i.e. crypto/security and Prof. Heninger) but others are more general. We don't have to focus on any topic in particular; just maintain variety and purpose.

## Day-of schedule

We have the rules/info/schedule document on the website, and then we have a day-of infosheet we hand out during checkin. Refer to documents on Google Drive for that one.

- TODO: put past day of schedule here

## Submission system
We used PC^2 for a while, then it got old, so we abandoned it in favor of [UCPCCC](https://github.com/boxysean/ucpccc) halfway through PClassic 2014s. Then we abandoned it for our own system, Bruce, which debuted at PClassic 2014f. Details for setting that up will eventually go here.

## Sponsors/Prizes
Dropbox has sort-of-sponsored by giving out space to the winning teams for the past couple years. This nice to have, but it might be nice to have something more, probably focused first on making t-shirts free and then on having more substantial prizes.

It's a bit harder to pitch sponsoring PClassic to companies than it is to pitch hackathon sponsorship, but HMMT and highschool hackathons have pulled it off so I think we just need to be persistent. We can try for either in-kind hardware donations or for monetary sponsorship. Our main selling points generally include:

- TODO: selling points

We can look into... TODO: other sponsor options

## Keys/access/assets
- PClassic.org is registered to Lewis.
- Webserver is a DO instance on Lewis's account. Need to migrate away from this eventually.
- The website contents live in the same repo as this document
- We have a shared dropbox folder for getting the problem distributions ready
- We have a shared google docs folder for like everything
- pclassic@gmail.com currently forwards to Lewis & Nate, a login for it exists

## Potential improvements
- Free tshirts
- Prizes other than dropbox space and trophies
- Lunch other than pizza
- A nicer map of engineering (not hand-drawn by Lewis)
- Physical feedback forms for teams to hand in at the end of the day
- Having Towne 108
- Streamlining the "it doesn't work how did our code fail help us" feedback loop
    - Idea: have a submission site that does show actual output but only on provided test cases
- Get people to give testimonies/quotes to put on the website about how awesome the event is
    - We did ask for this on recent feedback forms, should maybe make a page on the website for it
- Meyerson B1 for kickoff/awards if numbers will make Heilmeier tight