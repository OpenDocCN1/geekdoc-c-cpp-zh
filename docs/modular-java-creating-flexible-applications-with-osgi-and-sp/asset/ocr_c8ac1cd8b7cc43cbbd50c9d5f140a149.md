```
import dwmj.index.IndexService;

@Controller
@RequestMapping("/search.htm")
public class SearchController {

	@RequestMapping(method = RequestMethod.GET)
	public String showSearchForm(String searchString, ModelMap model) {
		if(searchString == null) return doSearch(searchString, model);
		return "searchForm";
	}

	@RequestMapping(method = RequestMethod.POST)
	public String doSearch(String searchString, ModelMap model) {
		List jarFiles = indexService.findJarFiles(searchString);
		model.addAttribute("matches");
		return "searchResults";
	}

	@Autowired
	IndexService indexService;
}
```

As of Spring 2.5, it's possible to write a controller by tagging an otherwise plain Java class with annotations that identify methods to handle requests. In this case, SearchController is annotated in four places with three different annotations that make it work as a Spring MVC controller:

+   • At the class level, SearchController is annotated with @Controller to identify the class as a controller. In a moment, we'll see how this annotation is used to automatically register SearchController as a bean in the Spring application context.

SearchController is also annotated at the class level with @RequestMapping. As used here, @RequestMapping tells Spring MVC this controller will handle requests with a URL pattern of /search.htm.

+   • The showSearchForm() method is annotated with @RequestMapping. But in this case, @RequestMapping is used to indicate that the showSearchForm() method will handle HTTP GET requests to /search.htm. If the GET request carries a searchString parameter, then it calls the doSearch() method to perform a search. Otherwise, it returns the logical view name of searchForm to tell Spring MVC to display the search form.