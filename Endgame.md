**UX Design**

A few things we took away from the UX Design is that we really needed to think about the user first. When we first did the design for Commu, we thought of it from a technical perspective by trying to maximize the amount of data that we can show the user. However, once we started thinking about the user and what they wanted to see and use in Commu, we switched our design to be more easy to use and have data only show up where the user would want it. Rather than spam the dashboard with charts, graphs, and data we instead separated data into separate issues and cards. We then consolidated all the data into those specific cards.

We continued this user focused UX design, when we began implementing specific section inside of the issues page. Rather than dumping data in random places, we thought about what the user would want to see first and how they would want it separated. By doing that, we were able to create a more intuitive hierarchy of information for the user to view.

**Software Design and Implementation**

When it came to the software design, we had a main issues page that the majority of our development lived. This meant that we had multiple developers modifying the same file which would have led to merge conflicts. To battle that, we opted for a component focused software design by separating each section into specific components so each developer could develop in their own space. We then embedded each of the components into the issue page.

Along with that, we all needed to access the database in order to request and post data. As a result, we decided to maintain a service/repo pattern so each developer could implement the pattern in their own component space.

**What is Next?**

Ideally, we would want to keep adding features that would consolidate data for the user. Currently the sources are hard mock data. There is no connection to Slack, Github, or Outlook. In the future, we would want to connect those sources and start using real data from the user's sources. 

We also want to add the ability to automatically add new issues based on the user's sources. Currently the issues already exist inside of the database and no new issues can be made. In the future, we want to both automate issue creation and allow the user to make their own issues and begin adding their own sources to the issues.