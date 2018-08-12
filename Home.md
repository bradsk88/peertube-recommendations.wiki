# PeerTube Recommendations

## Initial thoughts

I’m recording some thoughts here, informally.  There are a great many ways that we could go about solving this problem.  Let’s start by trying something.  We can pivot if we need to.

## Integration with PeerTube

First of all, I think that YouTube is an excellent example of how the PeerTube network of federated instances (The “fediverse”) should operate.  The paradigm of “user watches video, platform recommends several videos, user watches more videos due to successful recommendations” is a good model and we ought to imitate it.

I propose that we make “recommenders” a concept that is native to the standard PeerTube instance implementation.  I imagine a section of the UI cordoned off for recommendations, and the UI sending video watching statistics to the recommender as the user continues to use the platform.

Building on the above, I would propose that users may choose which recommender they wish to use.  I foresee the fediverse having a clear winner: a “standard” recommender that most people will choose to use because it works well for the majority of cases.  However, I can also imagine having “kid friendly”, “safe for work” and other, more specialized recommenders.  Personally, I can imagine myself using different recommenders while I’m doing different activities: working out, programming, sleeping, binge watching videos, etc.

One point I would like to emphasize is that the user should always understand which recommender is being used to surface their videos and ideally all recommenders should be open-sourced to get rid of any “conspiracy” worries such as those which currently haunt YouTube - wherein content creators believe YouTube is building their recommendation algorithm to give unfair advantage to certain parties.

# First Recommender - Implementation

My naive assumption is that a bayesian network would make an excellent recommender.

Something simple like:

Inputs:
* ID of video being watched
* Maybe: user demographic information
   * This is likely information the user would provide to the recommender itself.

Data in system:
* Data store of tuples in the form
   * (indexed) Origin video ID 
      * what video did they come from
   * Coincidental Video ID
      * What video did they watch after the origin
   * Experience
      * View length
         * When transitioning from origin->coincidental, what percentage of the video did the user watch.  Higher is better.
      * Likes/Dislikes
         * Not currently supported by PeerTube - but probably will be soon.
         * Higher ratio of likes/dislikes is better.


Output
* List of N vidoes, sorted by % likelihood that the user will both watch and enjoy (like) the coincidental/destination video.

### Example:

(We will ignore demographic info for now.  While important, I believe it will only serve to supplement the model described above and demonstrated below)

Origin video:
```
ID: 1
```
  
Coincident Videos: 
```
[  
        Video:  
                Origin ID: 1  
                ID: 2  
                Avg View Length: 50%  
        Video:  
                Origin ID: 1  
                ID: 3  
                Avg View Length: 100%  
]  
```
  
Output would be, in order: 
```
[  
  
        Video:  
                - ID: 3  
                - Expected Satisfaction: 100%  
  
        Video:  
                - ID: 2  
                - Expected Satisfaction: 50%  
] 
```

## The inevitable problem of many coincident results 

Using the strategy above, we encounter a problem wherein a single origin video has been followed up by a large variety of coincident videos.  Let’s say 1 million users watched video 1 and then each went on to watch a entirely unique coincident video.  This means, when recommending videos to a user based on their current video (Video 1), we will have to analyze 1 million other videos and prioritize them, all in the space of a single HTTP request.

To alleviate this issue, we can use an inverted index.

When a user finishes watching video X, we will trigger an asynchronous task to do the following work:

1. Get the origin video ID (video O)
   * The recommender will track the user’s short term (and maybe long-term) viewing history, so this should be as simple as looking up said history and inferring the origin video ID.
   * We can also track a unique “viewing ID” to handle the case where a user watches the same video multiple times in a short time-window.
1. Look up the most recent stats aggregation for [video O -> video X]
   * This will have been stored during a previous iteration of the task we’re currently outlining.
   * We may want to calculate these stats aggregations on a weekly or monthly basis to give more timely recommendations and avoid having “stale” recommendations.
   * Of course, have a sane fallback for if no prior data exists.  Probably provide a recommendation based on video tag similarity, description similarity, transcription text similarity, etc.
1. Compute a new stats aggregation
* Let’s say the previous stats aggregation was:  
Likelihood of full viewing: 50%  
Number of viewings: 2  
* And let’s say the current viewing saw the user watching the entire video.

  We would compute the new likelihood like so:
```
                L = ((2 * .50) + (1 * 1.0)) / 3
                L = 0.66...f
```

These aggregations would be stored in a record like:       
```
                        (Record Kind: “Recommendation”)
                        INDEXED: Origin Video ID [origin]: 1
                         Recommended Video ID [video_id]: 2
                        INDEXED: Likelihood of successful recommendation [p]: 0.66
```                     
Now that this background task has completed.  If a user requests recommendations for an origin video, we will simply look up the the top 10 recommendations, keyed by that origin ID, in descending order of [p].

We can even pre-sort the recommendations table by [p], effectively making this an indexed-value table scan with a very small limit, which can be highly performant.
                        
## Considerations for the inverted index

It will take some non-zero amount of time for the task to finish computing the new [p] value following a tracked view.  During this time, another user may request a recommendation using the same origin video ID.  In this case, we would just refer to the previously calculated [p] values.  Having these recommendations update immediately is of low importance.  As long as they are computed within the scope of a couple minutes, I think the user experience should be satisfactory.

Incorporating information such as demographic info, etc, will simply require us to build a composite key.  So, instead of looking up ordered [p] values by the origin ID alone, we would look them up using a composite index. I.e.

Look up all of the recommendations for: females, 20-25, for origin ID 1 and order by [p].  The performance of this query should be similar to that of the simple origin ID lookup.

We may want to keep the demographics, etc. in seperately indexed fields however.  Because we may fall short when trying to look up recommendations for a specific demo (i.e. not enough previous data for that demo), so we would want to do an additional lookup, removing specifics, until we had compiled a list of the minimum required size.  

Again, we can precompute these recommendations using a static set of demographics, etc. to avoid the need for multiple queries in a single request.

It should be noted that this problem becomes less of issue as more and more people use the recommendation service.