# By the way, what’s a AA?

## A taxonomy of the video game production scope

**Sep 09, 2025**

**Likes:** 0

You've probably heard terms like “AAA”, “AA”, “indie”. Maybe you’ve even heard of "III" or, brace yourself, [AAAA](https://www.forbes.com/sites/paultassi/2024/02/10/skull-and-bones-is-a-70-game-because-its-quadruple-a-says-ubisoft/).[1](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-1-170690552) But ask ten people on what those mean and you'll certainly get ten different answers. While [some](https://prolificstudio.co/blog/what-are-aa-games/) [blogs](https://inlingogames.com/blog/indie-vs-aaa-vs-aa-games/) ventured to define criteria, they remain ballpark figures.[2](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-2-170690552) Let's be honest, that non-definition might be enough for quick chats. We all understand that a ‘solodev’ title has a reduced scope compared to an ‘AA’ production, and we all agree that GTA VI will likely be the most ambitious ‘AAA’ game ever made. Then, can't we just go home and be happy with it?

The problem is: at HushCrasher, we believe that a serious discussion of the video game industry, from its financial health to its creative trends, requires a common framework. That's why we had to go down the rabbit hole of finding a clear and **objective method to classify games** , and finally conclude that using the word "indie" should be banned.

## Guess Who?

HushCrasher is a scream of rage against .·✩·.¸¸.·¯⍣✩ _intuition_ ✩⍣¯·.¸¸.·✩·. -based theories. Therefore, any _vibe-analysis_ is clearly out of the question. If only there were a way to identify games that share a similar scope without making any preconceived assumptions. The good news is there is a whole strand of data science dedicated to finding groups of similar elements based on their characteristics, known as [clustering](https://en.wikipedia.org/wiki/Cluster_analysis). 

First, we've gathered data from all games published on Steam since 2006, and enhanced it with credits from [Mobygames](https://www.mobygames.com/), a crowdsourced database on games and the people who made it. Second, we looked at characteristics that could serve as indicators of a game's scope (length and diversity of the credits, disk usage, number of available languages, etc.). Finally, we ran a clustering algorithm to identify distinct game categories, as detailed in our [research paper](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5429396).

[![](https://substackcdn.com/image/fetch/$s_!4x-f!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd8b18df8-d06a-4ce2-b6a4-6552c118bc0a_1632x2290.png)](https://substackcdn.com/image/fetch/$s_!4x-f!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fd8b18df8-d06a-4ce2-b6a4-6552c118bc0a_1632x2290.png)

It turns out **the main factors to classify a game are the length of its credits and its disk size** , far outweighing all the other metrics! And it makes sense, those two measures are tightly linked to the amount of work that was involved in making the game. Based on our methodology, we identify 4 distinct categories of games:

\- The **Kei** games. Those are what many would call 'solodev' games. Popular examples are Undertale, Papers Please, or Terraria. While they are often the work of a lone creator, they can also be made by a couple of friends or [sibl](https://www.bloomberg.com/news/newsletters/2024-11-08/how-two-latvian-brothers-created-golden-idol-a-hit-mystery-game-series)[ings](https://scalacube.com/blog/terraria/unraveling-the-origins-who-made-terraria). The term "Kei" captures this sense of small-scale, in reference to Japan's famously [tiny car](https://en.wikipedia.org/wiki/Kei_car).

\- The **Midi** games. Those are made by small and medium studios. Think of games like Hades and Valheim. These are in between the intimacy of Kei games and the larger ambition of AAs.

\- The **AA** games. This is the entry point for multi-million-dollar budgets. They are developed by large teams with hundreds of credited individuals, including contractors, and a growing number of middle management and support staff (HR, finance, etc.).

\- The **AAA** games. Here, sky's the limit. Let's just say that if a few thousands of people worked on the game and you had to buy a new SSD to install it, chances are it's a AAA.

Together they form the **Hushcrasher Classification System™ 1.0 (HCS)**. It's a tool designed to cut through the noise, categorizing games by the length of their credits and the game size. And just like that, we've invented 2 new labels for game categories. Do we hope they go mainstream? Hell yeah! If you wish to classify a game by yourself, follow our [guide](https://hushcrasher.com/tools/classification/).

Now that you know who's who let's see what we could learn from the last decade to better understand what's coming next.

## Indie and the Temple of Doom

"Why are there no _Indie ****_ category?" you may ask. Because one could award "indie" the most confusing term ever in video games. While everyone seems to agree that solodev, AA, and AAA largely refer to game scopes, this is not the case for _indie_ games. When speaking of it, people mix in lots of others characteristics: aesthetics ("indie vibe"), creative or financial freedom, team size, IP, and intention (making games "for the sake of it").[3](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-3-170690552) A good example of this is the recent confusion around [Dave the Diver](https://www.eurogamer.net/dave-the-diver-director-finally-ends-indie-debate-after-controversial-the-game-awards-2023-nomination). For instance, if you think that 'indie' means being self-published, you might be surprised to learn that:

  * A quarter of AAA games are self-published ( _e.g._ Cyberpunk 2077, Assassin's Creed, and GTA)

  * At least a quarter of Kei & Midi games, which are the types of games people would typically call 'indie', have a publisher.




We told you, this whole 'indie means self-published' is just flawed.

[![](https://substackcdn.com/image/fetch/$s_!iCc1!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F72933a36-9b27-4eef-82bd-d81a27496cc2_2001x1259.png)](https://substackcdn.com/image/fetch/$s_!iCc1!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F72933a36-9b27-4eef-82bd-d81a27496cc2_2001x1259.png)

## The ~~Indiepocalypse~~ Keipocalypse

In the last decade, it became possible for anyone to develop and publish a game - since the [Steam Direct](https://steamcommunity.com/games/593110/announcements/detail/1328973169870947116?l) program in 2017, getting your game on the platform only requires a $100 fee. Naturally, competition grew fierce. We've seen a massive surge in Kei games, sometimes referred to as the [indie](https://www.gamedeveloper.com/business/the-5-myths-of-the-indiepocalypse)[poca](https://galyonk.in/on-indiepocalypse-what-is-really-killing-indie-games-3da3c3a1ea76)[lypse](https://www.gamedeveloper.com/business/the-indie-bubble-revisited-or-are-we-all-totally-doomed-or-just-regular-doomed-). The number of Kei game releases has been multiplied by 16 in a matter of years. Today, they account for more than 7 out of 10 releases. This is without a doubt the greatest transformation in this industry over the past decade. Meanwhile, the share of A-games hasn't diminished, representing a stable 3% of all published games.

[![](https://substackcdn.com/image/fetch/$s_!medM!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4b716cea-f5c3-4126-9f4a-4a1972aec717_2076x1259.png)](https://substackcdn.com/image/fetch/$s_!medM!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F4b716cea-f5c3-4126-9f4a-4a1972aec717_2076x1259.png)

Sure, there are more Kei games available, but are people actually buying them? The truth is: the shock was so important that the market simply couldn't absorb it. Despite making up 75% of new releases in 2024, the share of reviews (a good [proxy for sales](https://vginsights.com/insights/article/how-to-estimate-steam-video-game-sales)) allocated to Kei games hasn't changed for a decade. It remained remarkably stable, never getting above ~25%.

[![](https://substackcdn.com/image/fetch/$s_!x5JZ!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04f2ba25-c06e-4fda-bb46-aa4d8ed1dd93_2076x1259.png)](https://substackcdn.com/image/fetch/$s_!x5JZ!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04f2ba25-c06e-4fda-bb46-aa4d8ed1dd93_2076x1259.png)

Of course, not all games are created equal. Many are never played; in fact, 4 out of 10 games released in 2024 haven't even received ten reviews.[4](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-4-170690552) Some are likely bad, but most are certainly just less visible, lost in the overwhelming flood of competing titles. This is where the real picture comes in: Kei games have definitely swamped the market, but they haven't exactly taken away the sales. If there's competition, it’s among Kei games themselves. What we're seeing is an almost perfect split: each segment claiming a quarter of the market.

[![](https://substackcdn.com/image/fetch/$s_!7NWa!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04ad677a-3d14-4680-997b-bfa3984827b3_2086x1259.png)](https://substackcdn.com/image/fetch/$s_!7NWa!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F04ad677a-3d14-4680-997b-bfa3984827b3_2086x1259.png)

With a flood of new games and no change in market share, the median revenue per game collapsed by an astounding 97%—from $80k in 2012 to below $3k in 2018.[5](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-5-170690552)

On a more positive note, the "Keipocalypse" is not just about destruction. The very same factors that led to market saturation—lower entry costs and facilitated distribution—have also led to a remarkable diversification of the industry. Developers can now create titles for very specific niches, knowing that even a few hundred sales can make the project worthwhile.

## Legend of Leagues

Players won't stop buying AAA because of the latest Kei game. In fact, they are probably not even the same players at all (and this might be a story for another time). This segmentation is also reflected in their retail prices, which are almost evenly spaced between each category. A Kei game costs only a few bucks, around $17 for Midi games, $40 for AAs, and $60 for most AAAs available on Steam.

[![](https://substackcdn.com/image/fetch/$s_!e42C!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6d949c6c-6fee-431d-9002-44cd38ed3a99_2001x1259.png)](https://substackcdn.com/image/fetch/$s_!e42C!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6d949c6c-6fee-431d-9002-44cd38ed3a99_2001x1259.png)

## Why don't we get more Open World-Platformers

A game's scope inherently dictates its genre possibilities, which means that by setting that scope, developers often tie their hands creatively. A Kei open-world would be a suicide mission, while hiring thousands of people to create a simple 2D platformer may be interesting, but would certainly be a money pit.

One way to gauge these differences is to look at the game tags that are _over-represented_ or _under-represented_ within each group. This reveals the usual suspects: 'Multiplayer' and 'Co-op' are common for A-games (AA and AAA) while '2D' and 'Pixel-Graphics' are distinctive of smaller scopes. This makes sense from an economic perspective, as the latter are much cheaper to make than the former. However, recent multiplayer Kei-hits such as _Lethal Company_ and _Peak_ might be a turning point.

[![](https://substackcdn.com/image/fetch/$s_!EshI!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa10148d6-7e4b-48d3-9f65-3b1391cdd7a7_2001x1274.png)](https://substackcdn.com/image/fetch/$s_!EshI!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fa10148d6-7e4b-48d3-9f65-3b1391cdd7a7_2001x1274.png)

The choice of scope even goes so far as to influence the type of creative risks a developer is willing to take. For instance, 3% of Kei and Midi games have the 'Experimental' tag, which is almost completely absent from A-games. Meanwhile, 'Remake' accounts for ~5% of premium games - larger studios, with more at stake, often prefer the safer bet of a known success.

## AAAs cost 10 times more than AAs

What’s the one thing we can’t leave out when talking about game scope? The budget. It’s time to talk numbers. In our next article, we focus on how much it costs to make a game. Subscribe to our newsletter to be kept updated when new article comes out!

[![How much does it cost to make a video game?](https://substackcdn.com/image/fetch/$s_!Sl2o!,w_140,h_140,c_fill,f_auto,q_auto:good,fl_progressive:steep,g_auto/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe1fe6df3-f605-4340-8ac7-ca76262eabae_2400x1483.png)

#### How much does it cost to make a video game?

[Julie Belzanne](https://substack.com/profile/20697402-julie-belzanne) and [Antoine Mayerowitz](https://substack.com/profile/17471632-antoine-mayerowitz)·Nov 4[Read full story](https://hushcrasher.substack.com/p/how-much-does-it-cost-to-make-a-video)](https://hushcrasher.substack.com/p/how-much-does-it-cost-to-make-a-video)

Thanks for reading! This post is public so feel free to share it.

[Share](https://hushcrasher.substack.com/p/taxonomy-of-games?utm_source=substack&utm_medium=email&utm_content=share&action=share&token=eyJ1c2VyX2lkIjozNDkyODg2MDAsInBvc3RfaWQiOjE3MDY5MDU1MiwiaWF0IjoxNzYyOTE2NzQ4LCJleHAiOjE3NjU1MDg3NDgsImlzcyI6InB1Yi01NTkzNzk1Iiwic3ViIjoicG9zdC1yZWFjdGlvbiJ9.7-gUWQ6uJscY-CcSWUEtmE_IPH3ZI0dLj4BPsa0Dd5M)

[1](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-anchor-1-170690552)

Hopefully it won't go any further than that because AAAAA is already taken by our lovely French [Andouillette](https://behind-the-french-menu.blogspot.com/2012/06/andouillettes-strange-sausages-of.html).

[2](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-anchor-2-170690552)

As a quick side-fact, even classifying game genres is still an unsolved issue in academia. See this [meta-analysis](https://doi.org/10.1371/journal.pone.0299819).

[3](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-anchor-3-170690552)

Mathews, C. C., & Wearn, N. (2016). [How are modern video games marketed?](https://link.springer.com/article/10.1007/s40869-016-0023-2). The computer games journal, 5(1), 23-37.

[4](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-anchor-4-170690552)

As of September 9 2025, out of the 18639 games released in 2024, 8296 have 9 reviews or less as recorder by [SteamDB](https://steamdb.info/stats/releases/).

[5](https://hushcrasher.substack.com/p/taxonomy-of-games#footnote-anchor-5-170690552)

Revenue estimates from [Gamalytic](https://gamalytic.com/). For a fair comparison, we consider the revenue in the first year after the release. 
