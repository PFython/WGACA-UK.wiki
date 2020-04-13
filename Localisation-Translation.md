**Need for translation**

Labels, texts, wordings used on the pages and in most gui-element has a language specific text which is hardcoded in the first MVP version. (made for UK)

Italy, Netherlands and Sweden expressed need to localise.

A manual harcoded effort per country could initially be faster to market but Peter and Aldo had a dialogue regarding automation and building a simplified onboarding experience for new countries and languages.

**Technical alternatives**

There seemed to be two different approaches. Two different alternatives where discussed. One was related to using tools for looking through source code to automatically find text for translation. There where a need to perform an update on the MVP to make it language aware.

- One approach was using dynamic variables and a reference lookup source where the hardcoded text needed to be changed and replaced and the text needed to be put in another central source of reference.

- Another approach was using a similar one source for reference of translations but that could keep the sourcecode of existing hardcoded text to be unchanged and still be hardcoded. That approach used another way of registering each translatable component in the gui that needed to be translated.

**Emerging hybrid solution**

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

![[images/translation/code_yaml_topy.png]]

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

**Bug and Solution**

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

