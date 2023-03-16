# Installing virtual env
`python -m venv venv`

# Installing requirements
`pip install -r requirements.txt`

# Keys
Copy keys into `varasto/` folder

# Migrations
`python manage.py migrate`

# Create Superuser
`python manage.py createsuperuser`

# Initialization
http://<host_name>/initialize

# Super user settings
http://<host_name>/admin/varasto/customuser/

* Set superuser Role to **superuser**
* Select **Storage staff** permission 
* Add **Administrator** group
* Specify 
   * First name, Last name
   * Phone number and Email
   * Personal code
   * Photo


### Done







