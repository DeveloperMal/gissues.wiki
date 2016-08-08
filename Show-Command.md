# Show Command

Viewing a single issue is easy with the `show` command. The `show` commands shows the issue with the issue number you provide. The issue can be open or closed. When you do the show command you will find information such as the title, issue number, body, the date and time it was created and the author.

To view comments see the `comments` command.

A basic usage of the `show` command looks like this:

```
$> giss wger-project/wger show 288
```

```
==================================================

<OPEN>[#288] Change the way you add meals
BY: nicomoccagatta [05/17/16 @ 13:23]
--------------------------------------------------

When you try to make a nutrition plan, I think it's a bit uncomfortable to add a time for the meal and then 
have to add the food at that meal. 
Maybe it should be better to set everything at once (time, ingredient and amount). 
If you think it's better, I could work on that :)
--------------------------------------------------
3 COMMENTS ...
==================================================

```



**EXAMPLES**

```
$> giss atom/atom show 10079
```

```==================================================

<OPEN>[#10079] Do not handle package activation exceptions in test mode.
BY: thedaniel [12/15/15 @ 23:32]
--------------------------------------------------

I've run into difficulty writing tests a few times when my package failed to activate but the test environment didn't have anything interesting in the console or test output indicating that's where it failed. 
In `package.coffee` we should just re-raise if we're in test mode rather than calling `::handleError`. 
I plan to do this today, just writing up this issue to remind myself when I switch contexts 
(or in case I never get to it!)
--------------------------------------------------
4 COMMENTS ...
==================================================

```


```
$> giss django/django show 6978
```

```
==================================================

<OPEN>[#6978] Don't set path_info to '/'
BY: frishberg [07/26/16 @ 15:29]
--------------------------------------------------

This addresses the root cause of the following problem:

`APPEND_SLASH` does not work on a project's root URL. Sample project url conf:

project/urls.py:

urlpatterns = [
    url('', include(project.main.urls, namespace='project'))
]

project/main/urls.py:

urlpatterns = [
    url('^$', IndexPage.as_view(), name='index'),
    url('^about/$', AboutPage.as_view(), name='about'),
    url('^faq/$', FAQPage.as_view(), name='faq'),
    ...
]


Django's `RegexURLResolver` class is instantiated with `^/` as its root URL (https://github.com/django/django/blob/1.9.8/django/core/urlresolvers.py#L152), and it is against this 
pattern that the request path is first matched before being checked against each URL pattern. For example, 
if the request path is `/about/`, the RegexURLResolver instance matches the leading `/` and runs the 
remainder of the string (`about/`) through each pattern. Essentially, this means that leading slashes 
in the request path are thrown away in matching patterns.

The request path is calculated from the `PATH_INFO` environment variable—except that the Django `WSGIRequest` class forces an empty string to a `/` (https://github.com/django/django/blob/1.9.8/django/core/handlers/wsgi.py#L86). That is, if `PATH_INFO` is 
an empty string, the URL resolver is still matching against `/`. Because of this behavior of the `WSGIRequest`
 class, Django's URL resolving mechanism cannot tell the difference between navigating to 
`http://example.com/my-project` and `http://example.com/my-project/`, since both result in the request path being `/`.

Before the URL resolution happens, Django's `CommonMiddleware` decides (https://github.com/django/django/blob/1.9.8/django/middleware/common.py#L76) whether it should force a 
redirect and append a slash to the current request path. It makes this decision in part by checking whether the 
current URL ends with `/`. If it does end with `/`, then no redirect happens. If the path is `/about`, 
the redirect still happens. If, however, the path is `/`, it already ends with `/` as far as Django 
is concerned. Therefore, no redirect is issued.

This bug is only noticeable when Django lives in a sub-path of the root of the domain. Therefore, even 
though the Django tests passed after I made this change, I am not confident that it really solves the problem. 
I am hoping someone can recommend the best way to test this problem, and to verify that it does not cause 
other problems.
--------------------------------------------------
4 COMMENTS ...
==================================================

```