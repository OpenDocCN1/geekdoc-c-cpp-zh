
- **Initialize method**
- Initialize method, 8–9
- interfaces
  - application, Gestures Viewer, 128
  - evolution of, 149
  - See also NUI API, user interface
- fStable method, 80

### J

- jitters, and smoothing filter, 154–157
- joints
  - access, 39–40
  - browsing, 23
  - capturing tracked position, 90
  - display, 37
  - filter position to smooth, 156–157
  - head, 44
  - and skeleton tracking, 19–21
  - See also skeletons

### K

- keyboard, as user interface, 149
- KinectAudioSource class, properties, 18–19
- KinectRecorder class, 50–51
  - to aggregate recording classes, 54–57
  - with Gestures Viewer, 140
- KinectReplay class
  - to aggregate replay classes, 57, 63
  - with Gestures Viewer, 140–141
- KinectSensor.ColorStream Enabled(), for format and frame rate, 13
- Kinect space, converting to XNA 3D space, 197
- Kinects.StatusChanged method, 8–9
- Kinect Studio, 49–50
- Kinect for Windows SDK
  - architecture, 11–12
  - initializing and cleaning functionality, 8–9
  - recording session, 49–57
  - release, 3
  - replaying session, 49, 57–69
  - requirements, 5–6
  - sensor. See sensor
  - system for debugging. See record system, replay system
  - Toolkit, 6, 49, 86–87

### L

- learning machine
  - creating, 116–119
  - saving gesture templates in, 110
  - saving posture templates in, 121–123
- lightsaber
  - adding, 191–195
  - controlling, 195–198
  - on top of image, 185
  - video background with, 189–190
- linear gestures, detecting, 95–98
- LoDef profile, 188

### M

- magnetization, 173–184
- ManualBeamAngle properties, 18
- MapSkeletonPointToDepth method, 167–168
- MaxBeamAngle properties, 18
- MaxSoundSourceAngle properties, 19
- methods
  - for adding entries in gesture detection, 91–95
  - for detecting linear gestures, 96–98
  - for detecting specific postures, 102
  - See also individual names
- microphone
  - array, 3–4
  - beam angle, 46
  - See also audio stream
- Microsoft Windows. See Windows
- MinSmoothProperties properties, 19
- mouse
  - left click, 157–161
  - replacing, 168–173
  - user as, 149
  - using skeleton analysis to move pointer, 152–157
  - See also sensor, skeleton(s)
- MouseController class
  - adding magnetized controls, 173–176
  - to applying smoothing filter, 154–156
  - final version, 178–184
  - replacing, 168–173
- MouseImposter controller, 168–169
- MOUSEINPUT structure, 151
- movement
  - detecting as gesture, 89
  - determining, 76–79
  - See also gesture(s), positions, posture
- multistream source, sensor as, 11

### N

- natural user interface. See NUI API
- near mode, 16
- NoiseSuppression properties, 19
- Notifier class, 27–28
- NotTracked, 23
- NUI API, 11
  - and skeleton tracking, 19
  - skeleton data produced by, 37

### O

- objects, for Gesture Viewer, 131–132
- OnProgressionCompleted, 176–177
- OpenNextFrame method, 15
- OpenSkeletonFrame method, 38

### P

- ParallelCombinedGestureDetector class, 124–125
- path, center of, 107
- pattern matching, 103–104
  - main concept, 104
  - See also templates
- pixels
  - and depth, 14, 16–17
  - getting data from, 34
  - manipulating, 199
- Plot method, 40, 42–43
- polling, 13, 15
- PositionOnly, 23
- positions
  - adding and recording, 76–78
  - defined, 89
  - detecting, 121–123
  - tracking with magnetization, 176
  - using algorithm to define, 98–102
- PostureDetector class, 98–99
- postures
  - detecting with Gestures Viewer, 139
  - recording new, 141–142
- PresenceControl, 164–165
- ProcessFrame method, 139, 141
- Progression property, 170
- Project Natal, 3
- properties, KinectAudioSource class, 18–19
- PropertyChanged event, 29

### R

- Record command, 128
- RecordedPath class, 116–118
- record system
  - controlling with voice, 69–72
  - Gestures Viewer session, 139–141
  - recording session, 49–57
  - See also pattern matching, templates
- reference time, 51
- ReplayColorImageFrame class, 59
- Replay command, 128
- ReplayFrame, 58, 59
- ReplaySkeletonFrame class, 62–63
- replay system
  - aggregated, 63–69
  - color streams, 59–60
  - depth streams, 61–62
  - Gestures Viewer session, 139–141
  - skeleton streams, 62–63
- RGB, converting to, 30–32
- rotational angle, for gestures, 108–109

### S

- screen space, converting skeleton space to, 41–42
- seated mode, 21
- segment, defining length, 106–107
- SendInput, importing Win32 function, 150
- sensor, 3–4
  - connecting application to, 188–189
  - connection angle, 138
  - controlling mouse pointer with, 149–152
  - creating application for, 163–184
  - detecting presence, 133
  - inner architecture, 4
  - jitter. See smoothing filter
  - limits, 4–5
  - as multistream source, 11
  - setting up correctly, 27
  - tracking skeletons, 22
  - and user's focused attention, 83
- SerialCombinedGestureDetector class, 125–126
- session, recording
  - and playing, 49–69
  - and replaying, 139–141
- SetHandPosition method, 156–157
  - complex, 174–176
  - updating, 172–173
- shader effect, 198–199

### shapes

- shapes. See WPF shapes
- skeleton(s)
  - browsing, 22–24
  - convert to screen space, 41–42
  - detecting eye position, 86–88
  - determining stability, 75–79
  - displacement speed, 79–82
  - global orientation, 82–83
  - graphic feedback for sensor tracking, 167–168
  - hand depth, 36
  - as mouse, 149
  - tracking, 19–24
  - 20 contours, 19–20
  - See also hand movements, joints
- skeleton display manager, 37–45
- SkeletonDisplayManager class, 37
- SkeletonFrame, constant, 99
- SkeletonFrameReady event, 165–166
- skeleton frame, recording, 53–54
- skeleton objects, array, 53
- SkeletonRecorder, 50
- skeleton stream, controlling position and orientation with, 195–197
- skeleton stream, using analysis to move mouse pointer, 152–157
- skeleton tracking, and depth display, 32
- smoothing filter, 154–157, 163–164
- sound source angle, 46
- SoundSourceAngleConfidence properties, 19
- SoundSourceAngle properties, 19
- SpeechRecognitionEngine class, 69–70
- speed, displacement, 79–82
- SpriteBatch object, 189
- Stability
  - list, 129
  - skeleton, 75–79
- standard mode, 16
- Start method, 65
- Stop method, 57–58
- streams
  - accessing with polling, 13, 15
  - audio, 17–19, 46–47
  - multiple, 11
  - skeleton, controlling saber with, 195–197
  - video, 12–13
- streams, color, 42
  - managing display, 27–32
  - recording, 51–52
  - replaying, 59–60
- streams, depth, 14–17, 42
  - managing display, 32–36
  - recording, 52
  - replaying, 61–62

### T

- TemplatedGestureDetector class, 119–121, 135–136
- TemplatedPostureDetector, initializing, 135–136
- templates
  - filling learning machine with, 119
  - pattern matching gestures, 103–119
  - posture, 121–123
  - saving. See learning machine, saving in
- Texture2D object, 189
- time interval, and progress bar, 168–169
- TimeStamp, 57
- toolkit, Kinect Studio, 6
  - as companion to Kinect for Windows SDK, 49
  - to detect eye position, 86–87
- Tools class
  - adding methods, 37–38, 41
  - creating, 22
  - for recording skeleton frames, 53
- Tools.Convert method, 152–153
- Trace method, 40, 42–43
- Tracked, 23
- trackingID, 78–79
- TrackingState, 23

### U

- Update method, 29, 188, 190
- USB/power cable, need for, 3
- user interface
  - adapting, 152–161
  - creating specifically for Kinect, 163
  - Gestures Viewer, 127, 129–131
  - prior to mouse, 149
- user. See skeleton(s)

### V

- Vector3, 76
- vertex
  - lightsaber, 191–192
  - shader, 199
  - See also 3D
- VertexPositionColor class, 191–192
- video background
  - adding, 189–190
  - creating lightsaber on top, 191–195
- video stream, 12–13
- Viewbox, 131
- View Depth/View Color button, 137
- visual feedback
  - beam angle, 46
  - for sensor tracking, 164–168
- Visual Studio projects list, 7
- voice command
  - controlling record system with, 69–72
  - Gesture Viewer, 143
- VoiceCommander class, 69–72, 143

### W

- Wheatley, Patrick O., 110
- Windows
  - integrating sensor within, 11–12
  - See also Kinect for Windows SDK
- Windows Game Application, beginning, 186–187
- Windows Presentation Foundation (WPF) 4.0
  - creating shapes, 37, 43–44
  - as default environment, 27
- Windows versions, compatibility with Kinect SDK, 12
- WriteableBitmap, 27, 29

### X

- XAML
  - adding behavior for easy integration, 177–184
  - adding page, 46
- Xbox 360 sensor, for developing, 6
- XNA
  - creating project, 186–188
  - shader effect, 198–199
  - summarizing code, 194
  - 3D, converting from Kinect, 197

### Y

- YUV format, and color display manager, 30–32
