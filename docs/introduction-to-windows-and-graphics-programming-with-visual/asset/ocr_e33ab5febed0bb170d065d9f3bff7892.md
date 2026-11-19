# Table 10.7 Listing of OnGestureTwoFingerTap from GestureDetailsView.cpp

| 01 | /* This is the listing of OnGestureTwoFingerTap */ |
| 02 | BOOL CGestureDetailsView::OnGestureTwoFingerTap(CPoint ptCenter) |
| 03 | { |
| 04 | m_Message1.Format(L"Two Finger Tap, here are the argument values:"); |
| 05 | m_Message2.Format(L"ptCenter.x ptCenter.y:"); |
| 06 | m_Message3.Format(L"%d %d", ptCenter.x, ptCenter.y); |
| 07 | RedrawWindow(); |
| 08 | return TRUE; |
| 09 | } |

between the two fingers. The function executes only once as a tap is received and, as expected, the results of the tap are controlled by the code placed in the function OnGestureTwoFingerTap. Table 10.7 shows the function as coded for this example of GestureDetails. In this case, the function creates three messages to be written by OnDraw. Lines 04–06 fill the CString member variables. The variable m_Message indicates that the tap was received. Then m_Message2 provides a label for the tap coordinates of ptCenter (in pixels) contained in m_Message3. Line 07 redraws the window and line 08 returns true after execution. Of course, in a real program, this function would do something useful, typically applying the value of the ptCenter coordinates.

The OnGestureTwoFingerTap function is a gesture function which executes only once for the tap event. When the tap is received, it is triggered and its code is followed. This is also the process for the function OnGesturePressAndTap which executes when a finger is pressing on the screen and a second finger performs a tap. This executes only once for the event and makes the coordinates of the pressed point available (ptPress) as well as the distance from the pressed point. In this example we simply create messages to display that information but, normally the data would be available for program functionality.

The other gesture functions OnGestureZoom, OnGestureRotate and OnGesturePan all result from a touch behavior that is not a single event but has some aspect of continuity to it. These functions do not just execute a single time but continue to execute as long as the gesture