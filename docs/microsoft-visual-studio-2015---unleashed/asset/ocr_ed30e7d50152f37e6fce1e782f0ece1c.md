5 Web Site template home page: _Layout.cshtml and Index.cshtml. The former defines the overall layout shared across the site. The latter is layout specific to the home page. Let's walk through this layout using line numbers from the markup.

+   - _Layout, line 25—Uses the navbar class to indicate that <div> defines navigation for the site (more on navbars to come).
+   - _Layout, line 26—Marks the <div> as a container. A Bootstrap container is meant to represent the full width of the page (the entire grid with padding). You typically stack containers on one another and use rows within containers. The container then scales based on page size.
+   - _Layout, line 45—Marks the <div> as another container—in this case, the body-container for styling the main body portion of your site.
+   - _Layout, line 46—ASP.NET Razor syntax indicating where the body of the page that uses the given layout will be rendered (in this case, Index.cshtml).
+   - Index, line 5—Uses the style class, carousel slide, to indicate the use of the Bootstrap carousel component (see “Component” section below).
+   - Index, line 68—Marks this <div> as a Bootstrap row in the grid system.
+   - Index, lines 69, 76, and 89—Each line indicates that the given <div> should be part of the grid system using the medium screen and targeting four columns when shown on that screen (col-md-4).

![](bbox=[0.12, 0.47, 0.88, 0.82])

FIGURE 18.9 Bootstrap layout styles applied to the ASP.NET 5 Web Site template.

As you may have noticed in the earlier walk-through, each page can define its own layout in the grid system. It will then render inside the body container, which spans the full page width. In fact, for content that is meant to take the full