CSB currently support search providers with POST request. But this feature is hidden from general users. For anyone who want add a search provider use POST method, please follow this guide.

1. Add a search provider in config page;
2. Fill all the fields, and save it
    * Fill Search URL with the URL receive POST request. Do not include POST parameters there
3. Export your options
4. Open the options by your favorite text editor
5. Find out the search provider you just added, edit its `search_url_post_params`
    * Write POST parameters in the form `key=value&another=that&q={searchTerms}`
6. Import this file back