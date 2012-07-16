# What is Formlet
Formlet is Firefox extension for saving form data to bookmarklets. 

It was inspired by [Form Saver](https://addons.mozilla.org/pl/firefox/addon/form-saver/), which unfortunately does not work since Firefox 4.x. While Formlet is completly new and independent extension, the basic idea has been preserved - forms data is saved as autofilling [bookmarklets](http://en.wikipedia.org/wiki/Bookmarklet).

# Why another form filler?
At Mozilla Addons you can find plenty of form fillers (eg, Autofill Forms, AutoFormer etc). But personally I liked the simplicity of Form Saver, which was saving form data to a simple bookmark. It is sufficient for form testing and does not require complicated configuration. What's more - bookmarklets created in this way will work also in other browsers!

# How it works
1. Fill out a form.
2. Right click on it and select "Save form with Formlet" from context menu
3. Select form options and confirm bookmark creation
4. Find bookmark and click it
5. Bookmark will fill the form with saved data.

If you do not want to bother with options dialogs from poin 3 - go to Formlet options and uncheck following options:
* Show dialog with options while saving
* Show bookmarks dialog while saving

Now bookmarks are created using default settings with just one click.

# Screenshots
## Addons Manager
![formlet](http://pliki.bianor.com.pl/formlet/addons-manager.png)
## Formlet options
![Formlet options](http://pliki.bianor.com.pl/formlet/options.png)
## Context menu entry
![Context menu entry](http://pliki.bianor.com.pl/formlet/context-menu.png)
## Form saving - options dialog
![Form saving - options dialog](http://pliki.bianor.com.pl/formlet/saving-options.png)
## Form saving - bookmarks dialog
![Form saving - bookmarks dialog](http://pliki.bianor.com.pl/formlet/saving-bookmark-dialog.png)
## Bookmarklet properties
![Form saving - bookmarks dialog](http://pliki.bianor.com.pl/formlet/bookmarklet-properties.png)

# Bookmarklets anatomy
Bookmarks created with Formlet have uri-s prefixed with "javascript" pseudo-protocol and contain `formFiller` function with JSON-formatted form data. Below you can find examples.

## Bookmarklet example
`javascript:(function%20formFiller(data)%20{"use%20strict";var%20methods%20=%20{getElement:%20function%20(form,%20name,%20index)%20{return%20form[name][index]%20||%20form[name];},%20setValue:%20function%20(element,%20value)%20{element.value%20=%20value;},%20setChecked:%20function%20(element,%20value)%20{element.checked%20=%20!!value;},%20setSelected:%20function%20(element,%20values)%20{var%20options%20=%20element.options;for%20(var%20i%20=%200;%20i%20<%20options.length;%20i++)%20{options[i].selected%20=%20values.indexOf(options[i].value)%20>=%200;}}};data%20=%20JSON.parse(data);var%20form%20=%20document.querySelector(data.form),%20elements%20=%20data.elements;for%20(var%20i%20=%200;%20i%20<%20elements.length;%20i++)%20{try%20{var%20element%20=%20methods.getElement(form,%20elements[i][0],%20elements[i][1]);methods[elements[i][2]](element,%20elements[i][3]);}%20catch%20(e)%20{}}})('{"form":"#test-form","elements":[["hidden-field",null,"setValue","hidden-field-value"],["name",null,"setValue","name"],["pass",null,"setValue","password"],["array[]",0,"setValue","array%201"],["array[]",1,"setValue","array%202"],["array[]",2,"setValue","array%203"],["array[]",3,"setValue","array%204"],["radio-choice-1",0,"setChecked",false],["radio-choice-1",1,"setChecked",true],["radio-choice-wrong-1",null,"setChecked",true],["radio-choice-wrong-2",null,"setChecked",true],["select-choice",null,"setSelected",["Choice%201"]],["select-choice-group[]",null,"setSelected",["volvo"]],["select-many",null,"setSelected",["Choice%201"]],["select-many-group[]",null,"setSelected",["volvo"]],["textarea",null,"setValue","textarea"],["checkbox",null,"setChecked",true]]}')`

## Bookmarklet example - formatted
	(function formFiller(data) {
		var methods = {
			getElement: function(form, name, index) {
				return form[name][index] || form[name];
			},
			setValue: function(element, value) {
				element.value = value;
			},
			setChecked: function(element, value) {
				element.checked = !!value;
			},
			setSelected: function(element, values) {
				var options = element.options;
				for (var i = 0; i < options.length; i++) {options[i].selected = values.indexOf(options[i].value) >= 0;}
			}};
		data = JSON.parse(data);
		var form = document.querySelector(data.form), elements = data.elements;
		for (var i = 0; i < elements.length; i++) {
			try {
				var element = methods.getElement(form, elements[i][0], elements[i][1]);
				methods[elements[i][2]](element, elements[i][3]);
			} catch (e) {}
		}
	})('{"form":"#test-form","elements":[["hidden-field",null,"setValue","hidden-field-value"],["name",null,"setValue","name"],["pass",null,"setValue","password"],["array[]",0,"setValue","array%201"],["array[]",1,"setValue","array%202"],["array[]",2,"setValue","array%203"],["array[]",3,"setValue","array%204"],["radio-choice-1",0,"setChecked",false],["radio-choice-1",1,"setChecked",true],["radio-choice-wrong-1",null,"setChecked",true],["radio-choice-wrong-2",null,"setChecked",true],["select-choice",null,"setSelected",["Choice%201"]],["select-choice-group[]",null,"setSelected",["volvo"]],["select-many",null,"setSelected",["Choice%201"]],["select-many-group[]",null,"setSelected",["volvo"]],["textarea",null,"setValue","textarea"],["checkbox",null,"setChecked",true]]}');

## Decoded form data
	{
		"form": "#test-form", 
		"elements": [
			["hidden-field", null, "setValue", "hidden-field-value"],
			["name", null, "setValue", "name"],
			["pass", null, "setValue", "password"],
			["array[]", 0, "setValue", "array 1"],
			["array[]", 1, "setValue", "array 2"],
			["array[]", 2, "setValue", "array 3"],
			["array[]", 3, "setValue", "array 4"],
			["radio-choice-1", 0, "setChecked", false],
			["radio-choice-1", 1, "setChecked", true],
			["radio-choice-wrong-1", null, "setChecked", true],
			["radio-choice-wrong-2", null, "setChecked", true],
			["select-choice", null, "setSelected", ["Choice 1"]],
			["select-choice-group[]", null, "setSelected", ["volvo"]],
			["select-many", null, "setSelected", ["Choice 1"]],
			["select-many-group[]", null, "setSelected", ["volvo"]],
			["textarea", null, "setValue", "textarea"],
			["checkbox", null, "setChecked", true]
		]
	}

