# PlateIQ Documentation
  In the plateiq Project we made image ocr which uses human AI via Mechanical Turk

## Dependencies
   Here i am showing some important dependencies.
   1. **Python = 3.5.0**
   2. **django=2.0.6**
   3. **djangorestframework=3.8.2**
   4. **boto=2.48.0**
   5. **gunicorn=19.8.1**

## Local Deployment
   To deploy locally run there command 
   1. **pip install -r requirements/local.txt**
   2. Go to the Postgres shell and Run
          **createdb plateiq-farm ;**
   3. **python manage.py migrate**
   4. **python manage.py runserver 0.0.0.0:8000**

## Production Deployment 
  To deploy On Heroku run there command on Heroku CLI. if you have some extra app on heroku then add -a  app_name in last of command after 1st command.
  1. **heroku create <App_Name> --buildpack https://github.com/heroku/heroku-buildpack-python**
  2. **heroku git:remote -a <app_name>**
  2. **heroku addons:create heroku-postgresql:hobby-dev**
  3. **heroku pg:backups schedule --at '02:00 America/Los_Angeles' DATABASE_URL**
  4. **heroku pg:promote DATABASE_URL**
  5. **heroku addons:create heroku-redis:hobby-dev**
  6. **heroku addons:create mailgun:starter**
  7. **heroku addons:create sentry:f1**
  8.  **heroku config:set PYTHONHASHSEED=random**
  9.  **heroku config:set WEB_CONCURRENCY=4**
  10. **heroku config:set DJANGO_DEBUG=False**
  11. **heroku config:set DJANGO_SETTINGS_MODULE=config.settings.production**
  12. **heroku config:set DJANGO_SECRET_KEY="$(openssl rand -base64 64)"** 
  13. **heroku config:set DJANGO_ADMIN_URL=admin**
  14. **heroku config:set DJANGO_ALLOWED_HOSTS=  # Set this to your Heroku app url, e.g. 'bionic-beaver- 
        28392.herokuapp.com'**   
  15. **heroku config:set DJANGO_AWS_ACCESS_KEY_ID=<AWS_ACCESS_KEY_ID>**
  16. **heroku config:set DJANGO_AWS_SECRET_ACCESS_KEY=<AWS_SECRET_ACCESS_KEY>**
  17. **heroku config:set DJANGO_AWS_STORAGE_BUCKET_NAME=<AWS_STORAGE_BUCKET_NAME>**
  18. **heroku config:set CURRENT_DOMAIN_URL=https://<App_Name>.herokuapp.com**
  19. **heroku config:set MTURK_REST_NOTIFICATION_URL=https://<App_Name>.herokuapp.com/external_hit/workersubmit**   
  20. **heroku authorizations:create -d "getting started token"**
  21. **heroku config:set HEROKU_API_KEY=<Token_generated_in_above_command>**
  22. **heroku config:set HEROKU_APP_NAME=<APP_NAME>**
  23. **heroku config:set MTURK_HOST_URL=<mechanicalturk.sandbox.amazonaws.com or mechanicalturk.amazonaws.com>**
  24. **heroku buildpacks:add https://github.com/heroku/heroku-buildpack-google-chrome.git**
  25. **heroku buildpacks:add https://github.com/heroku/heroku-buildpack-chromedriver.git**
  26. **heroku addons:create rediscloud**
  27. **git push heroku master**
  28. **heroku run python manage.py migrate**
  29. **heroku run python manage.py createsuperuser**
  30. **heroku run python manage.py collectstatic --no-input**
  31. **heroku run python manage.py check --deploy**
  32. **heroku open**

 ## Logical Explanation
   Basic idea of the project is that we have collection of images which is store in Aws S3 bucket and we have csv file which have datail of url of the image,goldtext and invoiceid. then to save csv data in model we use a custom management command parse_csv.
 ### Logic of parse_csv management command  
  In the custom command we pass the file_name by argument ***--parse_csv** and then handle the file and read the 
   csv file by Dictreader and save the data by column in Image Model.  
 **python manage.py parse_csv --csv_file File_name**  
 After saving the detail in Image Model we create Hit for Images by using Create_Hits management command.
  ### Logic of create_hits management command  
  to create a hit we need three models HitSettings for,Hits and Images. here we have two argument, first 
 **image_limit** that tell how many images we have to use and second is **label** that gives the instance of HitSettings and from Hitsetting we get the some variables like no_of_confirmation,Title,no_of_image_in_hit.
then after we start iteratet the no_of_images and in every iteration we first we make a group of image which have number goldtext if they exist then set value of no_of_confirmtion to 1 other wise it will remain as initial then after we create a instance of Hits model which generated with Hitsetting and pass these value on boto create_hit function and after response we change the status of image from unprocessed to processing , save the Hitid in our Hits model and with Hit model.Here we also set the Boto rest Notification for get notification when some event occurs like AnswerSubmit.   
 ### **python manage.py create_hits --label=somevalue --image_limit=limit**  
 if we want to check and manage our hits, go by the link **http://Domain_name/review_turkers/** and login as snadbox hit or production hit. you also see the Hit on Mturk Worker side 
## Answer Submission 
 When a answer is submitted by a worker on worker Mturk then a AnswerSubmission event occurs and we got a request from Mturk on the url which is set on rest_Notification at create hit time.  
In the Request we get AssignmentId,HitId. we use the assignmentId to get WorkerId of worker who submit the answer then we first check the worker object is exist for the workerid,if exist the left it otherwise create a new column in worker with workerId after save answer the  in TurkedText Model with orctext,hit_id with hits instance Im_file with image Instance  
### Gold_text consequence  
if the answer of image have goldtext then we check that worker answer is matched with goldtext or not.if matched then save answer as confirmed text ,make the image processing to processed and update the response count and worker accuracy and approved the answer.if not match then make image unprocessed and update the worker accuracy.   
### Last answer submission 
when the last answer submitted the we check the number of distinct workers associated with hitid in Turkedtext model if the value greater than or equal to no_of_confirmation and turkedtext model contain a ocrtext more than or equal to 75% from distinct worker exits for a worker id then save ocrtext in confirmed text and make image processed and after iteration update the response count and worker accuracy and no consequence follow this then at last iteration make image unproceessed
## Admin page configuration  
 For Admin interface we are using django jet,to implement jet in djago we install django-jet and add jet and jet-Dashboard in settings app.for admin we made a custom admin page which is dashboard.py and give a reference this in a variable of settings variable JET_INDEX_DASHBOARD.in admin interface we have option to
start celery and stop celery. 
### Celery Configurations 
 **Run on local Local**  
    To run celery on local you have to run this command **celery -A  plateiq_farm worker -l info -B** in teh root directory  and to stop ctrl+enter    
**Run on Production**  
  here we  are using Celery with Redis .we use celery as a scheduler to create hit in some periodic time.to initially we get a folder taskapp in the plateiq-farm form cookie-cutter.in taskapp we created a file task.py in which we write the function to call the create hit command. for scheduling we import the task.py in settings and set a celery_beat settings like what is the periodic time, function for scheduling.we also need to add celery command in ProcFile and give a name of command like create_hit.  
to run celery we have two options 
1. we can run from heroku cli by scaling up the celery dynos  
**heroku ps:scale create_hit=1**
and for stop use **heroku ps:scale create_hit=0**
2. from Django Admin Interface we have options for starting and stoping celery which is implemented by using Heroku3 api of heroku written in python. at here we created two views written in dashboard_module_view.py which call the starting dynos function by heroku api that start the celery and as like for stop celery. 