# cx_Freeze packaging issue

gevent does not work well with cx_Freeze after packaging. This seems to be a problem within cx_Freeze and could be workarounded like following. I already experienced this problem and solved it on Apr. 2015, but forgot AGAIN as of now(Oct. 2015), rofl. Let's not make this happen again :3

https://bitbucket.org/anthony_tuininga/cx_freeze/issues/42/recent-versions-of-gevent-break

> If you try to package a gevent project (tested with gevent-1.0rc3 on Ubuntu 12) you will will get the following > error when the package is run:
> 
>     Traceback (most recent call last):
>       File "/usr/local/lib/python2.7/dist-packages/cx_Freeze/initscripts/Console.py", line 27, in <module>
>         exec code in m.__dict__
>       File "test_thread.py", line 20, in <module>
>         q = queue.Queue()
>       File "/usr/local/lib/python2.7/dist-packages/gevent/queue.py", line 59, in __init__
>         self.hub = get_hub()
>       File "/usr/local/lib/python2.7/dist-packages/gevent/hub.py", line 169, in get_hub
>         hub = _threadlocal.hub = hubtype(*args, **kwargs)
>       File "/usr/local/lib/python2.7/dist-packages/gevent/hub.py", line 268, in __init__
>         loop_class = _import(self.loop_class)
>       File "/usr/local/lib/python2.7/dist-packages/gevent/hub.py", line 198, in _import
>         return _import(path[-1])
>       File "/usr/local/lib/python2.7/dist-packages/gevent/hub.py", line 210, in _import
>         x = __import__(module)
>       File "ExtensionLoader_gevent_core.py", line 22, in <module>
>       File "ExtensionLoader_gevent_core.py", line 9, in __bootstrap__
>     AttributeError: 'module' object has no attribute 'path'
> 
> After some investigation I found that this happens because cx_Freeze's __bootstrap__ code mistakenly loads gevent's os module, rather than the stdlib's os module.
> 
> This can be worked around by changing this line(cx_Freeze/freezer.py#L25) as follows:
> 
>     import imp, sys
>     os = sys.modules['os']
> 
> I'm not sure this is the best solution, but it works.