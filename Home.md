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

# setup the OAuth stuff for Twitter
twitter_setup(consumer.key, consumer.secret, oauth.token, oauth.token.secret)

# grab 300 tweets -- there is a limit, on how many can be pulled
# I'm working on getting around this!
tweets <- get_tweets(user,300)

# build the transition matrix
my.horse <- make_horse(tweets)

# generate a tweet
neigh(my.horse)