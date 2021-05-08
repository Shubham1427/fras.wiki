Refactoring performed:

## frecapi.py file:

- Some logic was common in both get_face_encoding and get_face_encoding_b64.
- So I put it out as a seperate function named get_face_encodings_from_image and call it from both of them
- Any change to this method will now be reflected in both the calling methods so it increases maintainability of the code. Earlier, changes needed to be done in both.

## views.py file:

- Completed a TODO: check ownership to make the view function more secure. I checked the user that is looged in should either be a superuser or the must have the ownership of the known face object to be able to update it.