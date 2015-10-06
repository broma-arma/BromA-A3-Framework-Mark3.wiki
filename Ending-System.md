All good things must come to an end, and of course, so does your own mission. Having a session ending abruptly and without any flavor can leave a bad taste in your players, especially after a long play-through with lots of investment. In order to tackle that, the Framework includes an interesting and intuitive Ending System, which includes settings and an ending screen.

_Keep in mind that the ending system is very self-sufficient and doesn't any changes to function._

## Endings List

Let's take a look at the default endings included at:

    \mission\settings\endings.sqf

At first, we will find the Victory ending, the default ending which will happen whenever the regular player side manages to finish a mission.

    case "victory": 
    {
        _winningSides = [side_a_side];
        _losingSides = [side_b_side, side_c_side];
        _showStats = true;
        _title = "Mission completed!";
        _reason = "%1 have completed all their objectives!";
        _endNumber = 1;
    }; 

Let's break this down.

* **"case victory"** refers to the name of the ending which will be referred later, in this case, _"victory"_.
* **_winningSides** contains the sides which won the mission.
* **_losing Sides** contains those who didn't.
* **_showStats** will determine if mission status will be shown in the ending screen.
* **_title** the ending screen title.
* **_reason** a sort of sub-title, which supports a few cool tricks. _"%1"_ will be changed into the winner faction name, _"%2"_ the loser faction, and _"%3"_ into the victory margin, if you're playing a TvT.
* **_endNumber** refers to your ending number, see _\missions\objective\debriefing.sqf_.

## Ending Screen

Now that the mission is over, let's head over to the file where everything will be displayed nice and properly:

    framework\engine\functions\engine\ending\fn_endingScreen.sqf

This is where the screen will be called, and although admittedly cryptic, the most important part lies in line 60, where the final screen is called. Simply read line 74 and you may easily figure out which values are being displayed.