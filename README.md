# trackly - **your life, tracked**

A single-page life planner that I built for myself and then cleaned up so anyone can use it. trackly keeps my day, my to-dos, my habits, my journal and my money in one calm place, in one file, with no app to install and no account needed.

![trackly](assets/myday.png)

## Why I made this

I used to struggle a lot with tracking my to-dos. My tasks were spread across sticky notes, my phone, random chats and my own memory, and by evening I had no idea what I had actually done. Habits were worse. I would start something, forget to log it, lose the streak and give up.

So I built one board that I keep open in my browser all day. I check it in the morning to see my routine and priorities, and I check it at night to tick things off and note how the day went. Once it became the one place I trust, planning stopped feeling like extra work. The more I used it, the more small comfortable tracking features I discovered, and that is exactly why I am sharing it. Give it a few days of real use and it starts to fit around your life instead of the other way around.

## Try it

Pick whichever is easiest for you. You do not need to pay for anything.

1. Open the live page: https://sakshiagarwal142.github.io/trackly/
2. Or download the file and open it offline. Download `index.html` from this repo, then double click it. It opens in your browser and works with no internet.

Both ways give you the full app. The only difference is where your data is saved, which I explain in the "Your data stays yours" section below.

## The one habit that makes it click

Keep it open as a pinned tab in your browser, or save it to your home screen on your phone. Glance at it in the morning and tick things off at night. That small loop is the whole point. When the board is always one click away, you actually use it, and that is when the tracking starts to feel effortless.

## How editing works everywhere

There is one `Edit` button at the top right. Tap it and the whole board turns editable. While you are in edit mode you can:

- Add new items with the box at the bottom of any list
- Rename anything by tapping the text
- Reorder items with the up and down controls
- Delete anything with the small cross or delete control
- Add a heading inside a list to group things

Tap `Done` when you are finished. Nothing is locked, so treat every example on the board as a starting point and make it yours.

Two more controls sit at the top:

- Refresh reloads the board
- Undo last change reverses your most recent edit, so you can experiment without worry

## Every feature, tab by tab

### My Day

This is your home screen for the day. It shows a greeting, the date, and a progress ring that fills as you finish your routine. You get two routines, one for Weekday and one for Weekend, because most people do not want the same plan every day. Tap the Weekday or Weekend switch to see each one. Each routine step has a time range and a circle you tap to mark it done. There is a small calendar button that shows your routine completion over the month, so you can see your streak build up. Below the routine is Priorities, a short list of what actually matters today.

### To-do

A month calendar for planning day by day. Pick any date and add the things you want to do that day. As you tick items off, the day fills in. Days where you finished everything look different from days you missed, so at a glance you can see how a week or month went. This is for time based planning, which is why it is separate from Lists.

### Lists

Your reusable checklists, like a shopping list or a packing list. Each list can hold items and headings, you can reorder them, and there is a search box to find something fast across all your lists. These are the lists you come back to again and again, not tied to any single day.

### Career

The same list tools, set up for work and growth. It starts with a Goals list and a Links and contacts list, so you have one place for what you are working toward and the people and links you need. Rename these or add your own.

### Journal

A simple journal with one entry per day. Write as much or as little as you like, and set a mood for the day. You can view it as a Calendar to jump to any date, or switch to All entries to read everything in one scroll. There is search here too, so past notes are easy to find.

### Finance

Two parts. Income sources is a short list of where your money comes from. Money log is a running record grouped by month. For each entry you note what it was, the amount, and whether it was money Received, money Spent, or Tab money (money set aside or owed). Each month shows a total, so you can see spending at a glance. A short guide inside the page explains how to log daily spends and upcoming bills, so you are never caught off guard.

![Finance](assets/finance.png)

### Vision board

Your big goals for the year, shown as sticky notes with a progress bar at the top. Add a goal, and mark one done to watch the bar fill in. It is the picture of where you are headed, kept on its own tab so it stays easy to glance at and hard to ignore.

![Vision board](assets/vision.png)

### More

This tab holds the habit tracking and support tools.
- Trackers. Habit trackers like exercise, reading, water, or anything you add. Tap a day to mark it done, see the current week, step through months, and watch your streak and monthly count grow. You can add your own trackers and hide the ones you do not use.
- Weekends. A weekend only checklist shown as a grid across the Saturdays and Sundays of the month, for the things you only do on weekends.
- Mindset. A set of cards for notes to yourself, reminders and motivation.
- How to use. Quick tips built right into the page.
- History. A list of your recent changes, which pairs with the Undo button so you can see and roll back what you edited.
- Backup. Download a backup of everything as a file, copy it as text, or restore from a file or a pasted backup. Good to run once in a while so your data is safe.

![Trackers and weekends](assets/more.png)

## Your data stays yours

Your entries are saved in your own browser on your own device. There is no sign up and nothing is sent anywhere by default.

- If you use the downloaded file or the live page while signed out, everything saves locally in that one browser. Use the Backup tools in the More tab to move your data or keep a copy.
- If you open it as a Claude artifact and are signed in, it syncs privately to your own account so you can pick it up on another device. Even on a shared link, your data is private to you and nobody else can see it.

Either way, you can download a full backup any time from the More tab.

## It is a template

Everything you see on first open is an example to show you how each part works. Replace it all with your own. If you opened an older copy of the board before, it refreshes those example sections to the latest version once, and then leaves your own edits alone.

## Under the hood

- One `index.html` file. That is the whole app.
- Plain HTML, CSS and JavaScript. No build step, no framework, no dependencies.
- Works offline once the page is open.
- No tracking and no server of your own to run.

## Make it yours

Fork this repo or just download `index.html`, open it, and start editing on the board itself. If you want to change how it looks or works, everything lives in that one file.
