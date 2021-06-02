Steps to test the Student Survey:

1. Go here: /admin/structure/webform/templates
2. Click 'select' next to 'Student Survey' to select the webform template
![skitch](https://user-images.githubusercontent.com/3948808/42056114-45fd9aee-7ae7-11e8-8258-7873ce6c6dc4.png)
3. Fill out the popup form with some data and submit
4. On following page, click settings in top bar:
![skitch 2](https://user-images.githubusercontent.com/3948808/42056193-8a5a3e86-7ae7-11e8-93aa-45752b544b6b.png)
5. On settings page, fill in the salesforce id for the campaign:
![skitch 4](https://user-images.githubusercontent.com/3948808/42056262-c6aeb574-7ae7-11e8-836b-79be22e9cb89.png)
6. Save the form
7. Open the 'build' tab:
![skitch 6](https://user-images.githubusercontent.com/3948808/42056366-fa43e0ee-7ae7-11e8-9876-efce669e55db.png)
8. Click Add element.
9. Select 'Student Survey Rating'
![skitch 8](https://user-images.githubusercontent.com/3948808/42056417-22894846-7ae8-11e8-83ea-659dd0d67164.png)
10. Fill our form, including Salesforce ID. This will be provided by the Salesforce admins, but we can use any string for the test.
11. Save the elements
12. This data should persist when reloading the page.
13. After you create the webform go here and import the xml from banner: /admin/config/system/student_survey_settings. This would be the list of users who we want to show the form to. This list will overwrite any previously uploaded lists, but the caches will need to be cleared for the new list to be used.
14. Place the Student Survey block in the Content region, here /admin/structure/block
15. Select whatever survey you want to show from the dropdown on the Student Survey block configuration screen
16. Then login as one of the selected students (or add yourself to the list), you should be hit with a popup, refresh the page and it will go away. Log out, and back in, and fill it out
17. Then hit /student_surveys/SOMESALESFORCEID?api-key=XXXXXXXXXXXX to see the responses. You may have to mimic responses or carefully choose your question id based on which one the student got to really see it work 
18. To disable the student survey, disable the Student Survey block

## Deployment Notes
1. Merge to master
2. When pushing up to TEST and LIVE, you'll need to run `drush cim` to enable the survey module.

## Troubleshooting
1. If one of the questions is blank, try rearranging them on the backend (i.e. move the top one below the second one) and hit save.

