load the project
```
git clone https://github.com/vchrombie/grimoirelab-sortinghat/
git checkout muggle
```

django backend
```
mkdir venv && python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pip install django-cors-headers wheel
pip install mysqlclient==2.0.1 PyJWT==1.7.1
./manage.py migrate --settings=config.settings.devel
./manage.py createsuperuser --settings=config.settings.devel
./manage.py runserver --settings=config.settings.devel
```

vue ui app
```
cd ui
yarn install
yarn serve
```
