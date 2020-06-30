# Week 1 - research

## Assess current situation
In order to start our project, we would have to identify issues with the current ticketflow, which is what we did starting in week 1.

The current ticketflow for the Rijksmuseum is not accessible for everyone. Screenreader and keyboard navigation isn't optimal and in some cases not possible. Our goal during this project was to allow everyone to order a ticket for their museum visit.

Some of the key issues and things we will tackle during our project:

* To many actions per screen
* Flow doesn't work (well) with keyboard navigation
* Too much information per screen
* Datepicker is cumbersome

## Competition analysis
After assessing the current situation we started a competition analysis, which means we looked at what competing websites we're doing in regard to the ticketflow. Using this technique we are able to identify do's and dont's we will be able to apply in our own project. Under this paragraphy you will find some examples of our competition analysis.


### Stedelijk museum
![Stedelijk museum](https://user-images.githubusercontent.com/43336468/82891193-9f2c4c00-9f4d-11ea-84fd-36fc8d83232d.png)

Stedelijk tries to convey a more minimalist approach to the ticket flow, which just ends up being terrible to people using a screen reader, by showing way too many options. Imagine having to go through this..

### Walibi
![Walibi](https://user-images.githubusercontent.com/43336468/82891190-9dfb1f00-9f4d-11ea-899e-2f0ab73a5890.png)

We found the way Walibi seperates actions into different pages really inspiring, especially since this is one of the things we found troubling in the current ticketflow. This method keeps more inline with the "one primary action per screen" principle. The thing we didn't like is the fact that the page contains multiple calls to action. So although the cognitive load is reduces by lessening the actions per screen, the screen still feels a bit cluttered. 

Walibi also seperates regular tickets and subscription holders ticket selection, which reduces the amount of options presented to the user at the same time, also a good thing!


### Disney
![Disney](https://user-images.githubusercontent.com/43336468/82891192-9f2c4c00-9f4d-11ea-9fc1-48e1bc21db94.png)

Disney uses a lot of color to convey information. This could be quite efficient at transferring information to the user, but just ends up being cluttered and awfull for people using a screen reader. We think they could have done a lot better here.


### Efteling
![Efteling](https://user-images.githubusercontent.com/43336468/82891194-9fc4e280-9f4d-11ea-8628-267156e6b1c6.png)

The Efteling uses a logical flow by allowing the user to select the amount of tickets first and then the date on which they wish to visit. Because these are displayed on the same page they allow for easy adjustment if a date/ticket combination isn't available but comes with the downside that it doesn't adhere to the "one primary action per screen" principle. 

They also use a nice example of progessive disclosure, showing the times once you select a date and only allowing you to select tickets for <4 year olds when you have selected adult tickets!

# week 2 - first working prototype
Using our wireframes and the feedback provided by our employer Q42, we set off and built the first working prototype of our ticketflow. During this time we set up how the different screens are arranged and created a basic style template. 

Our first flow
![flow](https://user-images.githubusercontent.com/43436118/86116874-6e03e600-bace-11ea-9b36-85376546c6a1.PNG)
As you can see, we tried to seperate the datepicker into different screens, which we ended up removing because it resulted in too many pages and unnecesary actions.

![iteratie-leeftijd](https://user-images.githubusercontent.com/43436118/86116901-76f4b780-bace-11ea-89ec-fe8daf8e340b.PNG)
We tried out filtering ticket options based on age, but ended up scrapping this because there would be too many exceptions.


Our first homescreen using the styling we had set up.
![first homescreen](https://user-images.githubusercontent.com/43336468/82735265-a7ec0a80-9d20-11ea-988b-e10be4c1fec8.png)

# Week 3 - Expanding on the foundations
During the third week i spent most of my time expanding on what we already had, while Lars was working on his version of an accessible datepicker. 

One of the ways i expanded on what we already had was adding the w3 accessible datepicker
![picker](https://user-images.githubusercontent.com/43436118/86117859-123a5c80-bad0-11ea-8b89-49c969ad9d64.PNG)

Adding the w3 accessible datepicker was a huge step forward for us, we figured if something good already exists, why try to reinvent the wheel. The reason this datepicker works so well is that it is fully useable with a keyboard, features excellent roll-over and skip to next/previous month/year buttons. It also features Aria labels to aid screen-reader users. This will not be our only datepicker input though, as you will see further on in the project.

During this time i also experimented with autofocussing the user onto a certain part in the page, usually the next step in the flow. Although Q42 wasn't that excited, because they found it too confusing and lacking in context. my teacher Vasillis found it to be quite an interesting idea and convinced me to keep it in for testing.

Our flow also evolved during this week, to something more alike to what we ended up with. We removed our age selector, put the datepicker on one screen and split up the ticket selection for regular and discounted tickets.

# Week 4 - The big ticket

