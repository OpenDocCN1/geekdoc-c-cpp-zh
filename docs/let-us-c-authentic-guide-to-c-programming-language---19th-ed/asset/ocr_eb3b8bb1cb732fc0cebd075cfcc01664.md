```
...
if ( some other condition )
    break ;
...
r = malloc ( ... ) ;
...
if ( yet another condition )
    break ;
return 0 ;
} while ( 0 ) ;
free ( p ) ;
free ( q ) ;
free ( r ) ;
return 1 ;
}
```

The do-while loop permits us to use breaks to reach the free() calls, which are now done only at one place. Note that p, q, r have been initialized to NULL so that they do not contain garbage address and we do not end up calling free() for a garbage address.

Awaiting more suggestions from you!