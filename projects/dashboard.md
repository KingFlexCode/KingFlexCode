[← Back to my profile](../README.md)

# Looking up a driving lesson

At the school, “What time is my lesson?” usually comes with a second question. “Where do I meet the instructor?” I built this early dashboard to put both answers on the same screen.

[View the original HTML and JavaScript](https://github.com/KingFlexCode/Driving-lessons-online-scheduler/blob/main/index.html)

## From lookup to schedule

The student enters a name and phone number. I used the same plain form controls people already know from their phones.

![Dashboard lookup form showing the original example placeholders](../assets/lookup.png)

The page calls a local API, then uses JavaScript to build one row per lesson. The status column lets someone check a past lesson and find the next one without switching views.

![May 4 is completed and May 11 is scheduled. Both lessons meet at the office.](../assets/lessons.png)

*I captured these screens from the original frontend with fictional responses in place of the local API. No student records were used.*

## What I’d change today

A name and phone number are easy to know about someone else. Before using this design with real records, I’d require a verified session and have the server decide which lessons that student can see.

I’d also give an empty schedule and an unavailable server different messages. If I’m standing outside waiting for a lesson, “You have no appointments” and “We couldn’t load your appointments” mean very different things.
