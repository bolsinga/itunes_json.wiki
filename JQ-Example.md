When diving into this data, I decided to try to figure out some `JQ` for older repairs to see if the automated tools could find similar things. I found `jq` syntax perplexing, so this is saving what I used for the future.

json repair song names

`perl -MJSON -e '@text=(<>);print to_json(from_json("@text", {relaxed=>1}), {pretty=>1})' ~/Documents/code/git/web_data/itunes-repair.json | jq '.[] | select ( .fix.song  ) | select ( .problem.album | contains ("Beethoven") | not ) '`