links
* https://www.allthingsdistributed.com/articles.html


## 2026

**The invisible engineering behind Lambda’s network \| All Things Distributed**

"When you’re running a single application on a single machine, the topology is trivial. But when you’re running millions of lightweight virtual machines on shared hardware, each needing its own isolated network path, its own security boundaries, and the ability to connect to a customer’s private network, the topology becomes one of the most consequential design decisions that you make. Every device you add, every rule you create, every tunnel you establish has a cost in latency, CPU, and memory. And those costs multiply with density. Get the topology right and builders just see fast, reliable connectivity."  
[https\://www\.allthingsdistributed.com/2026/04/the-invisible-engineering-behind-lambdas-network.html\#:\~:text=When%20you%E2%80%99re%20running,fast%2C%20reliable%20connectivity](https://www.allthingsdistributed.com/2026/04/the-invisible-engineering-behind-lambdas-network.html#:~:text=When%20you%E2%80%99re%20running,fast%2C%20reliable%20connectivity).

**S3 Files and the changing face of S3 \| All Things Distributed**

"Not out of the woods

Deciding on this stage and commit thing was one of those design decisions that provided some boundaries and separation of concerns. It gave us a clear structure, but it didn’t make the hard problems go away. The team still had to navigate real tradeoffs between file and object semantics, performance, and consistency. Let me walk through a few examples to show how nuanced these two abstractions really are, and how the team approached these decisions."  
[https\://www\.allthingsdistributed.com/2026/04/s3-files-and-the-changing-face-of-s3.html\#:\~:text=Not%20out%20of,approached%20these%20decisions](https://www.allthingsdistributed.com/2026/04/s3-files-and-the-changing-face-of-s3.html#:~:text=Not%20out%20of,approached%20these%20decisions).

**A chat with Byron Cook on automated reasoning and trust in AI systems \| All Things Distributed**

"There’s a quote that inspires me on this topic, from Christopher Strachey:

“It has long been my personal view that the separation of practical and theoretical work is artificial and injurious. Much of the practical work done in computing, both in software and in hardware design, is unsound and clumsy because the people who do it have not any clear understanding of the fundamental design principles of their work. Most of the abstract mathematical and theoretical work is sterile because it has no point of contact with real computing.”

In my experience, the best theoretical work is performed when under pressure from real-life challenges and events, including the invention of the digital computer itself. Amazon does a great job of cultivating this environment, giving us just enough pressure that we stay out of our comfort zone, but giving us enough space to go deep and innovate."  
[https\://www\.allthingsdistributed.com/2026/02/a-chat-with-byron-cook-on-automated-reasoning-and-trust-in-ai-systems.html\#:\~:text=There%E2%80%99s%20a%20quote,deep%20and%20innovate](https://www.allthingsdistributed.com/2026/02/a-chat-with-byron-cook-on-automated-reasoning-and-trust-in-ai-systems.html#:~:text=There%E2%80%99s%20a%20quote,deep%20and%20innovate).

**Now Go Build CTO Fellowship: Season 2 \| All Things Distributed**

"What makes this group unique are their journeys to become builders. A lawyer who understands the refugee experience. An international relations graduate who knows reproductive health policy. A student from Mali who saw firsthand what the education system in his country was failing to provide. And rather than waiting for technologists to show up and solve their problems, they picked up the tools themselves and got to work. It’s a scrappiness I’ve seen in the best builders I’ve worked with over two decades at Amazon, and the Fellowship exists to help them go further, faster."  
[https\://www\.allthingsdistributed.com/2026/07/now-go-build-cto-fellowship-season-2.html\#:\~:text=What%20makes%20this,go%20further%2C%20faster](https://www.allthingsdistributed.com/2026/07/now-go-build-cto-fellowship-season-2.html#:~:text=What%20makes%20this,go%20further%2C%20faster).

**On building scalable control planes \| All Things Distributed**

"When I look at the broader industry today, I see echoes of that same pressure playing out at a scale I did not expect, because the arrival of agentic coding has driven the cost of writing software down to almost nothing, and that pushes the hard part of the work somewhere else. When code is cheap, the bottleneck moves to judgment, to figuring out what to build, how to ship it safely, and how to anticipate what your customers will need before they ask. That is the same shift a good control plane makes for the people who build on it, taking the invisible work of keeping infrastructure alive off their plate so they can spend their attention on their customers, only now it is happening to software development as a whole, and even a single-person team feels the need to scale out.

I am not going to pretend I know what building software will look like a year from now, because we are in the middle of a remodel and the walls are still open. What I do know is that it is much easier to move fast when you are standing on a foundation that will not crack under you, and that the problems worth spending a career on have always been the ones that need your judgment rather than your ability to keep the bookkeeping layer from falling over. My hope is that DSQL gives the next generation of builders that foundation, and gives them back the time to go look around corners for their customers, which is the part I always wished we had more room for at EC2.

And as Werner says: “Now, go build.”"  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=When%20I%20look,Now%2C%20go%20build.%E2%80%9D](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=When%20I%20look,Now%2C%20go%20build.%E2%80%9D)

**On building scalable control planes \| All Things Distributed**

"Taking off the rose-tinted glasses  
If you’re still with me, you’re probably thinking to yourself: “what’s the catch?”

As a relatively new service, there are features that we just don’t support yet. Some of these are gaps that we’re actively filling. Others are more nuanced, and we want to take our time to make sure we build the right thing. A good example is foreign key constraints. Foreign key constraints are a classic database feature that can be very useful and aren’t fundamentally hard to implement. However, foreign keys can also be dangerous at scale. We want to get this right, and that takes time.

One of the advantages of running Postgres on a single node is that it maintains the working set in memory, and cached reads are insanely fast. Real architectures are more complicated though. For example, a control plane using Postgres would run across multiple availability zones and put a connection multiplexing proxy in front of the database. These are necessary steps for availability and scale, but they increase latency. When you build on DSQL, you don’t need to manage these things yourself. You get good (though not quite single-node Postgres good) latency that remains consistent as your application scales. This is exactly what I want as a control plane builder. Yes, I want fast, but I care even more about predictable latency as my application scales."  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=Taking%20off%20the,my%20application%20scales](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=Taking%20off%20the,my%20application%20scales).

**On building scalable control planes \| All Things Distributed**

"My first job at EC2 was health-checking the fleet, pinging every server and trying to figure out if it was healthy or not, and what I found was the opposite of magic. Things were failing constantly. Hosts were going down, hardware misbehaving, disks dying. I had seen the underbelly of EC2 and it was chaotic. My mental model had gone from “servers are precious things you protect” to “everything is on fire all the time.”

It took a while to shake that feeling, but what I would eventually come to realize was that these failures were tiny drops in an enormous ocean of things working fine. The system was just operating at a scale where failures were a constant, a statistical certainty rather than an emergency. And the thing that made it possible to run a service at that scale without a human responding to every failure, the thing keeping everything humming, was the control plane.

One way or another, my years at AWS have been spent working on control planes. Every AWS service has one, and I like to think of them as our unsung heroes. The better they work, the less anyone notices them. They’re the reason you don’t have to name your servers, and the reason that when hardware fails, you as a customer never have to deal with it. I’ve gotten to build control planes for two major AWS services: EC2, and DSQL. They’re nearly a decade apart, yet the hard lessons from building one led directly to the design of the other, and that’s the story I want to tell today.

What is a contro"  
[https\://www\.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html\#:\~:text=My%20first%20job,is%20a%20control](https://www.allthingsdistributed.com/2026/08/on-building-scalable-control-planes.html#:~:text=My%20first%20job,is%20a%20control)

**DuckDB and the changing physics of analytics \| All Things Distributed**

"One place where the physics have changed an awful lot and have wildly influenced system design is in data processing. Processing data, especially for reasonably sophisticated queries, turns into a very complicated systems problem very quickly. There’s a direct tension between the complexity of the query and the scale of the data being processed, which is that data dependencies between data in different parts of a data set make parallelization difficult and inefficient because you need more and more fast memory to work across those dependent bits of data, and parallelization, either because of distribution or concurrency control, inevitably means doing stuff that complicates and slows down that memory. For this reason, processing tasks are always easiest and most efficient to deal with on a single, fast computer, BUT, the volume of data that we deal with just keeps growing and growing. And so, when we need to process really big data sets and the constrained resource (the physics of the day) is our ability to read it fast enough – where the NIC or the disk on a single server just can’t even make it through the volume of data we want to process in, say, a single day — we tend to reach for distributed processing tools. We find ways to partition the processing task, we spread it out across a lot of parallel servers, we do as much as we can in partitioned parallel execution, and then we combine the results (hopefully as a much more compact set of intermediate data with a lot less work required) into a single answer."  
[https\://www\.allthingsdistributed.com/2026/08/duckdb-and-the-changing-physics-of-analytics.html\#:\~:text=One%20place%20where,a%20single%20answer](https://www.allthingsdistributed.com/2026/08/duckdb-and-the-changing-physics-of-analytics.html#:~:text=One%20place%20where,a%20single%20answer).


## 2025

https://www.allthingsdistributed.com/2025/05/just-make-it-scale-an-aurora-dsql-story.html

But after a few weeks, it compiled and the results surprised us. The code was 10x faster than our carefully tuned Kotlin implementation – despite no attempt to make it faster. To put this in perspective, we had spent years incrementally improving the Kotlin version from 2,000 to 3,000 transactions per second (TPS). The Rust version, written by Java developers who were new to the language, clocked 30,000 TPS.

This was one of those moments that fundamentally shifts your thinking. Suddenly, the couple of weeks spent learning Rust no longer looked like a big deal, when compared with how long it’d have taken us to get the same results on the JVM. We stopped asking, “Should we be using Rust?” and started asking “Where else could Rust help us solve our problems?

https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html

Time and time again we have seen that lowering the barrier for entry doesn’t eliminate the need for human expertise, it amplifies it. Generative AI lets us generate code in seconds, but if you put garbage in, you get really convincing garbage out. The AI doesn’t sit in budget meetings where leadership debates whether to optimize for cost or performance. It doesn’t understand that the customer service system needs five 9s of uptime while the internal reporting dashboard can go down during peak sales periods. It can’t read between the lines when a stakeholder says, “make it fast” but might mean “make it cheap.” The politics, the constraints, the unspoken priorities that shape every technical decision are nuanced and require a developer who understands why it matters to the humans who pay for it and the humans that will use it.

https://www.allthingsdistributed.com/2025/11/tech-predictions-for-2026-and-beyond.html#:~:text=Time%20and%20time,will%20use%20it.

https://www.allthingsdistributed.com/2025/05/just-make-it-scale-an-aurora-dsql-story.html

https://www.allthingsdistributed.com/2025/08/removing-friction-from-sage-maker-development.html

https://www.allthingsdistributed.com/2025/10/better-with-age.html

https://www.allthingsdistributed.com/2025/10/what-is-ussd-and-who-cares.html

Not everything needs to be engineered to the level of Apollo 11’s guidance computer. Sure, it’s a pinnacle of constraints-driven design using a measly 4KB of RAM to get astronauts to the moon and back safely. But that’s bespoke engineering for an extraordinary mission. The best engineering blends into the background of everyday life. You don’t think about driving your car or paying for groceries. No one writes headlines when someone sends money from Lagos to Kigali or uploads a file to S3. When technology works so well that it’s practically invisible—that’s probably the best compliment you can get.

As builders, it’s our job to abstract away the complex, to find elegant solutions for hard problems. And when we get it right, it can be a beautiful thing. But we need to avoid the temptation to engineer for the sake of engineering, and to always work backward from the needs of our customer.

That’s why what’s happening in Sub-Saharan Africa isn’t just impressive in a regional context, it’s a blueprint to build more resilient, efficient, cost-aware systems anywhere in the world.




## 2024
## 2023
## 2022
## 2021
## 2020
## 2019
## 2018
## 2017
## 2016
## 2015
## 2014
## 2013
## 2012
## 2011
## 2010
## 2009
## 2008
## 2007
## 2006



## 2005

**Feeds Redirected**

December 22, 2005 • 143 words

I have redirected the rss & atom feeds at weblogs.cs.cornell.edu to the their new home at http://www.allthingsdistributed.com/. I used a permanent redirect so I am hoping that bloglines and other aggregators will eventually figure out that they should start polling those feeds directly instead of continue to be redirected by the old site.

**The Return & The Move**
A lot of things happened in that past months that were worthwhile writing about. New distributed systems and architectural insights, great conversations, new gadgets, good books, interesting articles and conferences, and some very cool new Amazon.com technologies (e.g. [Mechanical Turk](http://www.mturk.com/) and [the public access to Alexa](http://websearch.alexa.com/welcome.html)). However I thought that it was appropriate to first move the weblog from the Cornell servers to a personal place. That took a while to materialize, but I believe I now have everything in place to execute this move.

**Two Recommended Essayists**
There are two online technology essay writers who I truly enjoy reading: [Scott Berkun](http://www.scottberkun.com/) and [Paul Graham](http://www.paulgraham.com/). Paul is probably the more well known of the two given his [Hacker and Painters](http://www.amazon.com/exec/obidos/tg/detail/-/0596006624/) book, but I think that both have a unique insights in the software industry and the development process. Both are excellent writers who take a deeper, philosophical look at human nature and the specifically the traits of professionals,