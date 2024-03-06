Gig-o-Matic uses the standard Django template and [translation mechanisms](https://docs.djangoproject.com/en/4.2/topics/i18n/translation/). These are quite fancy and can do a lot of things, but the vast majority of translations in the gig-o just uses the basics. They work thusly:


In the main project directory, you'll find a subdir called *locale*. In there is a set of subdirs, one for each language the gig-o knows about. Under there a couple of levels you'll find *django.po* which is the strings file that contains the translation from a "translation string" in the UI template to the specific language. For almost everything, the translation string *is* the English version of the string, as you'll see.

Let's add a string. In a template, enclose a string that you will want a translation for in a {% trans %} tag, like so:

`{% trans "testing-ing-ing" %}`

When you look at the template at this point, because there's no translation existing and Django doesn't know what to do, it will just show "testing-ing-ing". If you open the *django.po* file under en_US at this point you won't find "testing-ing-ing" in there anywhere.

Now we have a string to translate sitting in a template but the translation tools don't know about it. So run `django-admin makemessages -a` in the main project directory. This will add the string to the .po files for every language. If you open the en_US django.po file now, you should see:

    #: templates/registration/login.html:12
    msgid "testing-ing-ing"
    msgstr ""

The first line is a comment, telling you which template & line has the translation string. If you move the string someplace else, next time you run *makemessages* this will be updated.

The second line is the message id, which is what is in the {% trans %} block.

The third line is the translated string. Because we haven't told the system what to translate the string to, the empty string means "Use the msgid as the text." So, because the templates use English strings as the message ids, you'll never have to update the en_US messages.po file - they can all just translate to empty strings.

If you look in the django.po files for the other languages, you'll find that they also have entries for the new string and they also don't have translations. So let's make the Italian messages.po (in locale/it/LC_MESSAGES/django.po) show something else. In that file, find the msgid "testing-ing-ing" and make it look like this:

    #: templates/registration/login.html:12
    msgid "testing-ing-ing"
    msgstr "Ciao!"

So now when we look at the template you've been editing, it should say "Ciao!" where it used to say "test-ing-ing" - but before it can do that, we must "compile" the messages. You'll have to do this whenever you update the django.po files.

`django-admin compilemessages`

This will update the *django.mo* files that are sitting in the directories with the *django.po* files and are what django actually uses to find the strings it displays. Now when you look at the template you'll see "testing-ing-ing" but if you switch the language to Italian (it's in your profile) you'll see "Ciao!"

When you check this into git, technically you only need the django.po files since they just get compiled into the django.mo files but I just check them all in. Just make sure the .mo files represent the most recent updates to the .po files - if they get out of sync the wrong strings will display and it'll be hard to debug.

That's it. There are advanced topics like adding a language and accessing translated strings from inside the code, but those aren't needed very often and you can ready about them in the django docs!