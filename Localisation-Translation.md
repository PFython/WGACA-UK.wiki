### Moved [[here|3.1 Localisation]].  I'll delete this page in due course... please don't add anything else here.

# Table of Contents
* [Current "State of the Art" of Localisation topic](#current-state-of-the-art-of-localisation-topic)
  * [Aspects of Localisation](#aspects-of-localisation)
  * [Current state - per topic](#current-state---per-topic)
    * [Translation](#translation)
      * [Build your dictionary and code for Translations adoption](#build-your-dictionary-and-code-for-translations-adoption)
      * [Merge automatically generated dict and code intoyour APP](#merge-automatically-generated-dict-and-code-into-your-app)
      * [Translations library bugs and relative bugfix](#translations-library-bugs-and-relative-bugfix)
    * [Data formats](#data-formats)
    * [Address data](#address-data)
* [History of Localisation topic](#history-of-localisation-topic)
  * [Need for translation](#need-for-translation)
  * [Technical alternatives](#technical-alternatives)
  * [Emerging hybrid solution](#emerging-hybrid-solution)
  * [Bug and solution](#bug-and-solution)

# Current "State of the Art" of Localisation topic
WGACA APP was born en-GB - UK-London based.
COVID-19's spread is worldwide and we think the APP and its underlying idea could be useful worldwide.
Since WGACA is intended to be used by all kind of people, no english-language knowledge can be assumed on worldwide audience.

So the need for localised versions of WGACA APP.

This wiki page is intended to provide some sort of guidance to people wanting to fork their own country-localised WGACA clone, so to make their experience somewhat smooth and quick.

This kind of audience need to read just _State of the Art_ chapter.
## Aspects of Localisation
Localisation is not simply "Translation". Translation to another language is just one of the aspects.

We can identify easily at least the following localisation sub-topics:
* language translation
* data formats: e.g. currency, date format
* address data

Only translation has been somewhat managed by now.

## Current state - per Topic
### Translation
Translation itself can be broken down to at least two subtopics:
1. ANVIL's IDE design-time text-like components properties
2. run-time strings set in code

By now, we've focused on step 1 only.

For the reasons outlined in _History_ chapter, we've chosen to integrate excellent [Shaun's *Translations* ANVIL's library](https://anvil.works/library/localisation). Currently, this library has two small bugs you'll need to fix yourself. See [relative section below](https://github.com/PFython/WGACA-UK/wiki/Localisation-Translation#translations-library-bugs-and-relative-bugfix).

This library allows you to leave all your ANVIL Component's ```text``` properties unchanged, *Translations* will do _the magic_ runtime.

This library requires you to:
1. build a big dictionary, with all the translations you may need
2. register all components (and their properties) you want to translate.

Building these two items by hand is long, difficult and error-prone. Se we've developed a small script that can do this automatically, in order to standardize things, reduce errors and guide you with code-snippets and suggestions in the adoption of *Translations*.

#### Build your dictionary and code for Translations adoption
##### Prerequisites
This is a task that cannot be made inside ANVIL's IDE. At lease not yet. You'll need a locally-installed python interpreter on you own.

You'll also need to install required libraries: [yaml](https://pypi.org/project/PyYAML/), [dicttoxml](https://pypi.org/project/dicttoxml/) and [lxml](https://pypi.org/project/lxml/).

##### Download WGACA as a single YAML file
Next you'll need to get the whole WGACA APP as a single YAML file. 
To do so, follow these steps.

First, you'll need to fork a WGACA clone in your ANVIL's account. If you're not new to ANVIL you already know what I'm talking about: just click this [WGACA official DEV APP clone link](https://anvil.works/build#clone:P33PVE5OAIUCIJY3=TH42XLEGYI2TOLUOUTEK7QAO) to have it added to your ANVIL's space.

Then open your cloned APP, go to the settings menu:

[[images/translation/settings_menu.png]]

click on _Share APP_ and then on _Download as a file_:

[[images/translation/download_as_file.png]]

Now you should have a nice and big ```.yaml``` file sitting in your _Downloads_ folder.

##### Build your Translations dict and code snippets
Next, fire your preferred Python editor/IDE (e.g. [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/#section=windows)), create a blank new project and paste this source code:

```python
import yaml
import dicttoxml
from lxml import etree

with open("<your_downloaded_yaml_file_name>.yaml", 'r') as stream:
    yaml_object = yaml.safe_load(stream)
    xml_object = dicttoxml.dicttoxml(yaml_object)
    root = etree.fromstring(xml_object)
    tree = etree.ElementTree(root)
    nodes = root.xpath("/root/forms//text")
    locale = {}
    forms = {}
    for node in nodes:
        node_text = node.text
        # skip empty text fields
        if (not node_text is None) and (len(node_text) > 0):
            # get all sensitive info: form name, component name, component type
            node_path = tree.getpath(node)
            parent_base_path = '/'.join(node_path.split('/')[0:-2])
            component_type_path = parent_base_path + '/type'
            component_name_path = parent_base_path + '/name'
            form_path = '/'.join(node_path.split('/')[0:4])+'/class_name'
            form_name = root.xpath(form_path)[0].text
            component_name = root.xpath(component_name_path)[0].text
            component_type = root.xpath(component_type_path)[0].text
            # create empty form dict if not yet existing
            if not form_name in forms.keys():
                forms[form_name] = {}
            # populate translations dict
            if node_text not in locale.keys():
                locale[node_text] = 'your translation here'
            # populate component's data inside form
            if component_name not in forms[form_name].keys():
                forms[form_name][component_name] = "Translations.register_translation(self.{cn}, 'text')".format(
            cn=component_name)

    with open('output.py','w', encoding="utf-8") as output:
        output.encoding
        output.write('##################################################\n')
        output.write('##  INSERT THIS DICTIONARY IN YOUR MAIN MODULE  ##\n')
        output.write('##################################################\n')
        output.write('MY_LOCALE = {')
        for text_key in locale.keys():
            brackets = '"' if text_key.find('\n') == -1 else '"""'
            #brackets = '"'
            output.write('\t{br}{tk}{br}: {br}{tv}{br},\n'.format(br=brackets,
                                                                  tk=text_key.replace('"','\\"'), #.replace('\n','\\n'),
                                                                  tv=locale[text_key]))
        output.write('}')
        output.write('\n')
        output.write('##################################################\n')
        output.write('##  INSERT THIS CODE IN YOUR MAIN\'s init method ##\n')
        output.write('##################################################\n')
        output.write('Translations.set_dictionary(\'<your_locale_2_digits_code>\', MY_LOCALE)\n')
        output.write('Translations.set_locale(\'<your_locale_2_digits_code>\')\n')
        output.write('Translations.initialise(\'<your_locale_2_digits_code>\')\n')
        output.write('\n')

        for form in forms.keys():
            output.write('#################################################\n')
            output.write('##  INSERT THIS CODE IN FORM: {fn}\'s show method\n'.format(fn=form))
            output.write('#################################################\n')
            for component in forms[form].keys():
                output.write('{cv}\n'.format(cv=forms[form][component]))
            output.write('\n')
```
Replace with your values these placeholders:
* <your_downloaded_yaml_file_name>
* <your_locale_2_digits_code>

and execute the script.
At the end, if everything proceeded without errors, you should have a nice ```output.py``` new file sitting in your folder.
#### Merge automatically generated dict and code into your APP
Now you've built your dict and code snippets, let's see how to use them in your code.
##### output.py file contents and usage
Let's have a look at this file, here's an example from my ```IT``` translation.
###### The Translations dictionary
At the beginning you have a big translation dictionary, with all the _english_ textes found in the APP and a _"your translation here"_ placeholder for your translations.

Please note that if the source english text is a multi-line text, then we suppose the translation will be a multi-line text as well, so _triple brackets_ are used.

You'll need to place this big dictionary in your localised APP's main client module, just after all the ```import ...``` statements.
###### Translations Library initialistaion
Next in ```output.py``` you'll find the code you need to insert in your APP's main client module ```Init``` method to initialise *Translations* library:
```python
##################################################
##  INSERT THIS CODE IN YOUR MAIN's init method ##
##################################################
Translations.set_dictionary('<your_locale_2_digits_code>', MY_LOCALE)
Translations.set_locale('<your_locale_2_digits_code>')
Translations.initialise('<your_locale_2_digits_code>')
```
*Note*: you'll also need to include the appropriate import statement in your APP's main client module and in all the forms cited in your ```output.py```
```python
from Translations import Translations
```
###### Translations in the other forms
Next in ```output.py``` you'll find the code you need to insert in your APP forms' ```Show``` methods to get the translations magic happen, e.g.:
```python
#################################################
##  INSERT THIS CODE IN FORM: HomePage's show method
#################################################
Translations.register_translation(self.menu_about, 'text')
Translations.register_translation(self.menu_my_offers, 'text')
Translations.register_translation(self.menu_my_requests, 'text')
Translations.register_translation(self.menu_my_matches, 'text')
Translations.register_translation(self.menu_my_deliveries, 'text')
Translations.register_translation(self.menu_my_data, 'text')
```

Then you should be done!

#### Translations library bugs and relative bugfix
This section is needed until Shaun will publish an updated version of the official library, then will be removed.
Most of this section's content is taken from [this post on ANVIL's forum](https://anvil.works/forum/t/bug-in-localisation-library/4699).
In that post you can find all the story but here we're interested only to what you have to do in order to fix those two little bugs.

##### Bug #1
Open **Translations** library, head to _Translations_ module code and look for this part:
```python
TRANSLATIONS_LOWER = {}
def initialise(locale=None):
  """Set the library up - construct a lower-case dictionary so we can fall back to case-insensitive comparisons."""
  for locale, dictionary in TRANSLATIONS.items():
    for original, translated in dictionary.items():
      if locale not in TRANSLATIONS_LOWER:
        TRANSLATIONS_LOWER[locale] = {}
      TRANSLATIONS_LOWER[original.lower()] = translated.lower() # <===== THIS LINE
  if locale is not None:
    set_locale(locale)
```
Now, if the line highlghted with _THIS LINE_ text is present, please change it to:
```
      TRANSLATIONS_LOWER[locale][original.lower()] = translated.lower()
```
otherwise the key lookup in ```translate``` function will raise an error:
```python
def translate(original):
  """Translate a given string."""
  if LOCALE in TRANSLATIONS: 
    if original in TRANSLATIONS[LOCALE] or original.lower() in TRANSLATIONS_LOWER[LOCALE]:
      return TRANSLATIONS[LOCALE][original]
  return original
```
##### Bug #2 - in the docs, not in the code.
Even if [Translations documentation page](https://anvil.works/library/localisation) doesn't mention it, remember to call the ```initialise``` method after ```set_dictionary``` and ```set_locale```.
```python
Translations.initialise('IT')
```
otherwise the TRANSLATIONS_LOWER dicitonary never gets built.

### Data formats
Not managed. Each localisation will need to change it by hand in cloned-APP code.

### Address data
Currently WGACA APP is relying on a hard-coded London-only streets DB. 

This DB must be localised by hand as well, at least until the main WGACA APP will refer to some kind of country-independent online street data service.

# History of Localisation topic
## Need for translation

Labels, texts, wordings used on the pages and in most gui-element has a language specific text which is hardcoded in the first MVP version. (made for UK)

Italy, Netherlands and Sweden expressed need to localise.

A manual harcoded effort per country could initially be faster to market but Peter and Aldo had a dialogue regarding automation and building a simplified onboarding experience for new countries and languages.

## Technical alternatives

There seemed to be two different approaches. Two different alternatives where discussed. One was related to using tools for looking through source code to automatically find text for translation. There where a need to perform an update on the MVP to make it language aware.

- One approach was using dynamic variables and a reference lookup source where the hardcoded text needed to be changed and replaced and the text needed to be put in another central source of reference.

- Another approach was using a similar one source for reference of translations but that could keep the sourcecode of existing hardcoded text to be unchanged and still be hardcoded. That approach used another way of registering each translatable component in the gui that needed to be translated.

## Emerging hybrid solution

Tommy saw a brilliant post by Saun. [A Translation module](https://anvil.works/library/localisation)

A dropdown to select the language for translation

[[images/translation/select_language_dropdown.png]]
 
Code snippets needed ( initial ... more was needed ... a bug showed later ...)

[[images/translation/code_snippets_neeeded.png]]

Aldo was “done” with a first iteration of a code that used a hybrid - yaml to get text out of source and
then generated the Translation according to the post I mentioned from Saun.

In my clone I exported my WGACAUKDEVTEST.yaml file.

[[images/translation/WGACADEVTEST.yaml.png]]

I executed specific code from Aldo to read yaml and to produce an output.py file.

[[images/translation/code_yaml_topy.png]]

It generated an output.py file which I then modified for the Swedish SE Locale and translation.

[[images/translation/output_se_1.png]]

The outputed py-file than served as the master for the snippets and instructions in how to update the different fields
in the right page in the app.

[[images/translation/output_se_2.png]]





In my fork I exported the project yaml file - execeuted the code to get the output.py generated

Aldo provided an instruction - with a step by step …

Tommy translated the text to swedish in to a copy output_se.py with code and instructions from Aldo.
Went to the Translation Core module from Sauns Translation Demo sample

Copy the existing Translation module
Created the same Translation module
Pasted the Translation code
Added a Dependancy to Translation module
Added from Translations import Translations in all pages
Added the snippets according to the instruction on all pages/forms
Addes the dictionary with the translation to the main/init
Tested just starting the project
First pages looked “OK”
Sample of a page translated to Swedish - SE -locale

[[images/translation/translated_sample_swedish.png]]

## Bug and Solution

Aldo found a bug and solution - reported back to Saun

[A Translation module bug and solution reported](https://anvil.works/forum/t/bug-in-localisation-library/4699)

The Translation module "worked" but had some issues with a "KeyError" message complaining on the locale was missing or incorrect for not succefully mapped entries in the dictionary.

[[images/translation/keyError_bug_solution.png]]

The following 2 lines where also needed:

    Translations.set_locale('SE')

    Translations.initialise('SE')


Tommy verified the bug - same behaviour - applied Aldos fix which fixed and solved the problem.

We still have to find more fields to translate. Some pages is not yet in the yaml-file. 
Other components such as Buttons, Dropdowns with text is not within the yaml. They do not have 'text' attribute.
Dropdown is a list of items as well and it is not sure how the Translate module yet support that.

Needs to be verified and checked with Saun

