The cloud deployment is via Amazon Web Services.

It is a mix of Cloudformation and Chef configuration.

The Cloudformation is here:
https://github.com/camsys/hart/tree/master/cloudformation

The Chef repository is here:
https://github.com/camsys/hart/tree/master/chef-repo


## Gotchas
* During the initial rollout, the /api/api was redirected to /api via mod_rewrite.  It Sean Barbeau found issues with this redirect.  At issue was this:
```
RewriteRule ^/api/api(.+) /api$1 [R,T] 
```
The above redirect re-encoded some of the URL parameters breaking them for the android.  Its not clear if this is an improper encoding issue with the adroid or a fault of apache encoding.  The fix is this:
```
RewriteRUle ^/api/api(.+) /api$ [PT]
```
The "P" flag tells apache to proxy internal instead of redirecting.