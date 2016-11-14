List of Errors found but not resolved::

After attempting to create the same user
IntegrityError at /create_user/

line 56 in views.py
new_user = User.objects.create_user(first_name=request.POST['first'], username=request.POST['email'], email=request.POST['email'], password=request.POST['password'])


should'nt crash site but should throw error message of some sort



