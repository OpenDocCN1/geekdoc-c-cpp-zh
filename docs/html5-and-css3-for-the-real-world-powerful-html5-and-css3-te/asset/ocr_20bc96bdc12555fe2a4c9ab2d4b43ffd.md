```
for(i = 0, count = frmsToCheck.length; i < count; i++) {
    frmsToCheck[i].addEventListener('submit', function(e) {
        var i, count, phcHd;

        // first do all the checking for required
        // element and form validation.
        // Only remove placeholders before final submission
        phcHd = this.querySelectorAll('[placeholder]');
        for(i = 0, count = phcHd.length; i < count; i++) {
            //if the placeholder still equals the value
            if(phcHd[i].value == phcHd[i].getAttribute(
                'placeholder')) {
                // don't submit if required
                if(phcHd[i].hasAttribute('required')) {
                    // create error messaging
                    phcHd[i].classList.add('error');
                    e.preventDefault();
                } else {
                    // if not required, clear value before submitting.
                    phcHd[i].value = '';
                }
            } else {
                // remove legacy error messaging
                phcHd[i].classList.remove('error');
            }
        } );
    });
}
</script>
```

The first point to note about this script is that we're using the Modernizr JavaScript library to detect support for the placeholder attribute. There's more information about Modernizr in Appendix A, but for now it's enough to understand that it provides you with a whole raft of true or false properties for the presence of given HTML5 and CSS3 features in the browser. In this case, the property we're using is fairly self-explanatory. Modernizr.input.placeholder will be true if the browser supports placeholder, and false if it doesn't.

If we've determined that placeholder support is absent, we grab all the elements on the page with a placeholder attribute. For each of them, we check that the value