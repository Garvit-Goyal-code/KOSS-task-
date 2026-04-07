KOSS TASK DOCUMANTATION

PROBLEMS FACED
While working on this task, I ran into quite a few issues, especially in the beginning when I didn’t really know how things worked.
The biggest problem was dealing with the security of websites. Many websites don’t allow direct scraping and have systems to block bots. At first, I had no idea how to deal with this or why my requests were failing. I didn’t know how to “bypass” or work around these restrictions.
Another issue was related to creating a command line interface or any kind of user interface. I had never built one before, and I also didn’t know HTML/CSS, so I wasn’t sure how to make something that takes input from a user and displays output properly.
I also noticed a problem while working with the AccuWeather website. For some locations like Jaipur, Rajasthan, it showed multiple results, while for others like Kharagpur, West Bengal, it directly opened the page. Because of this inconsistency, my code wasn’t working reliably for all inputs.

SOLUTIONS FOUND
To solve the scraping issue, I started exploring YouTube and some online resources. I came across different approaches like using headers, BeautifulSoup, and Selenium.
After trying a few things, I found that adding headers to my requests helped a lot, because it made the request look more like it was coming from a real browser. This allowed me to access the website content properly. Then I used BeautifulSoup to extract the required data from the HTML.
I also looked into Selenium, which is useful for automating browsers, but for this task, using requests + BeautifulSoup was simpler and faster, so I stuck with that.
For the multiple results issue, I implemented a simple solution using a try block. If multiple results appeared, I just selected the first one. In most cases, that turned out to be the correct location, so it worked fine for this project.
For the interface part, I searched online for alternatives and found Streamlit. It turned out to be very easy to use since it works entirely in Python. Without needing any HTML or CSS, I was able to create a basic interface where users can input their location and get results. This made the project much more interactive.

CONCLUSION
Overall, this task helped me learn a lot of new things. I got hands-on experience with web scraping, understood how websites handle bot requests, and learned how to extract useful data. I also explored tools like BeautifulSoup and Streamlit, which I hadn’t used before.
There were definitely challenges, but figuring them out step by step made the learning process much better.

