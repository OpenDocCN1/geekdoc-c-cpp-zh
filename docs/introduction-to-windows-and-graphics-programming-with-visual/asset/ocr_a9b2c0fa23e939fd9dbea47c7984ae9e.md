lines 16–19 in the OnDraw function of Table 10.10 also follows the pattern of the FirstGesture project of Section 10.2.

Two of the remaining gesture functions used in this project are OnGestureTwoFingerTap and OnGesturePressAndTap. We use the press and tap gesture to start the simple animation. The two finger tap is used to reset the image to its starting point in the upper left corner of the window and to stop the animation (if it is running).

The code for OnGesturePressAndTap is shown in Table 10.13. It consists of a just a few important statements that will activate the animation. Line 06 sets the nose tip position to the place where the “press” touch took place. Line 07 sets timer number one to 500 milliseconds and line 08 updates the window resulting in the face movement to the pressed point. As the timer “ticks”, the OnTimer message handler is called and actually carries out the animation beginning at the new position. The OnTimer function used here is identical to that in Section 5.4 where we first discussed the SimpleAnimate project (Table 5.18).

Table 10.14 presents the code for OnGestureTwoFingerTap. The purpose of this function is to reset the image to the start point and remove zooming and rotation from the image. Exploring the function, we see that line 05 stops the animation by killing the timer and that lines 06

Table 10.14 Listing of OnGestureTwoFingerTap from TouchSimpleAnimateView.cpp

| Line | Code |
|------|------|
| 01 | /* This is a listing of OnGestureTwoFingerTap */ |
| 02 | BOOL CTouchSimpleAnimateView::OnGestureTwoFingerTap |
| 03 | (CPoint pCenter) |
| 04 | { |
| 05 | KillTimer(1); |
| 06 | m_ZoomMult = 1; |
| 07 | m_RotAngle = 0; |
| 08 | CTouchSimpleAnimateDoc* pDoc = GetDocument(); |
| 09 | pDoc->m_NoseTip.x = 100; |
| 10 | pDoc->m_NoseTip.y = 100; |
| 11 | pDoc->UpdateAllViews(NULL); |
| 12 | return TRUE; |
| 13 | } |