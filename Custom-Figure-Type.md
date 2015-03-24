Custom figure types are useful for adding new interactive elements to you publications. To get started login to the OSCI Toolkit Authoring Tools (Drupal).

Figures are nothing more than content types and can be added via the Drupal administration interface. For this tutorial we will be creating a custom video figure.

## Step 1

Navigate to the Add Content Type page of the Drupal admin

/admin/structure/types/add

## Step 2

Name your new figure type and click the the "Save and add Fields" button.

For our example we added a title of "Custom Video"

## Step 3

By default Drupal will create a title and body field. If you do not need the body field you can remove it here.

Add any additional fields and click the "Save" button at the bottom of the page.

For our example we added a Video URL Field.

## Step 4

Next select the "Manage Display" tab and then click on the "ePub" pill link.

Set the fields to be utilized by the figure to display as default (or whatever you need them to be displayed as for your custom figure).

Save the display settings.

## Step 5

Now that the figure type has been created it needs to be made available to the sections where content is entered.

Using the Drupal admin, navigate to the Structure -> Content Types page (admin/structure/types)

Click the "manage fields" link for the section content type.

## Step 6

Click the edit link for the field "Figure"

## Step 7

In the "Content Types that can be referenced" section, select your new figure type. Then save the settings for this field.

## Conclusion

You have now added a custom content type and made it available for use as a figure. It will not show up in the autocomplete when entering figures into a section.