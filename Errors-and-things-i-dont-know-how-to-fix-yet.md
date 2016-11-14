Im still trying to figure out how things are laid out in your project.
Looks like your using the built in user model
I tried creating a user with the email fake@umbc.edu and it crashes the website with key_error
line 65 in views.py
user = get_object_or_404(User, pk=request.session['user_id'])

Ok it only happened after first creating the user
After attempting to create it again I got
IntegrityError at /create_user/

line 56 in views.py
new_user = User.objects.create_user(first_name=request.POST['first'], username=request.POST['email'], email=request.POST['email'], password=request.POST['password'])



