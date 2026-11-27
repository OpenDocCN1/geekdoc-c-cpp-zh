```
{\ntheta = -theta; // negate theta if y-cmpt of u < 0, since acos\nresult is an element from [0,pi] radians ONLY (non-neg).\n}\n// Global position vecs of arrowhead triangle vertices\nA.x = head.x + long(cos(theta)*(-(h+d)) - sin(theta)*(-length*0.5) );\nA.y = head.y + long(sin(theta)*(-(h+d)) + cos(theta)*(-length*0.5) );\nB.x = head.x;\nB.y = head.y;\nC.x = head.x + long(cos(theta)*(-(h+d)) - sin(theta)*(length*0.5) );\nC.y = head.y + long(sin(theta)*(-(h+d)) + cos(theta)*(length*0.5) );\n// -- EXTRACT PEN COLOR FROM PEN\nCPen *pen = pDC->GetCurrentPen();\nEXTLOGPEN elPen;\nlpen->GetExtLogPen(&elPen);\npenColor = elPen.elpColor;\n// Draw arrowhead\npDC->MoveTo(A);\npDC->LineTo(B);\npDC->LineTo(C);\npDC->LineTo(A);
```

![](bbox=[0.182, 0.432, 0.818, 0.632])

![](bbox=[0.182, 0.652, 0.818, 0.862])

FIGURE 18.3 Validation of a model: (a) prior to validating the disconnected model and (b) upon validating the model showing disconnected block ports and connections in a lighter shade (red, when running the program), and connected connections in black.