MVP Details

* A dashboard to display a list of phone call entries
  * Should be able to display the phone call entries with basic information available in list format: number, urgency, basic descriptor / name
  * Should be able to sort the list based on specific criteria (start out with name / phone number - area code, etc)
  * Should be able to filter the list based on specific criteria (see above point)
* A form to enter new phone call information
  * Fields required for a new entry:
    * Name (first / last)
    * Number
    * Brief note / overview of the call
  * Fields that are optional for a new entry:
    * Additional notes (in log entry form, consisting of a timestamp and a text field for notes / information)
    * Urgency of the call (low, medium, high)
* A form to edit / update existing phone call information
  * This form will be populated with the existing entry, and will allow for editing of the following fields:
    * Name
    * Number
    * Description
    * Urgency
    * Addition of notes (previous notes cannot be updated / edited - only new notes can be added)