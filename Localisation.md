### Latest thought from Peter: 
How about I insert a simple custom comment in front of every line in my English code which I think needs localisation?  That's much quicker and less risk of typos than nesting functions to look up from a language dictionary, doesn't alter the actual code, and imho is more readable too.

For example:

    count=100
    # LOCALISE THE FOLLOWING LINE!
    print(f"I can count up to {count}")
    ...
    # LOCALISE THE FOLLOWING LINE!
    button.text = "Click me"
    ...
    # LOCALISE THE FOLLOWING LINE!
    text = "Hello " + """and good morning""" + user + '!  Your id is:', str(number) + "\n"
    ...
    # LOCALISE THE FOLLOWING LINE!
    time = datetime.datetime.now().strftime("%Y-%M-%D")
    ...
    # LOCALISE THE FOLLOWING LINE!
    english_plural = (english_singular + "i") if english_singular == "octopus" else (english_singular + "s")

You'd just need to write a utilty that:

1 Loops through all .py files in the Anvil hierarchy.

2 Builds an initial list of filenames and within that line numbers requiring localisation, plus the contents of that line currently.  This would be run once for each released version of WGACA to build up an 'index'.

3 Save the data somewhere that other users (not necessarily developers) can easily access and contribute.  I'm thinking Google Docs.  

4 Add columns to the data for each new language/localisation, and include the whole line including Python code, not just the language that needs translating.

5 Share with contributor and explain that they only need to offer translations for what they see between single quotes ('), double quotes (") or triple quotes (""").

6 Users can surely understand that print("Hello") needs to change to print("Ciao").

7 Translation is just one aspect of Localisations however (see later examples above).  Developers will need to get involved for those replacements but the mechanism is the same - insert the full Python line in the relevant Country column.

8 When ready, run a function which checks each row still exists in the latest version of each .py file and that the row contents is the same as the original index.  If all is correct, replace original line with new localised line.  Else, raise an error - the code may have changed between versions.

### From Anvil Docs
https://anvil.works/library/localisation

### From Anvil Forum
**What follows is a raw copy/paste of previous discussions about localisation in the Anvil Forum... volunteer needed to edit this down into the latest thinking please...**



aldo.ercolani
1d
Hi @tommy.hagvall and @WGACA
I was assigned 3 tasks by Peter at first but in the end I did not contribute to any of them.
Peter and I agreed on a change of plans, in part because we struggled trying to figure out how to effectively teamwork, in part because we needed to clarify a lot of open points in tasks #8 and #9 and last but not least the time I could dedicate to the initiative revealed not to be enough to meet Peter’s plans.
So in the end I did nothing of the three tasks initially assigned to me, and focused on having an italian-translated version of the APP released by Peter.
That said, Peter and I agreed that translation was not to be done “by hand”, but it was the right occasion to build some kind of translation tool.
I am focusing on that now.
The idea is basically this: each person willing to translate WGACA to another language starts by cloning the “reference” APP published by Peter.
Then translation takes two steps:
1.translating APP’s YAML file
2.translating all text strings written inside *.py source code. This second point needs a clean approach by the python coder, who should place all “language sensitive” strings in a separate .py source file. Otherwise, the hunt for strings in source code is a tough one.

I am now focused point 1)
The translator downloads the YAML file, uploads it into the tool.
The tool will parse the file and present the translator with a view on the strings keys, with enough context on APP / form so the translator can provide a good translation.
Translation will be stored in ANVIL’s Data Tables, so that subsequent editing of the same file will match APP/form/key and retrieve already available translated strings.
The tool will produce a translated version of the inpu YAML file.
The developer will upload that to Anvil.

The same approach could fit point 2)

But again, I am at a very early stage of it, having just found some YAML parsing python library and made my first tests with it.
Unfortunately, the time I can work on this is so small.

As for the experienced Dutch python developer Peter was talking about, I’ve not yet been contacted at all.
Maybe I missed his emails?

BR
WGACA
1d
2.translating all text strings written inside *.py source code. This second point needs a clean approach by the python coder

Oh dear… looks like I’ll have to ‘up’ my game!

Reply

WGACA
1d
Is the part of creating that first baseline of an English source of a vocabulary being the attribute to be mapped to another language. Is that structure completed ?

Realistically I’m not going to have much/any time to restructure the English that’s already inside my .py files so I think we have to be pragmatic here…

I was thinking of a list of mappings to intelligently (and hopefully safely) search and replace.

For example replace print("Hello_World") with print("Ciao_Mondo").

The fact it’s inside a print statement gives some level of reassurance that it can be safely replaced with a local language variant, whereas if you’d just globally replaced Hello_World with Ciao_Mondo you’d also possibly be changing any objects named Hello_World - which might be helpful for the local developer but I think it’s better to keep the code itself in English as a master reference, otherwise merging future versions is going to be a pain.

I’m learning as we go along, so I look forward to seeing what you come up with…

Reply

stefano.menci
1 
22h
For example replace print("Hello_World") with print("Ciao_Mondo") .

What about replacing print('Hello world') with print(lang['Hello world']) and defining a few lang modules like this:

lang-en.py
lang = {
  'Hello world': 'Hello world',
  'Hello moon': 'Hello moon',
}

lang-it.py
lang = {
  'Hello world': 'Ciao mondo',
  'Hello moon': 'Ciao luna',
}
Then all you need to do is import the correct lang-xx.py.

Most advanced editors (PyCharm, Notepad++) allow to do this with a regex find and replace.

1

Reply

WGACA
1 
21h
I like your thinking Stefano! Taking it one step further I imagine we could over-ride the print function to do the lang[string] lookup and save ourselves some editing.

from lang-it.py import lang

original_print = print
def local_print(expression):
    if type(expression) == str and expression in lang:
        original_print(lang[expression])
    else:
        original_print(expression)
print = local_print
Then:

>>> print("Hello world")
Ciao Mondo
>>> print(40+2)
42
However print isn’t the only place local language will appear, especially in Anvil where most output is set by calculation then changing .text attribute etc. . For example the status of an Offer or Request in WGACA might be something like this:

count = len(offers)
label_1.text = f"You have made {count} offers. Very generous of you!")
Hence my suggestion of search and replace e.g.

lang = {'label_1.text=f"You have made {count} offers.Very generous of you!")' : ' label_1.text=f"Hai fatto {count} offerte. Sei molto generoso!")'}

I’m not sure if this sort of case is already covered in https://anvil.works/library/localisation 1 but I need to step back now and focus on priority fixes and enhancements for WGACA. Thanks for contributing and I hope @aldo.ercolani and @tommy.hagvall will be able to move this forward from here…

All the best,
Peter

Reply

stefano.menci
21h
lang = {‘label_1.text=f"You have made {count} offers.Very generous of you!")’ : ’ label_1.text=f"Hai fatto {count} offerte. Sei molto generoso!")’}

If you use .format() instead of f strings you are still in business:

lang['very generous'] = 'You have made {} offers.Very generous of you!'
[...]
print(lang['very generous'].format(count))
