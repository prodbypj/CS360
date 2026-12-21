What I built
I developed an Android app for people who need help keeping track of upcoming events. I had things like work shifts, appointments, and assignment deadlines in mind. Users can create an account, sign in, and add, edit, or delete their own events. They can also turn on text reminders.

Designing the screens
The first thing I wanted someone to see after logging in was what they had coming up next. I put the events in date and time order so users would not have to scroll through everything they added to figure that out.
I used the same form for adding and editing events. If an appointment gets moved back an hour, the user can open the event and change just the time. I also used date and time pickers so users would not have to guess how to type either one. I gave reminders their own settings screen so users could start adding events without setting up text messages first.

How I approached the code
I started with the screens I built in Project Two and worked through what needed to happen when someone tapped each button. For example, saving an event meant checking the required fields, saving the information in SQLite, and updating the event list.
I kept the database code in EventStore.java and the reminder code in Reminders.java. I would use that approach again because it gave me a clear starting point when I needed to track down a problem.

Testing the app
I ran the app in the Android Studio emulator and then built and tested the APK. I had some trouble getting the emulator running at first. Once I got that sorted out, I was able to confirm that the installed app worked too. That extra step was worth doing because building the APK alone could not tell me what someone would experience after installing it.

A challenge I worked through
One challenge was figuring out what should happen if someone wanted to use the app but did not want to give it permission to send texts. I made the app ask for permission when the user tries to turn on reminders. If they decline, the app tells them reminders are off and lets them keep managing their events. I wanted users to know exactly what their choice affected.

What I am most proud of
I am most proud of how I connected the event list to the database. Each event belongs to an account, and the app uses the signed-in user's ID to look up their events. When someone changes the date of an event, the list refreshes and shows it in the right spot. Seeing an event move to its new spot was one of the clearest ways I could see how the work I did in Project Three brought my original screen design to life.
