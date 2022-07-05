PR-Crawler is a web crawler designated to crawl pull requests(PR) for the same issue from a given Github project.

Typically, the architecture of a web crawler program is shown in the figure below.

* Seed URLs: 

Seed URLs are the starting points for the web crawler. Seed URLs are initially provided by users. For PR-Crawler, they are links to pull requests of the specified project.
* URL Frontier: 
A priority queue that stores the URLs waiting to be crawled. Usually, it prioritizes the URLs in order to follow Politeness Policy. In order words, we don't want to overuse web resources. For PR-Crawler, we set a limit of concurrent requests and a retry interval.
* Fetcher: A component that fetches URLs from the **URL frontier** and downloads the actual web pages. 