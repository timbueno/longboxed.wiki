In one Vagrant console run the Celery app:

`celery -A longboxed.tasks worker`

In another Vagrant console: 

1. `python`

2. `import longboxed.tasks`

3. `longboxed.tasks.get_new_comics.delay()`

Look at the Vagrant console running the Celery process, it should indicate comic books are being added to the database.