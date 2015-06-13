
# Misc Templates


## Correctly get user IP address on heroku
~~~
def request_ip(request):
    return request.META.get('HTTP_X_FORWARDED_FOR', '') or request.META.get('REMOTE_ADDR')
~~~
