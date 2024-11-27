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

This week was basically more researching on how I was going to implement the Querying part of my project. I was doing some work with DuckDB and think I will definitely be able to get this to work, so I think what I might do is try to get the duckDB process implemented first, then if I have time, try to see what it would be to implement my own query engine. There is some decently low level stuff you need to do to accomplish this, but it could give me a reason to learn Zig, as I know there are some new database tools written in this language. 

In addition to what I said above, I did some fine tuning to the frontend CLI of the application, I fixed a bug with executing the python script within the cli, where it would cause some of the components of the CLI to get shifted around the view of the terminal. I also added a new progress bar when calling the Python script. It looks like this:


<img width="474" alt="Screenshot 2024-09-28 at 7 03 48 AM" src="https://github.com/user-attachments/assets/1eb75013-42a1-4888-b765-2008480fd2b9">



This next week I really need to focus on the data lake part of this application, that is getting the data loaded into a directory that we can query from and setting up the query editor within the CLI, hopefully using duckDB. Also have to start look at writing the connection to the BI tools such as tableau.

jdob: ✅ 

## Sep 29 - Oct 5

This week, I was able to make a lot of progress on the application. The main thing I was able to accomplish was to enabling the duck db integration to do live queries within the CLI. An example of the query can be seen below:



<img width="1763" alt="Screenshot 2024-10-04 at 10 32 40 PM" src="https://github.com/user-attachments/assets/42c99df4-32f4-4597-abad-df517e9332db">


This is an example of the query output using a SQL editor inside of the cli. To accomplish this I first set up a data lake that is created in the users ~/.local/share directory; from there depending on what service you selected in the create pipeline tab, it will define a new datalake for the service that you select, and all future ingestions from the service, will add another csv to that directory with its timestamp as part of the file name, so all of these combined csv files can be queried inside of the cli as one big table.

In addition to the SQL functionality that I added, I cleaned up the codebase and the cli in general. I changed the tui to take up the entire terminal window when it is running and did some centering, so everything looks a little better. I also broke the code into different files for each component of the bubble tea framework. This makes it a lot easier to work on. I thoroughly enjoyed how it can be broken out into packages and compile everything in that package, even when they are in different files. This is the first time that I kind of broke away from OOP fundamentals, and it was honestly quite enlightening. The fact that I could organize code in different files and not use classes, seems intuitive and efficient.


Overall, I made good progress getting where I want to go. I am running into some trouble that I have to figure out. The SQL editor needs some escape logic where I can refresh an editing window for the SQL, as right now, I kind of get stuck after I write a query and execute it. I also will need to add a more comprehensive editor. I wonder if there is a way I can embed a vim session in my window so that you can have a more natural SQL experience. This coming week I also want to work on more data connectors, and figure out a way for the user to bring their own data rather than relying on prebuilt data ingestions. Once this is done I need to start on the pipeline functionality and have a way to view the health of the pipeline. 

jdob: ✅ 

## Oct 6 - Oct 12

This week, I spent some time fine-tuning some of the parts of the applications. Specifically, I wanted to change the way text is rendered on the screen. Before, I was basically doing a string builder that would append characters onto the input string based on keypresses received from the Bubbletea app. This worked but was not an efficient way to edit text as you could not jump around characters. To solve this, I used a charm tool that allowed you to create text inputs or text areas for longer inputs. I got the text area working for the SQL query, which is a much nicer way to edit text. There are some things that I want to improve on, but overall, I am pretty happy with how it turned out. 

Other than that, I cleaned up the repo to make the project easier to develop. I wrote two quick bash scripts that allow you to develop using live changes on the application. It worked somewhat well, but it was still better than relaunching the cli everytime I changed something. Overall this week mainly was quality of life improvements. This next week I want to start on the byod functionality and also start working on visualization connectors.

jdob: ✅ 

## Oct 13 - Oct 19

Fall Break, no status needed

## Oct 20 - Oct 26

This week, I honestly was not able to get much done as I was sick most of the week. However, I did try to mess around with some small tweaks that need to be fixed. I still had some control flow issues where certain screens would cause problems navigating to other screens. For example, when I was in the query editor, pressing the ESC key would cause the entire program to exit when I needed it to go back to the data-lake select page to query other data lakes. There were other similar problems across the app that I started working to fix, and I think it will make it more stable in general. I also started to fix the Query editor, where the window can cause strange artifacts from the terminal to get left on the screen. I am still working on it, but I definitely want to get this completely fixed before the end of the project to make it more presentable. 

Going on to next week and the rest of this sprint, I want to get the query editor completely fixed, but I also want to get the rest of the project closer to the finish line. This will include setting up the end of the pipeline, where we are able to connect the data to third party tools. I also want to really work on the Bring Your Own Data functionality because if this actually gets used, I don't think the few native connectors will be good enough for the complex workflows people face. They will need a way to upload their own ingestion scripts, with a set of rules that will allow this tool to work for it and manage their pipelines. Once this is all in place, I do want to release this app, that will be downloadable with package managers. If not at least make it easy to clone the repo and run the go executeable.

jdob: ✅ 

## Oct 27 - Nov 2

This week I was able to get my first draft of the "bring your own data functionality". This was accomplished with some Python that will take a Python file path as an argument and parse the files based on a set of rules. All the script has to have is an "ingest_data" function that will return a pandas dataframe. From this my script will execute that function get the data frame and store it in the defined data lake. I then have a new feature on the front end that will accept user input of the absolute path to their specific script file, and they can format it however they would like from there. 

There were small blockers to getting this done. The Python part was not hard, but the front-end piece of formatting the UI took several hours to get working. Dealing with text input in Bubble Tea is never trivial, and it was difficult to get it working for this use case and pass the path strings around the application to get it working how I wanted. 

Next week, I want to clean up some of the UI pieces for this new feature and start making the SQL functionality more robust. In addition, I want to get started on the piece that will connect the data lake to external tools for visualization.

jdob: ✅ 

## Nov 3 - Nov 9

This week I did some cleanup to take out some leftover stuff that I was trying in the beginning that I am not longer using. Other than that I did not get to much more done. but this next week I want to work on the SQL editor more to make the workflow better and more intuitive. After that, hopefully get started on Dashboard connections to get a way to visualize the data in the data lake.

jdob: ✅ 

## Nov 10 - Nov 16

This week, I primarily focused on getting the connections set up to external sources. There were a couple of ways I could have done it, but the most straightforward way would have been to have the user install drivers for each service to connect to. I did not think this was sufficient because I want this to be flexible and do not want the user to install drivers to use Tableau, Grafana, or others.

So what I did was build REST API that can query the data lake from various endpoints. I built this API using the FastAPI framework and have three different endpoints to hit, which return queries from your local database. Next week, I want to keep refining the API and add more endpoints to make it more complete, then have a way to interface with this API inside of the TUI so the user can control the data pipelines via the API inside of the pipeterm application.

jdob: ✅ 

## Nov 17 - Nov 23

This week, I primarily did not get a lot of coding done, but was researching how to connect the API to other tools. I was trying the API against Grafana, using a custom data connector, and was running into some issues getting the API to take and was getting nondescriptive errors from Grafana. I am unsure at this point if it is a problem with the Grafana connector or my API. I have been testing the API against Postman, which does work, so I am thinking it could be something with Grafana and their API connector. I was looking at the github issues and it does seem like other people are having the same probelem, so still have to do some research what is going on. 


If I can't get it to work, I will have to find a way to connect to other tools. Other than that, this next week, I will focus on integrating the API within Pipeterm so I can manage the data pipelines inside the application. Overall, I think my project will be in good shape to present soon; I just have some fine-tuning to do. I also want to containerize the application so I can release it to a package manager for download.

jdob: ✅ 

## Nov 24 - Nov 30

Thanksgiving Break, no status needed
