
OpenWebConfiguration method, 111
OptimizationContract attribute, 884
output caching
- and internal serializer, 896
- util.ASP.NET internal, 708, 787
O/RM, 610–613
- Code-Only mode, 611
- Entity Framework, 611–612
- Linq-to-SQL, 610–611
- NHibernate, 612
- SQL code of, 612
out-of-band HTTP requests, 841–842
output cache
- expiration, 70
- and capabilities, 32
- saving pages to, 33
output cache profiles, 79–80
output cache providers, 79, 776–777
output caching, 28, 33, 58–59, 669, 721, 755–777. See also caching
- caching profiles, 774–775
- capabilities of, 758–759
- configuration settings, 79
- configuring, 58
- dependency object, adding, 762–763
- IIS 7.0 caching, 761–762
- of rendered versions of page, 765–768
- @OutputCache directive, 759–760
- page output duration, 761
- page output location, 760–761
- of portions of page, 768–774
- post-cache rendering with, 766
- post-cache substitution, 775–776
- server-side caching, 761
- sharing output of user controls, 772–773
- of static vs. interactive pages, 77
- of user controls, 770–775
- validation of page, 764–765
- varying by control, 770–772
- varying by custom string, 767–768
- varying by headers, 767
- varying by parameters, 765
- varying by directive, 759–760
@OutputCache attribute
- Shared attribute, 774
VaryByCustom attribute, 767–768
VaryByParam attribute, 765–766
<outputCacheProfiles> section, 774
OutputCacheProvider class, 79
overloaded constructors, 583

## P

packaging
- files, 43–51
- settings, 43–51

page caching, 665–666. See also caching
- output caching, 669

Page class, 36, 119, 190–208
- AddOnPreRenderCompleteAsync method, 202–203
- Async attribute, 201–202
- context properties, 193–194
- controls-related methods, 195–197
- Dispose method, 215
- events and methods, 198–199
- events of, 198–199
- intrinsic objects, 191
- LoadPageStateFromPersistenceMedium method, 215
- as naming container for controls, 190
- PreRender event, 210
- rendering methods, 194–195
- SavePageStateToPersistenceMedium method, 215
- script-related methods, 197–198
- ViewStateUserKey property, 192–193
- view state properties, 191–193

page classes
- derived, 12
- intermediate, 13

page composition, 319–345
- content pages, processing, 329–334
- content pages, writing, 323–328
- master pages, 320–324
- master pages, processing, 329–334
- master pages, programming, 333–336
- styling pages, 336–344

page controller classes
- code-behind classes, 12–13. See also code-behind classes
- implementation of, 5

Page Controller pattern, 11–14, 156, 618
- effectiveness of, 14
- HTTP handler components, 11
- revisiting, 14
- server-side definitions, 5

page development
- error handling, 269–285
- page localization, 303–312
- page personalization, 285–303
- resources, adding to pages, 312–317

@Page directive, 180–185
- Async attribute, 201–202
- configuration settings, 89–92
- EnableViewStateMac attribute, 713, 715
- page behavior attributes, 182–184
- page compilation attributes, 181–182
- page directive attributes, 184–185

page execution
- external page, embedding, 661–662
- helper methods, 660–663
- server-side redirection, 663

page-side factory, 177–179

page life cycle, 11–12, 119, 169, 174, 209–215
- in ASP.NET MVC, 22
- client data, processing, 211
- finalization, 214–215
- InitComplete events, 210
- Init events, 210
- LoadComplete event, 213
- Load events, 211
- managing, 177
- markup, generating, 215
- Page class events, 198–200
- postback, 212–213
- PreInit event, 209
- PreLoad event, 211
- PreRenderComplete event, 214
- PreRender event, 214
- restructuring, 14
- setup, 209–212
- Unload event, 215

page localization, 185, 303–312

page methods, 895–897
- objects accessible from, 897

page output, removal of, 178

page output, dependency object, 762–763

page personalization, 285–303

page processing. See also partial rendering

page requests
- context information, 175
- processing, 174–179

page processing, 209

page usability, 344–364

PageAsyncTask object, creating, 201

PageType attribute, 90

PageHandlerFactory class, 144, 177–178

Page_Load event
- Page_Load event properties, initializing, 295
- presenter instance, in, 626–627

pageLoaded event, 873

pageLoading event, 873

PageMethods class, 896

page output caching. See output caching

PageRequestManager client object, 872

PageSettings class, 441

pages, 6
- advertisement banners on, 262–263
- asynchronous pages, 121, 201–209
- batch mode compilation, 169
- behavior of, 757
- cacheability of, 757, 758–762
- content pages. See content pages
- culture setting, 309
- default, 284–285
- download experience, optimizing, 312–317
- dynamic compilation, 52
- embedding external pages in current page, 661–663
- error handling, for, 272–278
- errors, mapping to, 278–282
- event flow, 241
- heaviness of, 10, 11
- HTML forms on, 200
- initialization code, 905–906
- interaction model, 17
- invoking, 170–173
- layout of, 320. See also master pages
- life cycle of. See page life cycle
- master pages. See master pages
- namespaces, linking to, 188
- page behavior, 182–184
- partial rendering, 865. See also partial rendering
- passing values between, 379
- performance and quality analysis, 317
- platforms, 226–256
- postbacks. See postbacks
- processing directives, 179–190
- protecting access to, 784
- recompilation of, 170
- rendering, 214–215
- requested, representation of, 172–173
- resources, adding, 312–317
- run-time, modules, 170–171
- script files, linking to, 312–314
- scripts, adding to, 858–859
- serving to, user, 329–330
- sharing of output, 773
- single server-side form support, 300
- size of output, 714
- styling, 336–344
- testing for usability, 361–364
- themes, applying to, 340–341
- titles of, 348
- uploading, 215
- uploading asynchronously, 16
- usability, 319–344
- accessibility, 339, 444–364
- user controls, converting to, 769
- user controls, linking to, 189–190
- view state, enabling and disabling, 227
- view state, persisting, 200
- XML documents, injecting into, 264–265

Pages-For-Forms element, 16–17

<child> section, 89–92
- child sections, 91–92

controlRenderingCompatibilityVersion attribute, 352

page attribute, 451–452
- setting up, for, 464–465

paradigm shifts, 15

parameters, varying output caching by, 765

ParseControl method, 197

parser errors, 266–267

partial caching, 176–177

partial classes, 173
- code-behind classes, 173

partial rendering, 19–20, 851–879
- asynchronous postbacks, concurrent, 877–878
- benefits and limitations of, 876–877
- error handling, 857
- example of, 861
- mapping pages to, 865
- polling, and, 872, 878–879
- vs. postbacks, 860, 878–879
- postbacks, detecting from child controls, 866–868
- postbacks, triggering, 868–869
- refresh conditions, 866
- script loading, 858–859
- ScriptManager control, 852–860
- ScriptManagerProxy control, 852–858
- UpdatePanel control, 860–866

partial trust permission set, changing name of, 103

PartialCaching attribute, 770

partial-trust applications, 103

partition resolvers, 704

partitioning, 740, 746

partitioned cache with H/A, 746

Passport authentication, 76

PasswordRecovery control, 832–833

passwords
- changing, 833–834
- changing, 812
- removing or resetting, 832–833

Path attribute, 69

path property, 895

pathInfo placeholder, 165

patterns. See design patterns

Patterns & Practices group, 587

pending operations, canceling, 876

percentagePhysicalMemory-UsageLimit attribute, 78

performance
- analyzing pages for, 317
- caching and, 733, 759, 761
- closures and prototypes and, 849
- DHTML and, 843
- download experience, optimizing, 312–317
- exception handling and, 270
- nesting pages and, 330
- site precompilation and, 52
- Substitution control calls and, 707
- view state size and, 713–715

PerformanceDataBinding method, overriding, 535, 540

permission sets, configuring, 103

permissions, for applications, 788–789

PermissionSetName attribute, 103

per-request impersonation, 785

PersistenceMode attribute, 558

personalization, 285–303
- anonymous, 294–295
- migrating, 299–300
- anonymous user profiles, 294–295
- interaction with page, 292–300
- personalization events, 298–299
- personalization database, creating, 292–294
- profile providers, 300–303
- user profiles, creating, 285–292
- user-specific information, 299

Personalize event, 298

picture viewer handler, 128–133

PictureViewerInfo class, 129

pipelines, wiring up, 151–153

PipelineRuntime objects, invoking, 34

PlaceHolder controls, 265–266, 557

placeholders, 320–321, 323, 333
- controls of, 326
- default content, 323–324

POCO code generator, 601

policy files and security levels, mappings between, 97–98

polling, 739, 742
- partial rendering and, 872, 878–879
- impersonation, 878–879

pollTime attribute, 80

port 80, 27

port numbers, changing, 100

positional filters, 911

PostAcquireRequestState event, 33, 650

PostAuthenticateRequest event, 32, 650

PostAuthorizeRequest event, 32, 650

postBackElement property, 873

postbacks, 4–6, 766
- detection of, 365
- determining from child controls, 866–868
- full, 869–870
- handling, 5, 212–213
- HTML server controls for, 244
- partial rendering and, 860, 865
- replacing with AJAX calls, 10
- via scripts, 374
- SEO and, 355
- through submit buttons, 374
- to other page, 374–376. See also cross-page posting
- Timer control, 878–879
- triggering, 258, 868–869
- user interface, disabling, 874–875

PostBackTrigger object, 870

PostBackUrl property, 374

post-cache substitution, 775–776

postback controls
- processing, 211
- rendering, 369
- saving, 250–251
- testing, 363

posted names, matching control IDs, 211

acceptor, 250

PostBackRequest event, 33, 651

PostMapPathRequestHandler event, 32, 650

POST method, 365

posting forms with, 367

PostReleaseRequestState event, 33, 651

PostRequestHandlerExecute event, 33, 651

PostResolveRequestCache event, 32, 155–156, 650

PostUpdateRequestCache event, 33, 651

precedence of themes, 341

precompilation attribute, 109, 126

precompilation, 578

predictable IDs, 91

PreInit events, 209

PreLoad event, 211

Preload method, 62

prependTo function, 921

PreRender event, 214, 230

PreRenderComplete event, 214

PreRender event handlers for, 201
- Begin/End asynchronous handlers for, 201
- page processing, 202, 203

PreRequestHandlerExecute event, 33, 650

PreSendRequestContent event, 33, 150

PreSendRequestHeaders event, 33, 150

presentation layer, 269, 593, 596. See also pages
- in AJAX, 880
- DAL, invoking from, 608
- design patterns for, 615–623
- navigation workflow, binding to, 636

presentation logic, 217

Presentation Model (PM) pattern, 621

presenter
- creating, 626–632
- data retrieval, 628–629
- defined, 619
- instance of, getting, 626–627
- navigation and, 632–636
- Refresh method, 628
- role in MVVM pattern, 622
- role of, 621
- service layer, connecting to, 629–630
- sharing with Windows applications, 631–632
- testing, 639–642
- unit testing isolation, 641–642

PREVIOUSPAGE hidden field, 374

PreviousPage property, 375

@PreviousPageType directive, 376–377

principal objects, custom, 804

priority, 804
- cached item, 726, 730–731

privateBytesLimit attribute, 78

process model
- configuration settings, 92–95
- IIS integrated mode and, 95
- optimizing, 94

processor recycling, 28–55, 56
- configuration file changes and, 65
- event log entries for, 57
- unexpected restarts and, 56–58

processing, 14
- stepping from rendering, 9–11

processing directives, 179–190
- @Assembly directive, 185–187
- @Implements directive, 189
- @Import directive, 188
- @Page directive, 181–185
- @Reference directive, 189–190
- syntax, 180
- type attributes, 180–181

<processModel> section, 92–95

<processRequestInApplicationTrust> attribute, 102
