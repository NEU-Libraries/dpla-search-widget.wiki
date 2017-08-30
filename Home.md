Welcome to the dpla-search-widget wiki!


### NOTES ON SEARCHING SYNTAX: ###

_Lucene (and thereby the API) does not support grouping by parentheses, and the API Codex doesn't indicate any support for grouping operators at https://dp.la/info/developers/codex/requests/#boolean._


Here are some example queries and the numbers of results they return:

    `"\\(school OR schools\\) AND \\(integration OR desegregation\\) AND \\(Boston\\) "`
`* 1044 results`

    `"school OR schools AND integration OR desegregation AND Boston"
`* 1044 results`

    `"Boston AND school OR schools AND integration OR desegregation"
`* 10268 results`

    `"school OR schools AND Boston AND integration OR desegregation"
`* 10268 results`

    `"boston school integration OR desegragation"
`* 25114 results`

    `"boston school integration desegragation"
`*  0 results`
* confirms that the "OR" works above

    `"boston school OR schools integration OR desegregation"

`* 398,918 results`

_Note how that last query gets Lucene to consider a couple of independent OR clauses. It appears to be binding the ORs more tightly than the implied AND, which is not what I'm used to with various programming languages or SQL._

_You can try these and verify that they are recalling more records:_

* A DPLA site search:  `https://dp.la/search?utf8=%E2%9C%93&q=boston+school+OR+schools+integration+OR+desegregation`
* An API query:  
`curl 'https://api.dp.la/v2/items?q=boston%20school%20OR%20schools%20integration%20OR%20desegregation&api_key=YOUR API KEY'`

_However, after you dig in to the facets, you'll find lots of false positives, like a record for a school on Boston Road in the Bronx, NY. What you really need is to limit the query on particular DPLA fields like sourceResource.spatial and maybe title ... maybe description or subject. The only problem there is the quality of the metadata that we get from our providers. You'll get more accurate results, for example, filtering on Boston as a place (sourceResource.spatial) but you'll miss records where the provider provided missing or inaccurate spatial data.  As Dan Cohen mentioned, the "subject" data that we receive can be quite bad (though it's not our indexing that's goofy, it's the incoming data).  Anyway, the queries you've been doing are blanket searches on all of our fields, favoring title and description._

Here's an API query that tries to be more strict about the geographic location and subject:

curl -X GET \
  'https://api.dp.la/v2/items?api_key=YOUR API KEY&q=integration%20OR%20desegregation&sourceResource.spatial=boston&sourceResource.subject=school%20OR%20schools&fields=id%2CsourceResource.title%2CsourceResource.description&page_size=50'

I think that you may want to experiment a little to get the best balance between precision and recall.

Since you're working with the API and not just the DPLA search form, you can take advantage of the specific field parameters instead of having to use only "q".