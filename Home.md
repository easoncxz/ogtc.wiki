Welcome to the ogtc wiki!

# Deployment setup

This is a static, clientside-only app. It's deployed on to Netlify here:

- <https://easoncxz-ogtc.netlify.app/>

I pointed a CNAME record to that address:

- <https://ogtc.easoncxz.com/>

```
$ dig ogtc.easoncxz.com
;; ...

;; ANSWER SECTION:
ogtc.easoncxz.com.	3599	IN	CNAME	easoncxz-ogtc.netlify.com.
easoncxz-ogtc.netlify.com. 19	IN	A	54.206.19.82
```

Netlify took care of using Let's Encrypt to set up an SSL certificate for me.

Manage the deploy here:

- <https://app.netlify.com/sites/easoncxz-ogtc/overview>