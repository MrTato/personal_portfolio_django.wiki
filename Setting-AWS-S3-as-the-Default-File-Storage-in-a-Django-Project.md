# Setting AWS S3 as the Default File Storage in a Django Project

## Why am I writing this blog post?
It's often times tough and confusing to find a reliable tutorial that deals with these kinds of integrations, especially since **most tutorials use the deprecated way of connecting Django with AWS S3**. The connection is done with a package called ```django-storages```, but they have explained in their documentation how Django introduced a change in how static and file storage is configured. You can read about it here:
<https://django-storages.readthedocs.io/en/1.14.6/backends/amazon-S3.html>
These are the packages I am using as of the moment of this writing:
```
boto3==1.38.9
botocore==1.38.9
Django==5.1.1
django-storages==1.14.6
whitenoise==6.9.0
python-decouple==3.8
```
If you're new to this, welcome! If you've been googling for 5 hours how exactly you could configure this, I sincerely welcome you from the bottom of my heart.
### Installing Packages
1. Install necessary packages:
```bash
pip install boto3 django-storages python-decouple whitenoise
```
2. Go to ```{project_folder}/settings.py```
3. Add ```storages``` to your ```INSTALLED_APPS```
```python
INSTALLED_APPS = [
    # ... Your other apps
    'storages'
]
```
### Configuring AWS S3 bucket
Let's pause here. We will now configure the AWS S3 endpoint. (You can skip this part if you have already done this and you're actually stuck with the Django settings.)
First of all, the items we need to configure Django are the following:
* ```bucket_name```
* ```access_key```
* ```secret_key```
#### How do we get these?
That's the first obvious question. You first need to create an AWS account. Then you go inside the AWS S3 service. Let's start with creating the bucket:
1. Click on ```Create bucket```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/fcf7b14f-8bde-4551-9fa3-619afe1f30fc.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=euif9lzHkaqkvuxmNv2kUkE3O3g%3D&Expires=1746601920)
2. Provide a name to the bucket
3. Set it to ```General purpose```
4. Set ```ACLs disabled```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/0a6fd70a-65b2-4f75-a90b-6ea1f1c3ccc0.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=1z4e4Q3esroDOYjvEa3Nph4cnq0%3D&Expires=1746602433)
5. Disable ```Block all public access```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/61885cc0-6b24-4efb-9bc4-7a12add8bb3e.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=XAjZK917BzNpxf7g3e0vYA1S9t8%3D&Expires=1746602478)
6. Create the bucket. (Note: The other configurations are irrelevant for the connection to work)
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/bd08a24e-44af-4391-a36b-918302834842.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=8hfeXmdkf3WS%2FLqskUF1h%2BsuyLc%3D&Expires=1746602785)
7. Go inside the bucket, and then go to the Permissions tab
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/397a4eb9-6b67-4c6a-a7b2-22a4c9f48c72.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=P3OPXSQCZqHwiqagBGhrnBthGxM%3D&Expires=1746603009)
8. As you can see in the previous screen, I have configured a bucket policy. It goes as follows:
```js
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::{your-bucket-name}/*"
        }
    ]
}
```
Be sure to replace the value for ```your-bucket-name```

9. We can move on to the IAM service. Inside it, go to ```Users``` and click on ```Create user```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/b2a6af9a-de86-41bb-a78e-40edf104d154.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=ZC04KNUAEJqSArFcBe7Fb9jvpu8%3D&Expires=1746603152)
10. Provide a name for this user (this user will represent your Django backend api).
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/af9a7690-6d28-4d31-84ef-8c35ddccfe14.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=C7vnqS3bvRMFdNWp0WjAN7M5mIM%3D&Expires=1746603279)
11. Click on ```Attach policies directly``` and then on ```Create policy```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/e28cf08e-337f-4021-b46e-69ee529706e5.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=8sPXH665%2BszJ7vyn6UmjduXjEmQ%3D&Expires=1746603406)
12. Add the inline policy using the JSON editor. The inline policy would be this:
```js
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "Allow",
			"Effect": "Allow",
			"Action": "s3:*",
			"Resource": [
				"arn:aws:s3:::your-bucket-name",
				"arn:aws:s3:::your-bucket-name/*"
			]
		}
	]
}
```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/c28d70cd-3421-4f05-ab56-31c0c3f86581.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=io2xXKkBhSefpRkjWosEB21x2kI%3D&Expires=1746603527)
13. Click on ```Next``` and then on the confirmation page click on ```Create user```

14. Now that the user has been created, in the **Summary** section, you will see a button that says ```Create access key``` (you can also find this setting in the **Security credentials** tab). 
15. Click on ```Local code``` and then ```Next```
![](https://portfolio-media-bayardo.s3.amazonaws.com/markdownx/5fca53b0-c44c-4e4c-81dd-44f1f3c8026d.png?AWSAccessKeyId=AKIATH2XFGVUYW2CXC3M&Signature=jOaYNb4d7QNATk3MshwRjfaD7rA%3D&Expires=1746603894)
16. Set the description tag value (anything you want).
17. Now you will get your access key and secret. **Do not lose the secret. You will not be able to see this secret again, so go ahead and copy it in your ```.env``` file or somewhere safe.** _This value is sensitive and should not be shown to anybody aside from you._
We now have the pieces of data we needed from AWS. Time to go back to Django.
### Finish setting up Django
In ```settings.py```, you need to add the following:
```python
from decouple import config

STATIC_URL = 'static/'

STATIC_ROOT = BASE_DIR / 'staticfiles'

STATICFILES_DIRS = [
    BASE_DIR / 'api/static',
]

if DEBUG:
    MEDIA_URL = '/media/'
    MEDIA_ROOT = BASE_DIR / 'media'
    STORAGES = {
        "default": {
            "BACKEND": 'django.core.files.storage.FileSystemStorage',
        },
        "staticfiles": {
            "BACKEND": 'whitenoise.storage.CompressedManifestStaticFilesStorage',
        },
    }
else:
    STORAGES = {
        "default": {
            "BACKEND": "storages.backends.s3boto3.S3Boto3Storage",
            "OPTIONS": {
                "access_key": config('AWS_ACCESS_KEY_ID'),
                "secret_key": config('AWS_SECRET_ACCESS_KEY'),
                "bucket_name": config('AWS_STORAGE_BUCKET_NAME'),
            },
        },
        "staticfiles": {
            "BACKEND": 'whitenoise.storage.CompressedManifestStaticFilesStorage',
        },
    }
```
With this configuration, ```DEFAULT_FILE_STORAGE``` and ```STATICFILES_STORAGE``` would not be used. You can set ```STATIC_URL```, ```STATIC_ROOT``` and ```STATICFILES_DIRS``` to whatever values you want. The values I provided will work totally fine though.

18. Go to {project_name}/urls.py and add the following in order to serve media locally on development:
```python
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL,
                          document_root=settings.MEDIA_ROOT)
```
### Try out the project
```bash
# for collecting static files. Not related to AWS S3 but important
python manage.py collectstatic

python manage.py runserver
```
Your file uploads should now work with AWS S3. I hope this helped! Good luck out there!