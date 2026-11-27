+   28.4.1.3 CDiagramEngView::OnLButtonDown() ........................ 854

+   28.4.1.4 CDiagramEngView::OnLButtonUp() ........................ 855

+   28.4.1.5 CDiagramEngView::OnMouseMove() ...................... 856

+   28.4.2 Amending the CDiagramEngDoc-Based Functions ............ 857

+   28.4.2.1 CDiagramEngDoc::TrackBlock() ........................ 857

+   28.4.2.2 CDiagramEngDoc::TrackConnectionBend Point() ......... 859

+   28.4.2.3 CDiagramEngDoc::TrackConnectionEnd Point() .......... 860

+   28.5 Tracking of Multiple Items ................................ 864

+   28.6 Limiting Diagram Entity Placement ........................ 870

+   28.7 Fitting the Logical View to the Physical View .......... 874

+   28.8 Zooming In and Out of the View .......................... 877

+   28.8.1 Addition of Detail to the CDiagramEngView Zooming Functions ........................ 877

+   28.8.2 Addition of a ScaleSystemModel() Function to the CSystemModel Class .................... 879

+   28.8.3 Resetting the Default Model Geometry .................. 880

+   28.9 Summary .................................................... 884

+   References ...................................................... 884

# Chapter 29 Edit Menu ............................................ 885

+   29.1 Introduction ............................................... 885

+   29.2 Selection of All Content .................................. 885

+   29.2.1 Add a Select-All-Related Member Variable to the CDiagramEngDoc Class .................... 885

+   29.2.2 Complete the CDiagramEngDoc::OnEditSelectAll() Function ................................ 886

+   29.2.3 Add a Function to the CSystemModel Class to Get the Diagram Coordinate Minima ........... 888

+   29.2.4 Add a Resetting Mechanism to Cancel the Select-All Operation ............................ 890

+   29.3 Cut, Copy, and Paste ....................................... 893

+   29.3.1 Add CDiagramEngDoc-Based Event-Handler Functions ......... 894

+   29.3.2 Add the CCClipboard Class Declaration and Definition ....... 899

+   29.3.3 Add Class Copy Constructors and Related Methods .......... 901

+   29.3.3.1 CBlock Copy Constructor .............................. 901

+   29.3.3.2 CBlockShape Copy Constructor ........................ 903

+   29.3.3.3 CPort Copy Constructor .............................. 903

+   29.3.3.4 CConnection Copy Constructor ........................ 904

+   29.3.3.5 CConstantBlock Copy Constructor ...................... 904

+   29.3.3.6 CDerivativeBlock Copy Constructor .................... 907

+   29.3.3.7 CDivideBlock Copy Constructor ........................ 908

+   29.3.3.8 CGainBlock Copy Constructor .......................... 909

+   29.3.3.9 CIntegratorBlock Copy Constructor .................... 911

+   29.3.3.10 CLinearFBlock Copy Constructor ...................... 912

+   29.3.3.11 COutputBlock Copy Constructor ....................... 913

+   29.3.3.12 CSignalGeneratorBlock Copy Constructor .............. 915

+   29.3.3.13 CSubsystemBlock Copy Constructor .................... 916

+   29.3.3.14 CSubsystemInBlock Copy Constructor .................. 917

+   29.3.3.15 CSubsystemOutBlock Copy Constructor ................. 918