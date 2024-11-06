### Overview
The purpose of this development log is to keep track of progress and allow readers to see the entire development process and what has gone into this project.
```
File Structure:

WEATHER-PWA-2
├── frontend
│   ├── css
│   │   └── style.css
│   ├── js
│   │   └── app.js
│   ├── test-frontend
│   │   ├── test-css
│   │   │   └── test-styles.css
│   │   ├── test-js
│   │   │   └── test-app.js
│   │   ├── test-index.html
│   │   ├── test-manifest.json
│   │   ├── test-weather.py
│   ├── icon.2.png
│   ├── icon.png
│   ├── index.html
│   ├── manifest.json
│   └── sw.js
├── netlify
│   └── functions
│       └── weather.py
├── netlify.toml
├── LICENSE.md
├── README.md
└── requirements.txt
```


### [10-15-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-5%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Transfer files from weather-pwa 
  2. Allocate resources from weather-pwa README.md
  3. Use python to pull URL's from weather-pwa README.md and plug into templates in DEVLOG.md.
  4. Work on [Documents Read](#documents-read) and [Web Resources](#web-resources).
- **Progress made:** 
  1. Completed 1, 2, and 3. 
  2. Did a little of 4
- **Next steps:**
  1.  Finish 4 
  2. Delete all old file contents. 
  3. Start from scratch(kinda).
- **Comments:**
  -  When I decided to scrap my previous project and go with a second attempt I don't think I fully planned on making this as professional and organized as I am now. I like that it is streamlined and that it's easier to navigate the README.md. In my last version of this project the README.md became more of a journal than it did a typical readme. I am excited having spent about 4-5 hours today working on getting everythin ready and organized.
- **Challenges faced:** 
  1. I am not very well versed in .md or dev documentation in general.
- **Solutions found:** 
  1. Spent about 1 hour today reading .md guides and then listend to a few different youtube videos that walked through documentation and organizing a devLog for tracking progress on a project.

### [10-16-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-6%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Keep files/file names but delete contents.
  2. Create LICENSE.md
  3. Write README.md (keep it simple and professional)
  4. Drink coffee.
  5. Finish templates for DEVLOG.md
  6. Write manifest.json 
  7. Write sw.js (include path for app.js)
  8. Write index.html
  9. Check and make sure manifest.json is linked to index.html
  10. Create icon.png(192x192) and icon.2.png(512x512)
  11. Write style.css
  12. Cehck and make sure style.css is linked in index.html and sw.js
- **Progress made:** 
  1. Completed 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12
- **Next steps:**
  1. Write app.js and weather.py (try a new approach)
- **Comments:**
  - Now that I've gotten the core of my file structure more aligned to what I've been reading about I feel like I have a good starting point. I went ahead and added the path for app.js to my sw.js file even though I haven't written the app.js file yet. I find myself recognizing where to put code in these files now which is refreshgin and encouraging. I still have a lot of work to do. I will spend the rest of the day looking at the old app.js/weather.py files and consider some new approaches. In my previous attempt I was definitely too focused on python. This time around I will follow the already established format instead of recreating the wheel so to speak. Also instead of being super stylish and spending a lot of ttime trying to make the GUI look nice and trendy, I decided to go with a generic, bland, GUI look and color scheme.
- **Challenges faced:** 
  1. I had a hard time creating the icons from scratch. 
  2. I revisited the files in the previous attempt to see how I structured them and realized that with all the changes I was constantly making after reading this article or that I really couldn't tell which parts were specific to PWA deployment on Netlify and which were suggestions that may or may not have applied. 
  3. In some of the web resources they mention including a LICENSE.md file to protect myself but I have no idea what license to use. 
  4. I am not sure what a professional readme should look like. 
- **Solutions found:** 
  1. Ened up using a free online icon maker and uploaded my old icon.png to get my 192x192 and then found a very simple free opensource .jpg of a sun and cloud on google images and uploaded it to the same website to get a 512x512 icon. 
  3. I found that a simple MIT license will work for what I'm doing and was able to find a template on github. 
  4. I reread githubs documentaion on readme's and then googled a few examples of professional readme's before settling with the format I hvae now.

### [10-17-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-5%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
    1. start weather.py 
    2. start requirements.txt
    3. start app.js 
    4. start netlify.toml
    5. update README.md 
    6. do i need a runtime.txt?
- **Progress made:**
  1. completed: 1, 2, 3, 4, 5, 7
- **Next steps:**
  1. Continue writing weather.py 
  2. continue writing app.js
  3. Figure out if I need a runtime.txt. 
- **Comments:**
  - Excited. I'm finding myself doing more reading and learning than I am coding.. I would probably say there is a 1:4/hr ratio right now. I read for 45 minutes and then write code for 15 before having to read more to figure out the next part. I'm loving how much more professional this version of my project is becomming. 
- **Challenges faced:** 
  1. After all the reading I've done I realize that I need to code this in such a way that it wont crash if there are multiple users. 
  2. I am following a similar format to my previous version of this file with the biggest differences being that I removed matplotlib after reading how it might be too resource intensive for my PWA.
  3. I don't know anything about chartjs
- **Solutions found:** 
  1. asyncio solves my "multiple users" issue with my python file. Still need to read more about using it though
  2. Because I'm not using matplotlib I looked up some matplotlib alternatives for PWA on google. The first one I found that was described as "light weight" and didn't require an api to interface with python was chartjs. because I plan to include chartjs in my app.js file I plan to put a return response that throws everything my weather.py file processes out as a JSON response so app.js can grab it and turn it into a chart. But I still need to figure that part out so for now this is what I'll use for my weather.py file:
  ```
  import json
  from datetime import datetime, timedelta

  def handler(event, context):
      return {
          'statusCode': 200,
          'body': json.dumps({'message': 'hello world'})
      }
  #test
  test_event = {'httpMethod': 'GET'}
  result = handler(test_event, {})
  assert result['statusCode'] == 200
  assert json.loads(result['body'])['message'] == 'hello world'
  print("it works!")
  ```
  3. So I read through the [chartjs](#javascript) doc page to understand how to use it to render my weather graphs but I still don't understand how to use it yet. So I went back to my original app.js file and looked at the core parts of it and made this as a place holder until I have a better idea how to implement chartjs in my app.js file:
  ```
  document.addEventListener('DOMContentLoaded', () => {
      const form = document.getElementById('weather-form');
      const resultsDiv = document.getElementById('weather-results');

      form.addEventListener('submit', async (e) => {
          e.preventDefault();
          const zipcode = document.getElementById('zipcode').value;
          const country = document.getElementById('country').value;
          const period = document.getElementById('period').value;

          resultsDiv.textContent = `Submitted: ${zipcode}, ${country}, ${period}`;
      });
  });


  console.log("test #"); 
  ```
  4. I added the chartjs linnk to my sw.js file. And tomorrow I'll work on getting the weather.py file to dump zipcode country and period to the app.js file. 

### [10-18-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-4%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Continue writing weather.py
  2. continue writing app.js
  3. Figure out if I need a runtime.txt. 
  4. Recheck paths in html/sw
  5. Clean up DEVLOG.md (Daily Log Template)
  6. publish github repo....(can't believe I haven't dont this yet...)
- **Progress made:**
  1. completed 4, 5. I spent most of my time reading [chartjs](#javascript),[netlify](#netlify-config-documentation), and planning what to do next with weather.py and app.js. 
- **Next steps:**
  1. Continue work on weather.py and app.js
  2. recheck if I need a runtime.txt file
  3. publish github repo
  4. write netlify.toml
- **Comments:**
  This is turning into a massive project. I wish I had the knowledge of js and netlify to be able to get this project up and running. I'm realizing how in my previous attempt where I just copy & pasted ideas and work arounds that I stumbled upon in forums made this entire process more difficult for me. But, I have an idea how the weather.py and app.js files need to look like and from my last attempt I know that it is better if i understand what i'm coding and why. 
- **Challenges faced:**
  1. Project scale
  2. Lack of actual language knowledge
  3. Time
- **Solutions found:**
  1. The scale of this project seems to be continuing to grow. Again I spent the majority of my time reading to understand what I needed to do next. The most difficult part I think is making sure the python part is all compatible with python 3.8. 
  2. The continue problem I face right now is my lack of knowledge and experience. While I've done other projects that involve multiple languages I never really learned what I was coding but instaed wrote what I was instructed or advised to write. I'm not losing hope though. Each day I find myself understading just a little bit more than the day before.
  3. I can't do anything about the lack of time. I wish I could spend 10 hours a day 5 days a week working on this project but even the 20 hours I've put in over the past few days has taken a toll on my normal day-to-day. The light at the end of the tunnel here is my documentation. With how i'm documenting this development process it will be easier for me to pick up where I left off last. Still, I need to be more detail oriented with my progress and once I init my repo i'll begin using branches as I finish building weather.py and app.js. With this I will start doing 1-2 hours of work every other day so that I don't get burnt out working on this but also so I can have a better balance.

### [10-19-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-3%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Continue work on weather.py and app.js
  2. recheck if I need a runtime.txt file
  3. publish github repo
  4. write netlify.toml
  5. clean up README.md and DEVLOG.md
- **Progress made:**
  1. completed 1-ish, 2, 3, 4-ish, 5
- **Next steps:**
  1. start get_weather function in weather.py
  2. start headers in weather.py
  3. implement asyncio in weather.py
  4. build a project timeline and plan to start working on app.js after i've finished weather.py
  5. add stuff to netlify.toml
- **Comments:**
  - Accomplished. So I do not know very much about json as most of my experience with it has been copy&paste/edit, but I had a successful local test today of my weather.py file using json. Here was my output:
  ```
  PS D:\Code Stuff\Python\Projects\PWA-Projects\weather-pwa-2\netlify\functions> python weather.py
  {'statusCode': 200, 'body': '{"message": " 30350, US, 14 test."}'}
  it works!
  ```
  - It felt good being able to put this together. I realize that my file doens't have the clean look like all the examples I've read about but I don't really understand how to space out my code like the examples. I think this is because I'm so used to writing in python. I will explore cleaning up the code later once I've got a better "handle" on the file. (that was a programmer joke..i think..)
- **Challenges faced:**
  1. How do I avoid making the same mistake as before by changing a ton of code and not being able to go back.
  2. Writing a handler function.
- **Solutions found:**
  1. Read up on git branches and how to merge. I will make a branch for each part of the project and as they work i'll merge with master branch. rinse&repeat. 
  2. I've built functions for projects before but outside of my first attempt I haven't actually written a handler function. This time i'm building it in parts and testing each part so I don't get confused.


### [10-20-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-2%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. start get_weather function in weather.py
  2. start headers in weather.py
  3. implement asyncio in weather.py
  4. build a project timeline and plan to start working on app.js after i've finished weather.py
  5. add stuff to netlify.toml
  6. create api branch
- **Progress made:**
  1. completed 1, 6.
- **Next steps:**
  1. implement asyncio for get_weather and handler functions
  2. start headers in weather.py
  3. build a project timeline and plan to start working on app.js after i've finished weather.py
  4. add stuff to netlify.toml
- **Comments:**
  - I feel much better only comitting 2 hrs today to this project. It allows me to prioritize other things and keeps my goals for the day acheivable. It felt very good to be able to debug my get_weather function. I am definitely noticing that I can dissect my errors much easier than before and find myself going back to the [documents](#documents) and my web [recources](#web-resources) to find answers instead of google. I do look forward to seeing how far I can get in my weather.py file tomorrow.
- **Challenges faced:**
  1. I added a get_weather function to weather.py. When I attempted to run it locally I got this error:
  ```
  {'statusCode': 500, 'body': '{"error": "Error: start and end must have format \'%Y-%m-%dT%H:%M:%SZ\' | \'%Y-%m-%d\' | \'%Y-%m-%d %H:%M:%S\'"}'}
  ```
  2. Not enough time. 
- **Solutions found:**
  1. I'm getting the statusCode 500 because my time format doesn't work with noaa api. I need to change from '%m-%d-%Y' to '%Y-%m-%d' in both my startDate and endDate variables.
      ```
      python weather.py
      {'statusCode': 200, 'body': '{"message": " 30350, US, 7 test.", "dataLength": 148}'}
      weather fetched successfully
      ```
  2. Because I'm limiting myself to only working 2 hours it really forces me to be very productive with the time I'm allotting myself. I want to work more because I'm on a roll. Tomorrow I will be off from work so I will allow 2-6 hrs of work and try to get the weather.py file completed/tested/committed and merged with the master branch. 

### [10-21-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-3%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. implement asyncio for get_weather and handler functions
  2. start headers in weather.py
  3. build a project timeline and plan to start working on app.js after i've finished weather.py
  4. add stuff to netlify.toml
- **Progress made:**
  1. I added more to the get_weather funciton and then tested it locally.
  2. Added async to get_weather and wrote obs to asyncio.to_thread().
  3. finished handler function and added async test.
- **Next steps:**
  1. start headers in weather.py
  2. build a project timeline and plan to start working on app.js after i've finished weather.py
  3. add stuff to netlify.toml
- **Comments:**
  - I was unaware how difficult asyncio would be to add to my file. It definitely took a lot of trouble shooting and revisiting the [asyncio](#python) resource to see how functions are supposed to be called. 
- **Challenges faced:**
  1. asyncio prooved to be very difficult to figure out. I ran into constant issues with trying to make small edits to the file and then run it to make sure it still works.
- **Solutions found:**
  1.  The issue ended up being resolved by just making both the handler and get_weather async'd and then making a async def test() function to run it all. Here is my success message, mind the mess..i'll clean it up tomorrow:
  ```
  {'statusCode': 200, 'body': '{"weatherData": "Weather stats for zipcode: 30350, in US.\\nTimeframe: 2024-10-14 to 2024-10-21.\\nThe highest temperature was: 25.60\\u00b0C\\nThe lowest temperature was: 1.70\\u00b0C\\nRecent NOAA observations:\\n2\\n0\\n2\\n4\\n-\\n1\\n0\\n-\\n1\\n5\\nT\\n0\\n6\\n:\\n5\\n3\\n:\\n0\\n0\\n+\\n0\\n0\\n:\\n0\\n0\\n:\\n \\nC\\nl\\ne\\na\\nr", "temperatureData": [14.4, 20, 23.9, 25.6, 25.6, 25.6, 25, 22.2, 20, 16.1, 10, 7.2, 7.2, 7.2, 7.8, 7.8, 7.8, 8.3, 8.9, 9.4, 10, 11.1, 11.7, 12.8, 15, 23.9, 25, 25, 23.9, 23.3, 22.2, 20.6, 18.3, 14.4, 8.9, 4.4, 5, 6.1, 6.1, 6.7, 6.7, 7.2, 8.3, 7.2, 10, 11.7, 13.3, 18.3, 21.1, 21.7, 21.7, 21.7, 21.1, 19.4, 18.3, 16.1, 13.9, 10, 7.2, 7.2, 7.8, 6.1, 5.6, 6.1, 5, 7.8, 8.9, 10, 10, 12.8, 16.1, 18.9, 19.4, 19.4, 18.9, 18.3, 17.2, 16.1, 14.4, 11.7, 7.8, 4.4, 3.9, 3.3, 3.9, 4.4, 4.4, 5, 5.6, 6.1, 5.6, 7.8, 7.8, 13.3, 17.2, 17.2, 16.7, 15, 15, 13.3, 12.2, 5.6, 1.7, 2.2, 2.2, 4.4, 3.9, 5, 3.9, 5.6, 5, 6.7, 7.2, 9.4, 11.1, 12.8, 14.4, 15.6, 16.1, 15.6, 15, 13.3, 12.2, 5.6, 8.3, 8.9, 9.4, 10, 10.6, 11.1, 12.2, 13.3, 15.6, 17.8, 15.6, 13.9, 11.7, 11.1, 9.4, 8.3, 6.1, 6.1, 7.2, 7.2, 8.3, 7.8, 10, 11.7, 12.8], "humidityData": [69.541791158165, 46.856987253919, 31.775053898359, 28.706784578078, 27.731209401064, 28.706784578078, 29.749933156792, 37.981907559999, 48.797949894362, 67.133566942379, 96.056307711081, 96.63091973326, 96.63091973326, 96.63091973326, 92.7542403083, 92.7542403083, 92.7542403083, 96.659876800572, 92.815182297916, 89.741574390528, 92.875368778185, 86.313549377715, 82.954048467221, 77.168206621341, 66.902625351419, 28.234830673562, 25.524773678301, 27.565854317177, 26.134430869177, 29.274192554518, 30.215464079584, 35.99188817798, 44.814714364405, 66.775731951175, 92.815182297916, 96.555499312154, 95.898856650027, 92.658542027292, 96.601586728182, 92.692530298592, 92.692530298592, 89.56964455156, 89.656134409309, 89.56964455156, 76.720923803697, 68.525286256056, 59.60087967417, 39.821675072859, 30.98052053549, 29.862534127538, 28.824864741658, 29.862534127538, 30.98052053549, 31.830068112627, 38.450017201063, 47.724238637382, 57.319924622656, 74.11362974689, 82.390185843485, 85.913626837241, 85.976252301, 92.658542027292, 91.984495702735, 92.658542027292, 95.898856650027, 85.976252301, 82.606319428922, 76.720923803697, 76.720923803697, 63.745815259196, 47.724238637382, 37.033180796858, 35.897155182514, 34.412076346903, 34.267504594045, 35.578530191776, 36.53951762562, 40.890358323204, 49.287302578355, 60.890529422424, 82.466908225817, 89.344634867018, 92.531896684803, 92.496796158864, 95.862962320942, 92.560961924407, 96.555499312154, 92.59561987308, 91.984495702735, 88.858482392758, 91.984495702735, 82.466908225817, 79.084822103185, 48.981917189132, 33.774136944842, 32.579658788141, 33.628498620744, 35.895779599989, 37.488114333009, 40.073323923865, 46.625107432101, 82.183211819876, 95.789756140034, 92.431808462521, 89.16280483489, 79.13634713827, 79.060809598359, 75.890852100197, 81.959440634687, 72.793169832703, 75.890852100197, 65.087507484788, 62.894657114005, 56.164620165398, 46.310471804071, 36.569643523678, 32.955521762104, 31.879910834468, 33.453418495678, 36.071885398896, 42.044566007574, 43.385369563003, 46.625107432101, 75.992645524942, 65.447630659771, 62.844418715598, 58.633221785523, 63.101629529279, 63.240936158413, 58.64338077836, 50.442708205808, 46.93770497912, 43.737950678809, 35.18190179742, 45.625494580876, 54.98026300121, 63.49453116489, 68.877362479151, 77.156442416889, 79.712411892316, 88.858482392758, 85.79775135553, 79.552255325388, 76.261148548036, 70.756646043571, 76.360744861859, 60.908961322286, 52.131989560281, 46.795867603342]}'}
  Weather fetched and processed successfully
  ```


### [10-22-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-2%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. start headers in weather.py
  2. finish weather.py
  3. build a project timeline 
  4. start working on app.js after i've finished weather.py
  5. add stuff to netlify.toml
- **Progress made:**
  1. added a lambda_handler to my weather.py file so netlify can use it.
  2. added generic build, redirect, and function commands to the .toml. Then I added a runtime for weather.py specifying python3.8, and I added my headers here instead of in weather.py. Not sure if Netlify will like headers here but we will see.
  3. I commented out the async test but kept the code incase I need to troubleshoot down the road.
- **Next steps:**
  1. recheck .toml
  2. review weather.py
  3. start app.js
  4. build a project timeline
- **Comments:**
  - Today I hit the 30hr mark for this project. I am surprised that I've spent this much time working on it but I definitely notice that the time invested has produced results. Today I was able to breifly check the [Netlify](#netlify-config-documentation) config documentation for what to add to the .toml file and then went and added it. I am definitely gambling a little bit by adding the runtime there instead of making a runtime.txt file like I did on the last version of this project. If the headers don't work there I'll add them to the weather.py file as a function. I think as a hobby programmer I am definitely maybe feeling more confident. 
- **Challenges faced:**
  1. This was a pretty straight forward addition to the project. lambda_handler/runtime/headers/.toml. 
- **Solutions found:**
  1. I know that I won't have many days like today where the code just seems to fit and doesn't mess up the file but this was nice. I won't be able to check my .toml file until I attempt the deploy with netlify so fingers crossed. 

### [10-23-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-.5%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. recheck .toml
  2. review weather.py
  3. continue app.js
  4. build a project timeline
  5. check index.html
- **Progress made:**
  1. I created a new branch 'app.js api' and started to build the api call in app.js today. Checked my .toml file to make sure the api call directs to netlify/functions. Checked index.html to make sure i'm using the same form format that i put there. Checked to make sure I'm using the same names in both weather.py and app.js. 
- **Next steps:**
  1. build a project timeline
- **Comments:**
  - This was a branch I created and only really got 30min-1hr of work done and completely forgot to merge with master branch. I noticed it on 11-1-2024 when I was cleaning up my repository and checking to make sure everything is up to date.
- **Challenges faced:**
  1. Not sure exactly how my .js code is supposed to look.
- **Solutions found:**
  1. Will revisit once I have time to clean up the code.

### [10-30-2024] [![Day Status](https://img.shields.io/badge/Status-Complete-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-3.5%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. recheck .toml
  2. review weather.py
  3. start app.js
  4. build a project timeline
- **Progress made:**
  1. So I kind of followed the format for making a API call in .js. I made sure everything matched the weather.py file and did my best to match the .py handler format. I addedsome error handling like I did in my previous attempt and threw in a few console logs to make it easier to idenfiy if theres an issue. Local test worked kinda. Turns out I need to change a lot of the app.js file, .html file, and the weather.py file to run locally because i've written it so far to be published.
- **Next steps:**
  1. Sidelining all the current next steps to dedicate my next work session to getting everything set up to be tested locally. 
- **Comments:**
  - I realized today when I attempted to test the functions locally in my browser I was unable to due to writing it as 'POST'and not 'GET'. It is more complicated than that obviously. I've decided to change my code around to be tested locally and once it is successful locally I'll convert everything to be published. Mainly I'm doing this for the practice and for the experience.
- **Challenges faced:**
  1. unable to test locally
- **Solutions found:**
  1. need to rewrite files to be able to test locally

### [11-01-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-4%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Create test-frontend folder for testing locally
  2. Write python test file(no asyncio)
  3. write app.js test file
  4. Test local setup
- **Progress made:**
  1. Created a folder called test-frontend and added css/js folders
  2. Wrote a index.html file 
  3. used flask in test-weather.py to quickly get a test server running
  4. Got local test working
![](https://github.com/jlahire/weather-pwa-2/blob/master/images/local-test-success.png)
- **Next steps:**
  1. recheck .toml
  2. review weather.py
  3. continue app.js
  4. build a project timeline
- **Comments:**
  - I spent a lot of time today reading about Flask vs my Netlify setup. Flask seems like a better choice because I can see the changes I make right away instead of having to deploy to netlify every time I want to test something.
- **Challenges faced:**
  1. Wasn't sure how much of weather.py I needed to copy over
  2. CORs is annoying and gave me issues with local testing
  3. Had to figure out how to match my weather.py responses in Flask
- **Solutions found:**
  1. After reading the Flask docs I realized I could just make a simple version that does the core stuff
  2. Found flask-cors which was really easy to add
  3. Made the test responses simpler but kept the same data structure so the frontend still works


### [11-04-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-2%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. build a project timeline
  2. convert DEVLOG.md to GitHub wiki pages
  3. explore making repo a github project for better progress tracking
- **Progress made:**
  1. I created the project timeline and feel pretty good about my progress. I decided on my end date and roughly how many hours I want to commit to the project as a whole. See [timeline](https://github.com/jlahire/weather-pwa-2/wiki/Timeline). 
  2. I also converted my DEVLOG.md to GitHub Wiki Pages. It was not as difficult as I thought it would be because I was able to basically copy and paste everything. See [wiki](https://github.com/jlahire/weather-pwa-2/wiki).
  3. I spent probably 45 minutes working on the README.md file to make sure it was finished up. I added the API section reviewing previous dev logs to make sure I could explain it. 
- **Next steps:**
  1. Clean up GUI
  2. Add Chart.js
  3. Fix any issues
- **Comments:**
  - I feel pretty accomplished today. I stayed withing my timeframe(mostly) and got a decent amount of work completed. 
- **Challenges faced:**
  1. Understanding how the API works
  2. Creating the first wiki page
- **Solutions found:**
  1. Revisited older dev logs to read about how I built the API call and checking out the web resource for [api](https://github.com/jlahire/weather-pwa-2/wiki/Web-Resources#api) so that I could make sure I understood it correctly and how to explain its use for the README.md update.

### [11-5-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-3%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Clean up GUI
  2. Add Chart.js
  3. Fix any issues
- **Progress made:**
  1. I didn’t work at all on the GUI. Instead I focused on adding chartjs to my app.js file and making sure everything was pathed correctly and ready for deployment. I did 3 successful deployment attempts but still got a json error on Firefox which I was able to fix after reading about that error on Netlify blogs and the issue was in my toml file I was telling Netlify to treat every file as json. Once that was fixed I got the same error and switch browsers because in the Netlify blog it was mentioned that chrome seemed to give better error messages. Turned out I was also getting a String error. This is something I’ll need to work on tomorrow.
- **Next steps:**
  1. Trouble shoot string error
  2. Make GUI look better
- **Comments:**
  - I forgot to complete this devlog yesterday. Today is actually 11-6. I’m glad that I had a successful deploy yesterday but I was hoping to have zero errors.
- **Challenges faced:**
  1. JSON error
  2. String error
- **Solutions found:**
  1. Modified toml file
  2. Will work on tomorrow

## Final Log
### [11-6-2024] [![Day Status](https://img.shields.io/badge/Status-Completed-green)]()[![Hours Worked](https://img.shields.io/badge/Hours%20Worked-2%20hrs-black)]()
- **Author:** @jlahire
- **Tasks:**
  1. Trouble shoot string error
- **Progress made:**
  1. No progress was made on this front. I attempted a few fixes that were suggested online but in the end the issue might be with the limitations Netlify has for functions. I can’t confirm this but I’m going to bring this project to a close and may return to this at a later time. I’ve thoroughly enjoyed working on it and have learned a ton from the entire process.
  2. Below are images of successfully deploying on Netlify as a PWA as well as successfully “adding to Home Screen” as a pseudo app.
![](https://github.com/jlahire/weather-pwa-2/blob/master/images/netlify-deploy.jpeg)

![](https://github.com/jlahire/weather-pwa-2/blob/master/images/added-to-homescreen.jpeg)

![](https://github.com/jlahire/weather-pwa-2/blob/master/images/working-PWA-app.jpeg)
