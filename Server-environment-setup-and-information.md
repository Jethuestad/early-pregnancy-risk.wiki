### Setting up the Python and Django environment
1. Go to `server` folder
2. Create a python virtual environment `python3 -m venv epr-env`
3. Activate the virtual environment:
   - Windows: `epr-env\Scripts\activate`
      - Note: If you're using PowerShell you have to [enable scripts](https://superuser.com/questions/106360/how-to-enable-execution-of-powershell-scripts).
   - Linux & MacOS: `source env/bin/activate`
4. Install dependencies `pip3 install -r requirements.txt`
5. Go to the **epr** folder: `cd epr`
6. Delete the file and folders underneath. This is because loading fixtures may not work.
   - db.sqlite3
   - /migrations
   - /\_\_pycache\_\_
7. Make migrations `python3 manage.py makemigrations`
8. Synchronize the database `python3 manage.py migrate`
9. Populate the database using the data.json fixture. Run the command `python3 manage.py loaddata ./epr/fixtures/data.json`  
10. The environment should now be working, use `python3 manage.py runserver` to start the server.
    - Access the admin panel at http://127.0.0.1:8000/
    - Username: admin
    - Password: w2frCKuXTZrjj5C

### Errors during setup
If the error `Could not load contenttypes.ContentType(pk=7): UNIQUE constraint failed: django_content_type.app_label, django_content_type.model` occurs, then you need to rename all `"pk"` keys to `"id"` in the `contenttypes.contenttype` model manually, this is done inside the `/fixtures/data.json` file. Should be around 15 keys.

### Creating new fixtures
Use the function: `python3 manage.py dumpdata --indent=2 -v 2 -o data.json`
This file should be placed inside the `fixtures` folder. 

Before pushing the fixtures, you should rename all `"pk"` keys to `"id"` in the `contenttypes.contenttype` model manually.

### Endpoints
Communication to the server is done by sending requests to various endpoints.
- **/calculate/<lang_code>**
   - Methods: **POST**
   - Response body:
```json
{
    "success": true,
    "payload": [
        {
            "complication": "Gestational Diabetes Mellitus",
            "severity": 4,
            "risk_str": ">50 % of pregancies",
            "risk_score": 53
        },
        {
            "complication": "Gestational Diabetes Mellitus",
            "severity": 4,
            "risk_str": ">50 % of pregancies",
            "risk_score": 53
        }
    ]
}
```

### Exceptions
We utilize custom exceptions on a granular level in order to make debugging easier
| Status Code  | Status Name | Status Message  | Extra detail  |
|---|---|---|---|
|  400 | Bad JSON Exception  |  Ill-formated JSON! Please reformat and try again | Could not parse JSON  |
|  405 |  Method Not Allowed |  Expected {} method but got {} method instead |   |
| 500  | Internal Server Error  | Unexpected Error  | Used for otherwise uncaught exceptions  |

### Useful links
* [Django Documentation](https://docs.djangoproject.com/en/3.1/)
* [What is a REST API?](https://en.wikipedia.org/wiki/Representational_state_transfer)