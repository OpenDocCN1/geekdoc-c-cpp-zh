
## Revision 12 - 2015-11-16

- "Routing" Chapter
  - Fixed ROUTER_DIRECTIVES typo - Wayne R.
- "First App" Chapter
  - Updated example to angular-2.0.0-alpha-46
    - Fixed the method of subscribing to Observables in the "Form with Events" section
  - Fixed some bolding around NgFor to clarify the code example - Henrique M.
  - Fixed Duplicate identifier 'Promise' errors due to a bad tsconfig.json in angular2-reddit-base/ - Todd F.
  - Fixed language typos caught by Steffen G.
- "Forms" Chapter
  - Updated example to angular-2.0.0-alpha-46
    - Fixed the method of subscribing to Observables in the "Form with Events" section
  - Fixed a few typos and language issues - Christopher C., Travis P.
- "TypeScript" Chapter
  - Fixed some unclear language about enum - Frede H.
- "Built-in Components" Chapter
  - Fixed a typo where [class] needed to be [ng-class] - Neal B.
- "How Angular Works" Chapter
  - Fixed language typos - Henrique M.

## Revision 11 - 2015-11-09

- Fixed explanation of TypeScript benefits - Thanks Don H!
- Fixed tons of typos found by Wayne R - Thanks Wayne!
- "How Angular Works" Chapter
  - Fixed typos - Jegor U.
  - Converted a component to use inputs/outputs - Jegor U.
  - Fixed number to myNumber typo - Wayne R.
- "Built-in Components" Chapter
  - Fixed language typos - Wayne R., Jek C., Jegor U.
  - Added a tip-box explaining object keys with dashes - Wayne R.
- Use controller view value for ng-style color instead of the form field value
  - Wayne R.
- "Forms" Chapter
  - Fixed language typos - Wayne R., Jegor U.
- "Data Architecture in Angular 2"
  - Was accidentally part of "Forms" and is now promoted to an introductory mini-chapter - Wayne R.
- "RxJS Pt 1." Chapter
  - Fixed language typos - Wayne R.
- "RxJS Pt 2." Chapter
  - Fixed Unicode problem - Birk S.
  - Clarified language around combineLatest return value - Birk S.
- "Typescript" Chapter
  - Fixed language typo - Travis P., Don H.
- "Routing" Chapter
  - Fixed language typos - Jegor U., Birk S.
- "First App" Chapter
  - Fixed link to ng_for - Mickey V.
- "HTTP" Chapter
  - Fixed language typos - Birk S.
  - Clarified ElementRef role in YouTubeSearchComponent
  - Fixed link to RequestOptions - Birk S.

## Revision 10 - 2015-10-30

- Upgraded Writing your First Angular2 Web Application chapter to angular-2.0.0-alpha.44
- Upgraded Routing chapter to angular-2.0.0-alpha.44
- Fixed 'pages/about' on the rails route example. - Thanks Rob Y!

## Revision 9 - 2015-10-15

- Added Routing Chapter

## Revision 8 - 2015-10-08

- Upgraded chapters 1-5 to angular-2.0.0-alpha.39
- properties and events renamed to inputs and outputs
- Fixed an issue in the First App chapter that said #newtitle bound to the value of the input (it's really binding to the Control object) - Danny L
- CSSClass renamed to NgClass
- ng-non-bindable is now built-in so you don't need to inject it as a directive
- Updated the forms chapter as there were several changes to the forms API
- Fixed NgFor source url in First App chapter - Frede H.

## Revision 7 - 2015-09-23

- Added HTTP Chapter
- Fixed For -> NgFor typo - Sanjay S.

## Revision 6 - 2015-08-28

- Added RxJS Chapter Data Architecture with Observables - Part 1 : Services
- Added RxJS Chapter Data Architecture with Observables - Part 2 : View Components

## Revision 5 - 2015-08-01

- Finished built-in components chapter

## Revision 4 - 2015-07-30

- Added built-in components chapter draft
- Added a warning about linewrapping of long URLs - Thanks Kevin B!
- Explained how annotations are bound to components on the First App chapter - thanks Richard M. and others
- Copy typo fixes - thanks Richard M.!
- Fixed TypeScript using integer instead of number - Richard M. and Roel V.
- Fixed "var nate =" listings require a comma to be a valid JS object - thanks Roel V.
- Renamed a few "For" directive mentions to "NgFor" - thanks Richard M.
- Fixed type on "RedditArticle" - thanks Richard M.
- Explained how annotations are bound to components on the First App chapter (thanks Richard M. and others)
- Typos and grammar improvements on First App chapter (thanks Kevin B)
- Typos and code improvements on How Angular Works (thanks Roel V.)

## Revision 3 - 2015-07-21

- Added forms chapter

## Revision 2 - 2015-07-15

- Updated For directive to NgFor across all chapters and examples (templates changed from *for= to *ng-for= as well)
- Changed the suggested static web server from http-server to live-server so the execution command is valid both in OSX/Linux and Windows
- Changed the @Component's properties property to match the latest AngularJS 2 format
- Updated angular2.dev.js bundle to latest version for all examples
- Updated typings folder with latest version for all examples

## Revision 1 - 2015-07-01

Initial version of the book
