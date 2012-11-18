# Welcome to the `horse` wiki!

This package is silly.

Here is a simple example:

```{r}
# a simple example of using horse

# load
library(horse)

# YOUR twitter dev keys, see dev.twitter.com to get some
consumer.key <- ""
consumer.secret <- ""
oauth.token <- ""
oauth.token.secret <- ""

# which unlucky person will be Markovified?
user <- "hadleywickham"

# grab 1000 tweets
tweets <- get_tweets(user,consumer.key, consumer.secret, oauth.token, oauth.token.secret,1000)

# build the transition matrix
my.horse <- make_horse(tweets)

# generate a tweet
neigh(my.horse)
```