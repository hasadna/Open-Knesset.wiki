- Add the {% trans "some message" %} to the HTML template you want to edit.
- Run `./manage.py makemessages -l he` 
- Find the english text you entered in `Open-Knesset/knesset/locale/he/LC_MESSAGES/django.po`, and add the translation in the placeholder bellow.
- Run `./manage.py compilemessages -l he`

Your done!