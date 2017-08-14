Data Initialization
===================

This page describes what to do when the website is just deployed.

## For Meeting Functionality
### Add Members
Go to admin page and add members (website/members).

### Set Present Rotations
Go to admin page and set the rotation (meeting/present rotations). A presenter is scheduled after presenters with lower order, and the presenter with smallest order is scheduled after the one with largest order.

### Add at least One Meeting History
Go to admin page and add meeting history (meeting/meeting historys).

#### Add Present Histories (Optional)
Go to admin page and optionally add present histories (meeting/present historys).

### Configure the Auto-updater
Go to admin page and add a scheduled task (django q/scheduled tasks) with the following configuration:
- Func: `meeting.tasks.weekly_update`
- Schedule Type: Weekly
- Next Run: The time holding the meeting

### Configure the Automatic Email Notification
Go to admin page and add a scheduled task (django q/scheduled tasks) with the following configuration:
- Func: `meeting.tasks.send_meeting_notification`
- Args:
  - The first argument is the base URL of the site. Ex: `'https://covart.csie.ntu.edu.tw'` (including the quote)
  - The second and following arguments are recipients of the notification.
    - Ex 1: 'covartcsieorg@googlegroups.com'
    - Ex 2: 'covartcsieorg@googlegroups.com', 'hsuwc@csie.ntu.edu.tw'
- Schedule Type: Weekly
- Next Run: The time holding the meeting

### Configure the Rollcall Email Notification
To send an email to notify presenters to perform the rollcall, go to admin page and add a scheduled task (django q/scdheduled tasks) with the following configuration:
- Func: `meeting.tasks.send_rollcall_notification`
- Args: The base URL of the site. Ex: `'https://covart.csie.ntu.edu.tw'` (including the quote)
- Schedule Type: Weekly
- Next Run: The time slightly before the meeting starts

## For User Auth
### Create Users for each Member and Connect
This can be simply done with the admin page. However, to create users with no password, doing this from shell is more convenient.

```bash
$ source venv/bin/activate
$ python manage.py shell
```
```python
>>> from django.contrib.auth.models import User
>>> User.objects.create(username='his-username')
```

After users created, go to the admin page for members and connect the user of each member.

### Connect each User to the Social Account (Google)
For each user to allow login with google account, create a **User social auth** record like this:
- User: the user to connect
- Provider: google-oauth2
- Uid: the **email** of the google account the user connect to
- Extra data: keep the default