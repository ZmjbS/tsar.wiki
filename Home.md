# Roadmap

## Milestones for Release 1

[Event submission](https://github.com/ZmjbS/tsar/issues?milestone=1)
Creating events in the database.
**Done** --ZmjbS

[Event editing](https://github.com/ZmjbS/tsar/issues?milestone=4)
Modifying events.
**Done** --ZmjbS

[Event invitation responses](https://github.com/ZmjbS/tsar/issues?milestone=3)
User response to event invitations.
**Done** --ZmjbS

[Calendar works](https://github.com/ZmjbS/tsar/issues?milestone=2)
Calendar displays events and is browsable.
**Done** --ZmjbS

[Responsive layout](https://github.com/ZmjbS/tsar/issues?milestone=11)
Layout laid out with Bootstrap 2.0.
**Done** --ZmjbS

**[Realtime event attendance](https://github.com/ZmjbS/tsar/issues?milestone=13)**
In progress. --snjokall

**[Member login](https://github.com/ZmjbS/tsar/issues?milestone=5)**
<s>Started but inactive. At one point the idea was to connect this to Íslykill or ICE-SAR's database but little has budged on those fronts. As a last resort we'll just</s> manage login and logoff with the Django user system.

[Event tags](https://github.com/ZmjbS/tsar/issues?milestone=9)
**Done.** --ZmjbS

**[Release Candidate 1](https://github.com/ZmjbS/tsar/issues?milestone=17)**
A collection of various orphan enhancements and bugs that need to be squashed before the release.

## Features for later releases

**[Handle incorrect requests](https://github.com/ZmjbS/tsar/issues?milestone=20)**
Not started. Not critical, but **Very High** on the list of priorities. Might even try to get this into RC1.

**[Email support](https://github.com/ZmjbS/tsar/issues?milestone=14)**
Not started. **High** on the list of priorities. Shouldn't be too hard.

**[Event participant number restrictions](https://github.com/ZmjbS/tsar/issues?milestone=12&state=open)**
Not started (but partly implemented, though commented out, in models, views and templates). **High** on the list of priorities.

**[Logging](https://github.com/ZmjbS/tsar/milestones/Logging)**
Not started. **High** on the list of priorities. We want the system to be open enough so that anyone can create and modify events, but that makes logging a must. We need to be able to see who does what and be able to undo their mistakes.

**[Member invitation](https://github.com/ZmjbS/tsar/issues?milestone=6&state=open)**
Not started. **High** on the list of priorities. We can add members through the interface or via fixtures but this will make the signup significantly simpler.

**[Event geodata](https://github.com/ZmjbS/tsar/issues?milestone=10&state=open)**
Not started. **Moderately high** on the list of priorities.

**[Group statistics](https://github.com/ZmjbS/tsar/issues?milestone=8&state=open)**
Started. Concept put up and some work done on picking graphing software for bar charts. **Moderately high** on list of priorities as it's a useful tool for group managers.

**[[External authorisation server]]**
@iceoscara started working on this some time ago and had a server up. This feature hasn't since not gotten much attention. Not necessary and so **Low** on the list of priorities, but would be nice so that one can use the same user database for other services to authenticate against. Before moving to such a system, we'd have to make sure that the other services that we'd like to be able to use can also authenticate against it.

**[Abstract statistics generator](https://github.com/ZmjbS/tsar/issues?milestone=7&state=open)**
Not started. **Low** on the list of priorities (very useful but not necessary before there is data to analyse).
