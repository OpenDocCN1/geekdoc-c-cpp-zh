In the next example an htmSQL input file with an UPDATE section that includes SQL, SUCCESS, and ERROR sections is shown. An UPDATE section with a single INSERT statement adds the book particulars entered interactively into an html form. The values entered by the user are passed to this htmSQL file when it is invoked. The SUCCESS section is executed if the INSERT statement is successful; otherwise the error section is executed.

```
```
{*---------------------------------------------------------------------*}
{* File name:    ADD.HSQL                                              *}
{* Description:  This htmSQL input file adds a new book in the         *}
{*               stock table from information entered into            *}
{*               the webpage generated from enter.hsql                *}
{*---------------------------------------------------------------------*}

<html>

<head>
    <title>Bluesky Publishing Company</title>
</head>

<body bgcolor="white">

<h1>Add Stock</h1>

<p>
{*---------------------------------------------------------------------*}
{* start the update section                                            *}
{* connect to the server and use an INSERT statement to add a          *}
{* new book to the stock table                                         *}
{*---------------------------------------------------------------------*}

{update server="susieq:5010"}

    {sql} insert into bluesky.stock
          set isbn={&isbn},
              title={&title},
              auth_fst={&auth_fst},
              auth_lst={&auth_lst},
              category={&category},
              reprint={&reprint},
              stock={&stock},
              yrpubl={&yrPubl},
```
```