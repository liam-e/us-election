# us-election

A live tracker for the 2020 US presidential election results (November 2020).

`main.py` scrapes the electoral college counts for Biden and Trump from The Guardian's live
results page with headless Chrome (Selenium), writes them to
`public_html/us-election/data.json` and appends success or failure to `list.log`. The page in
`public_html/us-election/` displays the latest numbers.

## Running

Needs Python 3, `selenium`, `requests`, Chrome and chromedriver (on Linux the script expects it at
`/usr/local/bin/chromedriver`).

```sh
./mainscript.sh   # runs main.py from the project folder; suitable for cron
```

Serve `public_html/` with any static web server to see the page.

## Status

Archived. The Guardian page layout the scraper depends on has changed, and the Selenium API it
uses (`find_element_by_xpath`) was removed in Selenium 4.
