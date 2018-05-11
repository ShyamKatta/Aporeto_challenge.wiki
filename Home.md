Welcome to the Aporeto_challenge wiki!

# Deployed application link 
 [http://git-contribution.us-east-2.elasticbeanstalk.com/](http://git-contribution.us-east-2.elasticbeanstalk.com/)

# Problem Statement

* Implement a solution to fetch the contributions of a Github user in Last year(365 days) - The contributions are represented by the table sheet in a profile page. For instance: [@shyamkatta](http://www.github.com/shyamkatta).
* Need to use Github public API's

# Solution
## Approach
**Contributions** - contributions of a user are counted by
* commit
* raise/resolve an issue
* raise/approve a pull request
* create a repository

## Implementation
**Front-end** - A user request is served through Ajax call to the API - http://contrib.us-east-2.elasticbeanstalk.com/MyGitContributionsAPI?uname={Github_Username} <br/>
**The API call** - A nodejs script running on the back-end will listen to the requests, handles the request and services the response by interacting with required python script <br/>
**Backend** - The server side script running on ExpressJS manages the requests to API calls and requests from client<br/>
**Python script** - The python script will be invoked by NodeJS script with required parameters and will fetch the contributions using several API calls to Github <br/>
**Fetch contributions** - Fetch all the entities that sum up the contributions through the corresponding API calls and beware of excluding contributions to forked repositories<br/>
**Useful API calls** - There are several other approaches, for instance, using the search API
* [developer.github.com/v3/issues](developer.github.com/v3/issues)
* [developer.github.com/v3/repos/#list-user-repositories](developer.github.com/v3/repos/#list-user-repositories)
* [developer.github.com/v3/activity/events](developer.github.com/v3/activity/events)
* [developer.github.com/v3/pulls](developer.github.com/v3/pulls)
* [developer.github.com/v3/repos/commits](developer.github.com/v3/repos/commits)
* [developer.github.com/v3/repos/forks](developer.github.com/v3/repos/forks)

# ScreenShots
`User Interface`
***
![Home Page](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/Home_page.PNG)

`Contribution Array - Hover on any index to get the detailed list of contribution`
***
![contribution array](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/contribution_array.png)

`Contribution in date range`
***
![Contribution_date_range](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/contribution_date_range.PNG)

`Serving AJAX call`
***
![Ajax_loading](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/Loading.PNG)

`Deployment`
***
![AWS_deployement](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/Aws_deployement.PNG)

`Unit Tests`
***
![Unit_test](https://github.com/ShyamKatta/Aporeto_challenge/blob/master/Images/Mocha_unit_test.PNG)

# **Key Points**
* All the contributions except create a repository will be counted for only [Standalone](https://help.github.com/articles/why-are-my-contributions-not-showing-up-on-my-profile/) repositories, not forked ones
* Github contribution graph is little tricky. Here's why
1.  All the contributions made are saved in UTC timezone format, irrespective from where you contribute. 
2.  All the contributions are showed to an user based on the local timezone of a viewer. This implies the contributions you view for an user varies according to your timezone. Surprised? try changing your timezone and refresh for any user, say - [@shyamkatta](http://www.github.com/shyamkatta)
* Beware of using Github API through [OAuth](https://developer.github.com/apps/building-oauth-apps/authorization-options-for-oauth-apps/)/ basic authentication. Here's why,
1. Certain API requests require authentication (eg - view contributors of a repository)
2. There is a rate limit on the number of calls you make per hour (However, authenticated request has no limit)
3. Basic authentication exposes your password, hence you may choose to use access_token or use client_id and Client_secret together.
* Github contribution graph shows the contributions to [Private Repositories](https://stackoverflow.com/questions/16961947/how-to-list-organizations-private-repositories-via-github-api) too. But, the application developed by me will report contributions of public repositories and those returned by API calls.
* The API's are likely to change and sometimes gives no results. Even though this is a rare scenario, should not rely entirely on these apps.
* There are couple of other methods as suggested above. Here is the most interesting one.
Using [Google BigQuery](https://bigquery.cloud.google.com/welcome?pli=1) with the [Github Archive](https://www.gharchive.org/), one can pull all the repositories a user has made a pull request to.
* To get the all repositories user contributed to, an ideal solution would be
1. Search all events from latest 300 events and save the repositories (as git provides only 300 events that too in the past 90 days)
2. Save all the repos user is watching, might have contributed to those - using api.github.com/users/:user/subscriptions API call
3. Fetch all the organizations user is part of
4. Fetch organization repositories of organizations in previous step, save them
5. Search all the saved repositories, if uses is a contributor and save contributions from them - api.github.com/repos/:owner/:repo/contributors
6. There might even be several other repos user might have contributed to, but this method is the closest we can get, in this approach