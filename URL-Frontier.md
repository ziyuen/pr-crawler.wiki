**URL Frontier** is a priority queue that stores the URLs waiting to be crawled. Usually, it prioritizes the URLs in order to follow Politeness Policy. In order words, we don't want to overuse web resources. For PR-Crawler, we set a limit of concurrent requests and a retry interval.

To change the number of concurrent requests, you can just uncomment and change the corresponding part in `settings.py`:
```python
# Configure maximum concurrent requests performed by Scrapy (default: 16)
CONCURRENT_REQUESTS = 32
```

But it is important to note that if there are too many in a short amount of time, the web master will reject your requests with status code 429("rate limiting"). Therefore, you need to wait and retry otherwise your requests won't succeed. To set a retry interval, you can modify the parameter of `time.sleep(secs: float)` in `middlewares.py`:
```python
def process_response(self, request, response, spider):
    if request.meta.get('dont_retry', False):
        return response
    elif response.status == 429:
        # If the rate limit is renewed in a minute, put 60 seconds, and so on.
        RETRY_INTERVAL = 60
        self.crawler.engine.pause()
        time.sleep(RETRY_INTERVAL) 
        self.crawler.engine.unpause()
        reason = response_status_message(response.status)
        return self._retry(request, reason, spider) or response
    elif response.status in self.retry_http_codes:
        reason = response_status_message(response.status)
        return self._retry(request, reason, spider) or response
    return response
```
You can see that the retry interval is 60 seconds by default.