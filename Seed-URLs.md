**Seed URLs** are the starting points for the web crawler. They are initially provided by users. For PR-Crawler, they are links to pull requests of the specified project.

To get seed URLs from Github, you should first create a [PyGithub](https://pygithub.readthedocs.io/en/latest/introduction.html) agent. You need to provide your own **Github access token** for initialization. You can follow this [instruction](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) to generate your own access token.
```py
# replace 'access_token' with your own access token
g = Github('access_token')  
```

After creating the agent, you can specify a project name to crawl. You can also customize the pull requests you want to crawl by modifying the parameters. The agent will find the URLs of pull requests in the project, which serve as seed URLs. 

```py
# you need to specify the project name
self.PROJECT_NAME = 'project_name'
self.repo = g.get_repo(self.PROJECT_NAME)
# customize the PR you want to crawl
self.pulls = self.repo.get_pulls(state='closed',sort='closed', direction='desc', base='main')
```