This link explains what to do in order to get the proper setup for static files in production

https://devcenter.heroku.com/articles/django-assets#automatic-collectstatic

This is a short summary of steps:

1. settings.py

`# Static files (CSS, JavaScript, Images)
# https://docs.djangoproject.com/en/1.7/howto/static-files/

BASE_DIR = os.path.dirname(os.path.abspath(__file__))
STATIC_ROOT = 'staticfiles'
STATIC_URL = '/static/'

STATICFILES_DIRS = (
    os.path.join(BASE_DIR, 'static'),
)
`