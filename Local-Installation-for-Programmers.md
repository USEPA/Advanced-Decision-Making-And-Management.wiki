# Local Installation

## Please refer to the User Manual (UM) and SOPs

[Software Configuration Management (SCM)](https://qatrack.epa.gov/media/sop_tab/1399/G-LMMD-SOP-1399-0_SCM_signed.pdf) SOP for more information.

## Prerequisites

### Install VS Code https://code.visualstudio.com/insiders/

1. Install PostgreSQL on developer machine. (mysql not approved dbase)
2. Created dyoung11 user for postgres.
3. Created empty database "adam".

### Edit settings.py:
* ALLOWED_HOSTS = ['127.0.0.1', 'localhost']
* DATABASES:
  * 'USER': 'dyoung11',
  * 'PASSWORD': 'do not show',
  * 'HOST': 'localhost', #/opt/bitnami/mysql/tmp/mysql.sock

* pip install -r requirements.txt
* python manage.py migrate
