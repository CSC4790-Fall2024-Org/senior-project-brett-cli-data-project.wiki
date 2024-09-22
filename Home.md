## Sep 8 - Sep 14

Spent the week trying to get an initial TUI done and something to work off of. I knew I wanted to use Go, and through some research, there were two main libraries that are capable of making pretty nice TUIs. Tview was a simpler option with prebuilt views that you could use. However, it was sort of limited with creativity, and you can not really do anything outside of the view they had built.

I ended up settling on the second option, which was Bubbletea, which is sort of more similar to a frontend web framework. The basic idea is that it is composed of a "model" that defines the state of the program. This model is capable of a few methods that run the program, update the state of the model from certain events and data, and then render the UI based on the state of the program.

It was actually more straightforward than I thought at first glance; most of the commands are pretty boilerplate, and a lot of the terminal rendering is abstracted away in easy-to-use methods. Overall, I am pretty happy with the library so far, and I think I have a good base to work off of as I begin to add more of the data pipeline logic into the UI. 

##### Initial View of the TUI
<img width="753" alt="Screenshot 2024-09-14 at 12 54 58 AM" src="https://github.com/user-attachments/assets/56a09e76-7dd7-4825-b9ea-d5e1de59d3e8">

This is the welcome screen with the horrible name that I came up with (data pipeline...terminal...pipeterm!). There is an "action/menu" bar at the top that gives you some options to get around the user interface, They are pretty static right now with some hardcoded data in them, but the functionality of navigating around the UI is almost there. I still want to tweak the design more, as it is not entirely where I want it yet.

There are a few things that I am working out right now, like when I add a pipeline, the prompts are doing some weird text wrapping for the entry in the selections (Image below). I am not sure how I will change this as it is a built-in function with bubble tea, and I don't see why it would be doing this, but I need to dig in more. I am also running into some issues with terminal window resizing, which kind of ruins the whole UI until you shut it down and start it up again.

<img width="737" alt="Screenshot 2024-09-14 at 1 04 10 AM" src="https://github.com/user-attachments/assets/49392df7-3d07-41ab-ac14-fd812e8fa048">

Overall, I made more progress than I thought I would on the UI piece, but I still have a long way to go to get it looking and functioning like I want.

jdob: ✅ 
* As for the name, my team jokes that it's one of the hardest parts of the industry. I've seen some really crap ones; Pipeterm is actually kinda cool.

## Sep 15 - Sep 21

This past week mostly consisted of getting one data ingestion script completed. I used the simple salesforce API, which I am somewhat familiar with from using it an internship. Part of this was creating a development sandbox site on Salesforce and setting up some fake data in a report that I could pull down. The script is by no means finished, but I wanted to at least get the workflow started for future development. I also started on the Monday.com integration, but I might focus on Salesforce for now, just to simplify the process, then go back and add other data sources later.

I also spent a lot of time researching how to set up the data lake for the application. The big question that I had was how I would create the querying service for the files that I was storing. I considered a couple of options; there was writing one myself, which requires complex system-level programming. This is the most interesting, but I'm concerned about the amount of time this could take, which means the rest of my project might suffer. There are other tools that are set up for what I am trying to do, but I think I have settled on Duck DB. This is a query engine/database that is built for analytical purposes and workloads. It is also set up for local deployments but can also hit external endpoints in AWS S3 or GCP cloud storage. This db will allow me to query files in my local filesystem like a database using SQL. I have to figure out how to do the ETL and find schemas.

Next week, I plan on fine-tuning the Salesforce ingestion script and trying to find a way to connect it to my CLI. I also want to get a plan for how I am going to implement Duck DB in my application.

jdob: ✅ 

## Sep 22 - Sep 28

## Sep 29 - Oct 5

## Oct 6 - Oct 12

## Oct 13 - Oct 19

Fall Break, no status needed

## Oct 20 - Oct 26

## Oct 27 - Nov 2

## Nov 3 - Nov 9

## Nov 10 - Nov 16

## Nov 17 - Nov 23

## Nov 24 - Nov 30

Thanksgiving Break, no status needed
