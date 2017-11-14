![](https://user-images.githubusercontent.com/22379364/32755481-239d1924-c89b-11e7-957d-63119e859aec.png)

Explanation/How the crawler works: 
- Accepts 2 parameters : start url page , max depth of web crawler. 
- Crawls root page first and then adds into text file/cvs file 
- Once a page is crawled, it gets removed from to-be-crawled list and added to the crawled list along with its status code or "ok" status or "invalid url". 
- Keeps crawling till reached maxed depth 
- After finishing crawling it write to a file with specified file name which is where all of the url's will be with the different codes. 

