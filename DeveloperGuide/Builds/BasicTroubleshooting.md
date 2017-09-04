Requested Access to Resources Denied
====================================

Issue  
A build fails with:

    requested access to the resource is denied

Resolution  
You have exceeded one of the image quotas set on your project. Check your current quota and verify the limits applied and storage in use:

    $ oc describe quota
