## Use Case Diagram Changes

We changed the use case diagram to better match the current scope of Commu and what we are actually implementing for the MVP. The diagram now focuses more on what the user can do in Commu and where the information is coming from.

The main Commu use cases are:

- **Issues / Notifications** – The user can view project issues and notifications that combine information from different sources. This relates to [[View Issues #12](https://github.com/Tuvshno/Commu/issues/12)](https://github.com/Tuvshno/Commu/issues/12) and [[View Notifications #14](https://github.com/Tuvshno/Commu/issues/14)](https://github.com/Tuvshno/Commu/issues/14).
- **Ask a Question** – The user can ask questions about the information coming from the connected sources. This relates to [[Ask a Question #15](https://github.com/Tuvshno/Commu/issues/15)](https://github.com/Tuvshno/Commu/issues/15).
- **Summary** – The user can view a summary of project information so they can quickly understand what is happening. This relates to [[View Summary #13](https://github.com/Tuvshno/Commu/issues/13)](https://github.com/Tuvshno/Commu/issues/13).
- **Action** – The user can perform actions based on the information shown in Commu. This relates to [[Actions #16](https://github.com/Tuvshno/Commu/issues/16)](https://github.com/Tuvshno/Commu/issues/16).

We also separated Commu from the external sources. GitHub, Slack, and Emails provide the information that Commu uses for things like issues, notifications, summaries, and questions.

We added Developers, Managers, and Clients as actors to show where the information in those sources can come from. Developers mostly use GitHub and Slack, managers can use GitHub, Slack, and email, and clients can communicate through email.

Overall, the new diagram better shows how Commu connects information from different sources and gives the user one place to view and interact with that information.