This document will detail the required specifications / requirements for using the [Legs](https://github.com/uniformlyrandom/legs) framework for the Open Knesset (and other similar projects) scraping needs.

# User stories

## Moving the lobbyists scraping processes from okscraper to Legs

The main json legs file for lobbyists will look like this:

~~~js
[
	{
		"action" : "FETCH/url",
		"values" : {
			"url" : "http://www.knesset.gov.il/lobbyist/heb/lobbyist.aspx"
		},
		"yields" : "lobbyistIndexHtml"
	},
	{
		"action" : "EXTRACT_HTML_XPATH/lobbyistsIndexHtml/selector",
		"values" : {
			"selector" : "//*[@lobbyist_id]/@lobbyist_id"
		},
		"yields" : "lobbyist_ids"
	},
	{
		"action" : "MAP_PAR/lobbyist_ids/toParam/extractData",
		"values" : {
			"toParam":"lobbyist_id",
			"extractData" : [
                {
				    "action" : "REPLACE_REGEX/url/match/replace",
				    "values" : {
                        "url": "http://online.knesset.gov.il/WsinternetSps/KnessetDataService/LobbyistData.svc/View_lobbyist(LOBBYISTID)",
					    "match" : "LOBBYISTID",
					    "replace" : "http://www.seret.co.il/movies/$1"
				    }
    			}
            ]
		},
		"yields" : "links"
	}
]
~~~