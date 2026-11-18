![](bbox=[0.158, 0.082, 0.872, 0.263])

Figure 4.3.... and in Google Chrome

# Styling Required Form Fields

You can style required form elements with the :required pseudo-class, and optional form elements with the :optional pseudo-class (or use the negation pseudo-class :not(:required)). You can also style valid and invalid fields with the :valid and :invalid pseudo-classes respectively. With these pseudo-classes and a little CSS magic, you provide visual cues to sighted users indicating which fields are required, and give feedback for successful data entry:

```
input {
 background-position: 0% 50%;
 background-repeat: no-repeat;
 padding-left: 15px;
}
input:required {
 background-image: url('.../images/required.png');
}
input:focus:invalid {
 background-image: url('.../images/invalid.png');
}
input:focus:valid {
 background-image: url('.../images/valid.png');
}
```

We're adding a background image (an asterisk) to required form fields. We can't include generated content on an input as they're replaced or empty elements, so we use a background image instead. We've also added separate background images to valid and invalid fields. The change is only apparent when the form element has focus, to keep the form from looking too cluttered.