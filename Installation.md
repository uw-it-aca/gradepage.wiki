
Prerequisites

    A Python installation (3.6 or greater)
    pip or easy_install
    git

Step-by-step

    If you don't have it already, install virtualenv:

    $ pip install virtualenv

    if you don't have pip, you may be able to:

    $ easy_install virtualenv

Checkout the master of the gradepage project:

    $ git clone git@github.com:uw-it-aca/gradepage.git

        OR https://github.com/uw-it-aca/gradepage.git

Turn gradepage into a virtualenv:

    $ virtualenv gradepage   

    Activate your virtualenv:

    cd gradepage
    source bin/activate

Install required Python packages with pip:

    $ pip install .

Create a django project in the gradepage dir:

    $ django-admin.py startproject project .

    That '.' at the end is important!

Modify at least the following settings in project/settings.py:

        Add to your INSTALLED_APPS:

            'compressor',
            'django_user_agents',
            'supporttools',
            'userservice',
            'persistent_message',
            'rc_django',
            'grade_conversion_calculator',
            'uw_saml',
            'course_grader.apps.CourseGraderConfig',

        Add to your MIDDLEWARE:

            'userservice.user.UserServiceMiddleware',
            'django.contrib.auth.middleware.PersistentRemoteUserMiddleware',
            'django_user_agents.middleware.UserAgentMiddleware',


        Add to TEMPLATE_CONTEXT_PROCESSORS (may not exist in current django versions, so entire list):

            TEMPLATE_CONTEXT_PROCESSORS = (
            'django.contrib.auth.context_processors.auth',
            'django.core.context_processors.debug',
            'django.core.context_processors.i18n',
            'django.core.context_processors.media',
            'django.core.context_processors.static',
            'django.core.context_processors.tz',
            'django.contrib.messages.context_processors.messages',
            'django.core.context_processors.request',
            'course_grader.context_processors.user',
            'course_grader.context_processors.has_less_compiled',
            'course_grader.context_processors.debug_mode'
            )

        Add: 
           AUTHZ_GROUP_BACKEND = 'authz_group.authz_implementation.all_ok.AllOK'
           
    
Map urls to the gradepage app by adding the following to urlpatterns in project/urls.py:

    url(r'^', include('course_grader.urls')),
    url(r'^i18n', include('handlebars_i18n.urls')),
    url(r'^support', include('userservice.urls')),
    url(r'^restclients', include('restclients.urls')),

Create the gradepage database    

    $ python manage.py syncdb

You should now be able to run your development server:

    $ python manage.py runserver 0.0.0.0:<your port>


