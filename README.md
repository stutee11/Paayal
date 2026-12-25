# Paayal
PAYAL
A horror-themed multiplayer party game
LightHouse × Serverpod --- Challenge 01: Here, Together
PAYAL is a working name for the project.

Overview
PAYAL is a multiplayer game where one person hosts a room and friends
join using a QR code or short room code. Players answer seven
horror-themed prompts in secret. Rarer answers earn more points, while
matching answers earn half the points.

The group's combined score determines whether the chudail is kept away.
A fresh set of prompts, called a Night, unlocks every day at 12:00
a.m. India time.
How the Game Works
1. A host creates a room.
2. Friends join through the room's QR code or short code.
3. The host starts the game.
4. Players answer seven prompts privately.
5. Each round has a 20-second timer.
6. Answers are locked and then revealed.
7. Points are calculated and added to the group total.
8. The results show individual scores, group progress, and survival
   streaks.
Scoring
  Answer rarity tier     Points
  Whisper                    10
Shiver                     40
Haunting                   70
Forbidden                 100
Silence                     0

Matching answers receive half the points. The group's total score is
used to keep the chudail away.
Results and Visualisations
The results experience is planned to include:
- Where You Stand: A graveyard-style histogram of the night's
  scores, highlighting the player's score and showing the percentage
  of players who scored above them.
- Group Leaderboard: Candle visualisations, with candle height
  representing each player's score.
- Round by Round: A heartbeat line comparing the group's score
  with the chudail's approach.
- Your Answers: A breakdown of answers across the rarity tiers.
- Streak: A calendar showing nights survived.
Technology Stack
- Languages and UI: Dart, Flutter
- State management: Riverpod
- Backend: Serverpod
- Database: PostgreSQL
- Charts: fl_chart
- QR codes: qr_flutter
- Animations and effects: flutter_animate, audioplayers,
  vibration
- Answer checking: Edit distance in Dart and an LLM API (such as
  Claude or Gemini)
- Infrastructure: Serverpod Cloud
- Version control: Git and GitHub
Security: API keys and passwords must not be committed to source
code or Git. Store secrets using the appropriate cloud password/secret
configuration.
Team Responsibilities
The work is divided into five areas:
  Team member             Responsibility          Main work
  Person 1                Rooms and database      Serverpod models and
endpoints, PostgreSQL,
migrations, room
creation/join/leave,
host-only start rules,
and ended-room cleanup

  Person 2                Live game and scoring   Round flow, 20-second
server timer, answer
locking and reveal,
scoring, group total,
leaderboard, reconnect,
and late join

  Person 3                Content, answer         Daily prompt
checking, and charts    generation, accepted
answers and rarity
tiers, human review,
backup Nights, answer
normalisation, typo
suggestions, LLM
checks, and result
charts

  Person 4                Screens                 Lobby, play, reveal,
results layout, QR
display, timer,
autocorrect
confirmation, and
loading/empty/error
states
Person 5                Horror, testing, and    Atmosphere, animations,
demo                    sound, vibration, death
scene, safety options,
real-device testing,
deployment, and demo
Suggested Build Order
The team plan recommends building in this sequence:
1. Rooms and database models
2. Live round flow
3. Scoring
4. Daily Night and prompts
5. Results charts
6. Horror effects and visual polish
Person 1 starts first because the other workstreams depend on shared
models and room functionality. Person 1 also adds the Night and prompt
models needed by Person 3.
Collaboration Guidelines
- Agree on model names and endpoint names before implementation.
- Person 1 manages database migrations to reduce conflicts.
- Merge and test on two phones after each major step.
- Never edit generated code by hand.
- Use fake/sample data where a workstream is waiting for backend
  dependencies.
Dependency Summary
  Team member             Depends on              Can start with
  Person 1                No one; needs agreed    Models and room
model names             endpoints

  Person 2                Persons 1 and 3         A sample prompt written
in code

  Person 3                Persons 1 and 2         Prompts, answer lists,
autocorrect, and charts
with fake data

  Person 4                Persons 1, 2, and 3     Screens with fake data
Person 5                Persons 2 and 4 for     Art, sounds, and the
effects; everyone for   death scene
the demo
Horror Experience and Safety
The planned atmosphere includes candlelight, anklets, heartbeat sounds,
and chudail artwork. The death scene may use silence, a lunge, a scream,
blood, and claw marks.

The experience should also include:
- A warning screen
- Mute and reduced-gore options
- No strobing effects
Testing and Delivery
The team plan calls for:
- Testing on real phones
- Deployment to Serverpod Cloud
- A three-minute project demo
- A GitHub repository link
Project Status and Contributions
This README describes the project plan and intended responsibilities.
Update it as implementation progresses, and add the repository-specific
setup instructions, screenshots, demo link, and contribution details
when those are available.
