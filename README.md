# Welcome to Django!
Learn Django!!

### Prerequisites:
Python Installation - Python 3.10 and above
Django Setup:
pip install Django

1. Verify Djanngo Setup:
   ```
    $ python -m django --version
   ```
2. Create a directory djangotutorial
   ```
    $ mkdir djangotutorial
    ```
3. Bootstrap the new django 
  
   ```
    $ django-admin startproject mysite djangotutorial
    ```
   This will create djangotutorial/mysite. Startepoject structure:
   
   djangotutorial/
    manage.py
    mysite/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py

6. Verify the development server:
     ```
       $ python manage.py runserver
    ```

   <img width="1015" height="395" alt="image" src="https://github.com/user-attachments/assets/d769cf32-9f6e-43fd-9bc6-ce47d2e4f849" />

    Now that the server’s running, visit **http://127.0.0.1:8000/** with your web browser. You’ll see a “Congratulations!” page, with a rocket taking off. It worked!
   
   <img width="1360" height="687" alt="image" src="https://github.com/user-attachments/assets/7a7b509f-5d44-42f0-b9fd-1f10a692357d" />

8. Create you custum app: Polls App
  Write your first view at **polls/views.py**
  Define URLconf for **polls/urls.py**
  Define root URLconf at **mysite/urls.py**

  After wiring index view into URLconf run:

    
    $ python manage.py runserver


  
  **Polls app:**
  App running at - http://127.0.0.1:8000/polls/

  
  <img width="1360" height="688" alt="image" src="https://github.com/user-attachments/assets/ff3df9fc-6639-4fba-8ea4-8bea77b09f5b" />


**Reference:** https://docs.djangoproject.com/en/5.2/intro/tutorial01/
