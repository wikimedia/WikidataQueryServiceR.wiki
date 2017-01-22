# Being your own Netflix recommendation system (sort of)

## Query: movies with the same genre(s) as "Love Actually"

```SPARQL
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX pq: <http://www.wikidata.org/prop/qualifier/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX bd: <http://www.bigdata.com/rdf#>

SELECT DISTINCT ?similarLabel ?genreLabel WHERE {
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "en" .
  }
  ?film wdt:P31 wd:Q11424 .
  ?film rdfs:label "Love Actually"@en .
  ?film wdt:P136 ?genre .
  ?similar wdt:P136 ?genre .
}
```

## Fetching Data

```R
library(WikidataQueryServiceR)

# sparql_query is the SPARQL query above
results <- query_wikidata(sparql_query)

library(tidyverse)

movies <- results %>%
  group_by(title = similarLabel) %>%
  summarize(genres = paste0(unique(genreLabel), collapse = ", "),
            n_genres = length(unique(genreLabel)),
            imdb_id <- min(imdb)) %>%
  filter(n_genres > 1) %>%
  arrange(desc(n_genres), title)
```

## Results

What we have now is OK:

|title                                  |genres                                    | n_genres|imdb_id   | netflix_id|
|:--------------------------------------|:-----------------------------------------|--------:|:---------|----------:|
|Love Actually                          |romantic comedy, All-star, Christmas film |        3|tt0314331 |   60031262|
|12 Men of Christmas                    |romantic comedy, Christmas film           |        2|tt1446201 |         NA|
|A Christmas Melody                     |romantic comedy, Christmas film           |        2|tt4587740 |         NA|
|A Midwinter's Tale                     |Christmas film, romantic comedy           |        2|tt0113403 |         NA|
|A Night Before Christmas               |romantic comedy, Christmas film           |        2|tt0057637 |         NA|
|Alice                                  |romantic comedy, Christmas film           |        2|tt0099012 |   60020281|
|All I Want for Christmas               |Christmas film, romantic comedy           |        2|tt0101301 |   70003044|
|Arthur 2: On the Rocks                 |romantic comedy, Christmas film           |        2|tt0094678 |   60035940|
|Bachelor Mother                        |romantic comedy, Christmas film           |        2|tt0031067 |         NA|
|Bell, Book and Candle                  |Christmas film, romantic comedy           |        2|tt0051406 |     295269|
|Brazil                                 |romantic comedy, Christmas film           |        2|tt0036670 |         NA|
|Bridget Jones's Diary                  |romantic comedy, Christmas film           |        2|tt0243155 |   60020322|
|Bundle of Joy                          |romantic comedy, Christmas film           |        2|tt0049034 |         NA|
|Christmas in Connecticut               |romantic comedy, Christmas film           |        2|tt0037595 |         NA|
|Christmas in Love                      |romantic comedy, Christmas film           |        2|tt0418599 |         NA|
|Dear Secret Santa                      |romantic comedy, Christmas film           |        2|tt3210984 |         NA|
|Fitzwilly                              |romantic comedy, Christmas film           |        2|tt0061669 |   70147135|
|Four Christmases                       |romantic comedy, Christmas film           |        2|tt0369436 |   70099614|
|Ghosts of Girlfriends Past             |romantic comedy, Christmas film           |        2|tt0821640 |   70101700|
|Grumpy Old Men                         |romantic comedy, Christmas film           |        2|tt0107050 |     563572|
|Holiday Affair                         |Christmas film, romantic comedy           |        2|tt0041473 |         NA|
|It Happened on Fifth Avenue            |romantic comedy, Christmas film           |        2|tt0039502 |         NA|
|Just Friends                           |romantic comedy, Christmas film           |        2|tt0433400 |   70039185|
|Lady and the Tramp                     |romantic comedy, Christmas film           |        2|tt0048280 |     680728|
|Love Finds Andy Hardy                  |Christmas film, romantic comedy           |        2|tt0030386 |   60035256|
|Love the Coopers                       |romantic comedy, Christmas film           |        2|tt2279339 |         NA|
|Make the Yuletide Gay                  |romantic comedy, Christmas film           |        2|tt1305714 |   70119919|
|Meet John Doe                          |romantic comedy, Christmas film           |        2|tt0033891 |   15857227|
|Mongoland                              |romantic comedy, Christmas film           |        2|tt0273833 |         NA|
|New Year's Eve                         |romantic comedy, Christmas film           |        2|tt1598822 |   70189048|
|Nothing like the Holidays              |romantic comedy, Christmas film           |        2|tt1151915 |   70099616|
|Period of Adjustment                   |romantic comedy, Christmas film           |        2|tt0056341 |         NA|
|Q21498231                              |romantic comedy, Christmas film           |        2|tt5268648 |         NA|
|Q3301992                               |romantic comedy, Christmas film           |        2|tt2390281 |         NA|
|Q3339233                               |romantic comedy, Christmas film           |        2|tt0380585 |         NA|
|Remember the Night                     |Christmas film, romantic comedy           |        2|tt0032981 |   70123538|
|Scrooged                               |romantic comedy, Christmas film           |        2|tt0096061 |     940305|
|Serendipity                            |romantic comedy, Christmas film           |        2|tt0240890 |   60021634|
|Sleepless in Seattle                   |romantic comedy, Christmas film           |        2|tt0108160 |     973331|
|Station Nord                           |romantic comedy, Christmas film           |        2|tt0295633 |         NA|
|Susan Slept Here                       |romantic comedy, Christmas film           |        2|tt0047550 |         NA|
|The Apartment                          |romantic comedy, Christmas film           |        2|tt0053604 |   60011007|
|The Bishop's Wife                      |romantic comedy, Christmas film           |        2|tt0039190 |     309541|
|The Family Man                         |romantic comedy, Christmas film           |        2|tt0218967 |   60001831|
|The Family Stone                       |romantic comedy, Christmas film           |        2|tt0356680 |   70039170|
|The Holiday                            |romantic comedy, Christmas film           |        2|tt0457939 |   70045854|
|The Perfect Holiday                    |Christmas film, romantic comedy           |        2|tt0841032 |         NA|
|The Prince and Me 3: A Royal Honeymoon |romantic comedy, Christmas film           |        2|tt1094198 |         NA|
|The Santa Clause 2                     |romantic comedy, Christmas film           |        2|tt0304669 |   60024920|
|The Shop Around the Corner             |romantic comedy, Christmas film           |        2|tt0033045 |   60024404|
|The Sure Thing                         |romantic comedy, Christmas film           |        2|tt0090103 |   60029572|
|Twice Upon a Christmas                 |romantic comedy, Christmas film           |        2|tt0298580 |         NA|
|When Harry Met Sally                   |romantic comedy, Christmas film           |        2|tt0098635 |   60000226|
|While You Were Sleeping                |romantic comedy, Christmas film           |        2|tt0114924 |    1117761|
|White Christmas                        |romantic comedy, Christmas film           |        2|tt0047673 |   60003082|
|You've Got Mail                        |romantic comedy, Christmas film           |        2|tt0128853 |   18171032|

## More Details

We can use the [omdbapi package](https://github.com/hrbrmstr/omdbapi) to query [OMDb](http://www.omdbapi.com/) for additional information, especially when one of the returned movies did not have a label on Wikidata:

```R
# devtools::install_github("hrbrmstr/omdbapi")
library(omdbapi)

library(progress)
pb <- progress_bar$new(total = nrow(movies))
omdb_details <- lapply(movies$imdb_id, function(imdb_id) {
  pb$tick(); Sys.sleep(runif(1, 1, 3)) # for API
  results <- tryCatch(find_by_id(imdb_id),
                      error = function(e) { return(data.frame()) })
  return(results)
})

lapply(omdb_details, function(movie) {
  return(data.frame(
    imdb_id = movie$imdbID,
    title = movie$Title,
    year = movie$Year,
    rated = movie$Rated,
    imdb_genres = movie$Genre,
    imdb_rating = movie$imdbRating,
    stringsAsFactors = FALSE
  ))
}) %>%
  bind_rows %>%
  left_join(movies[, -1], ., by = "imdb_id") %>%
  mutate(
    imdb_url = paste0("http://www.imdb.com/title/", imdb_id, "/"),
    netflix_url = if_else(is.na(netflix_id), NA_character_, paste0("https://www.netflix.com/title/", netflix_id))
  ) %>%
  select(c(title, year, rated,
           wikidata_genres = genres, imdb_genres,
           imdb_rating, imdb_url, netflix_url)) %>%
  arrange(desc(imdb_rating), title)
```

|title                                |year |rated     |wikidata_genres                           |imdb_genres                  | imdb_rating|imdb_url                             |netflix_url                            |
|:------------------------------------|:----|:---------|:-----------------------------------------|:----------------------------|-----------:|:------------------------------------|:--------------------------------------|
|The Apartment                        |1960 |APPROVED  |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         8.3|http://www.imdb.com/title/tt0053604/ |https://www.netflix.com/title/60011007 |
|The Shop Around the Corner           |1940 |PASSED    |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         8.1|http://www.imdb.com/title/tt0033045/ |https://www.netflix.com/title/60024404 |
|Vechera na khutore bliz Dikanki      |1961 |N/A       |romantic comedy, Christmas film           |Comedy, Fantasy, Romance     |         7.8|http://www.imdb.com/title/tt0057637/ |NA                                     |
|Bachelor Mother                      |1939 |APPROVED  |romantic comedy, Christmas film           |Comedy, Romance              |         7.7|http://www.imdb.com/title/tt0031067/ |NA                                     |
|Love Actually                        |2003 |R         |romantic comedy, All-star, Christmas film |Comedy, Drama, Romance       |         7.7|http://www.imdb.com/title/tt0314331/ |https://www.netflix.com/title/60031262 |
|Meet John Doe                        |1941 |PASSED    |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         7.7|http://www.imdb.com/title/tt0033891/ |https://www.netflix.com/title/15857227 |
|Remember the Night                   |1940 |PASSED    |Christmas film, romantic comedy           |Comedy, Drama, Romance       |         7.7|http://www.imdb.com/title/tt0032981/ |https://www.netflix.com/title/70123538 |
|It Happened on Fifth Avenue          |1947 |APPROVED  |romantic comedy, Christmas film           |Comedy, Music, Romance       |         7.6|http://www.imdb.com/title/tt0039502/ |NA                                     |
|The Bishop's Wife                    |1947 |NOT RATED |romantic comedy, Christmas film           |Comedy, Drama, Fantasy       |         7.6|http://www.imdb.com/title/tt0039190/ |https://www.netflix.com/title/309541   |
|When Harry Met Sally...              |1989 |R         |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         7.6|http://www.imdb.com/title/tt0098635/ |https://www.netflix.com/title/60000226 |
|White Christmas                      |1954 |NOT RATED |romantic comedy, Christmas film           |Comedy, Musical, Romance     |         7.6|http://www.imdb.com/title/tt0047673/ |https://www.netflix.com/title/60003082 |
|Christmas in Connecticut             |1945 |NOT RATED |romantic comedy, Christmas film           |Comedy, Romance              |         7.5|http://www.imdb.com/title/tt0037595/ |NA                                     |
|A Midwinter's Tale                   |1995 |R         |Christmas film, romantic comedy           |Comedy                       |         7.3|http://www.imdb.com/title/tt0113403/ |NA                                     |
|Lady and the Tramp                   |1955 |APPROVED  |romantic comedy, Christmas film           |Animation, Adventure, Comedy |         7.3|http://www.imdb.com/title/tt0048280/ |https://www.netflix.com/title/680728   |
|Holiday Affair                       |1949 |APPROVED  |Christmas film, romantic comedy           |Comedy, Drama, Romance       |         7.2|http://www.imdb.com/title/tt0041473/ |NA                                     |
|Scrooged                             |1988 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Fantasy       |         7.0|http://www.imdb.com/title/tt0096061/ |https://www.netflix.com/title/940305   |
|The Sure Thing                       |1985 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         7.0|http://www.imdb.com/title/tt0090103/ |https://www.netflix.com/title/60029572 |
|Bell Book and Candle                 |1958 |UNRATED   |Christmas film, romantic comedy           |Comedy, Romance, Fantasy     |         6.9|http://www.imdb.com/title/tt0051406/ |https://www.netflix.com/title/295269   |
|Grumpy Old Men                       |1993 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.9|http://www.imdb.com/title/tt0107050/ |https://www.netflix.com/title/563572   |
|Serendipity                          |2001 |PG-13     |romantic comedy, Christmas film           |Comedy, Romance              |         6.9|http://www.imdb.com/title/tt0240890/ |https://www.netflix.com/title/60021634 |
|The Holiday                          |2006 |PG-13     |romantic comedy, Christmas film           |Comedy, Romance              |         6.9|http://www.imdb.com/title/tt0457939/ |https://www.netflix.com/title/70045854 |
|Love Finds Andy Hardy                |1938 |PASSED    |Christmas film, romantic comedy           |Comedy, Romance              |         6.8|http://www.imdb.com/title/tt0030386/ |https://www.netflix.com/title/60035256 |
|Mongoland                            |2001 |N/A       |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.8|http://www.imdb.com/title/tt0273833/ |NA                                     |
|Sleepless in Seattle                 |1993 |PG        |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.8|http://www.imdb.com/title/tt0108160/ |https://www.netflix.com/title/973331   |
|Bridget Jones's Diary                |2001 |R         |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.7|http://www.imdb.com/title/tt0243155/ |https://www.netflix.com/title/60020322 |
|Fitzwilly                            |1967 |N/A       |romantic comedy, Christmas film           |Comedy, Romance              |         6.7|http://www.imdb.com/title/tt0061669/ |https://www.netflix.com/title/70147135 |
|The Family Man                       |2000 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Fantasy       |         6.7|http://www.imdb.com/title/tt0218967/ |https://www.netflix.com/title/60001831 |
|While You Were Sleeping              |1995 |PG        |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.7|http://www.imdb.com/title/tt0114924/ |https://www.netflix.com/title/1117761  |
|Alice                                |1990 |PG-13     |romantic comedy, Christmas film           |Comedy, Fantasy, Romance     |         6.6|http://www.imdb.com/title/tt0099012/ |https://www.netflix.com/title/60020281 |
|Make the Yuletide Gay                |2009 |NOT RATED |romantic comedy, Christmas film           |Comedy, Romance              |         6.5|http://www.imdb.com/title/tt1305714/ |https://www.netflix.com/title/70119919 |
|Susan Slept Here                     |1954 |APPROVED  |romantic comedy, Christmas film           |Comedy, Drama                |         6.5|http://www.imdb.com/title/tt0047550/ |NA                                     |
|You've Got Mail                      |1998 |PG        |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.5|http://www.imdb.com/title/tt0128853/ |https://www.netflix.com/title/18171032 |
|Dear Secret Santa                    |2013 |PG        |romantic comedy, Christmas film           |Comedy, Family, Romance      |         6.4|http://www.imdb.com/title/tt3210984/ |NA                                     |
|Period of Adjustment                 |1962 |N/A       |romantic comedy, Christmas film           |Drama, Comedy                |         6.4|http://www.imdb.com/title/tt0056341/ |NA                                     |
|Brazil                               |1944 |APPROVED  |romantic comedy, Christmas film           |Comedy, Musical, Romance     |         6.3|http://www.imdb.com/title/tt0036670/ |NA                                     |
|Red Nose                             |2003 |N/A       |romantic comedy, Christmas film           |Comedy, Romance              |         6.3|http://www.imdb.com/title/tt0380585/ |NA                                     |
|The Family Stone                     |2005 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.3|http://www.imdb.com/title/tt0356680/ |https://www.netflix.com/title/70039170 |
|Just Friends                         |2005 |PG-13     |romantic comedy, Christmas film           |Comedy, Romance              |         6.2|http://www.imdb.com/title/tt0433400/ |https://www.netflix.com/title/70039185 |
|A Christmas Melody                   |2015 |TV-G      |romantic comedy, Christmas film           |Comedy, Music                |         6.1|http://www.imdb.com/title/tt4587740/ |NA                                     |
|Bundle of Joy                        |1956 |APPROVED  |romantic comedy, Christmas film           |Comedy, Musical              |         6.1|http://www.imdb.com/title/tt0049034/ |NA                                     |
|Nothing Like the Holidays            |2008 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         6.1|http://www.imdb.com/title/tt1151915/ |https://www.netflix.com/title/70099616 |
|All I Want for Christmas             |1991 |G         |Christmas film, romantic comedy           |Comedy, Family, Romance      |         6.0|http://www.imdb.com/title/tt0101301/ |https://www.netflix.com/title/70003044 |
|Ghosts of Girlfriends Past           |2009 |PG-13     |romantic comedy, Christmas film           |Comedy, Fantasy, Romance     |         5.7|http://www.imdb.com/title/tt0821640/ |https://www.netflix.com/title/70101700 |
|Love the Coopers                     |2015 |PG-13     |romantic comedy, Christmas film           |Comedy                       |         5.7|http://www.imdb.com/title/tt2279339/ |NA                                     |
|New Year's Eve                       |2011 |PG-13     |romantic comedy, Christmas film           |Comedy, Romance              |         5.7|http://www.imdb.com/title/tt1598822/ |https://www.netflix.com/title/70189048 |
|12 Men of Christmas                  |2009 |PG        |romantic comedy, Christmas film           |Comedy, Romance              |         5.6|http://www.imdb.com/title/tt1446201/ |NA                                     |
|Four Christmases                     |2008 |PG-13     |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         5.6|http://www.imdb.com/title/tt0369436/ |https://www.netflix.com/title/70099614 |
|The Santa Clause 2                   |2002 |G         |romantic comedy, Christmas film           |Comedy, Family, Fantasy      |         5.6|http://www.imdb.com/title/tt0304669/ |https://www.netflix.com/title/60024920 |
|Twice Upon a Christmas               |2001 |N/A       |romantic comedy, Christmas film           |Comedy, Drama, Family        |         5.5|http://www.imdb.com/title/tt0298580/ |NA                                     |
|Letters to Santa 2                   |2015 |N/A       |romantic comedy, Christmas film           |Comedy, Drama, Romance       |         5.4|http://www.imdb.com/title/tt5268648/ |NA                                     |
|North Station                        |2002 |N/A       |romantic comedy, Christmas film           |Comedy, Family, Romance      |         5.3|http://www.imdb.com/title/tt0295633/ |NA                                     |
|Max                                  |2012 |N/A       |romantic comedy, Christmas film           |Comedy                       |         5.1|http://www.imdb.com/title/tt2390281/ |NA                                     |
|Arthur 2: On the Rocks               |1988 |PG        |romantic comedy, Christmas film           |Comedy, Romance              |         4.3|http://www.imdb.com/title/tt0094678/ |https://www.netflix.com/title/60035940 |
|The Perfect Holiday                  |2007 |PG        |Christmas film, romantic comedy           |Comedy, Family, Fantasy      |         4.3|http://www.imdb.com/title/tt0841032/ |NA                                     |
|The Prince & Me 3: A Royal Honeymoon |2008 |PG        |romantic comedy, Christmas film           |Comedy, Family, Romance      |         4.2|http://www.imdb.com/title/tt1094198/ |NA                                     |
|Christmas in Love                    |2004 |N/A       |romantic comedy, Christmas film           |Comedy, Romance              |         4.1|http://www.imdb.com/title/tt0418599/ |NA                                     |

## Streaming Availability

We can use the [cablecuttr package](https://cran.r-project.org/package=cablecuttr) to query CanIStream.It to find out which of the 56 movies above we can watch that way. Unfortunately, we can only search by the movie title and when there are multiple results returned, cablecuttr picks the first one and then checks if that one is available for streaming. Which works when you're only looking up data for one movie and can pick the correct ID, but when batch-searching like this it can be kind of a crap-shoot:

```R
library(cablecuttr)
pb <- progress_bar$new(total = nrow(movies))
streaming_availability <- lapply(movies$title, function(title) {
  pb$tick(); Sys.sleep(runif(1, 1, 3)) # for API
  results <- tryCatch(suppressMessages(can_i_stream_it(title, media_type = "streaming")),
                      error = function(e) { return(data.frame()) })
  return(results)
})
names(streaming_availability) <- movies$title
bind_rows(streaming_availability, .id = "title")
```

|title                |friendly_name        |external_id | price|direct_url                                                       |short_url                                             |last_checked        |
|:--------------------|:--------------------|:-----------|-----:|:----------------------------------------------------------------|:-----------------------------------------------------|:-------------------|
|Bundle of Joy        |Youtube Free         |lXI7LOn_dfA |     0|https://www.youtube.com/watch?v=lXI7LOn_dfA                      |http://canistream.it/link/go/57224d88f5f807a40e06561a |2017-01-21 14:05:42 |
|Grumpy Old Men       |Amazon Prime Instant |B000RO840C  |     0|https://www.amazon.com/Grumpy-Old-Men-Jack-Lemmon/dp/B000RO840C  |http://canistream.it/link/go/50b29524f5f807d32e000000 |2017-01-21 11:49:58 |
|Scrooged             |Netflix Instant      |940305      |     0|http://dvd.netflix.com/Movie/Scrooged/940305                     |http://canistream.it/link/go/4f42d9c2f5f807007e00004e |2017-01-21 19:23:58 |
|Serendipity          |Netflix Instant      |60021634    |     0|http://dvd.netflix.com/Movie/Serendipity/60021634                |http://canistream.it/link/go/5600b671f5f807791e10e99c |2017-01-21 03:06:51 |
|Serendipity          |Amazon Prime Instant |B00COH0W00  |     0|https://www.amazon.com/Serendipity-John-Cusack/dp/B00COH0W00     |http://canistream.it/link/go/5600b672f5f807702210e99a |2017-01-21 03:06:53 |
|Sleepless in Seattle |Amazon Prime Instant |B007RPKWFE  |     0|https://www.amazon.com/Sleepless-Seattle-Tom-Hanks/dp/B007RPKWFE |http://canistream.it/link/go/515daf5bf5f8073f37000005 |2017-01-20 20:18:22 |