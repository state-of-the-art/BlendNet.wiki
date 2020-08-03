If BlendNet says "Something is wrong" or works incorrectly - it's the right place to find
the answer. BlendNet wants to automate the process as much as possible, but sometimes
environments are so much custom that the automation could work wrong. Let's check where you
can see the issues:

## Manager instance provisioning

This action actually uses bucket creation, bucket files upload, instance creation, autostarting
script that downloads the Manager scripts from bucket and runns them. After that Manager generates
CA and server SSL certificates and shares the CA certificate with Addon. Addon tries to connect the
Manager using ssl connection and the credentials from configuration (or generated ones).

What could go wrong here besides access to the GCP/Buckets from Addon:
* Error during the start of the Manager - check the serial console of the Manager instance for logs of
the "startup-script".
* Instance service account access - BlendNet using default account with access scopes, so Manager
should already have the required rights to access buckets & GCE.
* Firewall rules - Addon should have access to the newly created/started Manager port (default 8443)
on the external IP. So make sure that the rule was created by the Addon properly.

### Advanced users

Check the Blender stdout - run it using a console and you will see some debug messages from BlendNet.
If Blender is started without a console to check stdout - just restart it from the console and try to
reproduce your steps to see additional information about the issue.

Also if you know how python is working - you can add more debug output to the BlendNet addon - just
edit the sources in its directory, but please be careful.

### Getting support

If you got no clues - you always can as in the gitter chat (click on bage in the README.md) or create
an issue using this github repo, so we will try to help and adjust the automation to make sure it will
be fixed once and for all. But make sure you prepared all the required information about the issue -
you will need to describe your environment and prepare steps to reproduce the issue you see.