```
#define CENTER_VIEW(PARENT, VIEW) \
([CENTER_VIEW_H(PARENT, VIEW) ; CENTER_VIEW_V(PARENT, VIEW); })

// Align to parent
#define ALIGN_VIEW_LEFT(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeLeft \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeLeft \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_RIGHT(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeRight \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeRight \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_TOP(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute: NSLayoutAttributeTop \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeTop \
multiplier:1.0f constant:0.0f]]

#define ALIGN_VIEW_BOTTOM(PARENT, VIEW) \
[PARENT addConstraint: [NSLayoutConstraint \
constraintWithItem:VIEW attribute: NSLayoutAttributeBottom \
relatedBy:NSLayoutRelationEqual \
toItem:PARENT attribute:NSLayoutAttributeBottom \
multiplier:1.0f constant:0.0f]]

// Set Size
#define CONSTRAIN_WIDTH(VIEW, WIDTH) \
[VIEW addConstraint: [NSLayoutConstraint constraintWithItem:VIEW \
attribute:NSLayoutAttributeWidth \
relatedBy:NSLayoutRelationEqual toItem:nil \
attribute:NSLayoutAttributeNotAnAttribute \
multiplier:1.0f constant:WIDTH]]

#define CONSTRAIN_HEIGHT(VIEW, HEIGHT) \
[VIEW addConstraint: [NSLayoutConstraint constraintWithItem:VIEW \
attribute:NSLayoutAttributeHeight \
relatedBy:NSLayoutRelationEqual toItem:nil \
attribute:NSLayoutAttributeNotAnAttribute \
multiplier:1.0f constant:HEIGHT]]

#define CONSTRAIN_SIZE(VIEW, HEIGHT, WIDTH) \
[CONSTRAIN_WIDTH(VIEW, WIDTH) ; CONSTRAIN_HEIGHT(VIEW, HEIGHT);]
```