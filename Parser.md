**Parser** is a component that searches useful contents from the page provided by **Fetcher**. Useful contents are sent to **Content Store** to save. If the parser has found URLs we are interested in, it will send them back to **URL Frontier** via URL Filter.

Let's take a look at the `parse` function in `githubPR.py`:
```python
def parse(self, response):
    try:
        # extract linked issues
        linked_issues = self.extract_linked_issues(response)
        if not linked_issues:
            return
        # extract author association
        author_association = self.extract_author_association(response)
        # get PR info from Github API
        idx = self.url_to_idx[response.url]
        pr = self.pulls[idx]
        item = GithubalprItem(
            _id = self.PROJECT_NAME+'/'+str(pr.number),
            project_name = self.PROJECT_NAME,
            linked_issues = linked_issues,
            author_association = author_association,
            status = 'merged' if pr.merged else 'closed',
            changed_files = pr.changed_files,
            additions = pr.additions,
            deletions = pr.deletions,
            commits = pr.commits,
            comments = pr.comments,  # number of comments
            review_comments = pr.review_comments,
            time_span = time.mktime(pr.closed_at.timetuple()) - time.mktime(pr.created_at.timetuple())
        )
        yield item
    except Exception as e:
            self.logger.error(str(e))
            self.logger.error(traceback.format_exc())
```
First, we check if the scraped page has "linked_issues". If not, we just stop parsing since the page is not "useful".
Then, since Github API doesn't provide author association of the pull request, we need to scrape it from the page.
Finally, we can get other information related to this pull request by Github API and construct a scraped item. The schema of the scraped item is defined in `items.py`.
```python
class GithubalprItem(scrapy.Item):
    # define the fields for your item here like:
    # name = scrapy.Field()
    _id = scrapy.Field()
    project_name = scrapy.Field()
    linked_issues = scrapy.Field()
    author_association = scrapy.Field()
    status = scrapy.Field()
    changed_files = scrapy.Field()
    additions = scrapy.Field()
    deletions = scrapy.Field()
    commits = scrapy.Field()
    comments = scrapy.Field()
    review_comments = scrapy.Field()
    time_span = scrapy.Field()
```
Items will be saved to the content store via the pipeline. For now, PR-Crawler uses a MongoDB agent to store the items. You can use other database agents or just write to files while processing items in the pipeline. To do this, change the code in `pipelines.py`:
```python
# Define your item pipelines here
#
# Don't forget to add your pipeline to the ITEM_PIPELINES setting
# See: https://doc.scrapy.org/en/latest/topics/item-pipeline.html
from pymongo import MongoClient
from scrapy.exceptions import DropItem

class GithubalprPipeline(object):
    collection_name = 'LINKED_PRS'

    def __init__(self, mongo_host, mongo_port, mongo_database):
        self.mongo_host = mongo_host
        self.mongo_port = mongo_port
        self.mongo_database = mongo_database
        print("Created database client!")

    @classmethod
    def from_crawler(cls, crawler):
        return cls(
            crawler.settings.get('MONGO_HOST'),
            int(crawler.settings.get('MONGO_PORT')),
            crawler.settings.get('MONGO_DATABASE')
        )

    def open_spider(self, spider):
        self.client = MongoClient(host=self.mongo_host, port=self.mongo_port)
        self.database = self.client[self.mongo_database]
        self.collection = self.database[self.collection_name]

    def close_spider(self, spider):
        self.client.close()

    def process_item(self, item, spider):
        self.collection.insert_one(dict(item))
```