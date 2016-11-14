Im still trying to figure out how things are laid out in your project.
Looks like your using the built in user model
I tried creating a user with the email fake@umbc.edu and it crashes the website with key_error
line 65 in views.py
            user = get_object_or_404(User, pk=request.session['user_id'])
I assume you already created the user with the email 
Ill keep trying to work with this

