PR-Crawler is a web crawler designated to crawl pull requests(PR) for the same issue from a given Github project.

Typically, the architecture of a web crawler program is shown in the figure below.

![image](https://user-images.githubusercontent.com/46212662/177274290-35b0fab7-a89b-452b-9270-af58eb86c754.png)

* [Seed URLs](https://github.com/ziyuen/pr-crawler/wiki/Seed-URLs) are the starting points for the web crawler. They are initially provided by users. For PR-Crawler, they are links to pull requests of the specified project.

* [URL Frontier](https://github.com/ziyuen/pr-crawler/wiki/URL-Frontier) is a priority queue that stores the URLs waiting to be crawled. Usually, it prioritizes the URLs in order to follow Politeness Policy. In order words, we don't want to overuse web resources. For PR-Crawler, we set a limit of concurrent requests and a retry interval.

* **Fetcher** is a component that fetches URLs from [URL Frontier](https://github.com/ziyuen/pr-crawler/wiki/URL-Frontier) and downloads the actual web pages. For optimization, it can be integrated with DNS and document deduplication. For a large number of URLs, **Fetcher** can run distributedly to improve concurrency.

* **DNS Resolver** is to speed up DNS query by mapping frequently visited domains to the actual IP addresses.

* **Document Deduplication** is to avoid visiting the URLs that have been visited.

* [Parser](https://github.com/ziyuen/pr-crawler/wiki/Parser) is a component that searches useful contents from the page provided by **Fetcher**. Useful contents are sent to [Content Store](https://github.com/ziyuen/pr-crawler/wiki/Content-Store) to save. If the parser has found URLs we are interested in, it will send them back to [URL Frontier](https://github.com/ziyuen/pr-crawler/wiki/URL-Frontier) via **URL Filter**.

* **URL Filter** is a component to filter URLs that we parse from the web page. If a URL is of our interest, it will push to [URL Frontier](https://github.com/ziyuen/pr-crawler/wiki/URL-Frontier). Otherwise, it will simply abort the URL.

* [Content Store](https://github.com/ziyuen/pr-crawler/wiki/Content-Store) is where we store the crawled contents. There are multiple ways for storage such as MySQL, MongoDB, and csv files.

To customize PR-Crawler, the components you might modify are [Seed URLs](https://github.com/ziyuen/pr-crawler/wiki/Seed-URLs), [URL Frontier](https://github.com/ziyuen/pr-crawler/wiki/URL-Frontier), [Parser](https://github.com/ziyuen/pr-crawler/wiki/Parser), and [Content Store](https://github.com/ziyuen/pr-crawler/wiki/Content-Store).