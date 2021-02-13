### Setting up the Python and Django environment
1. Go to `server` folder
2. Create a python virtual environment `python3 -m venv epr-env`
3. Activate the virtual environment:
   - Windows: `epr-env\Scripts\activate`
   - Linux & MacOS: `source env/bin/activate`
4. Install dependencies `pip3 install -r requirements.txt`
5. Synchronize the database `python3 manage.py migrate`
6. The environment should now be working


### Useful links
* [Django Documentation](https://docs.djangoproject.com/en/3.1/)
* [What is a REST API?](https://en.wikipedia.org/wiki/Representational_state_transfer)