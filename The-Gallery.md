To add images to the gallery:

- Add the images to the `static_resources/gallery_photos` directory
- Run `python manage.py collectstatic`
- Run `python manage.py makegallery`

The gallery images can have captions added in the admin site.

To remove images from the gallery:
- Delete the image from the `static_resources/gallery_photos` directory
- Run `python manage.py collectstatic`
- Run `python manage.py cleangallery`

Note that if you simply remove the images from the admin site, **they will return the next time `makegallery` is ran**.

A feature is in progress to simplify these steps.