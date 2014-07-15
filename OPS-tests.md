This page covers the basics of automated testing of the OPS django application. Documentation on Django tests can be found [here](https://docs.djangoproject.com/en/1.6/topics/testing/overview/). Python's unittest documentation can be found [here](https://docs.python.org/2.7/library/unittest.html#module-unittest).

 The resources that make OPS automated testing possible are located at `/var/django/ops/opsTests/`. 

## How to run tests
* The following lines of code can be entered into a terminal and will initiate the tests defined in `/var/django/ops/opsTests/testOps.py`:
```bash
cd /var/django/ops
source /usr/bin/venv/bin/activate
python manage.py test opsTests/
```
* Errors will be output to the terminal if any are encountered.

## When to run tests
Tests are used to ensure the application functions without returning explicit errors. Running automated tests should not replace normal testing of changes to OPS that may produce unexpected behavior. Nevertheless, it may be a good idea to run tests for a variety of reasons, including: 

* Whenever major changes to code are made.
* Before pushing commits.
* For testing modifications to code.
* Debugging revisions or additions to existing Django views.

## How to add new tests
New tests should be defined in `/var/django/ops/opsTests.py` when new views are added. It may also be necessary to alter existing tests if an existing view is altered dramatically or new functionality introduced. 

New tests should follow approximately the same pattern as existing tests:

```python
def test_deleteLayer(self):
	# Set the json string that will be sent to the view
	jsonStr = '{ "properties": { "lyr_name": "fixtureTest" } }'
	
	#Create the request from the above app & jsonStr
	request = self.factory.post('delete/Llyer',{'app':'rds','data':jsonStr})
	#Get the response
	response = self.views.deleteLayer(request)
	
	#Check the status
	self.checkStatus(response)
```

## More
* More coming soon!