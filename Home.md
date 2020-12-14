Welcome to the Tracker wiki!
Dependencies: Qt, opencv

Run: tracker\release\tracker.exe

Using scenarios:

  For use web camera:
    1) Select camera number (0 - is default web camera)
    2) Click 'Run camera' button

  For use video file:
    1) Click 'Run video'
    2) Select video

  The video should start.

  To start tracking select object using the mouse:
    1) Push down the left mouse button on the object corner
    2) Move mouse for select object
    3) Push up the mouse button


Press ' ' for pause/start video.
Press 'Esc' for exit
Press 'r' for reset tracking and select a new object.

Tracker contains in trackerCore/ folder. Another sourses using for GUI, right frame generation, time counting...

Tracker api - trackerCore/trackerAPI. API description added in comments.

Check further details on [ Video surveillance as a service system](https://camdog.ai) (Video surveillance as a service system)