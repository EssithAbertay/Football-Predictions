
# Football Predictions

**Technologies:** Python | Flask | SQLite | SQLAlchemy | Bootstrap

**Project Status:** Still in Development!

## **Introduction**

Over the past few years, I've been part of and organised several prediction games for different football and esports leagues. For these I've run them using Excel spreadsheets, and for the small number of users they worked relatively well, at first they would be great, but as the season or tournament would progress they would become increasingly difficult to maintain for a number of reasons, whether a formula would be overwritten, or a participant would enter late, something always came up that would end up with me manually entering every player's predictions into the system.
<p align="center" >
<img width="531" height="437" alt="image" src="https://github.com/user-attachments/assets/f5357e85-0f35-4b18-96c3-26fd633ffaf2"/>
</p>
For the World Cup in the summer of 2026, I decided enough was enough, with a significantly increased number of participants (25 people instead of the usual 4-8), I knew I would not be able to keep a spreadsheet robust enough and avoid manually entering well over a 1000 entries. So I decided to build a website with the key design challenge of making it easy for everyone to use, whether they were a tech obsessed 21 year old with too much time on their hands, or a 65 year old who complains when sent a link, both of these users had to be able to use it.  

## **Overview**

There are four models primarily used in the application
- User
- Game
- Prediction
- Team

The user model is used to store information about each user, such as their usernames, display names, and password hashes but also each user can have multiple predictions, with each prediction being associated with a single user and fixture, allowing for predictions to be stored individually, independently of the user record.

The game model stores information about each fixture to be played, referencing the home and away teams from the Team model, as well as what each team scored, when it was due to be played, and its current status (scheduled, postponed, completed). Each fixture also stores a reference to relevant predictions.

Within the predictions model the user that made the prediction, the predicted scores, and the points awarded is tracked. The predictions model contains a bidirectional ORM relationship to the fixture and the user who made the prediction, to make it easier to access that information. The model also has a unique constraint on `user_id` and `game_id` so that it isn't possible for a user to submit multiple predictions for the same game.

Finally the Teams model contains basic information about each team, their name, short version of the name, and the logo filename.

### Site Pages
### Index
<img width="830" height="620" alt="Screenshot 2027-01-01 125302" src="https://github.com/user-attachments/assets/02de4e1c-c0e7-4ee5-b61e-01f0d895b0ae" />

###  Leaderboard
<img width="799" height="491" alt="Screenshot 2027-01-01 125327" src="https://github.com/user-attachments/assets/028b13ce-d52b-4610-a619-d96c5fb0ab21" />


### Matches
<img width="811" height="626" alt="Screenshot 2027-01-01 125555" src="https://github.com/user-attachments/assets/ca561439-b236-43d0-8372-fd0976279402" />


### Profiles
<img width="820" height="584" alt="Screenshot 2027-01-01 125348" src="https://github.com/user-attachments/assets/b573a2cc-c8f6-42ce-a7a7-a05969ca72f5" />


### FAQ
<img width="803" height="427" alt="Screenshot 2027-01-01 125649" src="https://github.com/user-attachments/assets/eefeaf95-cfa5-47cd-9f1e-caec3478ae60" />


### User Functions
- Account registration + Logins
- Enter predictions for upcoming games
- View past predictions and results
- View predictions of other users
- View overall leaderboard of users
- View scoring breakdown of each game

### Admin Functions
- Enter teams
- Enter fixtures
- Edit fixtures
- Add results

### Scoring System

| Prediction Type | Points |
|---|---:|
| Correct Score | 5 |
| Correct Result | 2 |
| Correct Draw Prediction | 3 |
| **Non-Draw Prediction Bonuses** | |
| Correct Team Score | +1 |
| Correct Score Margin | +1 |

## **Development Process**

Coming into this project I had a little experience with web development already, building my own portfolio site myself, and I'm a competent enough programmer in general. So I didn't think that handling a larger webstack would be too much more difficult, turns out, it's harder than I thought, the way of building while similar is still quite different to games and so stumbling onto [Miguel Grinberg's Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world) was fantastic, Flask was a perfect option for this project as it massively simplifies building a python webapp.

I initially started development of this project during Christmas of 2025, in-between university semesters, and began following the tutorial to learn the basics of Flask, SQlite, and eventually, Bootstrap. By the end of the break it was certainly on the rough end, but users could login, predict games, and view results, and an admin could add games or results! Technically I was at a point where I could say, "Right, I'm done, that's good enough!" but in reality it was nowhere near done. It was at the end of the university year when I continued development, picking up where I left off, implementing more of the features that are present today, and using Bootstrap to make it much nicer to look at. Within a couple weeks the site was ready just in time for the World Cup in less than a week.

At the end of 2026 summer, I returned to major work on the site, preparing for the upcoming Scottish Premiership, changing the scoring system, how I stored teams, and adding admin functionality so that editing teams, fixtures, and calculating scores was significantly easier. While the number of users shrank back down from the high of 25 during the world cup to 8 for the SPFL, I was determined to improve the site for the remaining users and so that in 2028 it would be ready and improved for the European Championship.

## **Challenges**

Designing for mobile was a real challenge, it's something I hadn't properly considered before in previous projects, and even during this one I regularly had to remind myself to go back and fix something or other. Near end of my initial development I had an issue that I thought was super tricky to solve, games that hadn't happened yet are supposed to have users predictions hidden (so that they can't copy one another) but for some reason they were completely public on users profiles. Despite working as expected on the index and leaderboard pages, what made this even more perplexing was that it worked as intended on my development build, and I just couldn't get reproduce the error on my end! I spent hours staring at the same lines of code before I realised, I had only implemented the obscuring on large screens, such as the desktop I was using, but not on mobile, where my users were reporting the bug. I immediately shrunk the screen and lo and behold, there it was, the error, plain as day, sitting in full view. It took five minutes to solve from there, but the lesson I learned from it was much longer lasting, when designing for different screen sizes, check them!

## **Future Development**
I'm still regularly working on the site, particularly with the SPFL currently underway. But there are a number of features I've been slowly working to add or looking to add in the future
- API use for fixture and result information
- User profile customisation

## **Conclusion**
Working on the site has taught me a lot about designing and developing software with people in mind, before I would often build as if I was the only user, but when people start relying on the things I make it becomes untenable to act like that. I've had to learn to consider how other people will use what I make and take those considerations into account when working on updates or new features. Overall the lessons I've learned I hope to bring into my other projects, including ones that don't involve web dev, like my video game projects.


