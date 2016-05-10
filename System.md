#### System Schedule
The system has a scheduler that performs some functions periodically. To run the schedule for only one time, run the following command:
```
$ php artisan schedule:run
```
To synchronize the schedule run, add this cron entry to the server:
```
* * * * * php /path/to/artisan schedule:run >> /dev/null 2>&1
```
Schedule commands can be found in `app/Console/Kernel.php`. Current commands are set to one minute for development. You can set them to more reasonable values in case of production.

The current available functions are:
##### - Send Confirmations
When events end, notifications are sent to registrants to promote them for attendance confirmation. This task can be done asynchronously
```
$ php artisan confirmations:send
``` 
