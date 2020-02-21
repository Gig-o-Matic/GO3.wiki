* go2 has a custom jinja filter called "html_content" that turns \n into <br> which is used for band descriptions and stuff where people wanted to use html styling. Maybe consider moving to md or something anyway. For now used the django 'linebreaksbr' - make sure that works right
* band_info when making google maps link subs in a "+" for every space. consider using split/join filter - make sure it works: {{the_band.hometown.split|join:'+'}}
* band_info dealing with odd-length section lists
* replaced all .key.urlsafe() with just .id
* member_info "truefalse.html" thing
* tranlation strings - UK version had a different time_format which appears in the gig edit page. Probably a cleaner way to do that.


Features to consider dropping:
* "public" calendar feeds for bands