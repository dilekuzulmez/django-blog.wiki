## **Kullandığım Komutlar**

 mkdir django

 cd django/

 virtualenv -p python3 myvenv

 source myvenv/bin/activate

 pip install django==1.10

 django-admin startproject mysite .

 cd mysite/

 python manage.py migrate

 python manage.py runserver

 python manage.py startapp myblog
 
 python manage.py runserver
 
 python manage.py createsuperuser

 python manage.py runserver
 
 git init

 vim .gitignore


 git status

 git add -A

 git commit -m ":package:" 

 git remote add origin https://github.com/dilekuzulmez/django-blog.git

 git push -u origin master

 python manage.py runserver

 git commit -m "Changed HTML file for mysite :bowtie:"
 
 python manage.py shell

 git commit -m "Changed template for can see database posts :eyes:"

 git commit -m "Added CSS, view and template :page_with_curl:"

 python manage.py runserver

 git commit -m "Added view for update and create in mysite"

 git commit -m "Updated README.md :ribbon:"