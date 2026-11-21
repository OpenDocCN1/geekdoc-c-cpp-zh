```
01 <ion-view view-title="My Run / My Ride">
02 <ion-content class="padding">
03 <div class="item item-body" ng-controller="CalculateCtrl">
04 <h1>Track My Pace</h1>
05 
06 <!-- user input form -->
07 <div class="list">
08 <label class="item item-input item-stacked-label">
09 <span class="input-label">Distance</span>
10 <input type="text" placeholder="miles" ng-model="entry.distance">
11 </label>
12 <label class="item item-input item-stacked-label">
13 <span class="input-label">Time</span>
14 <input type="text" placeholder="minutes" ng-model="entry.time">
15 </label>
16 </div>
17 <button id="btnCalc" ng-click="calculatePace()"
18 class="button button-block button-calm">calculate</button>
19 
20 <!-- pace calculation results -->
21 <div id="paceDisplay" style="display: none;">
22 <div class="pace">Your Pace: {{ pace }}</div>
23 <button type="button" ng-click="addEntry()"
24 class="button button-block button-calm">save to log</button>
25 </div>
26 </div>
27 </ion-content>
28 </ion-view>
```