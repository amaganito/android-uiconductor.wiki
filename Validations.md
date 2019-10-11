## Validations


**Validation**

UICD provides a very simple way to validate the content on the screen. Simple
press Ctrl (Command on Mac), and select the areas we want to validate using the
mouse. A validation pop up will show.

**Regular Validation**: This is used to check whether the selected element is
present on the screen or not while playing back the test case.

![this](/java/com/google/wireless/qa/uicd/g3doc/tutorial/images/regular_validation.gif)

**Loop Validation**: Loop Validation is like Regular Validation, except that
it will repeat the check multiple times. This is useful if the text you need
to validate may not show up immediately. A timeout can be given to specify how
long to wait before failing the validation.

**Validate Then Scroll**: Sometimes there may be an element that is not outside
the display's view you want to validate. This validation will attempt to scroll
in a given direction to find the element.

**Conditional Click**: This is used to click on an element only if the
validation being done is true. For example, you only want to click on the WiFi
button if it is currently off, otherwise you do not want to click on it. Note
that Conditional Click will not report any failures if the validation is not
true. It will only skip the action and proceed with the rest of the test case.

![this](/java/com/google/wireless/qa/uicd/g3doc/images/validation.png)
