# How does Zeus bypass captchas and API calls?


***

Zeus has a different approach to dork scanning then most dork scanners do. What it does is the following:

 - Automates a web browser using [selenium-webdriver](http://www.seleniumhq.org/projects/webdriver/)
 - Searches Google with your robot browser in the background by using [pyvirtualdisplay](https://media.readthedocs.org/pdf/pyvirtualdisplay/latest/pyvirtualdisplay.pdf)
 - Pulls the URL that has the search results from the automated web browser (Zeus itself never actually searches Google and only calls a Google URL once per session)
 - Adds all custom headers if any (proxy, user-agent, etc)
 - Parses the HTML of the search resulted URL for GET(query) parameter URL's
 - Saves them to a file
 - Performs any other task asked (sqlmap, arguments, nmap, etc..)