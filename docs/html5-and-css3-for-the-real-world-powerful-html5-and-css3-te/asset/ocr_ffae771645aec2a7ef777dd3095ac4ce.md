![](bbox=[0.21, 0.08, 0.76, 0.41])

Figure 4.11. A calendar control

For the month and week types, browsers display a similar UI as the date input type, but only allow the user to select full months or weeks. In those cases, individual days are unable to be selected; instead, clicking on a day selects the whole month or week. While `datetime-local` is supported in these browsers, `datetime` is not. `datetime` has been deprecated. `month`, `week`, and `datetime-local` are at risk as well, but have yet to fall to the same fate. Chrome lost support for `datetime` in version 26, Opera in version 15, and Safari in iOS7. Instead of using `datetime` since support should be deprecated, use `date` and `time` as two separate input types.

We recommend including a minimum and maximum when using the `date` input type. As with `number` and `range`, this is done with the `min` and `max` attributes.

The `placeholder` attribute that we added to our start date field earlier is made redundant in browsers supporting the datepicker interface, but it makes sense to leave it in place to guide users of IE, Safari, and Firefox until they implement the date and time controls. Until all browsers support the UI of the new input types, placeholders are a good way to hint to your users what kind of data is expected in those fields. Remember, they’ll just look like regular text fields in nonsupporting browsers.