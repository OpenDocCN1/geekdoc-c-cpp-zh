of the struct fields a meaningful name. Doing so will make it easier for future maintainers of this code to understand how the different values relate to each other and what their purpose is.

> > **NOTE**
> >
> > *Using primitive values when a complex type would be more appropriate is an anti-pattern known as primitive obsession.*

Listing 12-6 shows the improvements to the parse_config function.

src/main.rs

```
    fn main() {
        let args: Vec<String> = env::args().collect();

     ❶ let config = parse_config(&args);

        println!("Searching for {}", config.query❷);
        println!("In file {}", config.filename❷);

        let contents = fs::read_to_string(config.filename❸)
            .expect("Something went wrong reading the file");

        // --snip--
    }

    ❷ struct Config {
        query: String,
        filename: String,
    }

    ❸ fn parse_config(args: &[String]) -> Config {
     ❶ let query = args[1].clone();
     ❶ let filename = args[2].clone();

        Config { query, filename }
    }
```

*Listing 12-6: Refactoring parse_config to return an instance of a Config struct*

We’ve added a struct named Config defined to have fields named query and filename ❷. The signature of parse_config now indicates that it returns a Config value ❸. In the body of parse_config, where we used to return string slices that reference String values in args, we now define Config to contain owned String values. The args variable in main is the owner of the argument values and is only letting the parse_config function borrow them, which means we’d violate Rust’s borrowing rules if Config tried to take ownership of the values in args.

We could manage the String data in a number of different ways, but the easiest, though somewhat inefficient, route is to call the clone method on