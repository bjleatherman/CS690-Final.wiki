# Scenario: A Day in the Life of Daniel

_**Morning:**_

Daniel gets into his car and notices the fuel gauge is low. “Didn’t I just fill up last week?” he wonders. He can’t remember how much he spent or how long his last tank lasted. “It would be nice to track my fuel costs,” he thinks.
 
_**Late Morning:**_

While driving to work, Daniel hears a strange noise from the engine. “When was the last time I got an oil change?” he asks himself. He flips through old receipts in the glovebox but can’t find the answer.

_**Lunch:**_

At lunch, Daniel talks to a friend about car expenses. “I track my maintenance schedule,” his friend says. “It helps me avoid unexpected repairs.” Daniel realizes that his car is due for a tire rotation soon but has no system to remind him.
 
_**Afternoon:**_

Later in the day, Daniel receives a notification from his insurance company about renewal. “I should probably check if my last inspection is still valid,” he thinks, unsure of when he last had it done.
 
_**Evening:**_

As Daniel winds down for the day, he thinks about how much he relies on his car but feels unprepared when it comes to maintenance and expenses. “If I had a tool to log fuel usage, track service dates, and remind me about maintenance, I’d feel more in control,” he resolves.


***

# Business Requirements
A user is able to log fuel usage, track service dates, and receive reminders about service dates

## Use Cases and Functional Requirements

* **UC1: A user can log their fuel usage**  
  * [FR1: User can create a time-stamped fuel log event](https://github.com/bjleatherman/CS690-Final/issues/1)  
  * [FR2: User can enter how much gas was purchased](https://github.com/bjleatherman/CS690-Final/issues/2)  
  * [FR3: User can enter how many miles were driven](https://github.com/bjleatherman/CS690-Final/issues/3)

* **UC2: A user can view fuel usage**  
  * [FR4: User can view their previous entries](https://github.com/bjleatherman/CS690-Final/issues/4)  
  * [FR5: User can edit entries](https://github.com/bjleatherman/CS690-Final/issues/5)

* **UC3: A user can log a service event**  
  * [FR6: User can create a time-stamped service log event](https://github.com/bjleatherman/CS690-Final/issues/6)  
  * [FR7: User can enter how many miles were driven](https://github.com/bjleatherman/CS690-Final/issues/7)

* **UC4: A user can view service history**  
  * [FR8: User can view their previously entries](https://github.com/bjleatherman/CS690-Final/issues/8)  
  * [FR9: User can edit entries](https://github.com/bjleatherman/CS690-Final/issues/9)

* **UC5: A user can schedule a service reminder**  
  * [FR10: User can create a reminder for an upcoming service with a title and time](https://github.com/bjleatherman/CS690-Final/issues/10)

* **UC6: A user can view their reminder history**  
  * [FR11: User can view their reminder history](https://github.com/bjleatherman/CS690-Final/issues/11)  
  * [FR12: User can edit reminders](https://github.com/bjleatherman/CS690-Final/issues/12)

* **UC7: A user can receive a service reminder**  
  * [FR13: User can receive a reminder from the system when an event occurs](https://github.com/bjleatherman/CS690-Final/issues/13)  
  * [FR14: User can dismiss reminders](https://github.com/bjleatherman/CS690-Final/issues/14)  
  * [FR15: User can reschedule reminders](https://github.com/bjleatherman/CS690-Final/issues/15)

## Non-Functional Requirements
* **NFR1:** [Should be easy to use] (https://github.com/bjleatherman/CS690-Final/issues/16)
* **NFR2:** [Should be fast to use] (https://github.com/bjleatherman/CS690-Final/issues/17)

## Constraints
* **C1:** Project will be built in dotnet 8
* **C2:** Project will use a console UI
