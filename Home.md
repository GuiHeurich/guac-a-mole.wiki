# Guac-a-mole

Welcome to the guac-a-mole wiki!<br>
Below is a record of our processes and learning throughout the 2 week guac-a-mole project.

#### <a name="week1Monday">Week 1 - Monday</a> 
### Morning:

We spent the morning generated ideas and narrowing down what game we wanted to create. Everyone's individual learning goals where listed and commonalities noted:
<br>
**Interactive** - consideration of the user experience<br>
**Mobile** - developing for Android<br>
**Room for learning expansion** - base elements able to be swapped out, e.g computer controlled for machine learning or hard coding for procedural/random generation<br>
**Room for feature expansion** - the idea can logically be bulked out if desired<br>

The following daily schedule was also decided in order to ensure a good flow of knowledge and communication:

**Timetable:**

| Time          | Designation   | 
| :-----------: | :------------:| 
| 10:00         | Standup       | 
| 12:30 - 13:30 | Lunch break   |   
| 13:30         | Standup       |    
| 16:45         | Retrospective | 

### Afternoon check-in & reflection:

By the afternoon we had four solid ideas remaining. Our choice was finalised by weighing up the pros and cons of each idea; considerations such as scalability, originality, achievability. After settling on 'whack-a-mole' we outlined the minimum viable product and modelled what it would look like, noting some stretch features along the way:<br>

| M.V.P          |
| --- |
| 1. A mole appears        |
| 2. You can whack it        |
| 3. You get points        |
| 4. You get 3 lives        |

(Possible Add-ons)
1. Miss(clicking the wrong thing) clicking loses life
2. Power -ups
3. Difficulty setting
4. Store to buy extras
5. Leaderboards
6. Scalable difficulty
7. Mole is AI

We spent the remainder of the time looking into the best tools for the job and landed on the Unity engine which is written in C#. Points to tackle for tomorrow:

1. How do we test our code?
2. Github collaborations test with Unity
3. researching CI and CD
4. User stories / Readme


---

#### <a name="week1Tuesday">Week 1 - Tuesday</a> 
#### Morning:

After a quick recap we set out distributed 

Setup the project repo
add a Readme
Turn our MVP specifications into User stories
diagram logic flow, classes, mechanics, screen visuals

led us to the conclusion we needed to gain some familiarity with Unity and it's structure.

how to do tests?
source control - github collaborations with Unity
Atom or IDE (Visual Studio)

[Diagram][Diagram2]

* Turn project specifications into actionable user stories 

#### Afternoon:

* Selected Trello as our task manager and added these to the ticketing system
* Setup the Unity project

#### Reflections:
* Investigate CI tools
* Investigate CD tools
---

#### <a name="week1Wednesday">Week 1 - Wednesday</a> 
#### Morning:

We had a quick stand-up to discuss the tasks for the day.
We agreed that we are running a bit low on time to get an MVP by the end of the day. Although we were advancing on the Unity Test Runner, we decided to park it for the moment and spike the MVP today. We also decided to start by mobbing during the morning. 

We agreed to have a Retro at 4pm. 

#### Afternoon check-in:

Decided to keep working on the MVP's remaining user stories by:
- having a background object that decreases life if clicked;
- notifies the user with a message if game over;

If time, work on MVP's nice to haves:
- mole moves up and down;
- another mole appears;

We also discussed that it's hard to know, sometimes, what Unity is doing under the hood. What kinds/types of functions does it creates when a new sprite is created? What C# is it running?
Since this is something that other groups are also facing with other technologies, it might be a good idea to discuss this as a cohort. 

#### Retro

😄 MVP!!!, and extras: mole respawns
😄 Teamwork: stand-ups and check-ins; good communication
😄 Mobbing
😄 Increased familiarity with Unity and C#

😢 Unity bugs
😢 Unity re-start project problems

❓ Testing with Unity Test Runner
❓ Unity under the roof: what C# does it create by itself for each sprite, scene, etc?

---
#### <a name="week1Thursday">Week 1 - Thursday</a> 

#### Stand-up

We are ready to give tickets. We need to estimate things on Trello. 

##### Long-term plan(i.e. until Wednesday afternoon):

- What do we want as our final product?

MOLES
1. Multiple moles
2. Mole moves
3. Moles pop-up randomly

EFFECTS
1. Sound
2. Better(ish) graphics (lives are hearts not red squares)

GAME PLAY
1. User can play again after Game Over

##### Breaking the Long-Term Plan into 2-day Sprints

First Sprint(Today and Tomorrow):

Work on best practices
1. Run at least one comprehensive unit test
2. Decide on and make CI work
3. Deploy once

Work on the moles
1. Mole moves
2. Multiple mole moves

Second Sprint (Monday and Tuesday - Week 2)
1. Sound effect
2. Replay
3. Randomness

Third Sprint (Wednesday)
1. graphics

#### Afternoon Check-in
Status of current Sprint:
- Mole teleports but doesn't do it smoothly
- Unit test passing

Todo today:
- Get mole to move smoothly
- Decide and implement CI platform

---
#### <a name="week1Friday">Week 1 - Friday</a> 

#### Afternoon Check-in

- No new tests yet, but getting there with C#
(We need to write more tests; CI still parked)
- Added features in the morning:
1. Multiple moles
2. Spawning time
3. Exported as a package, but app not running on my phone
-- Need to see how to properly export from unity
-- Make it work on the simulator --> android studio
- If deploy goes well, then we should start working on the re-play (play again feature)



---

## <a name="week2Monday">Week 2 - Monday</a> 

### Morning Standup:

Discussed what needed to be done for the day which ended up being:

* Look into how to use CI with Unity (Travis CI)
* Look into adding Difficulty (game gets harder as time passes)
  * Speed
  * Randomness
* Solve bugs
  * Holding "Play Again" would make you loose a life
  * Mole death sound would only play on respawn
* Release version 0.3 + rename to **Guac-a-mole**


### Midday Checkin:

Talked about todays progress and what we need to do.

* New graphics merged
* Sound ready to merge
*Travis CI not working (still researching + trying to implement)
* Started work on pause button

**TO DO:**
* Fix bugs
* Update wiki + readme

### Retro:

Discussed the day and how/if we should implement Travis CI.

**What went well**

* Pause button working
* Fixed loosing life on clicking 'Play Again' bug
* Merged sound + graphics branches

**In progress**

* Working on sound bug
* Working on implementing Travis CI + looking at other forms of CI

**Look into**

* Why original version of pause button didnt work

## <a name="week2Tuesday">Week 2 - Tuesday</a> 

---

#### Useful links + problem solutions

### How to ... :

<br>**pause the game in case of game over**<br>

https://docs.unity3d.com/ScriptReference/Time-timeScale.html


<br>**Fix frozen time bug (Malfunctioning Invoke or Coroutine)**<br>

1. Tightening the loop. Featured tested each line of the script to ensure I knew the behaviour and concluded exactly which line was not behaving as intended:
```c#
  Invoke("CreateMole", 2f);
```
2. The official docs confirmed that this method had been written correctly, so there had to be another reason that is was not working.

3. The cause was that time was not flowing due to code in another script and so the delay 2 seconds never concluded. More useful details as to why can be found in this thread:
<br>https://answers.unity.com/questions/827164/invoke-not-working-from-start.html


<br>**Handle overlapping colliders**<br>

Sprite layers and order have no effect on the physical presence of an object!
<br>https://answers.unity.com/questions/598492/how-do-you-set-an-order-for-2d-colliders-that-over.html

```c#


```








