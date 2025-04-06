This document is to show how to run and use a running application.

# Run the application
* You can follow the steps in the [deployment document](https://github.com/bjleatherman/CS690-Final/wiki/Deployment-Documentation) to run it in your
local environment.

# Reminders
* Upon launching the application, the user will be shown any `reminders` that were set.
    * Turing the reminders off will be covered below
    * The user should press the `enter key` to dismiss the reminders and enter the program

![image](https://github.com/user-attachments/assets/8526055e-856d-4219-97b0-ed6b95edb044)

***

# Main Menu
* The user is presented with 3 different options in the root menu and the option to exit the program.
* The menus can be navigated via the `arrow keys` and the `enter button`
    * `Refuel Options` - Log fuel purchased, view fuel purchase history, edit fuel purchase history
    * `Maintenance Options` - Log maintenance events, view maintenance events, edit maintenance events
    * `Reminder Options` - Set reminders, edit reminders, toggle alarms
    * `Exit` - Exits the program

![image](https://github.com/user-attachments/assets/9dc4d8e3-9e70-497f-aacf-ca6e6bae5632)

***

## Refuel Menu
* When the user selects `Refuel Options`, they are taken to the refuel menu. Here they are presented with 2 choices and the option to go back
    * `Add Refuel Event` - Log information about a new fuel purchase
    * `All Refuel Events` - View and edit past refuel events
    * `Go Back` - Go back to the root menu

![image](https://github.com/user-attachments/assets/b07aef05-0ac7-4841-87e8-7106f66d4683)

### Adding A Refuel Event
* When adding a refuel event, the user will be prompted to enter 3 values
    * The amount of fuel purchased (unit agnostic)
    * The current odometer value of the vehicle (unit agnostic)
    * The amount of currency spent at the pump (unit agnostic)

![image](https://github.com/user-attachments/assets/5e7acea4-ea69-4409-b178-3b1c7f73fc1b)

### Viewing All Refuel Events
* Upon selecting the `All Refuel Events` option, the user will be shown all of the refuel events that have been entered.
* The `arrow keys` can the `enter key` can be used to navigate and select a refuel event for editing
    * `Any Event` - Edit the event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/397c2fb6-9036-4ec0-85c1-0d4c556dff42)


### Editing Refueling Events
* When the user selects an event to edit, they will be presented with all of the fields that can be edited, the option to delete the event, and the option to go back
* The `arrow keys` can the `enter key` can be used to navigate and select a field for editing
* The Header text for this page will show the initial values for  all fields for the current refuel event
    * `Edit Date : ---` - Takes the user to a sub menu where they can enter a new `DateTime` string to update the date of the fuel purchase
    * `Edit Fuel Added: ---` - Takes the user to a sub menu where they can enter a new value for the amount of fuel added
    * `Edit Odometer: ---` - Takes the user to a sub menu where they can enter a new value for the odometer of their vehicle at time of purchase
    * `Edit Cost: ---` - Takes the user to a sub menu where they can enter a new value for the cost of the fuel
    * `DELETE` - Gives the user the option to delete the current event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/77f90eaa-b243-404b-a58a-1e499524b0a7)

![image](https://github.com/user-attachments/assets/297776ab-a36c-4ce4-8f8a-6b8f7a52b5cb)

![image](https://github.com/user-attachments/assets/61af6df5-0a0c-4060-9b9b-b5371be83c73)

![image](https://github.com/user-attachments/assets/210355d3-3225-47fc-a276-09a080047299)

![image](https://github.com/user-attachments/assets/dbf58293-aa16-40f9-81a0-762e6317c021)

***

## Maintenance Menu
* When the user selects `Maintenance Options`, they are taken to the maintenance menu. Here they are presented with 2 choices and the option to go back
    * `Add Maintenance Event` - Log information about maintenance performed
    * `All Maintenance Events` - View and edit past maintenance events
    * `Go Back` - Go back to the root menu

![image](https://github.com/user-attachments/assets/eaf303c3-87c1-4800-b765-66da7a7dc290)

### Adding A Maintenance Event
* When adding a maintenance event, the user will be prompted to enter 3 values
    * The type of maintenance performed
    * The current odometer value of the vehicle (unit agnostic)
    * The amount of currency spent (unit agnostic)

![image](https://github.com/user-attachments/assets/ab556c02-3d94-4af9-8916-da019409e65a)

### Viewing All Maintenance Events
* Upon selecting the `All Maintenance Events` option, the user will be shown all of the maintenance events that have been entered.
* The `arrow keys` can the `enter key` can be used to navigate and select a maintenance event for editing
    * `Any Event` - Edit the event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/26a29706-6cd6-479d-814e-2a937f9df4a8)

### Editing Maintenance Events
* When the user selects an event to edit, they will be presented with all of the fields that can be edited, the option to delete the event, and the option to go back
* The `arrow keys` can the `enter key` can be used to navigate and select a field for editing
* The Header text for this page will show the initial values for  all fields for the current refuel event
    * `Edit Date : ---` - Takes the user to a sub menu where they can enter a new `DateTime` string to update the date of the fuel purchase
    * `Edit Maintenance Type: ---` - Takes the user to a sub menu where they can enter a new value for the type of maintenance performed
    * `Edit Odometer: ---` - Takes the user to a sub menu where they can enter a new value for the odometer of their vehicle at time of purchase
    * `Edit Cost: ---` - Takes the user to a sub menu where they can enter a new value for the cost of the fuel
    * `DELETE` - Gives the user the option to delete the current event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/12a8dac8-b39d-4efc-b72a-0105f7469503)

![image](https://github.com/user-attachments/assets/e1b59f0f-85c5-45d0-bb45-9e7eba130876)

![image](https://github.com/user-attachments/assets/76c3c798-c046-495c-8a67-ba177229f519)

![image](https://github.com/user-attachments/assets/fe2c8733-dacb-41b4-b1d6-0eee0d02b835)

![image](https://github.com/user-attachments/assets/29f97457-6a2b-4c7c-9fa2-0bef068c43eb)

![image](https://github.com/user-attachments/assets/d22c494e-4b5a-4ed7-b06c-93445e05059e)


***


## Reminder Menu
* When the user selects `Reminder Options`, they are taken to the reminder menu. Here they are presented with 2 choices and the option to go back
    * `Add Reminder` - Create a new reminder
    * `All Reminder Events` - View and edit currently added reminders
    * `Go Back` - Go back to the root menu

![image](https://github.com/user-attachments/assets/08cae471-9352-446d-91e1-23bb4168e2d5)

### Adding A Reminder
* When adding a reminder, the user will be prompted to enter 2 values
    * The Name for the reminder that they are setting
    * The `DateTime` that the reminder will go off (Note Alarms that are set for the past will be automatically set to silent. they can be turned on in the `All Reminder Events Menu`)

![image](https://github.com/user-attachments/assets/c710317d-9501-429b-a858-2c2532883a5f)

### Viewing All Reminder Events
* Upon selecting the `All Reminder  Events` option, the user will be shown all of the reminder events that have been entered.
* The `arrow keys` can the `enter key` can be used to navigate and select a refuel event for editing
    * `Any Event` - Edit the event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/14bea7f8-6043-4a09-82ab-2a23a774c164)

### Editing Reminder Events
* When the user selects an event to edit, they will be presented with all of the fields that can be edited, the option to delete the event, and the option to go back
* The `arrow keys` can the `enter key` can be used to navigate and select a field for editing
* The Header text for this page will show the initial values for  all fields for the current refuel event
    * `Edit Reminder Text: ---` - Takes the user to a sub menu where they can change the text of a reminder event
    * `Edit Reminder Time: ---` - Takes the user to a sub menu where they can enter a new `DateTime` string for the alarm to be associated with
    * `Turn Alarm: [ON/ OFF]` - Allows the user to toggle if the alarm will be displayed when the program starts and if the `Reminder Time` is in the past
    * `DELETE` - Gives the user the option to delete the current event
    * `Go Back` - Returns the user to the previous menu

![image](https://github.com/user-attachments/assets/133faf22-ec01-4f7f-8e2d-e6e9f856159d)

![image](https://github.com/user-attachments/assets/da109765-4b61-4fe9-8061-d8362a0afb84)

![image](https://github.com/user-attachments/assets/8ff6a838-b161-4c44-b7cd-2a1753266030)

![image](https://github.com/user-attachments/assets/e8362336-9173-4b8a-a83c-f6362b8a9df4)
