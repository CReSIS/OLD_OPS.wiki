This page contains information relevant to debugging Django views. This page is still in development. 

Things to note: 

1) The createPath view is logged by python to /cresis/snfs1/web/ops2/django_logs/createPath.log. This log can be used to monitor progress and track down potential inefficiencies during large path insertions. 

2) The debugView.py script located in the /var/django/ops/ops/ directory can be used to debug views on the server line-by-line using an IDE such as eclipse.