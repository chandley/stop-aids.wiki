By default Rails applies a same-origin policy, which restricts Ajax requests to pages served from the Rails server. This is vexing if you are trying to setup Ajax queries on pages served by a different server (e.g. node).

We set up Cross-Origin Resouce Sharing in the application_controller - this should relax the restriction.

[this article gives good background](http://www.tsheffler.com/blog/?p=428)

If this approach does not work you can try server-side proxying